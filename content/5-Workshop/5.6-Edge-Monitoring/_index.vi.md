---
title: "Bảo mật biên, Giám sát & Kiểm thử"
date: 2026-12-04
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

#### 1. Bảo vệ tầng biên với AWS WAF

Để chặn các cuộc tấn công lớp ứng dụng (SQL Injection, XSS, spam request) trước khi chạm vào backend Spring Boot:

1. Mở **AWS WAF & Shield Console → Web ACLs → Create web ACL**.
2. Chọn **Resource type**: **`Regional resources`** và Region **`Asia Pacific (Sydney) — ap-southeast-2`**.
3. Đặt tên Web ACL là **`pulsefit-waf-acl`**.
4. Tại mục **Associated AWS resources**, bấm **Add AWS resources** → chọn **Application Load Balancer** → chọn **`pulsefit-alb`**.
5. Tại bước **Add rules**, thêm các rule bảo vệ:
   * **Add managed rule groups → AWS managed rule groups**:
     * Bật **`Core rule set`** (`AWSManagedRulesCommonRuleSet`) — chặn các lỗ hổng OWASP phổ biến.
     * Bật **`SQL database`** (`AWSManagedRulesSQLiRuleSet`) — chặn tấn công SQL Injection.
   * **Add my own rules and rule groups → Rule builder**:
     * Tạo **Rate-based rule** đặt tên `pulsefit-rate-limit`, đặt ngưỡng giới hạn (ví dụ **`500` requests trong 5 phút** trên mỗi IP), Action: **`Block`** để chống vét cạn mật khẩu (`/login`, `/api/v1/auth/login`) và DDoS nhẹ.
6. Bấm **Next → Create web ACL**.

![Cấu hình AWS WAF Web ACL gắn vào ALB](/images/5-Workshop/5.6-Edge-Monitoring/aws-waf.png)

---

#### 2. Định tuyến tên miền với Amazon Route 53 *(Tùy chọn nếu có tên miền)*

Nếu bạn có tên miền riêng đang quản lý trên **Amazon Route 53**:

1. Mở **Route 53 Console → Hosted zones → chọn tên miền của bạn**.
2. Bấm **Create record**:
   * **Record name**: `api` (hoặc để trống cho domain chính).
   * **Record type**: **`A – Routes traffic to an IPv4 address and some AWS resources`**.
   * Bật **`Alias`** → chọn **`Alias to Application and Classic Load Balancer`** → Region `ap-southeast-2` → chọn **`pulsefit-alb`**.
3. Bấm **Create records**.

{{% notice note %}}
Nếu bạn không sử dụng tên miền riêng trong bài thực hành này, có thể bỏ qua bước Route 53 và truy cập trực tiếp bằng **ALB DNS Name** (ví dụ `http://pulsefit-alb-xxxxxxxxx.ap-southeast-2.elb.amazonaws.com`).
{{% /notice %}}

---

#### 3. Giám sát tập trung & Kiểm toán (CloudWatch & CloudTrail)

##### Bước 3.1: Kiểm tra Log ứng dụng trên Amazon CloudWatch Logs
1. Mở **Amazon CloudWatch Console → Logs → Log groups**.
2. Chọn Log Group **`/ecs/pulsefit-backend`** (được ECS Task Definition tự động tạo).
3. Mở Log Stream mới nhất để kiểm tra quá trình khởi động Spring Boot và kết nối MySQL; khi thấy dòng **`Started GymApiApplication`** nghĩa là backend đã sẵn sàng phục vụ.
4. Bạn có thể dùng **CloudWatch Logs Insights** chọn `/ecs/pulsefit-backend` để truy vấn nhanh các log lỗi (`ERROR` / `Exception`).

##### Bước 3.2: Tạo CloudWatch Alarm cảnh báo sự cố
1. Vào **CloudWatch → Alarms → Create alarm → Select metric**.
2. Chọn **`ECS → ClusterName, ServiceName → CPUUtilization`** (cho `pulsefit-backend-service`), đặt điều kiện `Greater > 80` trong 2 chu kỳ 5 phút.
3. Cấu hình gửi thông báo qua **Amazon SNS** về email cá nhân khi vượt ngưỡng (có thể tạo thêm Alarm cho chỉ số `HTTPCode_Target_5XX_Count` của `pulsefit-alb`).

##### Bước 3.3: Bật kiểm toán lịch sử API với AWS CloudTrail
1. Mở **AWS CloudTrail Console → Trails → Create trail**.
2. Đặt tên **`pulsefit-audit-trail`**.
3. Tại **Storage location**, chọn **`Use existing S3 bucket`** và trỏ vào bucket **`pulsefit-logs-assets-<YOUR_SUFFIX>`** đã tạo ở Phần 5.4.
4. Giữ **Management events** (Read & Write) và bấm **Create trail** để ghi nhận toàn bộ lịch sử thao tác API trên tài khoản AWS.

![CloudWatch Logs và CloudTrail](/images/5-Workshop/5.6-Edge-Monitoring/cloudwatch-cloudtrail.png)

---

#### 4. Kiểm soát ngân sách với AWS Budgets & Cost Explorer

1. Truy cập **AWS Billing and Cost Management → Cost Explorer** để theo dõi biểu đồ chi phí phát sinh theo từng dịch vụ (`ECS`, `RDS`, `ELB`, `EC2-Other`/NAT Gateway).
2. Vào **Budgets → Create budget → Customize (advanced) → Cost budget**:
   * Đặt tên: `pulsefit-monthly-budget`.
   * Nhập ngân sách tháng (ví dụ **`$10.00`**) và thêm **Alert threshold** tại `80%` chi phí thực tế (gửi cảnh báo về email của bạn ngay khi gần chạm ngưỡng).

![Thiết lập cảnh báo chi phí trên AWS Budgets](/images/5-Workshop/5.6-Edge-Monitoring/aws-budgets.png)

---

#### 5. Kiểm thử hệ thống End-to-End

Thay `<ENDPOINT>` bên dưới bằng **ALB DNS Name** hoặc **Tên miền Route 53** của bạn:

##### 5.1. Kiểm tra Health Check & REST API
```powershell
curl http://<ENDPOINT>/actuator/health
```
Kết quả hợp lệ trả về:
```json
{"status":"UP"}
```

##### 5.2. Kiểm tra Web Admin (Thymeleaf) & Swagger UI
Mở trình duyệt truy cập:
* **Web Admin Portal**: [http://pulsefit-alb-607758148.ap-southeast-2.elb.amazonaws.com/login](http://pulsefit-alb-607758148.ap-southeast-2.elb.amazonaws.com/login) *(đăng nhập quản trị viên, kiểm tra quản lý hội viên, lễ tân, quét QR check-in)*.
* **Swagger UI**: [http://pulsefit-alb-607758148.ap-southeast-2.elb.amazonaws.com/swagger-ui.html](http://pulsefit-alb-607758148.ap-southeast-2.elb.amazonaws.com/swagger-ui.html) *(kiểm tra danh sách tài liệu API v1)*.

##### 5.3. Kết nối ứng dụng Flutter Mobile (`mobile-app`) lên AWS
Từ thư mục `mobile-app` trên máy cá nhân, truyền endpoint AWS qua `--dart-define`:

```powershell
cd mobile-app
flutter pub get
flutter run --dart-define=API_BASE_URL=http://<ENDPOINT>
```
Kiểm tra các luồng thực tế trên ứng dụng: đăng nhập tài khoản Member/PT (JWT), mở mã QR động 30s, đặt lịch tập với PT và trò chuyện với Chatbot Gemini AI.

##### 5.4. Kiểm thử khả năng chặn tấn công của AWS WAF
Gửi thử một request chứa chuỗi SQL Injection giả lập tới hệ thống:

```powershell
curl -i "http://<ENDPOINT>/api/v1/auth/login?username=admin'%20OR%20'1'='1"
```
Nếu cấu hình WAF hoạt động chính xác, hệ thống sẽ chặn ngay tại lớp biên và trả về mã **`HTTP/1.1 403 Forbidden`**.

![Kiểm thử thành công Web Admin, Mobile App và WAF](/images/5-Workshop/5.6-Edge-Monitoring/e2e-verification.png)