---
title: "Mạng VPC & Bảo mật"
date: 2026-12-04
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

#### 1. Quy hoạch hạ tầng mạng Multi-AZ

Để đảm bảo hệ thống **PulseFit** vừa có tính sẵn sàng cao (trải trên 2 Availability Zones) vừa cô lập được lớp xử lý và dữ liệu khỏi Internet công cộng, ta quy hoạch một Custom VPC với dải IP `10.0.0.0/16` tại Region `ap-southeast-2`:

| Thành phần mạng | CIDR Block | Availability Zone | Mục đích sử dụng |
| :--- | :--- | :--- | :--- |
| **VPC (`pulsefit-vpc`)** | `10.0.0.0/16` | Region `ap-southeast-2` | Mạng ảo riêng cho toàn bộ hệ thống PulseFit |
| **`pulsefit-public-subnet-1`** | `10.0.1.0/24` | `ap-southeast-2a` | Chứa Application Load Balancer & NAT Gateway (AZ1) |
| **`pulsefit-public-subnet-2`** | `10.0.2.0/24` | `ap-southeast-2b` | Chứa Application Load Balancer & NAT Gateway (AZ2) |
| **`pulsefit-private-subnet-1`** | `10.0.11.0/24` | `ap-southeast-2a` | Chứa ECS Fargate Task & Amazon RDS (AZ1) |
| **`pulsefit-private-subnet-2`** | `10.0.12.0/24` | `ap-southeast-2b` | Chứa ECS Fargate Task & Amazon RDS Standby (AZ2) |

---

#### 2. Tạo VPC, Subnets, Internet Gateway & NAT Gateway

Bạn có thể tạo nhanh toàn bộ hạ tầng mạng bằng trình hướng dẫn **VPC and more** hoặc tạo thủ công từng thành phần:

1. Mở **VPC Console → Your VPCs → Create VPC**.
2. Chọn **Resources to create**: **`VPC and more`**.
3. Điền các thông số cấu hình:
   * **Name tag auto-generation**: `pulsefit`
   * **IPv4 CIDR block**: `10.0.0.0/16`
   * **Number of Availability Zones (AZs)**: **`2`**
   * **Number of public subnets**: **`2`** (`10.0.1.0/24`, `10.0.2.0/24`)
   * **Number of private subnets**: **`2`** (`10.0.11.0/24`, `10.0.12.0/24`)
   * **NAT gateways**: Chọn **`1 per AZ`** (khớp sơ đồ Production Multi-AZ) hoặc **`In 1 AZ`** nếu muốn tiết kiệm chi phí khi thực hành.
   * **VPC endpoints**: `None` *(có thể bổ sung S3 Gateway Endpoint nếu cần)*
   * **DNS options**: Đánh dấu chọn cả **`Enable DNS hostnames`** và **`Enable DNS resolution`**.
4. Bấm **Create VPC** và chờ khoảng 1–2 phút để AWS tự động tạo VPC, Internet Gateway, NAT Gateway và gắn Route Tables tương ứng.

{{% notice tip %}}
**Lưu ý chi phí NAT Gateway:** Mỗi NAT Gateway tính phí theo giờ (~$0.045–$0.059/giờ tùy Region) + lưu lượng xử lý. Khi thực hành bài lab cá nhân, bạn có thể chọn **1 NAT Gateway (`In 1 AZ`)** thay vì `1 per AZ`, và nhớ xóa NAT Gateway + Release Elastic IP ở Phần 5.7 ngay sau khi kiểm thử xong.
{{% /notice %}}

5. Kiểm tra lại bảng định tuyến (**Route Tables**):
   * **Public Route Table** (gắn với 2 Public Subnets): phải có route `0.0.0.0/0` trỏ về **`igw-...` (Internet Gateway)**.
   * **Private Route Table** (gắn với 2 Private Subnets): phải có route `0.0.0.0/0` trỏ về **`nat-...` (NAT Gateway)** để ECS Fargate có thể kéo image từ ECR, đọc Secrets Manager và gọi ra Gmail SMTP / Gemini API.

![Sơ đồ VPC Resource Map trên AWS Console](/images/5-Workshop/5.3-Network-Security/vpc-resource-map.png)

---

#### 3. Thiết lập chuỗi Security Groups phân tầng

Để áp dụng mô hình bảo mật nhiều lớp (*Defense in Depth*), ta tạo 3 Security Groups tham chiếu chéo lẫn nhau: không một kết nối nào từ Internet có thể đi thẳng vào container ECS hay cơ sở dữ liệu RDS.

##### Bước 3.1: Security Group cho Application Load Balancer (`pulsefit-alb-sg`)
1. Vào **VPC Console → Security Groups → Create security group**.
2. Đặt tên **`pulsefit-alb-sg`**, chọn VPC `pulsefit-vpc`.
3. Thêm **Inbound rules**:
   * Type: `HTTP` | Port: `80` | Source: `0.0.0.0/0`
   * Type: `HTTPS` | Port: `443` | Source: `0.0.0.0/0`
4. Giữ Outbound mặc định (hoặc giới hạn port `8081` tới `pulsefit-ecs-sg` sau khi tạo xong bước 3.2).

##### Bước 3.2: Security Group cho ECS Fargate Service (`pulsefit-ecs-sg`)
1. Tạo Security Group tên **`pulsefit-ecs-sg`** trong `pulsefit-vpc`.
2. Thêm **Inbound rule**:
   * Type: **`Custom TCP`** | Port range: **`8081`** | Source: **`Custom` → chọn `pulsefit-alb-sg`**.
   *(Điều này đảm bảo chỉ có Load Balancer mới được phép gọi vào cổng `8081` của Spring Boot).*
3. Giữ **Outbound rule** `All traffic` → `0.0.0.0/0` để container kết nối được MySQL, ECR, Secrets Manager, CloudWatch, Gemini API và SMTP.

##### Bước 3.3: Security Group cho Amazon RDS MySQL (`pulsefit-rds-sg`)
1. Tạo Security Group tên **`pulsefit-rds-sg`** trong `pulsefit-vpc`.
2. Thêm **Inbound rule**:
   * Type: **`MYSQL/Aurora`** | Port range: **`3306`** | Source: **`Custom` → chọn `pulsefit-ecs-sg`**.
   *(Chỉ những container gắn `pulsefit-ecs-sg` mới được kết nối vào database).*

| Security Group | Tầng áp dụng | Inbound (Port ← Source) |
| :--- | :--- | :--- |
| **`pulsefit-alb-sg`** | Public Subnets (ALB) | `80`, `443` ← `0.0.0.0/0` |
| **`pulsefit-ecs-sg`** | Private Subnets (ECS Fargate) | `8081` ← `pulsefit-alb-sg` |
| **`pulsefit-rds-sg`** | Private Subnets (RDS MySQL) | `3306` ← `pulsefit-ecs-sg` |

![Cấu hình Security Groups phân tầng](/images/5-Workshop/5.3-Network-Security/security-groups.png)

---

#### 4. Kiểm tra kết quả

Chạy lệnh AWS CLI (hoặc kiểm tra trên giao diện VPC Console) để xác nhận đủ 4 subnet và 3 Security Group đã được tạo đúng VPC:

```powershell
aws ec2 describe-vpcs --filters "Name=tag:Name,Values=pulsefit-vpc" --region ap-southeast-2 --query "Vpcs[*].[VpcId,CidrBlock,State]" --output table
aws ec2 describe-security-groups --filters "Name=group-name,Values=pulsefit-*" --region ap-southeast-2 --query "SecurityGroups[*].[GroupName,GroupId]" --output table
```