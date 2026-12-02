---
title : "Worklog Tuần 10"
date : 2026-12-04
weight : 10
chapter : false
pre : " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:
* Xây dựng đường ống CI/CD tự động hoàn chỉnh cho kho mã nguồn dự án PulseFit từ GitHub Actions lên Amazon ECR và Amazon ECS Fargate thông qua xác thực bảo mật OIDC.
* Gia cố lớp bảo vệ biên mạng và định tuyến bằng việc tích hợp AWS WAF và Amazon Route 53 vào Application Load Balancer (ALB).
* Thiết lập cơ chế giám sát vận hành tập trung, cảnh báo tự động (Amazon CloudWatch) và kiểm toán truy vết API (AWS CloudTrail) cho môi trường triển khai dự án.
* Kiểm thử tích hợp đầu cuối (End-to-End) giữa ứng dụng di động Flutter, cổng quản trị Web Admin (Thymeleaf) và hệ thống Backend API đang chạy trên AWS.

### Các công việc triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Trao đổi cùng mentor và nhóm FCAJ để rà soát kết quả triển khai ECS Fargate và RDS MySQL ở Tuần 9.<br>- Cấu hình IAM OIDC Identity Provider và IAM Role chuyên biệt cho repository dự án PulseFit để cấp quyền triển khai tự động mà không dùng Access Key tĩnh. | 30/11/2026 | 30/11/2026 | [AWS Study Group - GitHub OIDC & ECS](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Hoàn thiện file workflow `.github/workflows/deploy.yml` tự động chạy kiểm thử Maven, đóng gói Multi-stage Docker Image, đẩy lên Amazon ECR và cập nhật ECS Fargate Service.<br>- Thực nghiệm đẩy commit chỉnh sửa mã nguồn lên nhánh chính và xác nhận quy trình Rolling Update diễn ra không gián đoạn dịch vụ. | 01/12/2026 | 01/12/2026 | [Tài liệu GitHub Actions & Amazon ECS](https://docs.aws.amazon.com/ecs/) |
| 4 | - Tăng cường bảo mật lớp biên và định tuyến lưu lượng:<br>  + Tạo **AWS WAF Web ACL** (kích hoạt bộ quy tắc chống SQL Injection, XSS và Rate-based Rule giới hạn tần suất request) và gắn trực tiếp vào Application Load Balancer.<br>  + Cấu hình bản ghi DNS trên **Amazon Route 53** trỏ về ALB.<br>  + Thiết lập CloudWatch Alarm cảnh báo chỉ số CPU/Memory của Fargate và kiểm tra lịch sử gọi API trên **AWS CloudTrail**. | 02/12/2026 | 02/12/2026 | [Tài liệu AWS WAF & Route 53](https://docs.aws.amazon.com/waf/) |
| 5 | - Thực hiện kiểm thử tích hợp toàn hệ thống (End-to-End Testing):<br>  + Kết nối ứng dụng di động **Flutter** và giao diện **Web Admin Portal** vào endpoint của hệ thống trên AWS.<br>  + Kiểm thử các luồng nghiệp vụ trọng tâm: đăng ký/đăng nhập xác thực JWT, quản lý gói tập hội viên, tạo và quét mã QR check-in/check-out, luồng thanh toán VNPay Sandbox và theo dõi log trên CloudWatch Logs Insights. | 03/12/2026 | 03/12/2026 | [AWS Study Group - Workshop Verification](https://cloudjourney.awsstudygroup.com/) |
| 6 | - Bắt đầu biên soạn nội dung chính thức cho website Workshop song ngữ (Việt – Anh) trên Hugo (`FCAJ-workshop-template`):<br>  + Hoàn thiện sơ đồ kiến trúc AWS (Region `ap-southeast-2`) với đánh số thứ tự luồng dữ liệu rõ ràng.<br>  + Viết nội dung Trang chủ, Phần 1 (Giới thiệu & Kiến trúc) và Phần 2 (Chuẩn bị hạ tầng mạng & bảo mật), kiểm tra hiển thị cục bộ qua `hugo server -D`. | 04/12/2026 | 04/12/2026 | [FCAJ Workshop Template Guide](https://cloudjourney.awsstudygroup.com/) |

### Kết quả đạt được tuần 10:
* **Vận hành trơn tru quy trình CI/CD tự động cho dự án:** Mỗi lần cập nhật mã nguồn trên GitHub đều tự động kích hoạt quy trình kiểm thử, đóng gói Docker Image lên Amazon ECR và triển khai phiên bản mới lên Amazon ECS Fargate an toàn thông qua cơ chế OIDC.
* **Hoàn thiện hàng rào bảo mật đa lớp cho ứng dụng:** Bảo vệ thành công cổng giao tiếp công khai bằng AWS WAF Web ACL kết hợp Route 53, đồng thời giám sát chặt chẽ hiệu năng và lịch sử thay đổi hạ tầng thông qua CloudWatch và CloudTrail.
* **Xác nhận tính ổn định khi tích hợp thực tế trên đám mây:** Ứng dụng di động Flutter và Web Admin Portal giao tiếp mượt mà với Backend Spring Boot và cơ sở dữ liệu RDS MySQL 8.0 trên AWS; các luồng xác thực JWT, QR check-in và thanh toán hoạt động chính xác.
* **Khởi động hoàn thiện tài liệu Workshop song ngữ:** Hoàn tất sơ đồ kiến trúc chuẩn AWS cùng các chương mở đầu của website hướng dẫn triển khai trên Hugo, sẵn sàng cho giai đoạn hoàn thiện toàn bộ tài liệu và kiểm thử tổng thể ở các tuần cuối.