---
title : "Worklog Tuần 12"
date : 2026-12-18
weight : 12
chapter : false
pre : " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:
* Cấu hình quy trình tự động build và xuất bản website Workshop song ngữ (Việt – Anh) lên **GitHub Pages** từ repository cá nhân.
* Kiểm tra toàn diện đường dẫn tĩnh, ảnh minh họa, nút chuyển đổi ngôn ngữ và liên kết tải tệp đính kèm trên môi trường truy cập công khai.
* Tổ chức rà soát chéo (Peer Review) và tiếp nhận phản hồi từ mentor cùng các thành viên nhóm FCAJ về tính rõ ràng, chính xác của tài liệu hướng dẫn triển khai hệ thống PulseFit.
* Chỉnh sửa, bổ sung các lưu ý xử lý lỗi thực tế (Troubleshooting) và tối ưu hóa cấu trúc trình bày dựa trên góp ý đánh giá.

### Các công việc triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Trao đổi cùng mentor và nhóm FCAJ để rà soát nội dung Worklog Tuần 11.<br>- Cập nhật cấu hình `baseURL`, thông tin tác giả và menu điều hướng song ngữ trong file `config.toml` của dự án Hugo để chuẩn bị xuất bản công khai. | 14/12/2026 | 14/12/2026 | [Hugo Host on GitHub Pages](https://gohugo.io/hosting-and-deployment/hosting-on-github/) |
| 3 | - Thiết lập GitHub Actions workflow tự động biên dịch Hugo Extended và triển khai lên **GitHub Pages** mỗi khi có cập nhật trên nhánh chính.<br>- Kiểm tra trực tiếp website Workshop qua đường dẫn công khai: rà soát hiển thị hình ảnh sơ đồ kiến trúc, định dạng khối lệnh và các nút tải file (`Dockerfile`, `deploy.yml`, `task-definition.json`, `infrastructure.yaml`). | 15/12/2026 | 15/12/2026 | [GitHub Pages Documentation](https://docs.github.com/en/pages) |
| 4 | - Thực hiện rà soát chéo (Peer Review) cùng các thành viên trong nhóm FCAJ: nhờ thành viên khác làm theo từng bước hướng dẫn trên website Workshop để đánh giá mức độ dễ hiểu và tính chính xác của các câu lệnh CLI, cấu hình VPC/Security Group và ECS Task Definition. | 16/12/2026 | 16/12/2026 | [FCAJ Workshop Review Checklist](https://cloudjourney.awsstudygroup.com/) |
| 5 | - Tổng hợp góp ý từ mentor và buổi rà soát chéo:<br>  + Bổ sung mục **Xử lý sự cố thường gặp (Troubleshooting)** cho các lỗi phổ biến khi triển khai (lỗi Health Check của ALB trên cổng ứng dụng, lỗi quyền IAM pull image từ ECR, lỗi kết nối Security Group tới RDS MySQL).<br>  + Chuẩn hóa lại các khung chú ý (`notice warning` / `notice tip`) và cân chỉnh độ đồng nhất thuật ngữ giữa hai bản tiếng Việt và tiếng Anh. | 17/12/2026 | 17/12/2026 | [AWS Study Group - Workshop Standards](https://cloudjourney.awsstudygroup.com/) |
| 6 | - Đẩy toàn bộ bản cập nhật hoàn chỉnh lên GitHub, xác nhận pipeline GitHub Pages biên dịch thành công và kiểm tra lại toàn bộ trang Workshop trên cả trình duyệt máy tính lẫn thiết bị di động.<br>- Cập nhật đầy đủ nhật ký công việc từ Tuần 1 đến Tuần 12 lên website. | 18/12/2026 | 18/12/2026 | [FCAJ Workshop Repository](https://cloudjourney.awsstudygroup.com/) |

### Kết quả đạt được tuần 12:
* **Xuất bản thành công website Workshop lên GitHub Pages:** Hoàn tất tự động hóa quá trình build Hugo và triển khai website hướng dẫn song ngữ hoạt động ổn định trên môi trường Internet công khai, không gặp lỗi vỡ giao diện hay hỏng đường dẫn tài nguyên.
* **Nâng cao chất lượng tài liệu qua rà soát chéo thực tế:** Phát hiện và khắc phục kịp thời các điểm dễ gây nhầm lẫn trong hướng dẫn cấu hình mạng, phân quyền IAM và thông số biến môi trường thông qua quá trình kiểm thử độc lập của thành viên nhóm.
* **Hoàn thiện chuyên mục Xử lý sự cố (Troubleshooting):** Bổ sung các tình huống lỗi thực tế gặp phải trong quá trình triển khai Spring Boot lên AWS ECS Fargate và RDS MySQL, giúp người đọc dễ dàng tự chẩn đoán và khắc phục khi thực hành.
* **Đồng bộ hóa toàn diện nội dung song ngữ & Worklog:** Đảm bảo sự nhất quán 1-1 giữa hai phiên bản tiếng Việt và tiếng Anh trên toàn bộ các chương Workshop cũng như chuỗi nhật ký thực tập đến hết Tuần 12.