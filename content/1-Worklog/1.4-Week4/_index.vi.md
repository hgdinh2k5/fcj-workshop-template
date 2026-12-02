---
title : "Worklog Tuần 4"
date : 2026-10-23
weight : 4
chapter : false
pre : " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:
* Nắm vững kiến thức về lưu trữ đối tượng (Object Storage) trên đám mây và thực hành quản lý dữ liệu, phân quyền với Amazon S3.
* Hiểu rõ kiến trúc cơ sở dữ liệu quan hệ được quản lý hoàn toàn (Managed Relational Database) thông qua dịch vụ Amazon RDS (MySQL).
* Áp dụng cơ chế bảo mật thông tin nhạy cảm (mật khẩu cơ sở dữ liệu, khóa bí mật) bằng AWS Secrets Manager thay cho việc lưu cứng trong file cấu hình.
* Thực hành triển khai Amazon RDS trong Private Subnet, kết nối kiểm thử từ EC2 và dọn dẹp tài nguyên đúng quy trình.

### Các công việc triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Trao đổi cùng nhóm FCAJ để rà soát nội dung Worklog Tuần 3 về VPC và IAM.<br>- Tìm hiểu tổng quan về Amazon S3: khái niệm Bucket, Object, các lớp lưu trữ (S3 Standard, S3 Intelligent-Tiering, S3 Glacier), cơ chế quản lý phiên bản (Versioning) và mã hóa dữ liệu. | 19/10/2026 | 19/10/2026 | [AWS Study Group - Giới thiệu Amazon S3](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Nghiên cứu cơ chế kiểm soát truy cập trên S3: Block Public Access, Bucket Policy, cấu hình CORS và quy tắc vòng đời dữ liệu (Lifecycle Rules).<br>- Thực hành thao tác với S3 qua AWS CLI (`aws s3 mb`, `aws s3 cp`, `aws s3 sync`) và thử nghiệm triển khai Static Website Hosting trên S3. | 20/10/2026 | 20/10/2026 | [Tài liệu hướng dẫn Amazon S3](https://docs.aws.amazon.com/s3/) |
| 4 | - Tìm hiểu dịch vụ cơ sở dữ liệu quan hệ Amazon RDS (trọng tâm là MySQL Engine):<br>  + Phân loại DB Instance Class, Storage Auto-scaling, DB Subnet Group và Parameter Group.<br>  + Cơ chế sẵn sàng cao (Multi-AZ Deployment), Read Replica, Automated Backups và Manual Snapshot. | 21/10/2026 | 21/10/2026 | [AWS Study Group - Cơ bản về Amazon RDS](https://cloudjourney.awsstudygroup.com/) |
| 5 | - Nghiên cứu giải pháp quản lý thông tin nhạy cảm với AWS Secrets Manager (lưu trữ thông tin đăng nhập DB, cơ chế xoay vòng mật khẩu tự động) và AWS Systems Manager Parameter Store.<br>- Thiết kế bảo mật mạng cho tầng dữ liệu: cô lập RDS trong Private Subnet và cấu hình Security Group chaining (chỉ mở cổng `3306` cho Security Group của ứng dụng/EC2). | 22/10/2026 | 22/10/2026 | [Tài liệu Amazon RDS & Secrets Manager](https://docs.aws.amazon.com/rds/) |
| 6 | - Thực hành triển khai tích hợp VPC, EC2, RDS và Secrets Manager:<br>  + Tạo DB Subnet Group trải trên 2 Private Subnet thuộc 2 Availability Zone.<br>  + Khởi tạo cơ sở dữ liệu Amazon RDS for MySQL trong Private Subnet.<br>  + Lưu thông tin kết nối MySQL vào AWS Secrets Manager và truy xuất kiểm tra qua AWS CLI (`aws secretsmanager get-secret-value`).<br>  + Kết nối từ EC2 Instance vào RDS MySQL Endpoint (`mysql -h <endpoint> -u admin -p`), tạo bảng mẫu và kiểm thử truy vấn.<br>- Dọn dẹp toàn bộ tài nguyên (xóa RDS không tạo Final Snapshot, xóa Secret, Terminate EC2, xóa NAT Gateway/VPC) để tránh phát sinh chi phí. | 23/10/2026 | 23/10/2026 | [AWS Study Group - Lab RDS & VPC](https://cloudjourney.awsstudygroup.com/) |

### Kết quả đạt được tuần 4:
* **Quản lý lưu trữ đối tượng với Amazon S3:** Nắm vững các lớp lưu trữ, tính năng Versioning, Lifecycle Rules và cấu hình phân quyền Bucket Policy an toàn; thành thạo việc đồng bộ tệp tin giữa máy cá nhân và S3 thông qua dòng lệnh `aws s3`.
* **Hiểu rõ kiến trúc Amazon RDS:** Phân biệt được ưu điểm của dịch vụ cơ sở dữ liệu được quản lý (tự động sao lưu, vá lỗi, chuyển đổi dự phòng Multi-AZ) so với việc tự cài đặt MySQL thủ công trên EC2.
* **Cô lập và bảo mật tầng cơ sở dữ liệu:** Biết cách thiết lập DB Subnet Group trong Private Subnet và cấu hình Security Group tham chiếu chéo để chặn hoàn toàn truy cập trực tiếp từ Internet vào cổng `3306` của MySQL.
* **Áp dụng thực hành tốt về quản lý bí mật (Secrets Management):** Lưu trữ và truy xuất thông tin xác thực cơ sở dữ liệu qua AWS Secrets Manager, loại bỏ rủi ro lộ mật khẩu dạng văn bản thuần trong mã nguồn hoặc file cấu hình ứng dụng.
* **Kiểm thử kết nối và quản trị chi phí:** Kết nối thành công từ máy chủ ứng dụng EC2 tới RDS MySQL trong mạng nội bộ và thực hiện dọn dẹp sạch tài nguyên sau bài lab, đảm bảo không phát sinh chi phí ngoài ý muốn.