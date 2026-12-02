---
title : "Worklog Tuần 11"
date : 2026-12-11
weight : 11
chapter : false
pre : " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:
* Hoàn thiện toàn bộ các chương hướng dẫn triển khai kỹ thuật song ngữ (Việt – Anh) cho website Workshop cá nhân trên nền tảng Hugo (`FCAJ-workshop-template`).
* Chuẩn hóa bộ hình ảnh minh họa độ phân giải cao (đánh số thứ tự thao tác, khoanh vùng trực quan và che thông tin nhạy cảm) cùng sơ đồ kiến trúc chuẩn AWS.
* Đóng gói và tích hợp đầy đủ các tệp cấu hình, mã nguồn triển khai (`Dockerfile`, `deploy.yml`, `task-definition.json`, template CloudFormation) vào mục tài liệu đính kèm trên website.
* Thực hiện kiểm thử khả năng chịu lỗi (Fault Tolerance), tự phục hồi của Amazon ECS Fargate và hiệu quả chặn tấn công của AWS WAF trong thực tế.

### Các công việc triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Trao đổi cùng mentor và nhóm FCAJ để rà soát nội dung Worklog Tuần 10.<br>- Chuẩn hóa toàn bộ ảnh chụp màn hình AWS Console (đánh số bước `(1)`, `(2)`, `(3)` rõ ràng, che toàn bộ AWS Account ID và khóa bảo mật) cùng ảnh sơ đồ kiến trúc AWS (`ap-southeast-2`) độ phân giải cao đưa vào thư mục `static/images/`. | 07/12/2026 | 07/12/2026 | [FCAJ Workshop Style Guide](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Biên soạn hoàn chỉnh **Phần 3 (Đóng gói Docker, khởi tạo RDS MySQL & Triển khai ECS Fargate)** cho cả hai bản tiếng Việt và tiếng Anh.<br>- Chuẩn hóa và đưa các tệp `Dockerfile` (Multi-stage Java 21) và `task-definition.json` vào thư mục `static/files/` để người đọc tải về thực hành. | 08/12/2026 | 08/12/2026 | [Tài liệu Amazon ECS & Docker](https://docs.aws.amazon.com/ecs/) |
| 4 | - Biên soạn **Phần 4 (Thiết lập CI/CD tự động với GitHub Actions & OIDC)** và **Phần 5 (Kiểm thử tích hợp & Giám sát CloudWatch)** song ngữ.<br>- Đính kèm tệp workflow `.github/workflows/deploy.yml` và mẫu hạ tầng CloudFormation (`infrastructure.yaml`) vào website Workshop. | 09/12/2026 | 09/12/2026 | [Tài liệu GitHub Actions & CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/) |
| 5 | - Thực hiện kiểm thử khả năng chịu lỗi, bảo mật và hiệu năng cho hệ thống PulseFit trên AWS:<br>  + Giả lập sự cố dừng đột ngột container đang chạy để kiểm tra cơ chế Health Check của ALB và tự động khởi tạo lại Task mới của ECS Fargate.<br>  + Gửi các request kiểm thử vượt ngưỡng tần suất và payload SQL Injection giả lập để xác nhận AWS WAF Web ACL chặn chính xác.<br>  + Theo dõi biểu đồ CPU/Memory và nhật ký truy vấn trên Amazon CloudWatch. | 10/12/2026 | 10/12/2026 | [AWS Well-Architected - Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/) |
| 6 | - Biên soạn **Phần 6 (Hướng dẫn dọn dẹp tài nguyên AWS theo đúng thứ tự phụ thuộc)** cho cả hai ngôn ngữ.<br>- Chạy kiểm tra cục bộ (`hugo server -D`) toàn bộ các trang Workshop: đối chiếu từng cặp trang `EN / VI`, kiểm tra link tải file đính kèm, định dạng code snippet và đẩy cập nhật lên GitHub. | 11/12/2026 | 11/12/2026 | [Hugo Documentation](https://gohugo.io/documentation/) |

### Kết quả đạt được tuần 11:
* **Hoàn thiện trọn bộ nội dung kỹ thuật Workshop song ngữ:** Đã biên soạn đầy đủ các phần hướng dẫn từ giới thiệu kiến trúc, chuẩn bị hạ tầng, triển khai container, thiết lập CI/CD cho đến kiểm thử và dọn dẹp tài nguyên bằng cả tiếng Việt và tiếng Anh với cấu trúc đồng nhất.
* **Chuẩn hóa tài nguyên trực quan & tệp đính kèm thực hành:** Toàn bộ ảnh minh họa đều đạt độ sắc nét cao, chú thích trực quan và tuân thủ quy tắc bảo mật thông tin; các tệp `Dockerfile`, `deploy.yml`, `task-definition.json` và `infrastructure.yaml` được gắn nút tải trực tiếp hoạt động ổn định.
* **Kiểm chứng thực tế tính sẵn sàng cao và bảo mật của hệ thống:** Xác nhận Amazon ECS Fargate tự động phục hồi container khi xảy ra sự cố mà không làm gián đoạn dịch vụ, đồng thời AWS WAF ngăn chặn hiệu quả lưu lượng bất thường ngay tại lớp biên.
* **Đảm bảo chất lượng hiển thị website trước khi xuất bản:** Đã rà soát kỹ lỗi chính tả, cú pháp Markdown, hiển thị bảng biểu và nút chuyển đổi ngôn ngữ trên môi trường Hugo local.