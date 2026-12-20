---
title: "Các bước chuẩn bị"
date: 2026-12-04
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

#### 1. Công cụ & Môi trường cần thiết

Trước khi bắt đầu triển khai hạ tầng AWS cho **PulseFit**, bạn cần chuẩn bị:
* **Tài khoản AWS:** Có quyền thao tác trên các dịch vụ `VPC`, `EC2` (Security Group/ALB/NAT), `RDS`, `S3`, `ECR`, `ECS`, `IAM`, `Secrets Manager`, `Route 53`, `WAF`, `CloudWatch`, `CloudTrail` và `Budgets`.
* **Region thực hành:** Chọn **`ap-southeast-2` (Asia Pacific - Sydney)** ở góc trên bên phải AWS Management Console.
* **Công cụ cài trên máy cá nhân:**
  * [Git](https://git-scm.com/)
  * [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) (đã cấu hình `aws configure` với tài khoản của bạn)
  * [Docker Desktop](https://www.docker.com/products/docker-desktop/) (đang chạy để build Docker image)
  * **JDK 21** và **Flutter SDK** *(chỉ cần thiết nếu bạn muốn biên dịch và chạy kiểm thử ứng dụng Flutter ở bước cuối)*

Kiểm tra nhanh phiên bản công cụ trên PowerShell / Terminal:

```powershell
aws --version
docker --version
git --version
```

---

#### 2. Clone mã nguồn dự án PulseFit

Tải mã nguồn dự án từ nhánh `develop` về máy cá nhân:

```powershell
git clone --branch develop https://github.com/NgQuVi/gym-management-system.git
cd gym-management-system
```

Cấu trúc mã nguồn chính liên quan đến quá trình triển khai:
* `backend/gym-api/Dockerfile`: File đóng gói ứng dụng Spring Boot theo mô hình Multi-stage build (Java 21, mở cổng `8081`).
* `backend/gym-api/src/main/resources/application.yml`: File cấu hình đọc các biến môi trường từ AWS Secrets Manager.
* `docs/architecture/ecs-task-definition-template.json`: Mẫu cấu hình Task Definition cho ECS Fargate.
* `.github/workflows/aws-ecs-deploy.yml`: Workflow CI/CD tự động kiểm thử, build Docker image và deploy lên ECS.

---

#### 3. Khởi tạo AWS IAM Roles & Quyền CI/CD

Theo nguyên tắc đặc quyền tối thiểu (*Least Privilege*), bạn cần tạo 2 IAM Role cho ECS và 1 bộ quyền cho GitHub Actions.

##### Bước 3.1: Tạo `ecsTaskExecutionRole` (Dành cho ECS Agent)
Role này cho phép ECS Fargate kéo Docker image từ ECR, đẩy log lên CloudWatch và đọc biến bí mật từ AWS Secrets Manager lúc khởi chạy container.

1. Truy cập **IAM Console → Roles → Create role**.
2. Chọn **Trusted entity type**: `AWS service`, **Use case**: `Elastic Container Service` → **`Elastic Container Service Task`**.
3. Gắn Managed Policy: **`AmazonECSTaskExecutionRolePolicy`**.
4. Đặt tên Role là **`ecsTaskExecutionRole`** và bấm **Create role**.
5. Mở lại Role **`ecsTaskExecutionRole`**, chọn **Add permissions → Create inline policy** (tab JSON) để bổ sung quyền đọc Secrets Manager:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadPulseFitSecrets",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:secretsmanager:ap-southeast-2:<AWS_ACCOUNT_ID>:secret:pulsefit/production/backend-*"
    }
  ]
}
```

6. Đặt tên policy là `PulseFitSecretsReadPolicy` và lưu lại.

*(Thay `<AWS_ACCOUNT_ID>` bằng ID tài khoản AWS 12 chữ số của bạn).*

##### Bước 3.2: Tạo `ecsTaskRole` (Dành cho ứng dụng Spring Boot)
Role này cấp quyền cho chính code Java bên trong container tương tác với Amazon S3.

1. Tạo một IAM Role mới với Trusted entity **`Elastic Container Service Task`**.
2. Đặt tên Role là **`ecsTaskRole`** (chưa cần gắn policy ngay nếu chưa tạo bucket, sẽ gắn inline policy S3 sau khi tạo S3 Bucket ở Phần 5.4, hoặc gắn quyền giới hạn theo tên bucket dự kiến `pulsefit-assets-*`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PulseFitS3ObjectAccess",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::pulsefit-assets-<YOUR_SUFFIX>",
        "arn:aws:s3:::pulsefit-assets-<YOUR_SUFFIX>/*"
      ]
    }
  ]
}
```

![Cấu hình IAM Roles cho ECS](/images/5-Workshop/5.2-Prerequisite/iam-roles.png)

##### Bước 3.3: Tạo quyền triển khai cho GitHub Actions CI/CD
Để workflow `.github/workflows/aws-ecs-deploy.yml` đẩy được image lên ECR và cập nhật ECS Service:

1. Vào **IAM → Users → Create user** đặt tên `pulsefit-github-cicd` (hoặc cấu hình **GitHub OIDC Identity Provider** nếu dùng xác thực không cần Access Key tĩnh).
2. Gắn inline policy sau cho User/Role CI/CD:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ECRAccess",
      "Effect": "Allow",
      "Action": [
        "ecr:GetAuthorizationToken",
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload",
        "ecr:PutImage"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ECSDeployAccess",
      "Effect": "Allow",
      "Action": [
        "ecs:DescribeTaskDefinition",
        "ecs:RegisterTaskDefinition",
        "ecs:DescribeServices",
        "ecs:UpdateService"
      ],
      "Resource": "*"
    },
    {
      "Sid": "PassECSRoles",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": [
        "arn:aws:iam::<AWS_ACCOUNT_ID>:role/ecsTaskExecutionRole",
        "arn:aws:iam::<AWS_ACCOUNT_ID>:role/ecsTaskRole"
      ]
    }
  ]
}
```

3. Nếu dùng IAM User, vào tab **Security credentials → Create access key** (chọn *Third-party service*) và lưu lại `AWS_ACCESS_KEY_ID` và `AWS_SECRET_ACCESS_KEY` để khai báo vào GitHub Secrets ở Phần 5.5.

---

#### 4. Lưu trữ biến cấu hình nhạy cảm trên AWS Secrets Manager

Thay vì ghi cứng mật khẩu cơ sở dữ liệu hay khóa JWT trong file `application.yml` hoặc Docker image, toàn bộ thông tin nhạy cảm sẽ được lưu tại **AWS Secrets Manager**.

1. Truy cập **AWS Secrets Manager Console** (Region `ap-southeast-2`) → bấm **Store a new secret**.
2. Chọn **Secret type**: **`Other type of secret`**.
3. Tại mục **Key/value pairs**, thêm các cặp biến môi trường khớp với `application.yml` và Task Definition:

| Secret Key | Giá trị mẫu / Hướng dẫn điền |
| :--- | :--- |
| `SPRING_DATASOURCE_URL` | `jdbc:mysql://localhost:3306/gym_db` *(tạm thời; sẽ cập nhật RDS Endpoint ở Phần 5.4)* |
| `SPRING_DATASOURCE_USERNAME` | `admin` *(hoặc tên user quản trị RDS của bạn)* |
| `SPRING_DATASOURCE_PASSWORD` | `<Mật_khẩu_DB_mạnh>` |
| `AUTH_JWT_SECRET` | `<Chuỗi_bí_mật_ngẫu_nhiên_tối_thiểu_32_ký_tự>` |
| `GEMINI_API_KEY` | `<API_Key_Google_Gemini_của_bạn>` |

{{% notice note %}}
Nếu bạn kích hoạt tính năng gửi email mật khẩu tạm cho lễ tân hoặc cổng thanh toán VNPay trên môi trường Cloud, có thể bổ sung thêm vào Secret này các khóa: `MAIL_DELIVERY=smtp`, `SPRING_MAIL_HOST=smtp.gmail.com`, `SPRING_MAIL_PORT=587`, `SPRING_MAIL_USERNAME`, `SPRING_MAIL_PASSWORD`, `VNPAY_TMN_CODE`, `VNPAY_HASH_SECRET`. Nếu chưa cấu hình SMTP, ứng dụng sẽ mặc định chạy ở chế độ `MAIL_DELIVERY=console`.
{{% /notice %}}

4. Bấm **Next**, đặt **Secret name** chính xác là: **`pulsefit/production/backend`**.
5. Bấm **Next → Next → Store**, sau đó mở lại Secret vừa tạo và **copy giá trị Secret ARN** để dùng cho bước cấu hình ECS Task Definition ở Phần 5.5.

![Tạo Secret trên AWS Secrets Manager](/images/5-Workshop/5.2-Prerequisite/secrets-manager.png)