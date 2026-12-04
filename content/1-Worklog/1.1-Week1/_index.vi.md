---
title : "Worklog Tuần 1"
date : 2026-10-04
weight : 1
chapter : false
pre : " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:
* Làm quen với các thành viên trong chương trình First Cloud AI Journey (FCAJ), nắm vững nội quy thực tập và quy trình báo cáo trên GitHub.
* Hiểu rõ tổng quan về điện toán đám mây AWS và phân loại các nhóm dịch vụ cốt lõi.
* Khởi tạo tài khoản AWS Free Tier an toàn, làm quen giao diện AWS Management Console và cấu hình AWS CLI trên máy cá nhân.
* Nắm vững kiến thức nền tảng và thực hành triển khai máy chủ ảo Amazon EC2, địa chỉ Elastic IP cùng ổ đĩa lưu trữ Amazon EBS.

### Các công việc triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 5 | 
- Tham gia buổi Onboarding, làm quen với các thành viên và mentor trong nhóm FCAJ.<br>
- Đọc, ghi chú nội quy đơn vị thực tập, lộ trình 3 tháng (01/10/2026 – 01/01/2027) và quy chuẩn viết Worklog/Workshop.<br>
- Cài đặt Hugo Extended trên Windows, khởi tạo repository cá nhân từ `FCAJ-workshop-template` và chạy thử website tại local. 
| 01/10/2026 | 01/10/2026 | Tài liệu nội quy & Onboarding FCAJ |
| 6 | - Tìm hiểu tổng quan về AWS và phân loại các nhóm dịch vụ nền tảng:<br>  + **Compute (Tính toán):** Amazon EC2, AWS Lambda, Amazon ECS<br>  
+ **Storage (Lưu trữ):** Amazon S3, Amazon EBS, Amazon EFS<br>  + **Networking (Mạng):** Amazon VPC, Subnet, Security Group, Route Table<br>  
+ **Database (Cơ sở dữ liệu):** Amazon RDS, Amazon DynamoDB<br>  + **Security & Identity (Bảo mật):** AWS IAM, MFA<br>- Đăng ký và xác minh tài khoản AWS Free Tier, kích hoạt MFA cho Root User và thiết lập cảnh báo chi phí qua AWS Budgets. 
| 02/10/2026 | 02/10/2026 | [AWS Study Group - Tổng quan dịch vụ AWS](https://cloudjourney.awsstudygroup.com/) |
| 7 | 
- Làm quen giao diện AWS Management Console, cách tìm kiếm dịch vụ và lựa chọn Region phù hợp (`ap-southeast-1`, `ap-southeast-2`).<br>
- Cài đặt AWS CLI v2 trên Windows và cấu hình thông tin xác thực (`aws configure`).<br>
- Thực hành các câu lệnh AWS CLI cơ bản để kiểm tra tài khoản, danh sách Region và thông tin dịch vụ EC2. 
| 03/10/2026 | 03/10/2026 | [Tài liệu hướng dẫn AWS CLI](https://docs.aws.amazon.com/cli/) |
| Chủ nhật | 
- Nghiên cứu kiến thức cơ bản về Amazon EC2 (Instance Types, AMI, Key Pair, Security Group, các loại ổ đĩa EBS), phương thức kết nối SSH và cơ chế cấp phát Elastic IP.<br>
- Thực hành triển khai tổng hợp:<br>  
+ Khởi tạo EC2 Instance (`t2.micro` / `t3.micro`) kèm Key Pair và Security Group mở cổng SSH (22)<br>  
+ Kết nối SSH vào EC2 Instance từ Windows Terminal<br>  
+ Cấp phát và gắn địa chỉ Elastic IP cho EC2<br>  
+ Tạo mới, gắn (Attach), định dạng (`mkfs`) và mount ổ đĩa Amazon EBS vào hệ thống<br>
- Dọn dẹp toàn bộ tài nguyên (Terminate EC2, xóa volume EBS, giải phóng Elastic IP) sau khi hoàn thành bài lab. 
| 04/10/2026 | 04/10/2026 | [AWS Study Group - Thực hành EC2 & EBS](https://cloudjourney.awsstudygroup.com/) |

### Kết quả đạt được tuần 1:
* **Hòa nhập & Thiết lập môi trường làm việc:** Nắm rõ nội quy chương trình FCAJ, thống nhất quy trình làm việc nhóm và dựng thành công website báo cáo song ngữ (Việt – Anh) bằng Hugo trên Windows.
* **Nắm vững các nhóm dịch vụ cốt lõi của AWS:** Hiểu rõ khái niệm điện toán đám mây AWS và phân biệt được chức năng của từng nhóm dịch vụ chính gồm Compute, Storage, Networking, Database và Security.
* **Khởi tạo & Bảo mật tài khoản AWS Free Tier:**
  * Đăng ký thành công tài khoản AWS Free Tier phục vụ thực hành.
  * Bật xác thực hai lớp (MFA) cho tài khoản Root, tạo IAM User phân quyền riêng cho thao tác hằng ngày và thiết lập ngưỡng cảnh báo chi phí qua AWS Budgets.
* **Sử dụng thành thạo AWS Management Console:** Nắm vững cách điều hướng, tìm kiếm dịch vụ, chuyển đổi Region và theo dõi trạng thái tài nguyên trực tiếp trên giao diện web.
* **Cài đặt & Vận hành AWS CLI trên máy tính:** Cấu hình hoàn chỉnh `Access Key`, `Secret Key`, `Default Region` và định dạng đầu ra; thực hiện thành công các thao tác cơ bản qua dòng lệnh:
  * Kiểm tra thông tin tài khoản và cấu hình hiện tại (`aws sts get-caller-identity`, `aws configure list`).
  * Truy vấn danh sách các Region của AWS (`aws ec2 describe-regions`).
  * Tạo và quản lý Key Pair phục vụ kết nối SSH (`aws ec2 create-key-pair`, `aws ec2 describe-key-pairs`).
  * Kiểm tra thông tin các dịch vụ và máy chủ EC2 đang chạy (`aws ec2 describe-instances`).
* **Kết hợp quản lý song song Web Console và CLI:** Thành thạo quy trình khởi tạo EC2, kết nối SSH, cấu hình Elastic IP, gắn ổ đĩa EBS và dọn dẹp tài nguyên đồng bộ giữa giao diện web và dòng lệnh.