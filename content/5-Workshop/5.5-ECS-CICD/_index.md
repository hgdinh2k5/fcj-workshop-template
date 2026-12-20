---
title: "ECS Fargate & CI/CD"
date: 2026-12-04
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

#### 1. Create an Amazon ECR Repository & Push the Initial Image

##### Step 1.1: Create a Private ECR Repository
1. Open **Amazon ECR Console → Repositories → Create repository** (`ap-southeast-2`).
2. Select **Visibility settings**: **`Private`**.
3. **Repository name**: **`pulsefit-backend-repo`**.
4. Under **Image scan settings**, enable **`Scan on push`** to automatically inspect pushed images for vulnerabilities.
5. Click **Create**.

##### Step 1.2: Review the Multi-stage Dockerfile
The backend uses [Dockerfile](/attachments/Dockerfile) (`backend/gym-api/Dockerfile`), splitting the Maven build stage from a slim JRE 21 runtime stage running as a non-root user (`spring`):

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

##### Step 1.3: Build and Push the First Image
From the repository root (`gym-management-system`), run the following commands (replace `<AWS_ACCOUNT_ID>` with your account ID):

```powershell
# 1. Authenticate Docker to Amazon ECR
aws ecr get-login-password --region ap-southeast-2 | docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-2.amazonaws.com

# 2. Build the Docker image for linux/amd64 (compatible with ECS Fargate x86_64)
docker build --platform linux/amd64 -t pulsefit-backend-repo:latest -f backend/gym-api/Dockerfile .

# 3. Tag and push to ECR
docker tag pulsefit-backend-repo:latest <AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-2.amazonaws.com/pulsefit-backend-repo:latest
docker push <AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-2.amazonaws.com/pulsefit-backend-repo:latest
```

![Docker Image Pushed to Amazon ECR](/images/5-Workshop/5.5-ECS-CICD/ecr-repo.png)

---

#### 2. Create Target Group & Application Load Balancer (ALB)

##### Step 2.1: Create Target Group (`pulsefit-tg`)
1. Open **EC2 Console → Load Balancing → Target Groups → Create target group**.
2. Configure:
   * **Target type**: **`IP addresses`** *(required for ECS Fargate `awsvpc` mode)*.
   * **Target group name**: `pulsefit-tg`
   * **Protocol / Port**: **`HTTP`** | **`8081`**
   * **VPC**: **`pulsefit-vpc`**
   * **Health check path**: **`/actuator/health`** *(returns HTTP `200` when Spring Boot is ready)*.
   * Expand **Advanced health check settings**: set *Healthy threshold* = `2`, *Interval* = `30s`, *Timeout* = `5s`.
3. Click **Next → Create target group** (do not register static targets; ECS will register task IPs automatically).

##### Step 2.2: Create Application Load Balancer (`pulsefit-alb`)
1. Open **EC2 Console → Load Balancing → Load Balancers → Create load balancer → Application Load Balancer**.
2. Configure:
   * **Load balancer name**: `pulsefit-alb`
   * **Scheme**: **`Internet-facing`**
   * **VPC**: **`pulsefit-vpc`**
   * **Mappings**: Select both AZs (`ap-southeast-2a`, `ap-southeast-2b`) with **`pulsefit-public-subnet-1`** and **`pulsefit-public-subnet-2`**.
   * **Security groups**: Select **`pulsefit-alb-sg`** (remove the `default` SG).
   * **Listeners and routing**: Protocol **`HTTP`**, Port **`80`**, Default action **Forward to `pulsefit-tg`**. *(If you have a custom domain and an ACM SSL certificate, add an **`HTTPS:443`** listener and redirect HTTP 80 → HTTPS 443).*
3. *(Optional, matches diagram)*: Under **Attributes → Edit → Monitoring**, enable **Access logs** targeting the S3 bucket created in Section 5.4.
4. Copy the ALB **DNS name** (e.g., `pulsefit-alb-xxxxxxxxx.ap-southeast-2.elb.amazonaws.com`).

![Application Load Balancer and Target Group](/images/5-Workshop/5.5-ECS-CICD/alb-target-group.png)

---

#### 3. Provision ECS Cluster, Task Definition & Service

##### Step 3.1: Create ECS Cluster
1. Open **Amazon ECS Console → Clusters → Create cluster**.
2. **Cluster name**: **`pulsefit-production-cluster`**.
3. **Infrastructure**: Select **`AWS Fargate (serverless)`**.
4. Click **Create**.

##### Step 3.2: Register Task Definition (`pulsefit-backend-task`)
1. Go to **Task definitions → Create new task definition → Create new task definition with JSON**.
2. Paste the template based on [ecs-task-definition-template.json](/attachments/ecs-task-definition-template.json), replacing `<AWS_ACCOUNT_ID>` and `<SECRET_ARN>` with your actual values:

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

3. Click **Create**.

##### Step 3.3: Create ECS Fargate Service (`pulsefit-backend-service`)
1. Open **`pulsefit-production-cluster`** → **Services → Create**.
2. Configure:
   * **Compute options**: `Launch type` → **`FARGATE`**.
   * **Deployment configuration**:
     * **Task definition family**: `pulsefit-backend-task` (latest revision).
     * **Service name**: **`pulsefit-backend-service`**.
     * **Desired tasks**: **`2`** *(runs across both AZs per the Production diagram)* or **`1`** *(for cost-saving demos)*.
   * **Networking**:
     * **VPC**: **`pulsefit-vpc`**
     * **Subnets**: Select the two Private Subnets (**`10.0.11.0/24`** and **`10.0.12.0/24`**).
     * **Security group**: **`pulsefit-ecs-sg`**.
     * **Public IP**: **`Turned off`** *(tasks reside in Private Subnets and use NAT Gateway for outbound traffic)*.
   * **Load balancing**:
     * Select **`Application Load Balancer`** → **Use an existing load balancer** (`pulsefit-alb`).
     * **Target group**: **`pulsefit-tg`** (Container `gym-api-container:8081`).
     * **Health check grace period**: Set `90` seconds to give Spring Boot time to initialize and connect to MySQL.
   * **Service auto scaling** *(matches the Auto Scaling Group in the diagram)*: Enable *Use service auto scaling*, Min tasks = `1` (or `2`), Max tasks = `4`, Target tracking policy on **`ECSServiceAverageCPUUtilization`** at **`70%`**.
3. Click **Create** and wait 2–3 minutes until the task status reaches **`Running`** and the target shows **`Healthy`**.

![ECS Fargate Service Running](/images/5-Workshop/5.5-ECS-CICD/ecs-service-running.png)

---

#### 4. Automate CI/CD with GitHub Actions

The repository includes [aws-ecs-deploy.yml](/attachments/aws-ecs-deploy.yml) (`.github/workflows/aws-ecs-deploy.yml`), which runs a two-stage pipeline on pushes to `main` or `develop`:
1. **Job `test` (`Verify Code & Unit Tests`):** Sets up JDK 21 (Temurin) and executes `./mvnw -B test -pl backend/gym-api -Dtest=BookingRulesTest,ChatServiceTest`. A test failure aborts deployment.
2. **Job `deploy` (`Build, Push to ECR & Deploy to ECS`):** Runs only after `test` passes:
   * Authenticates with AWS and Amazon ECR.
   * Builds the Docker image from `backend/gym-api/Dockerfile`, tags it with both `${{ github.sha }}` and `latest`, and pushes to ECR.
   * Downloads the active Task Definition (`aws ecs describe-task-definition`), injects the new image URI, and triggers a rolling update (`wait-for-service-stability: true`).

##### Configure GitHub Repository Secrets
In your GitHub repository (`gym-management-system`), open **Settings → Secrets and variables → Actions → New repository secret** and add all 8 secrets:

| Secret Name | Value |
| :--- | :--- |
| `AWS_ACCESS_KEY_ID` | Access Key from `pulsefit-github-cicd` (Section 5.2) |
| `AWS_SECRET_ACCESS_KEY` | Corresponding Secret Key |
| `AWS_REGION` | `ap-southeast-2` |
| `ECR_REPOSITORY` | `pulsefit-backend-repo` |
| `ECS_CLUSTER` | `pulsefit-production-cluster` |
| `ECS_SERVICE` | `pulsefit-backend-service` |
| `ECS_TASK_DEFINITION` | `pulsefit-backend-task` |
| `CONTAINER_NAME` | `gym-api-container` |

##### Verify the CI/CD Pipeline
Go to **Actions → Deploy to Amazon ECS → Run workflow** (or push a small commit under `backend/gym-api/`) and verify that both jobs turn green and deploy the updated task revision.

![GitHub Actions CI/CD Deployment Success](/images/5-Workshop/5.5-ECS-CICD/github-actions-cicd.png)