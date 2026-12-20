---
title: "Prerequisites"
date: 2026-12-04
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

#### 1. Required Tools & Accounts

Before provisioning the AWS infrastructure for **PulseFit**, prepare the following:
* **AWS Account:** With permissions to manage `VPC`, `EC2` (Security Groups/ALB/NAT), `RDS`, `S3`, `ECR`, `ECS`, `IAM`, `Secrets Manager`, `Route 53`, `WAF`, `CloudWatch`, `CloudTrail`, and `Budgets`.
* **Target Region:** Select **`ap-southeast-2` (Asia Pacific - Sydney)** in the top-right corner of the AWS Management Console.
* **Local Workstation Tools:**
  * [Git](https://git-scm.com/)
  * [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) (configured via `aws configure`)
  * [Docker Desktop](https://www.docker.com/products/docker-desktop/) (running locally to build images)
  * **JDK 21** and **Flutter SDK** *(only required if you plan to run local builds or test the Flutter mobile app)*

Verify your local toolchain:

```powershell
aws --version
docker --version
git --version
```

---

#### 2. Clone the PulseFit Repository

Clone the source code from the `develop` branch:

```powershell
git clone --branch develop https://github.com/NgQuVi/gym-management-system.git
cd gym-management-system
```

Key deployment-related files in the repository:
* `backend/gym-api/Dockerfile`: Multi-stage Docker build for the Spring Boot application (Java 21, exposes port `8081`).
* `backend/gym-api/src/main/resources/application.yml`: Spring configuration mapping environment variables injected from AWS Secrets Manager.
* `docs/architecture/ecs-task-definition-template.json`: ECS Fargate Task Definition template.
* `.github/workflows/aws-ecs-deploy.yml`: GitHub Actions CI/CD pipeline for automated testing, Docker image push, and ECS deployment.

---

#### 3. Create AWS IAM Roles & CI/CD Permissions

Following the principle of least privilege, create two IAM roles for ECS and dedicated credentials/roles for GitHub Actions.

##### Step 3.1: Create `ecsTaskExecutionRole` (Used by the ECS Agent)
This role allows ECS Fargate to pull Docker images from ECR, stream logs to CloudWatch, and fetch secrets from AWS Secrets Manager at startup.

1. Open **IAM Console → Roles → Create role**.
2. Set **Trusted entity type** to `AWS service` and **Use case** to `Elastic Container Service` → **`Elastic Container Service Task`**.
3. Attach the managed policy: **`AmazonECSTaskExecutionRolePolicy`**.
4. Name the role **`ecsTaskExecutionRole`** and click **Create role**.
5. Open **`ecsTaskExecutionRole`**, select **Add permissions → Create inline policy** (JSON tab), and add Secrets Manager read access:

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

6. Name the inline policy `PulseFitSecretsReadPolicy` and save it.

*(Replace `<AWS_ACCOUNT_ID>` with your 12-digit AWS account ID).*

##### Step 3.2: Create `ecsTaskRole` (Used by the Spring Boot Application)
This role grants the running container permissions to interact with Amazon S3.

1. Create another IAM role with the trusted entity **`Elastic Container Service Task`**.
2. Name the role **`ecsTaskRole`** and attach an inline policy scoped to your S3 bucket (`pulsefit-assets-<YOUR_SUFFIX>`, created in Section 5.4):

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

![Creating IAM Roles for ECS](/images/5-Workshop/5.2-Prerequisite/iam-roles.png)

##### Step 3.3: Configure GitHub Actions CI/CD Permissions
To allow `.github/workflows/aws-ecs-deploy.yml` to push images to ECR and deploy updates to ECS:

1. Open **IAM → Users → Create user** and name it `pulsefit-github-cicd` (alternatively, configure a **GitHub OIDC Identity Provider** to avoid static access keys).
2. Attach the following inline policy:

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

3. If using an IAM User, open **Security credentials → Create access key** (*Third-party service*) and securely note down `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` for Section 5.5.

---

#### 4. Store Sensitive Configuration in AWS Secrets Manager

Instead of hardcoding database credentials or JWT signing keys into `application.yml` or the Docker image, store them centrally in **AWS Secrets Manager**.

1. Open **AWS Secrets Manager Console** (`ap-southeast-2`) → click **Store a new secret**.
2. Choose **Secret type**: **`Other type of secret`**.
3. Under **Key/value pairs**, add the keys expected by `application.yml` and the Task Definition:

| Secret Key | Sample Value / Instructions |
| :--- | :--- |
| `SPRING_DATASOURCE_URL` | `jdbc:mysql://localhost:3306/gym_db` *(temporary; update with RDS Endpoint in Section 5.4)* |
| `SPRING_DATASOURCE_USERNAME` | `admin` *(or your chosen RDS master username)* |
| `SPRING_DATASOURCE_PASSWORD` | `<Strong_DB_Password>` |
| `AUTH_JWT_SECRET` | `<Random_Secret_String_At_Least_32_Chars>` |
| `GEMINI_API_KEY` | `<Your_Google_Gemini_API_Key>` |

{{% notice note %}}
If you enable real email delivery for receptionist onboarding or VNPay payments in the cloud environment, also add `MAIL_DELIVERY=smtp`, `SPRING_MAIL_HOST=smtp.gmail.com`, `SPRING_MAIL_PORT=587`, `SPRING_MAIL_USERNAME`, `SPRING_MAIL_PASSWORD`, `VNPAY_TMN_CODE`, and `VNPAY_HASH_SECRET`. Without SMTP credentials, the backend falls back to `MAIL_DELIVERY=console`.
{{% /notice %}}

4. Click **Next**, set **Secret name** to **`pulsefit/production/backend`**.
5. Click **Next → Next → Store**, then open the newly created secret and **copy its Secret ARN** for the ECS Task Definition setup in Section 5.5.

![Storing Secret in AWS Secrets Manager](/images/5-Workshop/5.2-Prerequisite/secrets-manager.png)