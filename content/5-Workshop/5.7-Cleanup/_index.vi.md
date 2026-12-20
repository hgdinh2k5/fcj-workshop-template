---
title: "Dọn dẹp tài nguyên"
date: 2026-12-04
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

#### Tổng kết Workshop

Chúc mừng bạn đã hoàn thành quá trình triển khai **PulseFit Gym Management System** lên **Amazon ECS Fargate** cùng hạ tầng VPC Multi-AZ, RDS MySQL, GitHub Actions CI/CD, AWS WAF và CloudWatch/CloudTrail.

{{% notice warning %}}
**Quan trọng về chi phí:** Các dịch vụ như **NAT Gateway**, **Application Load Balancer**, **ECS Fargate Task**, **Amazon RDS** và **Elastic IP nhàn rỗi** tính phí liên tục theo giờ. Sau khi hoàn tất kiểm thử và chụp ảnh báo cáo, bạn **phải dọn dẹp tài nguyên theo đúng thứ tự phụ thuộc dưới đây** để tránh bị AWS báo lỗi ràng buộc hoặc phát sinh chi phí ngoài ý muốn.
{{% /notice %}}

---

#### Thứ tự xóa tài nguyên chuẩn xác

##### Bước 1: Dừng và xóa Amazon ECS Service & Cluster
1. Mở **Amazon ECS Console → Clusters → `pulsefit-production-cluster`**.
2. Chọn Service **`pulsefit-backend-service`** → bấm **Update service** → chỉnh **Desired tasks** về **`0`** và lưu lại (nếu có bật Auto Scaling thì tắt/xóa scaling policy).
3. Chờ các Task dừng hẳn, sau đó bấm **Delete service** (chọn *Force delete* nếu cần).
4. Quay lại trang Cluster, bấm **Delete cluster** (`pulsefit-production-cluster`).
5. Vào **Task definitions → `pulsefit-backend-task`** → chọn các revision và bấm **Actions → Deregister** (và xóa hẳn nếu cần).

##### Bước 2: Gỡ và xóa AWS WAF & Route 53
1. Mở **AWS WAF & Shield Console → Web ACLs → `pulsefit-waf-acl`**.
2. Vào tab **Associated AWS resources**, chọn `pulsefit-alb` và bấm **Disassociate**.
3. Quay lại danh sách Web ACLs, chọn `pulsefit-waf-acl` và bấm **Delete**.
4. *(Nếu có tạo ở 5.6)*: Vào **Route 53 → Hosted zones** và xóa bản ghi `A (Alias)` đã tạo.

##### Bước 3: Xóa Application Load Balancer & Target Group
1. Mở **EC2 Console → Load Balancers** → chọn **`pulsefit-alb`** → **Actions → Delete load balancer**.
2. Mở **EC2 Console → Target Groups** → chọn **`pulsefit-tg`** → **Actions → Delete**.

##### Bước 4: Xóa NAT Gateway & Giải phóng Elastic IP *(Rất dễ quên!)*
1. Mở **VPC Console → NAT gateways**.
2. Chọn các NAT Gateway của `pulsefit-vpc` → **Actions → Delete NAT gateway**.
3. **Chờ 1–2 phút** đến khi trạng thái chuyển hẳn sang **`Deleted`**.
4. Mở **EC2 Console → Elastic IPs** → chọn các địa chỉ Elastic IP từng gắn với NAT Gateway → **Actions → Release Elastic IP addresses**. *(Nếu không Release, Elastic IP nhàn rỗi vẫn bị tính phí theo giờ).*

![Xóa NAT Gateway và giải phóng Elastic IP](/images/5-Workshop/5.7-Cleanup/cleanup-nat-eip.png)

##### Bước 5: Xóa Amazon RDS & DB Subnet Group
1. Mở **Amazon RDS Console → Databases** → chọn **`pulsefit-mysql-db`** → **Actions → Delete**.
2. Bỏ chọn **Create final snapshot** và **Retain automated backups** (nếu chỉ là môi trường lab), tích xác nhận và nhập `delete me` → **Delete**.
3. Chờ DB xóa xong hoàn toàn, vào **RDS → Subnet groups** → chọn **`pulsefit-db-subnet-group`** → **Delete**.

##### Bước 6: Xóa Amazon ECR & Amazon S3 Bucket
1. Mở **Amazon ECR Console → Repositories** → chọn **`pulsefit-backend-repo`** → **Delete** (tích chọn xóa kèm các image bên trong hoặc xóa hết image trước).
2. Mở **Amazon S3 Console** → chọn bucket **`pulsefit-logs-assets-<YOUR_SUFFIX>`**:
   * Bấm **Empty** → nhập `permanently delete` → **Empty** để xóa sạch toàn bộ object bên trong trước.
   * Quay lại danh sách bucket, chọn lại bucket đó → bấm **Delete**.

![Làm rỗng và xóa S3 Bucket](/images/5-Workshop/5.7-Cleanup/cleanup-s3.png)

##### Bước 7: Xóa CloudTrail, CloudWatch, Secrets Manager, IAM & VPC
1. **CloudTrail**: Vào **CloudTrail → Trails** → chọn `pulsefit-audit-trail` → **Delete**.
2. **CloudWatch**: Xóa các Alarm đã tạo và xóa Log Group **`/ecs/pulsefit-backend`** trong **CloudWatch → Log groups**.
3. **Secrets Manager**: Mở `pulsefit/production/backend` → **Actions → Delete secret** (chọn thời gian chờ tối thiểu `7 days`).
4. **IAM**: Xóa user `pulsefit-github-cicd` (hoặc OIDC role) và các role `ecsTaskExecutionRole` / `ecsTaskRole` nếu chỉ tạo phục vụ riêng bài lab này.
5. **VPC**: Cuối cùng, vào **VPC Console → Your VPCs** → chọn **`pulsefit-vpc`** → **Actions → Delete VPC**. AWS sẽ tự động dọn dẹp đồng thời các Subnets, Internet Gateway, Route Tables và Security Groups thuộc VPC này.

![Xóa VPC hoàn tất dọn dẹp tài nguyên](/images/5-Workshop/5.7-Cleanup/cleanup-vpc.png)

---

#### Kiểm tra lại chi phí lần cuối
Sau 24 giờ, bạn nên mở lại **AWS Billing and Cost Management → Bills** để chắc chắn không còn dịch vụ nào đang chạy ngầm phát sinh phí theo giờ.