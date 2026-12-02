---
title : "Worklog Tuần 5"
date : 2026-10-30
weight : 5
chapter : false
pre : " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:
* Nắm vững tư duy đóng gói ứng dụng bằng Container và kỹ thuật tối ưu hóa Docker Image thông qua Multi-stage Build.
* Quản lý vòng đời và lưu trữ Docker Image an toàn trên kho chứa Amazon Elastic Container Registry (ECR).
* Hiểu rõ kiến trúc điều phối container không máy chủ (Serverless Container) với Amazon ECS và AWS Fargate.
* Kết hợp Application Load Balancer (ALB) và AWS Secrets Manager để triển khai ứng dụng web/API chạy ổn định, bảo mật trong Private Subnet.

### Các công việc triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Trao đổi cùng nhóm FCAJ để rà soát nội dung Worklog Tuần 4 về S3, RDS và Secrets Manager.<br>- Tìm hiểu tổng quan về Containerization và Docker: so sánh kiến trúc Container với Virtual Machine (VM), vòng đời của Image và Container.<br>- Nghiên cứu kỹ thuật **Multi-stage Dockerfile** nhằm giảm kích thước image và tách biệt môi trường biên dịch (build) với môi trường chạy thực tế (runtime). | 26/10/2026 | 26/10/2026 | [AWS Study Group - Giới thiệu Docker & Container](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Thực hành viết Multi-stage `Dockerfile` cho ứng dụng backend Java 21 (Spring Boot) và chạy kiểm thử cục bộ.<br>- Tìm hiểu dịch vụ **Amazon ECR**: cách tổ chức Private Repository, phân quyền truy cập qua IAM, tính năng quét lỗ hổng bảo mật (Image Scanning) và cấu hình Lifecycle Policy để tự động dọn dẹp các phiên bản image cũ. | 27/10/2026 | 27/10/2026 | [Tài liệu hướng dẫn Amazon ECR](https://docs.aws.amazon.com/ecr/) |
| 4 | - Nghiên cứu dịch vụ điều phối container **Amazon ECS**:<br>  + Phân biệt hai mô hình triển khai **AWS Fargate** và **EC2 Launch Type**.<br>  + Cấu trúc các thành phần cốt lõi: ECS Cluster, Task Definition (CPU, Memory, Port Mapping, Log Configuration) và ECS Service.<br>  + Phân biệt vai trò của **Task Execution Role** (kéo image từ ECR, ghi log CloudWatch) và **Task Role** (cấp quyền cho ứng dụng bên trong container gọi các dịch vụ AWS). | 28/10/2026 | 28/10/2026 | [AWS Study Group - Cơ bản về Amazon ECS](https://cloudjourney.awsstudygroup.com/) |
| 5 | - Tìm hiểu dịch vụ cân bằng tải **Application Load Balancer (ALB)**: cấu hình Listener, Target Group (chế độ IP target dành cho Fargate) và đường dẫn kiểm tra sức khỏe (Health Check).<br>- Nghiên cứu cơ chế tích hợp **AWS Secrets Manager** trực tiếp vào ECS Task Definition để nạp biến môi trường nhạy cảm lúc khởi chạy container. | 29/10/2026 | 29/10/2026 | [Tài liệu Elastic Load Balancing & ECS](https://docs.aws.amazon.com/ecs/) |
| 6 | - Thực hành triển khai ứng dụng container lên AWS:<br>  + Tạo Private Repository trên Amazon ECR, xác thực Docker CLI (`aws ecr get-login-password`), build và đẩy Docker Image lên ECR.<br>  + Khởi tạo ECS Cluster chạy trên AWS Fargate và tạo Task Definition gắn biến môi trường từ Secrets Manager.<br>  + Tạo Application Load Balancer ở Public Subnet và triển khai ECS Service trong Private Subnet.<br>  + Kiểm thử truy cập ứng dụng qua tên miền DNS của ALB và kiểm tra nhật ký hệ thống trên Amazon CloudWatch Logs.<br>- Dọn dẹp toàn bộ tài nguyên (xóa ECS Service, Cluster, ALB, Target Group, ECR Image và NAT Gateway) sau bài lab để tránh phát sinh chi phí. | 30/10/2026 | 30/10/2026 | [AWS Study Group - Lab ECS Fargate & ALB](https://cloudjourney.awsstudygroup.com/) |

### Kết quả đạt được tuần 5:
* **Đóng gói ứng dụng chuẩn hóa với Docker:** Hiểu rõ cơ chế hoạt động của Container, viết được Multi-stage `Dockerfile` giúp tối ưu dung lượng image, nâng cao tính bảo mật (chạy bằng user không có quyền root) và đảm bảo tính đồng nhất giữa môi trường phát triển và đám mây.
* **Quản trị kho chứa image trên Amazon ECR:** Thành thạo quy trình xác thực CLI, gắn thẻ phiên bản (tagging), đẩy image lên Private Repository và thiết lập Lifecycle Policy để tối ưu chi phí lưu trữ.
* **Nắm vững kiến trúc Amazon ECS trên AWS Fargate:** Hiểu cách vận hành container mà không cần quản trị máy chủ EC2 bên dưới; phân biệt chính xác quyền hạn giữa Task Execution Role và Task Role.
* **Triển khai dịch vụ chịu tải cao và bảo mật:** Biết cách đặt ECS Task trong Private Subnet, kết hợp Application Load Balancer ở Public Subnet để điều hướng lưu lượng truy cập an toàn và cấu hình Health Check tự động thay thế container khi gặp sự cố.
* **Giám sát và kiểm soát chi phí vận hành:** Theo dõi được luồng khởi động và lỗi ứng dụng qua CloudWatch Logs, đồng thời thực hiện quy trình xóa tài nguyên theo đúng thứ tự phụ thuộc sau khi hoàn tất thực hành.