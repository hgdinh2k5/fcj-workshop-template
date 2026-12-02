---
title : "Worklog Tuần 8"
date : 2026-11-20
weight : 8
chapter : false
pre : " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:
* Xác định phạm vi và chốt đề tài Workshop cá nhân: triển khai Hệ thống Quản lý Phòng Gym (PulseFit) lên nền tảng đám mây AWS.
* Thiết kế sơ đồ kiến trúc hệ thống hoàn chỉnh tuân thủ các nguyên tắc của AWS Well-Architected Framework.
* Ước tính chi phí vận hành hạ tầng bằng AWS Pricing Calculator và xây dựng phương án tối ưu ngân sách trong quá trình thử nghiệm.
* Khởi tạo tầng hạ tầng mạng và bảo mật nền tảng (VPC, Subnets, Security Groups, IAM Roles, AWS Secrets Manager và S3) cho môi trường triển khai dự án.

### Các công việc triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Trao đổi cùng mentor và nhóm FCAJ để rà soát Worklog Tuần 7.<br>- Chốt đề tài Workshop cá nhân: triển khai ứng dụng Backend Modular Monolith (Spring Boot, Web Admin Thymeleaf và REST API cho ứng dụng di động Flutter) lên AWS.<br>- Phân tích yêu cầu kỹ thuật của hệ thống và ánh xạ từng thành phần sang các dịch vụ AWS tương ứng. | 16/11/2026 | 16/11/2026 | [AWS Study Group - Workshop Guidelines](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Thiết kế sơ đồ kiến trúc AWS tổng thể (Region `ap-southeast-2`) bằng Draw.io sử dụng bộ icon chuẩn của AWS:<br>  + **Tầng biên & Cân bằng tải:** Amazon Route 53, AWS WAF, Application Load Balancer (ALB).<br>  + **Tầng tính toán & Lưu trữ:** Amazon ECS (AWS Fargate), Amazon ECR, Amazon RDS (MySQL 8.0), Amazon S3.<br>  + **Tầng bảo mật, Giám sát & CI/CD:** AWS IAM, AWS Secrets Manager, Amazon CloudWatch, AWS CloudTrail, GitHub Actions.<br>- Đánh số thứ tự luồng dữ liệu cho cả luồng người dùng truy cập và luồng triển khai tự động. | 17/11/2026 | 17/11/2026 | [AWS Architecture Center](https://aws.amazon.com/architecture/) |
| 4 | - Rà soát thiết kế kiến trúc theo các trụ cột của **AWS Well-Architected Framework** (Bảo mật, Độ tin cậy, Tối ưu chi phí).<br>- Sử dụng **AWS Pricing Calculator** để dự toán chi phí chạy thực tế cho Fargate, RDS MySQL, ALB và NAT Gateway; lập kế hoạch quản trị chi phí (chỉ bật tài nguyên tính phí theo giờ trong khung giờ kiểm thử). | 18/11/2026 | 18/11/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 5 | - Triển khai hạ tầng mạng và phân quyền IAM nền tảng cho dự án:<br>  + Khởi tạo Custom VPC (`10.0.0.0/16`) gồm 2 Public Subnet và 2 Private Subnet trải trên 2 Availability Zone.<br>  + Cấu hình Internet Gateway, NAT Gateway và các Route Table tách biệt lưu lượng.<br>  + Thiết lập chuỗi Security Group phân tầng (ALB SG → ECS Fargate SG → RDS MySQL SG).<br>  + Tạo các IAM Role theo nguyên tắc đặc quyền tối thiểu (`ecsTaskExecutionRole`, `ecsTaskRole`). | 19/11/2026 | 19/11/2026 | [Tài liệu Amazon VPC & IAM](https://docs.aws.amazon.com/vpc/) |
| 6 | - Khởi tạo **AWS Secrets Manager** để lưu trữ an toàn các biến cấu hình nhạy cảm của hệ thống (thông tin kết nối MySQL, khóa ký JWT, cấu hình cổng thanh toán VNPay).<br>- Tạo Private Amazon S3 Bucket phục vụ lưu trữ tài nguyên tĩnh/sao lưu và bật chặn truy cập công khai (Block All Public Access).<br>- Kiểm tra chéo bảng định tuyến, quy tắc tường lửa và chụp ảnh minh họa phục vụ viết tài liệu Workshop. | 20/11/2026 | 20/11/2026 | [Tài liệu AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/) |

### Kết quả đạt được tuần 8:
* **Hoàn thiện định hướng & đặc tả kiến trúc Workshop:** Xác định rõ phạm vi triển khai thực tế của hệ thống Quản lý Phòng Gym trên đám mây, phân tách rạch ròi từng phân hệ từ lớp giao tiếp biên cho đến tầng lưu trữ dữ liệu nội bộ.
* **Thiết kế thành công Sơ đồ Kiến trúc chuẩn AWS:** Xây dựng hoàn chỉnh bản vẽ kiến trúc đa vùng sẵn sàng (Multi-AZ) trực quan, thể hiện đầy đủ luồng request của người dùng (Mobile/Web) và luồng CI/CD từ GitHub Actions lên Amazon ECS Fargate.
* **Kiểm soát và dự toán chi phí hạ tầng:** Nắm được cách sử dụng AWS Pricing Calculator để ước lượng ngân sách vận hành và thiết lập quy trình bật/tắt tài nguyên hợp lý trong giai đoạn phát triển.
* **Sẵn sàng hạ tầng mạng và bảo mật cho dự án:** Hoàn tất khởi tạo Custom VPC, phân vùng Public/Private Subnet, thiết lập Security Group tham chiếu chéo, tạo IAM Role chuẩn quyền hạn và lưu trữ an toàn toàn bộ thông tin bí mật trên AWS Secrets Manager.