---
title : "Worklog Tuần 7"
date : 2026-11-13
weight : 7
chapter : false
pre : " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:
* Hiểu rõ cơ chế quản lý tên miền và các chính sách định tuyến lưu lượng thông qua Amazon Route 53.
* Nắm vững quy trình cấp phát và quản lý chứng chỉ số SSL/TLS với AWS Certificate Manager (ACM) để mã hóa kết nối HTTPS.
* Triển khai tường lửa ứng dụng web ở biên mạng bằng AWS WAF nhằm ngăn chặn các cuộc tấn công phổ biến (SQL Injection, XSS, DDoS lớp ứng dụng).
* Tìm hiểu mạng phân phối nội dung toàn cầu Amazon CloudFront và cơ chế bảo vệ dữ liệu tĩnh trên Amazon S3 bằng Origin Access Control (OAC).

### Các công việc triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Trao đổi cùng nhóm FCAJ để rà soát nội dung Worklog Tuần 6 về CI/CD và giám sát CloudWatch/CloudTrail.<br>- Tìm hiểu dịch vụ **Amazon Route 53**: khái niệm Public/Private Hosted Zone, các loại bản ghi DNS (`A`, `CNAME`, `Alias`) và các chính sách định tuyến (Simple, Weighted, Latency, Failover Routing). | 09/11/2026 | 09/11/2026 | [AWS Study Group - Giới thiệu Amazon Route 53](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Nghiên cứu dịch vụ **AWS Certificate Manager (ACM)**:<br>  + Quy trình yêu cầu chứng chỉ SSL/TLS công khai và xác thực quyền sở hữu tên miền qua DNS Validation.<br>  + Cấu hình HTTPS Listener (cổng `443`) trên Application Load Balancer và thiết lập quy tắc tự động chuyển hướng từ HTTP (`80`) sang HTTPS. | 10/11/2026 | 10/11/2026 | [Tài liệu hướng dẫn AWS Certificate Manager](https://docs.aws.amazon.com/acm/) |
| 4 | - Tìm hiểu dịch vụ bảo mật biên **AWS WAF (Web Application Firewall)**:<br>  + Cấu trúc Web ACL, Rule Group và thứ tự ưu tiên xử lý quy tắc.<br>  + Áp dụng AWS Managed Rules (Core Rule Set, SQLi, Known Bad Inputs) và Rate-based Rules để giới hạn tần suất truy cập bất thường. | 11/11/2026 | 11/11/2026 | [AWS Study Group - Bảo mật với AWS WAF](https://cloudjourney.awsstudygroup.com/) |
| 5 | - Nghiên cứu dịch vụ **Amazon CloudFront**: kiến trúc Edge Location, cơ chế bộ nhớ đệm (Caching Behavior, TTL), vô hiệu hóa cache (Invalidation) và cấu hình **Origin Access Control (OAC)** để chặn truy cập trực tiếp vào S3 Bucket, chỉ cho phép đi qua CloudFront. | 12/11/2026 | 12/11/2026 | [Tài liệu hướng dẫn Amazon CloudFront](https://docs.aws.amazon.com/cloudfront/) |
| 6 | - Thực hành tích hợp phân phối nội dung và bảo vệ ứng dụng ở lớp biên:<br>  + Tạo S3 Bucket ở chế độ riêng tư và cấu hình CloudFront Distribution kết nối qua OAC.<br>  + Tạo AWS WAF Web ACL tích hợp bộ quy tắc chống SQL Injection/XSS và giới hạn request, gắn vào CloudFront/ALB.<br>  + Kiểm thử truy cập HTTPS qua tên miền CloudFront và gửi request mô phỏng tấn công để kiểm tra khả năng chặn của WAF.<br>- Dọn dẹp toàn bộ tài nguyên (xóa Web ACL, vô hiệu hóa và xóa CloudFront Distribution, xóa S3 Bucket) sau bài thực hành để tránh phát sinh chi phí. | 13/11/2026 | 13/11/2026 | [AWS Study Group - Lab CloudFront & WAF](https://cloudjourney.awsstudygroup.com/) |

### Kết quả đạt được tuần 7:
* **Quản lý DNS và định tuyến lưu lượng với Amazon Route 53:** Phân biệt được bản ghi `CNAME` với `Alias` đặc thù của AWS và nắm vững cách lựa chọn chính sách định tuyến phù hợp cho từng kịch bản sẵn sàng cao hoặc tối ưu độ trễ.
* **Mã hóa truyền tải đầu cuối bằng HTTPS (ACM):** Hiểu rõ vòng đời chứng chỉ SSL/TLS, cơ chế tự động gia hạn của ACM và cách tích hợp trực tiếp vào Application Load Balancer để bảo vệ dữ liệu trao đổi giữa ứng dụng khách và máy chủ.
* **Bảo vệ ứng dụng web và API với AWS WAF:** Biết cách thiết lập Web ACL kết hợp Managed Rules và Rate-based Rules để lọc lưu lượng độc hại, chống tấn công vét cạn (brute-force) và bảo vệ cổng giao tiếp của hệ thống.
* **Tối ưu tốc độ tải và bảo mật tài nguyên tĩnh với CloudFront & OAC:** Nắm vững cách phân phối nội dung qua mạng lưới Edge Location và khóa chặt quyền truy cập S3 Bucket bằng Origin Access Control.
* **Hoàn thiện tư duy kiến trúc bảo mật nhiều lớp:** Kết nối trọn vẹn luồng đi của người dùng từ biên mạng (Route 53 → WAF → CloudFront/ALB) vào tầng xử lý nội bộ (ECS Fargate → RDS), đồng thời thực hiện dọn dẹp tài nguyên đúng quy trình sau mỗi bài lab.