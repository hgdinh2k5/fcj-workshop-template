---
title: "Tổng quan về Workshop"
date: 2026-12-04
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

#### 1. Giới thiệu ứng dụng PulseFit (`gym-management-system`)

**PulseFit** là hệ thống quản lý vận hành phòng tập thể hình toàn diện hỗ trợ 4 nhóm vai trò: **Admin**, **Lễ tân (Receptionist)**, **Huấn luyện viên (Trainer/PT)** và **Hội viên (Member)**.

Về mặt kỹ thuật, mã nguồn dự án được tổ chức theo mô hình Monorepo:
* **`backend/gym-api` (Spring Boot `3.5.15` – Java `21`):** Đơn vị triển khai backend duy nhất chạy trên cổng **`8081`**, áp dụng kiến trúc **Modular Monolith** phân tách rõ 6 module nghiệp vụ (`auth`, `member`, `membership`, `trainer`, `booking`, `notification`) và dùng chung một cơ sở dữ liệu MySQL (`gym_db`). Bên cạnh các endpoint REST API (`/api/v1/**`), Spring Security (JWT + Session) và Swagger UI (`/swagger-ui.html`), ứng dụng còn tích hợp sẵn giao diện **Web Admin (Thymeleaf)** tại `/login` và endpoint kiểm tra sức khỏe **`/actuator/health`**.
* **`mobile-app` (Flutter):** Ứng dụng di động dành cho Member và PT (xem lịch PT, đặt/hủy lịch tập, quét/tạo mã QR check-in động, nhận thông báo và trò chuyện với trợ lý AI **Google Gemini**).
* **Dịch vụ tích hợp ngoại vi:** **Gmail SMTP** (gửi mật khẩu tạm thời cho tài khoản lễ tân mới tạo), **Google Gemini API** (chatbot tư vấn luyện tập) và **VNPay Sandbox** (thanh toán gói tập).

---

#### 2. Kiến trúc tổng thể trên AWS

Sơ đồ dưới đây minh họa toàn bộ kiến trúc triển khai hệ thống PulseFit trên nền tảng AWS:

![Kiến trúc hệ thống PulseFit trên AWS](/images/5-Workshop/5.1-Workshop-overview/ARCHITECTURE.png)

##### A. Thành phần theo từng lớp dịch vụ

| Nhóm tầng | Dịch vụ AWS / Thành phần | Vai trò trong hệ thống PulseFit |
| :--- | :--- | :--- |
| **Biên & Định tuyến** | **Amazon Route 53, AWS WAF** | Phân giải tên miền và lọc các tấn công web phổ biến (SQL Injection, XSS, giới hạn tần suất request) trước khi lưu lượng chạm tới Load Balancer. |
| **Mạng ảo** | **Amazon VPC (2 AZ), Public/Private Subnets, NAT Gateway** | Cô lập mạng lưới vận hành; đặt ALB & NAT Gateway ở Public Subnet và ẩn toàn bộ container ECS cùng cơ sở dữ liệu RDS trong Private Subnet. |
| **Cân bằng tải & Tính toán** | **Application Load Balancer (ALB), Amazon ECS (AWS Fargate), Auto Scaling** | Phân phối lưu lượng HTTP/HTTPS vào cổng `8081` của các container Spring Boot không cần quản lý máy chủ EC2; tự động tăng/giảm số lượng Task theo tải. |
| **Cơ sở dữ liệu & Lưu trữ** | **Amazon RDS for MySQL (Multi-AZ), Amazon S3** | Lưu trữ dữ liệu nghiệp vụ `gym_db` với cơ chế dự phòng đa vùng sẵn sàng; S3 lưu trữ log truy cập ALB, log kiểm toán CloudTrail và tài nguyên tĩnh. |
| **Bảo mật & Bí mật** | **AWS IAM, AWS Secrets Manager** | Phân quyền tối thiểu cho ECS Task (`ecsTaskExecutionRole`, `ecsTaskRole`) và tiêm an toàn biến nhạy cảm (`SPRING_DATASOURCE_*`, `AUTH_JWT_SECRET`, `GEMINI_API_KEY`) lúc khởi chạy container. |
| **CI/CD** | **GitHub Actions, Amazon ECR** | Tự động chạy Unit Test (`BookingRulesTest`, `ChatServiceTest`), đóng gói Multi-stage Docker image, đẩy lên kho ECR riêng tư và cập nhật ECS Service. |
| **Giám sát & Chi phí** | **Amazon CloudWatch, AWS CloudTrail, AWS Cost Explorer, AWS Budgets** | Thu thập log ứng dụng tại `/ecs/pulsefit-backend`, theo dõi chỉ số CPU/Memory/HTTP 5xx, kiểm toán lịch sử gọi API và cảnh báo vượt ngân sách. |

---

#### 3. Giải thích luồng dữ liệu trên sơ đồ

##### Luồng 1: Yêu cầu từ người dùng (Đánh số màu cam `1` → `9`)
1. **Bước `1` – `2` (Client):** Hội viên/PT thao tác trên **Mobile App (Flutter)** hoặc quản trị viên/lễ tân truy cập **Web Admin (Thymeleaf)** qua trình duyệt để gửi yêu cầu HTTP/HTTPS.
2. **Bước `3` (DNS):** **Amazon Route 53** định tuyến tên miền hệ thống tới lớp bảo vệ biên **AWS WAF**.
3. **Bước `4` (Edge Security):** **AWS WAF** kiểm tra các rule bảo mật (Managed Rules, Rate Limit); lưu lượng hợp lệ được chuyển tiếp đến **Application Load Balancer (ALB)** nằm trong Public Subnet.
4. **Bước `5` (Load Balancing & Access Logs):** ALB định tuyến request theo cơ chế cân bằng tải đến các **Amazon ECS Service (AWS Fargate)** nằm trong Private Subnet trên 2 Availability Zone (thuộc Auto Scaling Group), đồng thời ghi nhận Access Logs lưu vào **Amazon S3**.
5. **Bước `6` (Database):** Các container `gym-api` giao tiếp với **Amazon RDS for MySQL (Multi-AZ)** qua cổng `3306` để truy vấn và lưu trữ dữ liệu phòng gym.
6. **Bước `7` (Object Storage):** Container đọc/ghi dữ liệu tệp tin hoặc tài nguyên tĩnh lên **Amazon S3** thông qua quyền của `ecsTaskRole`.
7. **Bước `8` – `9` (Outbound Internet):** Khi hệ thống cần gửi email mật khẩu tạm qua **External Email Service (Gmail SMTP / SendGrid)** hoặc gọi **Google Gemini API**, lưu lượng đi ra từ Private Subnet qua **NAT Gateway** để tới dịch vụ bên ngoài.

##### Luồng 2: Quy trình CI/CD tự động (Đánh số màu xám `1` → `2`)
1. **Bước `1` (Build & Push):** Khi lập trình viên đẩy mã nguồn lên nhánh `main` hoặc `develop`, **GitHub Actions** (`.github/workflows/aws-ecs-deploy.yml`) tự động kiểm thử Maven, build Docker image từ `backend/gym-api/Dockerfile` và đẩy lên **Amazon ECR**.
2. **Bước `2` (Pull & Deploy):** GitHub Actions cập nhật bản sửa đổi mới cho ECS Task Definition (`pulsefit-backend-task`), sau đó **ECS Fargate** kéo image mới từ **ECR** và thực hiện Rolling Update thay thế container cũ không gián đoạn dịch vụ.

---

#### 4. Lưu ý về phương án tối ưu chi phí khi thực hành

{{% notice tip %}}
Sơ đồ kiến trúc trên đại diện cho mô hình **Production tiêu chuẩn (Multi-AZ)** có **ALB**, **2 NAT Gateway**, **RDS Multi-AZ** và **AWS WAF**. Nếu bạn thực hành trên tài khoản AWS Free Tier hoặc nguồn Credit học tập hạn chế, ở từng chương tiếp theo bạn có thể áp dụng cấu hình rút gọn (tương ứng phần dự toán trong mục **2. Proposal**):
* Dùng **1 NAT Gateway** (hoặc chạy ECS ở Public Subnet kèm Public IP khi demo ngắn hạn để bỏ NAT Gateway).
* Dùng **RDS Single-AZ `db.t3.micro`/`db.t4g.micro` (Free Tier)** hoặc **Aiven Cloud MySQL Free Tier** kết nối qua SSL.
* Đưa số lượng ECS Task về **`Desired tasks = 0`** ngay sau khi kiểm thử xong và thực hiện **Phần 5.7 (Dọn dẹp tài nguyên)** khi kết thúc bài lab.
{{% /notice %}}