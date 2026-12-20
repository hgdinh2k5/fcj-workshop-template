---
title: "ECS Fargate & CI/CD"
date: 2026-12-04
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

#### 1. Tạo Amazon ECR Repository & Push Docker Image

##### Bước 1.1: Tạo kho chứa Docker Image riêng tư
1. Mở **Amazon ECR Console → Repositories → Create repository** (Region `ap-southeast-2`).
2. Chọn **Visibility settings**: **`Private`**.
3. **Repository name**: **`pulsefit-backend-repo`**.
4. Tại mục **Image scan settings**, bật **`Scan on push`** để tự động quét lỗ hổng bảo mật mỗi khi đẩy image mới.
5. Bấm **Create**.

##### Bước 1.2: Tìm hiểu Multi-stage Dockerfile của dự án
Ứng dụng sử dụng [Dockerfile](/attachments/Dockerfile) (`backend/gym-api/Dockerfile`) tách làm 2 giai đoạn giúp giảm kích thước image cuối cùng và tăng bảo mật nhờ chạy bằng user không có quyền root (`spring`):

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

##### Bước 1.3: Build và Push Image đầu tiên lên ECR
Từ thư mục gốc `gym-management-system`, chạy các lệnh sau (thay `<AWS_ACCOUNT_ID>` bằng ID tài khoản AWS của bạn):

```powershell
# 1. Đăng nhập Docker vào Amazon ECR
aws ecr get-login-password --region ap-southeast-2 | docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-2.amazonaws.com

# 2. Build Docker image cho kiến trúc linux/amd64 (tương thích ECS Fargate x86_64)
docker build --platform linux/amd64 -t pulsefit-backend-repo:latest -f backend/gym-api/Dockerfile .

# 3. Gắn tag và đẩy image lên ECR
docker tag pulsefit-backend-repo:latest <AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-2.amazonaws.com/pulsefit-backend-repo:latest
docker push <AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-2.amazonaws.com/pulsefit-backend-repo:latest
```

![Docker Image đã đẩy lên Amazon ECR](/images/5-Workshop/5.5-ECS-CICD/ecr-repo.png)

---

#### 2. Tạo Target Group & Application Load Balancer (ALB)

##### Bước 2.1: Tạo Target Group (`pulsefit-tg`)
1. Mở **EC2 Console → Load Balancing → Target Groups → Create target group**.
2. Cấu hình:
   * **Target type**: **`IP addresses`** *(bắt buộc cho ECS Fargate mode `awsvpc`)*.
   * **Target group name**: `pulsefit-tg`
   * **Protocol / Port**: **`HTTP`** | **`8081`**
   * **VPC**: **`pulsefit-vpc`**
   * **Health check path**: **`/actuator/health`** *(trả về HTTP `200` khi Spring Boot khởi động xong)*.
   * Mở rộng **Advanced health check settings**: giữ hoặc chỉnh *Healthy threshold* = `2`, *Interval* = `30s`, *Timeout* = `5s`.
3. Bấm **Next → Create target group** (không cần chọn target thủ công vì ECS Service sẽ tự đăng ký IP của Task).

##### Bước 2.2: Tạo Application Load Balancer (`pulsefit-alb`)
1. Mở **EC2 Console → Load Balancing → Load Balancers → Create load balancer → Application Load Balancer**.
2. Cấu hình:
   * **Load balancer name**: `pulsefit-alb`
   * **Scheme**: **`Internet-facing`**
   * **VPC**: **`pulsefit-vpc`**
   * **Mappings**: Chọn 2 AZ (`ap-southeast-2a`, `ap-southeast-2b`) và gắn **`pulsefit-public-subnet-1`**, **`pulsefit-public-subnet-2`**.
   * **Security groups**: Chọn **`pulsefit-alb-sg`** (xóa `default` SG).
   * **Listeners and routing**: Protocol **`HTTP`**, Port **`80`**, Default action **Forward to `pulsefit-tg`**. *(Nếu bạn có tên miền riêng và chứng chỉ SSL trên AWS Certificate Manager, hãy thêm Listener **`HTTPS:443`** trỏ tới `pulsefit-tg` và cấu hình chuyển hướng HTTP 80 → HTTPS 443).*
3. *(Tùy chọn khớp sơ đồ)*: Sau khi tạo xong ALB, vào tab **Attributes → Edit → Monitoring** để bật **Access logs** lưu về S3 Bucket đã tạo ở Phần 5.4.
4. Copy **DNS name** của ALB (dạng `pulsefit-alb-xxxxxxxxx.ap-southeast-2.elb.amazonaws.com`).

![Application Load Balancer và Target Group](/images/5-Workshop/5.5-ECS-CICD/alb-target-group.png)

---

#### 3. Tạo ECS Cluster, Task Definition & Service

##### Bước 3.1: Tạo ECS Cluster
1. Mở **Amazon ECS Console → Clusters → Create cluster**.
2. **Cluster name**: **`pulsefit-production-cluster`**.
3. **Infrastructure**: Chọn **`AWS Fargate (serverless)`**.
4. Bấm **Create**.

##### Bước 3.2: Tạo Task Definition (`pulsefit-backend-task`)
1. Vào **Task definitions → Create new task definition → Create new task definition with JSON**.
2. Dán nội dung dựa trên mẫu [ecs-task-definition-template.json](/attachments/ecs-task-definition-template.json), thay `<AWS_ACCOUNT_ID>` và `<SECRET_ARN>` bằng giá trị thật của tài khoản bạn:

```json
{
  "family": "pulsefit-backend-task",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "512",
  "memory": "1024",
  "executionRoleArn": "arn:aws:iam::<AWS_ACCOUNT_ID>:role/ecsTaskExecutionRole",
  "taskRoleArn": "arn:aws:iam::<AWS_ACCOUNT_ID>:role/ecsTaskRole",
  "containerDefinitions": [
    {
      "name": "gym-api-container",
      "image": "<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-2.amazonaws.com/pulsefit-backend-repo:latest",
      "essential": true,
      "portMappings": [
        {
          "containerPort": 8081,
          "hostPort": 8081,
          "protocol": "tcp"
        }
      ],
      "environment": [
        { "name": "SPRING_PROFILES_ACTIVE", "value": "prod" },
        { "name": "MYSQL_SSL_MODE", "value": "REQUIRED" }
      ],
      "secrets": [
        {
          "name": "SPRING_DATASOURCE_URL",
          "valueFrom": "<SECRET_ARN>:SPRING_DATASOURCE_URL::"
        },
        {
          "name": "SPRING_DATASOURCE_USERNAME",
          "valueFrom": "<SECRET_ARN>:SPRING_DATASOURCE_USERNAME::"
        },
        {
          "name": "SPRING_DATASOURCE_PASSWORD",
          "valueFrom": "<SECRET_ARN>:SPRING_DATASOURCE_PASSWORD::"
        },
        {
          "name": "AUTH_JWT_SECRET",
          "valueFrom": "<SECRET_ARN>:AUTH_JWT_SECRET::"
        },
        {
          "name": "GEMINI_API_KEY",
          "valueFrom": "<SECRET_ARN>:GEMINI_API_KEY::"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/pulsefit-backend",
          "awslogs-region": "ap-southeast-2",
          "awslogs-stream-prefix": "ecs",
          "awslogs-create-group": "true"
        }
      }
    }
  ]
}
```

3. Bấm **Create**.

##### Bước 3.3: Triển khai ECS Fargate Service (`pulsefit-backend-service`)
1. Vào Cluster **`pulsefit-production-cluster`** → tab **Services → Create**.
2. Cấu hình các mục chính:
   * **Compute options**: `Launch type` → **`FARGATE`**.
   * **Deployment configuration**:
     * **Task definition family**: `pulsefit-backend-task` (revision mới nhất).
     * **Service name**: **`pulsefit-backend-service`**.
     * **Desired tasks**: **`2`** *(chạy song song trên 2 AZ theo sơ đồ Production)* hoặc **`1`** *(khi thử nghiệm tiết kiệm chi phí)*.
   * **Networking**:
     * **VPC**: **`pulsefit-vpc`**
     * **Subnets**: Chọn 2 Private Subnets (**`10.0.11.0/24`** và **`10.0.12.0/24`**).
     * **Security group**: **`pulsefit-ecs-sg`**.
     * **Public IP**: **`Turned off`** *(do container nằm trong Private Subnet và đi Internet qua NAT Gateway)*.
   * **Load balancing**:
     * Chọn **`Application Load Balancer`** → **Use an existing load balancer** (`pulsefit-alb`).
     * **Target group**: **`pulsefit-tg`** (Container `gym-api-container:8081`).
     * **Health check grace period**: Đặt `90` giây để Spring Boot kịp khởi động và kết nối MySQL trước khi ALB kiểm tra sức khỏe.
   * **Service auto scaling** *(khớp khối Auto Scaling Group trên sơ đồ)*: Bật *Use service auto scaling*, đặt Minimum tasks = `1` (hoặc `2`), Maximum tasks = `4`, chính sách Target tracking theo **`ECSServiceAverageCPUUtilization`** tại ngưỡng **`70%`**.
3. Bấm **Create** và chờ 2–3 phút đến khi ECS Task báo **`Running`** và Target Group báo **`Healthy`**.

![ECS Fargate Service đang chạy ổn định](/images/5-Workshop/5.5-ECS-CICD/ecs-service-running.png)

---

#### 4. Tự động hóa CI/CD với GitHub Actions

Dự án đã có sẵn pipeline [aws-ecs-deploy.yml](/attachments/aws-ecs-deploy.yml) (`.github/workflows/aws-ecs-deploy.yml`) gồm 2 giai đoạn tự động mỗi khi push code lên nhánh `main` hoặc `develop`:
1. **Job `test` (`Verify Code & Unit Tests`):** Cài đặt JDK 21 (Temurin) và chạy kiểm thử Maven `./mvnw -B test -pl backend/gym-api -Dtest=BookingRulesTest,ChatServiceTest`. Nếu test thất bại, quá trình deploy sẽ dừng lại ngay.
2. **Job `deploy` (`Build, Push to ECR & Deploy to ECS`):** Chỉ chạy khi `test` thành công:
   * Đăng nhập AWS và Amazon ECR.
   * Build Docker image từ `backend/gym-api/Dockerfile` gắn cả 2 tag `${{ github.sha }}` và `latest` rồi đẩy lên ECR.
   * Tải cấu hình Task Definition hiện tại (`aws ecs describe-task-definition`), cập nhật trường `image` bằng URI image mới và triển khai Rolling Update lên ECS Service (`wait-for-service-stability: true`).

##### Cấu hình GitHub Secrets cho Repository
Trên GitHub Repository mã nguồn (`gym-management-system`), vào **Settings → Secrets and variables → Actions → New repository secret** và thêm đủ 8 biến sau:

| Tên Secret | Giá trị cấu hình |
| :--- | :--- |
| `AWS_ACCESS_KEY_ID` | Access Key của user `pulsefit-github-cicd` (tạo ở Phần 5.2) |
| `AWS_SECRET_ACCESS_KEY` | Secret Key tương ứng |
| `AWS_REGION` | `ap-southeast-2` |
| `ECR_REPOSITORY` | `pulsefit-backend-repo` |
| `ECS_CLUSTER` | `pulsefit-production-cluster` |
| `ECS_SERVICE` | `pulsefit-backend-service` |
| `ECS_TASK_DEFINITION` | `pulsefit-backend-task` |
| `CONTAINER_NAME` | `gym-api-container` |

##### Kiểm thử Pipeline CI/CD
Vào tab **Actions → Deploy to Amazon ECS → Run workflow** (hoặc đẩy một commit thay đổi nhỏ trong `backend/gym-api/`) để quan sát cả 2 job `Verify Code & Unit Tests` và `Build, Push to ECR & Deploy to ECS` hoàn tất màu xanh.

![GitHub Actions CI/CD hoàn tất triển khai lên ECS](/images/5-Workshop/5.5-ECS-CICD/github-actions-cicd.png)