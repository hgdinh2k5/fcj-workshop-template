---
title: "Bản đề xuất"
date: 2026-12-04
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# PulseFit — Nền Tảng Quản Lý Phòng Gym Thông Minh Trên Đám Mây AWS
## Giải pháp Container hóa AWS ECS Fargate kết hợp Web Admin, Flutter Mobile App và Trợ lý AI

### 1. Tóm tắt điều hành (Executive Summary)
**PulseFit Gym Management System** là nền tảng quản lý vận hành phòng gym toàn diện được thiết kế theo kiến trúc **Modular Monolith** trên nền tảng **Spring Boot 3.5 (Java 21)** kết hợp ứng dụng di động đa nền tảng **Flutter** và giao diện quản trị web **Thymeleaf**. Hệ thống phục vụ 4 nhóm vai trò cốt lõi gồm **Quản trị viên (Admin)**, **Lễ tân (Receptionist)**, **Huấn luyện viên cá nhân (PT)** và **Hội viên (Member)**.

Toàn bộ phần Backend và Web Admin được đóng gói thành Docker Container và triển khai trên **Amazon ECS Fargate** (Region `ap-southeast-2` — Sydney), lưu trữ cơ sở dữ liệu trên **Aiven Cloud MySQL** với kết nối mã hóa SSL, bảo mật thông tin nhạy cảm bằng **AWS Secrets Manager**, giám sát tập trung qua **Amazon CloudWatch** và tích hợp **Google Gemini AI** cùng **Gmail SMTP** để tự động hóa tư vấn luyện tập và cấp phát tài khoản.

---

### 2. Tuyên bố vấn đề (Problem Statement)

#### Vấn đề hiện tại
* **Quản lý thủ công rời rạc:** Nhiều phòng gym vừa và nhỏ vẫn sử dụng sổ sách, file Excel hoặc phần mềm cài đặt cục bộ tại quầy lễ tân, dẫn đến khó đồng bộ dữ liệu theo thời gian thực giữa lễ tân, huấn luyện viên và khách hàng.
* **Gian lận thẻ tập & Check-in chậm:** Việc dùng thẻ cứng hoặc kiểm tra bằng tên thủ công dễ xảy ra tình trạng dùng chung thẻ, mất thẻ và gây ùn ứ tại quầy vào giờ cao điểm.
* **Thiếu công cụ tương tác & tư vấn cá nhân hóa:** Hội viên không chủ động đặt lịch với PT, khó theo dõi tiến độ thể hình và không có công cụ hỗ trợ gợi ý giáo án, dinh dưỡng tức thì.
* **Chi phí duy trì hạ tầng truyền thống cao:** Thuê máy chủ vật lý hoặc EC2 chạy cố định đòi hỏi cấu hình bảo trì hệ điều hành và tốn chi phí cố định ngay cả khi lưu lượng thấp.

#### Giải pháp
PulseFit giải quyết toàn diện các bài toán trên thông qua kiến trúc đám mây hiện đại:
* **Quản lý tập trung & Đa nền tảng:** Một hệ thống Backend duy nhất (`gym-api`) cung cấp cả **Web Admin** cho Admin/Lễ tân/PT và **RESTful API + WebSocket** cho ứng dụng **Flutter Mobile**.
* **Check-in bảo mật bằng QR động (Dynamic QR 30s):** Hội viên mở mã QR trên ứng dụng di động (tự động hết hạn và làm mới sau mỗi 30 giây), lễ tân hoặc cổng kiểm soát quét mã để xác thực trạng thái gói tập theo thời gian thực.
* **Tích hợp AI & Tự động hóa:** Tích hợp **Google Gemini AI** làm trợ lý tư vấn lịch tập/dinh dưỡng cho hội viên và **Gmail SMTP** để tự động gửi mật khẩu tạm thời bảo mật khi tạo tài khoản mới.
* **Triển khai Serverless Container trên AWS:** Sử dụng **Amazon ECR** lưu trữ image, **Amazon ECS Fargate** tự động chạy container không cần quản lý máy chủ vật lý, kết hợp **GitHub Actions CI/CD** tự động build và deploy khi có thay đổi mã nguồn.

#### Lợi ích và hoàn vốn đầu tư (ROI)
* **Tối ưu chi phí hạ tầng:** Kết hợp mô hình AWS ECS Fargate trả tiền theo thời gian chạy thực tế (tự động đưa `Desired tasks = 0` khi không sử dụng) và **Aiven Cloud MySQL (Free Tier)** giúp tiết kiệm tối đa ngân sách thử nghiệm mà vẫn đảm bảo hiệu năng đám mây thực tế.
* **Giảm tải vận hành 60–70%:** Tự động hóa quy trình check-in, gia hạn/bảo lưu gói tập, đặt lịch PT và cấp phát tài khoản qua email.
* **Sẵn sàng mở rộng:** Cấu trúc Modular Monolith phân tách rõ các module nghiệp vụ (`auth`, `member`, `membership`, `trainer`, `booking`, `attendance`, `chatbot`), dễ dàng nâng cấp lên mô hình đa vùng (Multi-AZ) hoặc tách thành Microservices trong tương lai.

---

### 3. Kiến trúc giải pháp (Solution Architecture)

![Kiến trúc hệ thống PulseFit trên AWS](/images/2-Proposal/aws-architecture.png)

```mermaid
flowchart TB
    subgraph Users ["Client Applications (Người dùng)"]
        direction LR
        MobileApp["📱 Flutter Mobile App\n(Member / PT)"]
        WebBrowser["💻 Web Browser\n(Admin / Receptionist)"]
    end

    subgraph AWSCloud ["AWS Cloud (Region: ap-southeast-2 Sydney)"]
        IGW["🌐 Internet Gateway"]
        subgraph VPC ["Amazon VPC (Public Subnet)"]
            subgraph ECSCluster ["ECS Cluster: pulsefit-production-cluster"]
                Task["🐳 ECS Fargate Task (0.5 vCPU, 1GB RAM)\nContainer: gym-api-container (Port 8081)"]
            end
        end

        ECR["📦 Amazon ECR\n(pulsefit-backend-repo)"]
        Secrets["🔑 AWS Secrets Manager\n(DB, JWT, Gemini Key)"]
        CloudWatch["📊 Amazon CloudWatch\n(/ecs/pulsefit-backend)"]
        IAM["🛡️ AWS IAM Roles\n(ecsTaskExecutionRole)"]
    end

    subgraph External ["External Cloud Services"]
        AivenDB[("🗄️ Aiven Cloud MySQL\n(SSL Mode: REQUIRED)")]
        Gmail["📧 Gmail SMTP (Port 587)"]
        Gemini["🤖 Google Gemini AI API"]
    end

    MobileApp -->|"HTTP REST API / WS (:8081)"| IGW
    WebBrowser -->|"HTTP Web Admin (:8081)"| IGW
    IGW --> Task
    ECR -.->|"Pull Image"| Task
    Secrets -.->|"Inject Env"| Task
    IAM -.->|"Permissions"| Task
    Task -->|"Logs"| CloudWatch
    Task ==>|"JDBC SSL"| AivenDB
    Task ==>|"STARTTLS"| Gmail
    Task ==>|"HTTPS"| Gemini
```

#### Các dịch vụ AWS & Cloud sử dụng
* **Amazon ECS (Fargate):** Chạy container Backend (`pulsefit-backend-task`) theo kiến trúc Serverless Container với cấu hình `512 CPU` (0.5 vCPU) và `1024 MB` RAM.
* **Amazon ECR:** Kho lưu trữ Docker Image riêng tư (`pulsefit-backend-repo`) tích hợp trực tiếp với pipeline GitHub Actions.
* **Amazon VPC & Internet Gateway:** Hạ tầng mạng ảo quản lý Subnet, Route Table, Security Group mở cổng `8081` cho API và Web Admin.
* **AWS Secrets Manager:** Lưu trữ mã hóa các thông tin nhạy cảm (`SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`, `AUTH_JWT_SECRET`, `GEMINI_API_KEY`).
* **Amazon CloudWatch Logs:** Thu thập nhật ký ứng dụng tại Log Group `/ecs/pulsefit-backend` phục vụ kiểm tra lỗi và theo dõi hiệu năng.
* **AWS IAM:** Quản lý phân quyền `ecsTaskExecutionRole` và `ecsTaskRole` theo nguyên tắc đặc quyền tối thiểu.
* **Dịch vụ ngoại vi tích hợp:** **Aiven Cloud MySQL** (CSDL đám mây có SSL), **Google Gemini API** (Chatbot AI), và **Gmail SMTP** (Gửi email tự động).

#### Thiết kế thành phần (Component Design)
* **Frontend Web Admin:** Spring MVC + Thymeleaf phục vụ quản trị viên và lễ tân (Dashboard, quản lý gói tập, hội viên, lễ tân, quét mã Check-in, duyệt bảo lưu).
* **Mobile Client:** Ứng dụng Flutter (Riverpod state management) dành cho Hội viên & PT (Thẻ QR động, đặt lịch tập PT, theo dõi chỉ số InBody, Chat AI).
* **Backend API Core:** Spring Boot `3.5.15` bảo mật bằng Spring Security + JWT (`jjwt 0.12.6`) và mã hóa mật khẩu `BCrypt`.

---

### 4. Triển khai kỹ thuật (Technical Implementation)

#### Các giai đoạn triển khai
1. **Phân tích & Thiết kế kiến trúc:** Đặc tả Use Case (Admin, Lễ tân, PT, Hội viên), thiết kế ERD cho MySQL và quy hoạch kiến trúc Modular Monolith + hạ tầng AWS.
2. **Phát triển ứng dụng (Backend & Mobile):** Xây dựng các module Spring Boot API, giao diện Web Admin và ứng dụng Flutter Mobile; tích hợp Google Gemini AI, QR động 30s và Gmail SMTP.
3. **Container hóa & Tự động hóa CI/CD:** Viết multi-stage `Dockerfile` tối ưu dung lượng image Java 21, cấu hình `.github/workflows/aws-ecs-deploy.yml` tự động chạy Unit Test và đẩy image lên ECR.
4. **Triển khai AWS & Tối ưu chi phí:** Thiết lập Secrets Manager, VPC, ECS Cluster/Service, CloudWatch Logs và thực hiện kiểm thử tải, tối ưu N+1 Query.

#### Code Snippet & File đính kèm triển khai
* **Multi-stage Dockerfile (`backend/gym-api/Dockerfile`):**
```dockerfile
FROM eclipse-temurin:21-jdk-jammy AS builder
WORKDIR /app
COPY .mvn/ .mvn
COPY mvnw pom.xml ./
COPY backend/gym-api/pom.xml ./backend/gym-api/
RUN sed -i 's/\r$//' ./mvnw && chmod +x ./mvnw && ./mvnw -B -pl backend/gym-api dependency:go-offline
COPY backend/gym-api/src ./backend/gym-api/src
RUN ./mvnw -B -pl backend/gym-api clean package -DskipTests

FROM eclipse-temurin:21-jre-jammy
WORKDIR /app
RUN addgroup --system spring && adduser --system --ingroup spring spring
USER spring:spring
COPY --from=builder /app/backend/gym-api/target/*.jar app.jar
EXPOSE 8081
ENTRYPOINT ["java", "-Djava.security.egd=file:/dev/./urandom", "-jar", "app.jar"]
```

* **Tài liệu đính kèm:**
  * [ECS Task Definition Template](/attachments/ecs-task-definition-template.json)
  * [GitHub Actions CI/CD Workflow](/attachments/aws-ecs-deploy.yml)
  * [Dockerfile Backend](/attachments/Dockerfile)

---

### 5. Lịch trình & Các cột mốc (Timeline & Milestones)

* **Tháng 1 (Khởi tạo & Thiết kế):** Nghiên cứu dịch vụ AWS (VPC, ECR, ECS Fargate, Secrets Manager, CloudWatch), hoàn thiện đặc tả Use Case và thiết kế cơ sở dữ liệu MySQL.
* **Tháng 2 (Phát triển cốt lõi):** Xây dựng Backend Spring Boot, Web Admin (Thymeleaf), Mobile App (Flutter) và tích hợp các tính năng nâng cao (QR Check-in, Đặt lịch PT, Gemini Chatbot).
* **Tháng 3 (Cloud Deployment & Kiểm thử):** Đóng gói Docker, thiết lập AWS ECS Fargate + Aiven Cloud MySQL, cấu hình GitHub Actions CI/CD, tối ưu hiệu năng (N+1 Query), kiểm thử bảo mật và hoàn thiện báo cáo Workshop.

---

### 6. Ước tính ngân sách (Budget Estimation)

Dựa trên cấu hình thực tế tại Region `ap-southeast-2` (Sydney) và dữ liệu đo lường từ **AWS Cost and Usage**:

| Dịch vụ / Tài nguyên | Thông số sử dụng | Chi phí chạy 24/7 | Chi phí tối ưu (Chế độ Demo) |
| :--- | :--- | :---: | :---: |
| **Amazon ECS Fargate** | 1 Task (0.5 vCPU, 1 GB RAM) | ~$20.50 / tháng | **$0.50 – $2.00 / tháng** *(Đưa Desired=0 khi không demo)* |
| **Amazon VPC (Public IPv4)** | 1 Public IPv4 gắn vào Task | ~$3.65 / tháng | **$0.10 – $0.30 / tháng** |
| **AWS Secrets Manager** | 1 Secret (`pulsefit/production/backend`) | $0.40 / tháng | $0.40 / tháng |
| **Amazon ECR** | Lưu trữ image (~300–500 MB) | $0.05 / tháng | $0.05 / tháng |
| **Amazon CloudWatch** | Log Group (`/ecs/pulsefit-backend` < 5 GB) | $0.00 (Free Tier) | $0.00 (Free Tier) |
| **Aiven Cloud MySQL** | Gói miễn phí lưu trữ đám mây (SSL) | $0.00 / tháng | $0.00 / tháng |
| **Tổng cộng ước tính** | | **~$24.60 – $25.54 / tháng** | **~$1.05 – $2.75 / tháng** |

*(Ghi chú: Hệ thống sử dụng nguồn AWS Credits học tập và tắt Task về 0 ngoài giờ thuyết trình để tiết kiệm tối đa ngân sách).*

---

### 7. Đánh giá rủi ro (Risk Assessment)

| Rủi ro | Mức độ ảnh hưởng | Xác suất | Chiến lược giảm thiểu (Mitigation) | Kế hoạch dự phòng (Contingency) |
| :--- | :---: | :---: | :--- | :--- |
| **Vượt ngân sách / Hao hụt Credit AWS** | Trung bình | Trung bình | Cài đặt AWS Budgets cảnh báo chi phí; không tạo NAT Gateway hay RDS Multi-AZ khi chỉ demo; đặt ECS `Desired tasks = 0` sau khi kiểm thử. | Dùng CloudShell/Console thu hồi tài nguyên dư thừa ngay lập tức; chạy dự phòng tại Local Docker. |
| **Thay đổi Public IP khi Restart Task** | Trung bình | Cao | Theo dõi IP mới qua ECS Task Details hoặc dùng đường dẫn biến môi trường `--dart-define=API_BASE_URL=...` trên Flutter. | Tích hợp Application Load Balancer (ALB) + Route 53 khi đưa lên môi trường Production thương mại. |
| **Lệch thời gian khiến mã QR báo hết hạn** | Thấp | Trung bình | Đồng bộ giờ hệ thống (NTP) trên thiết bị và dùng chuẩn timestamp UTC (`Instant.now()`) từ Backend. | Cho phép người dùng bấm nút **Làm mới (Refresh)** hoặc lễ tân hỗ trợ check-in bằng SĐT. |
| **Gián đoạn kết nối API Gemini / SMTP** | Thấp | Thấp | Tách biệt cơ chế gửi mail (`console` fallback khi thiếu SMTP) và xử lý exception mượt mà trên App. | Xem mật khẩu tạm trực tiếp trên CloudWatch Logs (`/ecs/pulsefit-backend`). |

---

### 8. Kết quả kỳ vọng (Expected Outcomes)

* **Cải tiến kỹ thuật:** Số hóa hoàn toàn quy trình vận hành phòng gym từ khâu quản trị đến trải nghiệm hội viên trên di động; hệ thống chạy ổn định trên hạ tầng AWS Container Serverless, có khả năng tự động triển khai qua GitHub Actions và hỗ trợ mở rộng lên Multi-AZ + ALB khi cần chịu tải lớn.
* **Giá trị lâu dài:** Tài liệu hóa trọn vẹn quy trình kiến trúc, triển khai CI/CD và tích hợp AI thực tiễn trên AWS, làm nền tảng tham khảo chuẩn mực cho các dự án phát triển phần mềm kết hợp Cloud Computing sau này.
