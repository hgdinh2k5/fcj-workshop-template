---
title : "Worklog Tuần 2"
date : 2026-10-09
weight : 2
chapter : false
pre : " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:
* Giao lưu, kết nối với các thành viên trong chương trình First Cloud AI Journey (FCAJ) và nắm vững nội quy thực tập.
* Hiểu rõ tổng quan về điện toán đám mây AWS cùng các nhóm dịch vụ cốt lõi.
* Khởi tạo tài khoản AWS Free Tier và thành thạo thao tác quản lý tài nguyên song song trên AWS Management Console và AWS CLI.
* Nắm vững kiến thức nền tảng và thực hành triển khai máy chủ ảo Amazon EC2, kết nối SSH, địa chỉ Elastic IP và ổ đĩa Amazon EBS.

### Các công việc triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Làm quen, trao đổi với các thành viên trong nhóm FCAJ và thống nhất kênh làm việc.<br>- Đọc, ghi chú đầy đủ nội quy đơn vị thực tập, quy chuẩn trình bày Worklog và quy trình nộp bài trên GitHub. | 05/10/2026 | 05/10/2026 | Tài liệu nội quy FCAJ |
| 3 | - Tìm hiểu tổng quan về nền tảng AWS và phân loại các nhóm dịch vụ chính:<br>  + **Compute (Tính toán):** Amazon EC2, AWS Lambda, Amazon ECS<br>  + **Storage (Lưu trữ):** Amazon S3, Amazon EBS, Amazon EFS<br>  + **Networking (Mạng):** Amazon VPC, Subnet, Security Group, Route Table<br>  + **Database (Cơ sở dữ liệu):** Amazon RDS, Amazon DynamoDB<br>  + **Security & Identity (Bảo mật):** AWS IAM, MFA, AWS Secrets Manager | 06/10/2026 | 06/10/2026 | [AWS Study Group - Tổng quan AWS](https://cloudjourney.awsstudygroup.com/) |
| 4 | - Tạo tài khoản AWS Free Tier, kích hoạt xác thực hai lớp (MFA) cho Root User và thiết lập cảnh báo ngân sách.<br>- Tìm hiểu giao diện AWS Management Console và cách lựa chọn Region phù hợp (`ap-southeast-1`, `ap-southeast-2`).<br>- Thực hành cài đặt và cấu hình AWS CLI v2 trên Windows (`aws configure`) cùng các câu lệnh truy vấn cơ bản. | 07/10/2026 | 07/10/2026 | [AWS Study Group - AWS Console & CLI](https://cloudjourney.awsstudygroup.com/) |
| 5 | - Nghiên cứu kiến thức nền tảng về dịch vụ Amazon EC2:<br>  + Phân loại Instance Types (`t2.micro`, `t3.micro`)<br>  + Amazon Machine Image (AMI) và cơ chế xác thực Key Pair<br>  + Cấu hình tường lửa Security Group và các loại ổ đĩa lưu trữ EBS<br>- Tìm hiểu các phương thức kết nối SSH vào EC2 Instance và cơ chế cấp phát địa chỉ Elastic IP. | 08/10/2026 | 09/10/2026 | [AWS Study Group - Cơ bản về EC2](https://cloudjourney.awsstudygroup.com/) |
| 6 | - Thực hành triển khai tổng hợp trên Amazon EC2:<br>  + Khởi tạo một EC2 Instance mới kèm Key Pair và Security Group mở cổng SSH (22)<br>  + Kết nối thành công vào máy chủ ảo qua giao thức SSH<br>  + Cấp phát và gắn địa chỉ Elastic IP cố định cho EC2<br>  + Tạo mới, gắn (Attach), định dạng và mount ổ đĩa Amazon EBS vào hệ thống<br>- Dọn dẹp toàn bộ tài nguyên (Terminate EC2, xóa EBS, giải phóng Elastic IP) sau khi hoàn thành bài thực hành. | 09/10/2026 | 09/10/2026 | [AWS Study Group - Thực hành EC2 & EBS](https://cloudjourney.awsstudygroup.com/) |

### Kết quả đạt được tuần 2:
* **Nắm vững các nhóm dịch vụ cốt lõi của AWS:** Hiểu rõ khái niệm điện toán đám mây AWS và phân biệt được vai trò của từng nhóm dịch vụ nền tảng gồm:
  * Compute (Amazon EC2, ECS, Lambda)
  * Storage (Amazon S3, EBS, EFS)
  * Networking (Amazon VPC, Security Group, Route Table)
  * Database (Amazon RDS, DynamoDB)
  * Security & Management (AWS IAM, CloudWatch, AWS Budgets)
* **Khởi tạo và bảo mật tài khoản AWS Free Tier:** Đăng ký và cấu hình hoàn chỉnh tài khoản AWS Free Tier, bật MFA cho Root User và tạo IAM User riêng phục vụ quá trình thực hành.
* **Thành thạo AWS Management Console:** Nắm vững cách điều hướng, tìm kiếm dịch vụ, chuyển đổi Region và theo dõi trạng thái tài nguyên trực tiếp trên giao diện web.
* **Cài đặt và cấu hình AWS CLI trên máy tính:** Hoàn tất thiết lập thông tin xác thực và môi trường dòng lệnh gồm:
  * Access Key ID
  * Secret Access Key
  * Default Region (`ap-southeast-1`)
  * Default Output Format (`json`)
* **Vận hành các tác vụ cơ bản thông qua AWS CLI:**
  * Kiểm tra thông tin tài khoản và cấu hình hiện tại (`aws sts get-caller-identity`, `aws configure list`).
  * Truy vấn danh sách các Region của AWS (`aws ec2 describe-regions`).
  * Xem thông tin chi tiết dịch vụ và các EC2 Instance đang chạy (`aws ec2 describe-instances`).
  * Tạo mới và quản lý Key Pair phục vụ kết nối SSH (`aws ec2 create-key-pair`, `aws ec2 describe-key-pairs`).
  * Kiểm tra trạng thái Security Group, Elastic IP và các dịch vụ đang hoạt động (`aws ec2 describe-security-groups`, `aws s3 ls`).
* **Kết hợp quản lý song song Web Console và CLI:** Có khả năng khởi tạo, kết nối SSH, gắn ổ đĩa EBS, đối chiếu và dọn dẹp tài nguyên AWS đồng bộ giữa giao diện web và dòng lệnh.