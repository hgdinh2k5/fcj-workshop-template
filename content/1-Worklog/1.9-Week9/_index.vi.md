---
title : "Worklog Tuần 9"
date : 2026-11-27
weight : 9
chapter : false
pre : " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:
* Khởi tạo cơ sở dữ liệu quan hệ Amazon RDS for MySQL 8.0 trong Private Subnet và nạp cấu trúc dữ liệu (schema) cho hệ thống Quản lý Phòng Gym (PulseFit).
* Đóng gói ứng dụng Backend Spring Boot (Core REST API & Web Admin Portal) bằng Multi-stage Dockerfile và đẩy lên kho chứa Amazon ECR.
* Triển khai Application Load Balancer (ALB) ở Public Subnet kết hợp Amazon ECS Cluster & Fargate Service chạy trong Private Subnet.
* Kiểm thử kết nối giữa ECS Fargate với RDS MySQL, cơ chế nạp biến môi trường từ AWS Secrets Manager và luồng ghi nhật ký trên Amazon CloudWatch Logs.

### Các công việc triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Trao đổi cùng mentor và nhóm FCAJ để rà soát tiến độ Tuần 8.<br>- Hoàn thiện chi tiết sơ đồ kiến trúc AWS (đánh số thứ tự luồng truy cập và luồng triển khai) và cấu hình profile `application-prod.properties` cho Spring Boot đọc toàn bộ thông số qua biến môi trường (`DB_HOST`, `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD`, `JWT_SECRET`, `VNPAY`). | 23/11/2026 | 23/11/2026 | [AWS Study Group - Workshop Architecture](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Tạo DB Subnet Group trải trên 2 Private Subnet (`ap-southeast-2a`, `ap-southeast-2b`) và khởi tạo cơ sở dữ liệu **Amazon RDS for MySQL 8.0**.<br>- Sử dụng Bastion Host tạm thời kết hợp SSH Tunnel để kết nối vào RDS Endpoint, khởi tạo schema và dữ liệu mẫu ban đầu, sau đó xóa Bastion Host để đảm bảo bảo mật và tiết kiệm chi phí. | 24/11/2026 | 24/11/2026 | [Tài liệu hướng dẫn Amazon RDS](https://docs.aws.amazon.com/rds/) |
| 4 | - Tạo Private Repository trên **Amazon ECR** (`pulsefit-backend`), bật tính năng quét lỗ hổng bảo mật khi đẩy image (Scan on Push).<br>- Hoàn thiện **Multi-stage Dockerfile** (dùng Maven để build và Eclipse Temurin 21 JRE Alpine để chạy), build kiểm thử trên máy cá nhân và đẩy image phiên bản đầu tiên lên Amazon ECR. | 25/11/2026 | 25/11/2026 | [Tài liệu hướng dẫn Amazon ECR](https://docs.aws.amazon.com/ecr/) |
| 5 | - Khởi tạo **Application Load Balancer (ALB)** trên 2 Public Subnet và cấu hình Target Group (chế độ `ip` target, đường dẫn kiểm tra sức khỏe `/actuator/health`).<br>- Tạo **Amazon ECS Cluster** (AWS Fargate) và đăng ký Task Definition (1 vCPU, 2 GB RAM) tích hợp trực tiếp biến bí mật từ AWS Secrets Manager và driver ghi log sang CloudWatch Logs. | 26/11/2026 | 26/11/2026 | [Tài liệu Amazon ECS Fargate](https://docs.aws.amazon.com/ecs/) |
| 6 | - Triển khai **ECS Fargate Service** trong Private Subnet gắn với Target Group của ALB.<br>- Theo dõi quá trình khởi động container trên CloudWatch Logs, kiểm thử truy cập giao diện Web Admin (Thymeleaf) và các endpoint REST API (đăng nhập JWT, quản lý hội viên, gói tập) qua tên miền DNS của ALB.<br>- Chụp ảnh màn hình độ phân giải cao từng bước cấu hình để bổ sung vào tài liệu Workshop. | 27/11/2026 | 27/11/2026 | [AWS Study Group - Lab Deploy ECS & RDS](https://cloudjourney.awsstudygroup.com/) |

### Kết quả đạt được tuần 9:
* **Vận hành ổn định tầng cơ sở dữ liệu Amazon RDS:** Khởi tạo thành công MySQL 8.0 trong Private Subnet được bảo vệ bởi Security Group riêng biệt (chỉ mở cổng `3306` cho ECS Fargate) và hoàn tất khởi tạo dữ liệu hệ thống.
* **Đóng gói Container tối ưu & quản lý trên Amazon ECR:** Tạo thành công Docker Image nhẹ, chạy bằng user không có quyền root và lưu trữ an toàn trên Private Repository của Amazon ECR.
* **Triển khai thành công Backend lên Amazon ECS Fargate:** Đưa ứng dụng Spring Boot lên chạy trên môi trường Serverless Container đa vùng sẵn sàng (Multi-AZ) phía sau Application Load Balancer với cơ chế tự động kiểm tra sức khỏe (Health Check).
* **Bảo mật cấu hình & Giám sát tập trung:** Xác thực thành công việc nạp thông tin kết nối cơ sở dữ liệu, khóa JWT và cấu hình VNPay từ AWS Secrets Manager lúc runtime, đồng thời thu thập toàn bộ log vận hành về Amazon CloudWatch Logs.
* **Kiểm thử thông suốt dịch vụ & Thu thập minh chứng Workshop:** Xác nhận cả Web Admin Portal và hệ thống REST API đều phản hồi ổn định qua địa chỉ ALB, đồng thời lưu trữ đầy đủ bộ ảnh chụp màn hình cho phần hướng dẫn triển khai trên website Workshop.