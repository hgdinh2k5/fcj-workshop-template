---
title : "Worklog Tuần 1"
date : 2026-12-02
weight : 1
chapter : false
pre : " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:
* Làm quen quy trình thực tập (Onboarding), văn hóa làm việc nhóm và tìm hiểu các dịch vụ cốt lõi của AWS.
* Thiết lập tài khoản AWS an toàn theo nguyên tắc đặc quyền tối thiểu (IAM, MFA, Billing Alarm).
* Thành thạo thao tác cơ bản trên AWS Management Console và cài đặt, cấu hình AWS CLI trên máy cá nhân.
* Khởi tạo và thực hành quản trị máy chủ ảo Amazon EC2 cùng ổ đĩa lưu trữ Amazon EBS.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Tham gia buổi Onboarding, nắm rõ lộ trình thực tập và tiêu chí đánh giá.<br>- Làm quen các thành viên trong nhóm, thống nhất quy tắc làm việc và cách viết Worklog/Workshop trên GitHub. | DD/MM/YYYY | DD/MM/YYYY | Tài liệu Onboarding FCAJ |
| 3 | - Tìm hiểu tổng quan hạ tầng toàn cầu AWS (Region, Availability Zone, Edge Location).<br>- Thiết lập bảo mật tài khoản: bật MFA cho Root User, tạo IAM User/Group phân quyền và cấu hình AWS Budgets cảnh báo chi phí. | DD/MM/YYYY | DD/MM/YYYY | [AWS Study Group - Lab 000001](https://cloudjourney.awsstudygroup.com/) |
| 4 | - Cài đặt và cấu hình AWS CLI v2 trên Windows (`aws configure`).<br>- Thực hành kiểm tra định danh và truy vấn tài nguyên cơ bản qua dòng lệnh (`aws sts get-caller-identity`, `aws s3 ls`, `aws ec2 describe-instances`). | DD/MM/YYYY | DD/MM/YYYY | [AWS CLI Documentation](https://docs.aws.amazon.com/cli/) |
| 5 | - Thực hành khởi tạo Amazon EC2 (chọn AMI, Instance Type, Key Pair, Security Group).<br>- Kết nối SSH vào EC2 Instance, cài đặt Web Server cơ bản và kiểm tra truy cập qua Public IP. | DD/MM/YYYY | DD/MM/YYYY | [AWS Study Group - EC2 Lab](https://cloudjourney.awsstudygroup.com/) |
| 6 | - Thực hành tạo, gắn (Attach), định dạng và mount ổ đĩa Amazon EBS vào EC2 Instance.<br>- Tạo EBS Snapshot sao lưu dữ liệu, thử nghiệm dọn dẹp tài nguyên (Terminate EC2, xóa EBS) và tổng hợp Worklog tuần 1. | DD/MM/YYYY | DD/MM/YYYY | [Amazon EBS Documentation](https://docs.aws.amazon.com/ebs/) |

### Kết quả đạt được tuần 1:
* **Onboarding & Quy trình làm việc:** Hiểu rõ cấu trúc chương trình First Cloud AI Journey, cài đặt hoàn chỉnh môi trường Hugo trên Windows để tự dựng và kiểm tra website Worklog/Workshop tại local (`hugo server -D`).
* **Bảo mật & Quản trị tài khoản AWS:**
  * Kích hoạt MFA cho tài khoản Root, hạn chế dùng Root cho thao tác hằng ngày.
  * Tạo IAM User riêng có quyền quản trị cần thiết và thiết lập ngưỡng cảnh báo chi phí qua AWS Budgets để tránh phát sinh phí ngoài ý muốn.
* **AWS Management Console & AWS CLI:**
  * Nắm vững cách tìm kiếm dịch vụ, chọn đúng Region (ví dụ `ap-southeast-1` / `ap-southeast-2`) và đọc thông số tài nguyên trên Console.
  * Cấu hình thành công AWS CLI v2 bằng Access Key của IAM User, xác thực hoạt động với lệnh `aws sts get-caller-identity`.
* **Thực hành Amazon EC2 & EBS:**
  * Khởi tạo thành công EC2 Instance chạy Amazon Linux / Ubuntu, cấu hình Inbound Rules cho cổng SSH (22) và HTTP (80) trong Security Group.
  * Gắn thêm volume EBS mới, thực hiện `mkfs` và `mount` vào hệ thống tệp Linux, tạo Snapshot và dọn dẹp sạch tài nguyên sau khi hoàn thành bài lab.