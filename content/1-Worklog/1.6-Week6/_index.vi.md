---
title : "Worklog Tuần 6"
date : 2026-11-06
weight : 6
chapter : false
pre : " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:
* Hiểu rõ quy trình tích hợp và triển khai liên tục (CI/CD) cho ứng dụng đóng gói container lên đám mây AWS.
* Thiết lập cơ chế xác thực an toàn giữa GitHub Actions và AWS thông qua OpenID Connect (OIDC) và IAM Role, loại bỏ việc lưu trữ khóa truy cập tĩnh.
* Xây dựng đường ống (pipeline) tự động biên dịch mã nguồn, chạy kiểm thử đơn vị (Unit Test), đóng gói Docker Image, đẩy lên Amazon ECR và cập nhật Amazon ECS Service.
* Nắm vững giải pháp giám sát vận hành và truy vết bảo mật hệ thống bằng Amazon CloudWatch và AWS CloudTrail.

### Các công việc triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Trao đổi cùng nhóm FCAJ để rà soát nội dung Worklog Tuần 5 về Docker, ECR và ECS Fargate.<br>- Tìm hiểu kiến trúc CI/CD hiện đại: cấu trúc file workflow YAML trong GitHub Actions (`on`, `jobs`, `steps`, `secrets`), cơ chế kích hoạt theo nhánh (`main`/`develop`) và quy trình Rolling Update trên Amazon ECS. | 02/11/2026 | 02/11/2026 | [AWS Study Group - Giới thiệu CI/CD trên AWS](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Nghiên cứu cơ chế xác thực **GitHub OIDC (OpenID Connect)** với AWS IAM:<br>  + Tạo IAM Identity Provider cho `token.actions.githubusercontent.com`.<br>  + Cấu hình Trust Policy giới hạn đúng repository và nhánh được phép cấp phát token tạm thời.<br>  + Gắn các quyền tối thiểu cần thiết (`ecr:GetAuthorizationToken`, `ecr:BatchCheckLayerAvailability`, `ecr:PutImage`, `ecs:RegisterTaskDefinition`, `ecs:UpdateService`). | 03/11/2026 | 03/11/2026 | [Tài liệu cấu hình OIDC GitHub & AWS](https://docs.github.com/en/actions) |
| 4 | - Tìm hiểu dịch vụ giám sát **Amazon CloudWatch**:<br>  + Thu thập và truy vấn nhật ký ứng dụng bằng CloudWatch Logs Insights.<br>  + Theo dõi chỉ số tài nguyên (CPU Utilization, Memory Utilization của ECS Service; Request Count, HTTP 5xx của ALB).<br>  + Thiết lập CloudWatch Alarm kết hợp Amazon SNS gửi email cảnh báo khi tài nguyên vượt ngưỡng hoặc vượt ngân sách. | 04/11/2026 | 04/11/2026 | [Tài liệu hướng dẫn Amazon CloudWatch](https://docs.aws.amazon.com/cloudwatch/) |
| 5 | - Nghiên cứu dịch vụ kiểm toán và truy vết **AWS CloudTrail**: cách ghi nhận lịch sử gọi API trên toàn tài khoản AWS, phân biệt Management Events với Data Events và cách tra cứu Event History để điều tra thay đổi cấu hình hạ tầng. | 05/11/2026 | 05/11/2026 | [Tài liệu hướng dẫn AWS CloudTrail](https://docs.aws.amazon.com/cloudtrail/) |
| 6 | - Thực hành xây dựng pipeline CI/CD hoàn chỉnh từ GitHub lên AWS ECS Fargate:<br>  + Viết file workflow `.github/workflows/deploy.yml` tự động chạy `mvn test`, build Multi-stage Docker Image và gắn thẻ theo `GITHUB_SHA`.<br>  + Cấu hình bước đăng nhập ECR, push image mới, cập nhật bản sửa đổi (revision) mới cho ECS Task Definition và triển khai lên ECS Service.<br>  + Thử nghiệm đẩy một commit mới lên GitHub, theo dõi luồng chạy tự động trên tab Actions và kiểm tra tính năng Rolling Update không gián đoạn dịch vụ qua ALB.<br>- Dọn dẹp toàn bộ tài nguyên (ECS Service, Cluster, ALB, ECR, CloudWatch Alarm và NAT Gateway) sau bài thực hành để tránh phát sinh chi phí. | 06/11/2026 | 06/11/2026 | [AWS Study Group - Lab CI/CD ECS với GitHub Actions](https://cloudjourney.awsstudygroup.com/) |

### Kết quả đạt được tuần 6:
* **Tự động hóa quy trình Build – Test – Deploy với GitHub Actions:** Xây dựng thành công pipeline tự động hóa toàn bộ chuỗi công việc từ kiểm tra mã nguồn, chạy Unit Test, đóng gói Docker Image cho đến cập nhật phiên bản mới trên Amazon ECS Fargate mỗi khi có thay đổi trên nhánh chính.
* **Bảo mật xác thực CI/CD bằng OIDC:** Thiết lập thành công kết nối giữa GitHub Actions và AWS thông qua IAM OIDC Identity Provider, loại bỏ hoàn toàn rủi ro lộ `AWS_ACCESS_KEY_ID` và `AWS_SECRET_ACCESS_KEY` tĩnh trong GitHub Secrets.
* **Nắm vững cơ chế triển khai không gián đoạn (Rolling Update):** Hiểu cách Amazon ECS thay thế dần các container cũ bằng phiên bản mới sau khi vượt qua bước kiểm tra sức khỏe (Health Check) của Application Load Balancer.
* **Giám sát hiệu năng và cảnh báo chủ động với CloudWatch:** Biết cách sử dụng CloudWatch Logs Insights để lọc lỗi ứng dụng và cấu hình CloudWatch Alarms gửi thông báo qua Amazon SNS khi chỉ số CPU/Memory hoặc lỗi HTTP 5xx tăng cao.
* **Kiểm toán và quản trị bảo mật với AWS CloudTrail:** Nắm được cách theo dõi lịch sử thao tác API của người dùng và các dịch vụ trên tài khoản AWS, nâng cao khả năng kiểm soát và truy vết sự cố hạ tầng.