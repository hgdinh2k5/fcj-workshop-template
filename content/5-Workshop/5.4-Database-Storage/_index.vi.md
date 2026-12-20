---
title: "Cơ sở dữ liệu & Lưu trữ"
date: 2026-12-04
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

#### 1. Tạo DB Subnet Group cho Amazon RDS

Trước khi khởi tạo cơ sở dữ liệu trong Private Subnet, bạn cần khai báo nhóm subnet dành riêng cho RDS:

1. Truy cập **Amazon RDS Console → Subnet groups → Create DB subnet group**.
2. Điền thông tin:
   * **Name**: `pulsefit-db-subnet-group`
   * **Description**: `Private subnets for PulseFit MySQL RDS`
   * **VPC**: Chọn **`pulsefit-vpc`** (`10.0.0.0/16`).
3. Tại mục **Add subnets**:
   * **Availability Zones**: Chọn cả **`ap-southeast-2a`** và **`ap-southeast-2b`**.
   * **Subnets**: Chọn 2 Private Subnets (`10.0.11.0/24` và `10.0.12.0/24`).
4. Bấm **Create**.

---

#### 2. Khởi tạo Amazon RDS for MySQL

1. Vào **Amazon RDS Console → Databases → Create database**.
2. Cấu hình các thông số chính:
   * **Creation method**: `Standard create`
   * **Engine options**: **`MySQL`** (phiên bản **`MySQL 8.0.x`**)
   * **Templates**: Chọn **`Production`** (hỗ trợ **Multi-AZ** như sơ đồ kiến trúc) hoặc **`Free tier`** (Single-AZ nếu chỉ thực hành tiết kiệm chi phí).
   * **DB instance identifier**: `pulsefit-mysql-db`
   * **Credentials Settings**:
     * **Master username**: `admin`
     * **Master password**: Nhập mật khẩu mạnh (khớp với giá trị sẽ lưu trong Secrets Manager).
   * **Instance configuration**: Chọn `db.t3.small` (Production) hoặc `db.t3.micro` / `db.t4g.micro` (Free Tier).
   * **Availability and durability**: Chọn **`Multi-AZ DB instance`** nếu chạy cấu hình HA theo sơ đồ, hoặc **`Single-AZ`** khi lab.
   * **Connectivity**:
     * **Virtual private cloud (VPC)**: **`pulsefit-vpc`**
     * **DB subnet group**: **`pulsefit-db-subnet-group`**
     * **Public access**: **`No`** *(tuyệt đối không mở public cho database)*
     * **VPC security group**: Chọn **Choose existing** → **`pulsefit-rds-sg`** (xóa `default` SG nếu có).
   * **Additional configuration**:
     * **Initial database name**: **`gym_db`** *(bắt buộc trùng tên database mặc định của PulseFit)*.
3. Bấm **Create database** và chờ 5–10 phút đến khi trạng thái chuyển thành **`Available`**.

![Khởi tạo Amazon RDS MySQL trong Private Subnet](/images/5-Workshop/5.4-Database-Storage/rds-mysql.png)

{{% notice info %}}
**Cơ chế tạo bảng dữ liệu:** Backend `gym-api` được cấu hình `spring.jpa.hibernate.ddl-auto: update` trong `application.yml`, nên khi ECS Fargate khởi chạy lần đầu và kết nối vào `gym_db`, Hibernate sẽ tự động tạo toàn bộ bảng. Với môi trường vận hành dài hạn, khuyến nghị chuyển sang quản lý schema bằng công cụ migration có phiên bản (như Flyway/Liquibase).
{{% /notice %}}

---

#### 3. Cập nhật RDS Endpoint vào AWS Secrets Manager

1. Mở chi tiết DB **`pulsefit-mysql-db`** vừa tạo, copy giá trị **Endpoint** (ví dụ: `pulsefit-mysql-db.xxxxxxxxxxxx.ap-southeast-2.rds.amazonaws.com`).
2. Quay lại **AWS Secrets Manager → Secrets → `pulsefit/production/backend`**.
3. Bấm **Retrieve secret value → Edit**, cập nhật các khóa:
   * `SPRING_DATASOURCE_URL`:
     ```text
     jdbc:mysql://<RDS_ENDPOINT>:3306/gym_db?sslMode=REQUIRED&serverTimezone=UTC&characterEncoding=UTF-8&useLocalSessionState=true&useLocalTransactionState=true&elideSetAutoCommits=true&cachePrepStmts=true&prepStmtCacheSize=250&prepStmtCacheSqlLimit=2048&useServerPrepStmts=true&tcpKeepAlive=true
     ```
   * `SPRING_DATASOURCE_USERNAME`: `admin`
   * `SPRING_DATASOURCE_PASSWORD`: `<Mật_khẩu_RDS_của_bạn>`
4. Bấm **Save**.

{{% notice tip %}}
**Phương án thay thế không mất phí (như trong mục 2. Proposal):** Nếu muốn tắt RDS để tiết kiệm ngân sách khi demo, bạn có thể tạo một MySQL instance miễn phí trên **Aiven Cloud MySQL**, bật `MYSQL_SSL_MODE=REQUIRED` và điền `Host:Port` của Aiven vào biến `SPRING_DATASOURCE_URL` trong Secrets Manager.
{{% /notice %}}

---

#### 4. Khởi tạo Amazon S3 Bucket (Lưu trữ Logs & Tài nguyên)

Theo sơ đồ kiến trúc, **Amazon S3** đóng vai trò kho lưu trữ tập trung cho nhật ký kiểm toán (**AWS CloudTrail**), nhật ký truy cập (**ALB Access Logs**) và tệp tin tĩnh của hệ thống:

1. Mở **Amazon S3 Console → Create bucket** (Region `ap-southeast-2`).
2. **Bucket name**: Đặt tên duy nhất toàn cầu, ví dụ `pulsefit-logs-assets-<YOUR_SUFFIX>`.
3. **Object Ownership**: `ACLs disabled (recommended)`.
4. **Block Public Access settings**: Đánh dấu giữ nguyên **`Block all public access`** để ngăn rò rỉ dữ liệu.
5. **Default encryption**: Giữ mặc định **`Server-side encryption with Amazon S3 managed keys (SSE-S3)`**.
6. Bấm **Create bucket**.

*(Lưu ý: Nếu bạn có sử dụng `ecsTaskRole` ở bước 5.2, hãy đảm bảo ARN bucket trong policy của `ecsTaskRole` trùng khớp với tên bucket vừa tạo).*

![Cấu hình Amazon S3 Bucket riêng tư](/images/5-Workshop/5.4-Database-Storage/s3-bucket.png)