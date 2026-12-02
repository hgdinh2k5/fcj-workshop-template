---
title : "Worklog Tuần 3"
date : 2026-10-16
weight : 3
chapter : false
pre : " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:
* Nắm vững kiến thức nền tảng về mạng ảo trên đám mây AWS thông qua dịch vụ Amazon VPC.
* Hiểu rõ cách phân chia mạng con (Public Subnet, Private Subnet), cơ chế định tuyến lưu lượng qua Internet Gateway và NAT Gateway.
* Phân biệt và cấu hình hai lớp bảo mật mạng gồm Security Group và Network ACL (NACL).
* Thành thạo quản lý định danh và phân quyền truy cập tài nguyên bằng AWS IAM (Users, Groups, Policies, Roles) theo nguyên tắc đặc quyền tối thiểu.

### Các công việc triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Trao đổi cùng nhóm FCAJ để rà soát nội dung Worklog Tuần 2.<br>- Tìm hiểu tổng quan về Amazon VPC: không gian địa chỉ IP (CIDR Block), Default VPC vs. Custom VPC và cách phân bổ Subnet theo Availability Zone. | 12/10/2026 | 12/10/2026 | [AWS Study Group - Giới thiệu Amazon VPC](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Nghiên cứu cơ chế định tuyến và kết nối Internet trong VPC:<br>  + **Internet Gateway (IGW):** Cấp quyền truy cập Internet hai chiều cho Public Subnet.<br>  + **NAT Gateway:** Cho phép tài nguyên trong Private Subnet kết nối ra ngoài (tải bản vá, gọi API) mà vẫn chặn truy cập từ Internet vào.<br>  + **Route Table:** Cấu hình bảng định tuyến cho từng loại Subnet. | 13/10/2026 | 13/10/2026 | [Tài liệu Amazon VPC Routing](https://docs.aws.amazon.com/vpc/) |
| 4 | - Tìm hiểu các lớp bảo mật mạng trong VPC:<br>  + **Security Group (Stateful):** Kiểm soát lưu lượng ở cấp độ Instance.<br>  + **Network ACL (Stateless):** Kiểm soát lưu lượng ở cấp độ Subnet với quy tắc Allow/Deny.<br>- Tìm hiểu thêm về VPC Peering và VPC Endpoints để kết nối nội bộ giữa các dịch vụ AWS không đi qua Internet công cộng. | 14/10/2026 | 14/10/2026 | [AWS Study Group - Bảo mật VPC](https://cloudjourney.awsstudygroup.com/) |
| 5 | - Nghiên cứu chuyên sâu về dịch vụ AWS IAM:<br>  + Cấu trúc JSON của IAM Policy (Effect, Action, Resource, Condition).<br>  + Phân biệt Managed Policy và Inline Policy.<br>  + Cơ chế **IAM Role** cấp quyền tạm thời cho các dịch vụ AWS (EC2, ECS) thay vì lưu cứng Access Key trong mã nguồn. | 15/10/2026 | 15/10/2026 | [Tài liệu hướng dẫn AWS IAM](https://docs.aws.amazon.com/iam/) |
| 6 | - Thực hành triển khai kiến trúc mạng hoàn chỉnh trên AWS:<br>  + Khởi tạo Custom VPC (`10.0.0.0/16`) gồm 2 Public Subnet và 2 Private Subnet trên 2 Availability Zone.<br>  + Tạo Internet Gateway, NAT Gateway và cấu hình Route Table tương ứng.<br>  + Triển khai Bastion Host ở Public Subnet để SSH gián tiếp vào EC2 Instance nằm trong Private Subnet.<br>  + Tạo IAM Role gắn vào EC2 để truy vấn tài nguyên AWS qua CLI mà không cần cấu hình Access Key.<br>- Dọn dẹp toàn bộ tài nguyên (xóa NAT Gateway, giải phóng Elastic IP, Terminate EC2, xóa VPC) để tránh phát sinh chi phí. | 16/10/2026 | 16/10/2026 | [AWS Study Group - Lab VPC & Bastion Host](https://cloudjourney.awsstudygroup.com/) |

### Kết quả đạt được tuần 3:
* **Thiết kế được kiến trúc mạng tách lớp trên Amazon VPC:** Nắm vững cách tổ chức hạ tầng mạng chuẩn thực tế bằng việc tách biệt tầng giao tiếp công khai (Public Subnet) và tầng xử lý ứng dụng/cơ sở dữ liệu nội bộ (Private Subnet) trải trên nhiều Availability Zone để tăng tính sẵn sàng cao.
* **Cấu hình thuần thục định tuyến & cổng kết nối:** Biết cách thiết lập Internet Gateway, NAT Gateway và chỉnh sửa Route Table để kiểm soát chính xác luồng dữ liệu ra/vào từng phân vùng mạng.
* **Áp dụng đúng mô hình bảo mật nhiều lớp:** Phân biệt rõ cơ chế hoạt động Stateful của Security Group và Stateless của NACL, thiết lập quy tắc chỉ mở đúng các cổng cần thiết (SSH, HTTP/HTTPS) và giới hạn nguồn IP truy cập.
* **Quản trị phân quyền an toàn với AWS IAM:** Đọc hiểu và viết được các IAM Policy cơ bản; áp dụng thành công IAM Role cho EC2 Instance nhằm loại bỏ rủi ro lộ thông tin xác thực tĩnh (`Access Key` / `Secret Key`).
* **Thực hành triển khai và dọn dẹp hạ tầng chuẩn xác:** Hoàn thành bài lab dựng VPC đa vùng sẵn sàng, kết nối thành công qua Bastion Host và chủ động xóa NAT Gateway cùng Elastic IP ngay sau khi thực hành để đảm bảo không phát sinh chi phí ngoài dự kiến.