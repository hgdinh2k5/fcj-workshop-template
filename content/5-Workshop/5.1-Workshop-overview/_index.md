---
title: "Workshop Overview"
date: 2026-12-04
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

#### 1. PulseFit Application Overview (`gym-management-system`)

**PulseFit** is an end-to-end gym operations platform serving four user roles: **Admin**, **Receptionist**, **Personal Trainer (PT)**, and **Member**.

Technically, the repository is structured as a monorepo:
* **`backend/gym-api` (Spring Boot `3.5.15` – Java `21`):** The single deployable backend unit listening on port **`8081`**. Built as a **Modular Monolith**, it separates domain logic into six modules (`auth`, `member`, `membership`, `trainer`, `booking`, `notification`) backed by a single MySQL database (`gym_db`). Alongside REST endpoints (`/api/v1/**`), Spring Security (JWT + Session), and Swagger UI (`/swagger-ui.html`), it also serves the **Web Admin (Thymeleaf)** portal at `/login` and the health endpoint **`/actuator/health`**.
* **`mobile-app` (Flutter):** Cross-platform mobile client for Members and Trainers (PT booking, dynamic QR check-in, in-app notifications, and **Google Gemini** AI fitness assistant).
* **External Integrations:** **Gmail SMTP** (automated onboarding emails with temporary passwords), **Google Gemini API** (AI fitness chatbot), and **VNPay Sandbox** (membership payment gateway).

---

#### 2. Solution Architecture on AWS

The diagram below illustrates the target cloud architecture for PulseFit on AWS:

![PulseFit AWS Architecture Diagram](/images/5-Workshop/5.1-Workshop-overview/ARCHITECTURE.png)

##### A. Services Breakdown by Layer

| Layer | AWS Services / Components | Role in PulseFit |
| :--- | :--- | :--- |
| **Edge & Routing** | **Amazon Route 53, AWS WAF** | Resolves domain DNS and filters common web exploits (SQL injection, XSS, rate-limiting) before traffic reaches the load balancer. |
| **Networking** | **Amazon VPC (2 AZs), Public/Private Subnets, NAT Gateway** | Isolates network tiers by placing ALB and NAT Gateways in Public Subnets while keeping ECS Fargate tasks and RDS inside Private Subnets. |
| **Load Balancing & Compute** | **Application Load Balancer (ALB), Amazon ECS (AWS Fargate), Auto Scaling** | Distributes HTTP/HTTPS requests to port `8081` across serverless Spring Boot containers and scales task counts automatically based on workload. |
| **Database & Storage** | **Amazon RDS for MySQL (Multi-AZ), Amazon S3** | Persists `gym_db` relational data with Multi-AZ failover; S3 stores ALB access logs, CloudTrail audit logs, and application assets. |
| **Security & Secrets** | **AWS IAM, AWS Secrets Manager** | Enforces least-privilege roles (`ecsTaskExecutionRole`, `ecsTaskRole`) and injects sensitive runtime variables (`SPRING_DATASOURCE_*`, `AUTH_JWT_SECRET`, `GEMINI_API_KEY`). |
| **CI/CD** | **GitHub Actions, Amazon ECR** | Automatically runs unit tests (`BookingRulesTest`, `ChatServiceTest`), builds a Multi-stage Docker image, pushes it to a private ECR repository, and updates the ECS service. |
| **Monitoring & Finance** | **Amazon CloudWatch, AWS CloudTrail, AWS Cost Explorer, AWS Budgets** | Collects container logs under `/ecs/pulsefit-backend`, tracks CPU/Memory/HTTP 5xx alarms, records API audit trails, and alerts on budget thresholds. |

---

#### 3. Data & Deployment Flow Walkthrough

##### Flow 1: User Traffic Flow (Orange badges `1` → `9`)
1. **Steps `1` – `2` (Clients):** Members/Trainers interact with the **Mobile App (Flutter)** while Admins/Developers access the **Web Admin (Thymeleaf)** portal via browser.
2. **Step `3` (DNS):** **Amazon Route 53** resolves the application domain and forwards requests to **AWS WAF**.
3. **Step `4` (Edge Inspection):** **AWS WAF** inspects incoming traffic against Managed Rules and Rate-based Rules, forwarding clean traffic to the **Application Load Balancer (ALB)** in the Public Subnets.
4. **Step `5` (Load Balancing & Access Logs):** The ALB routes traffic to **Amazon ECS Service (AWS Fargate)** tasks running in Private Subnets across two Availability Zones (managed by an Auto Scaling Group) while storing ALB access logs in **Amazon S3**.
5. **Step `6` (Database):** `gym-api` containers connect over port `3306` to **Amazon RDS for MySQL (Multi-AZ)**.
6. **Step `7` (Object Storage):** Containers read/write static files or assets to **Amazon S3** using `ecsTaskRole` permissions.
7. **Steps `8` – `9` (Outbound Internet):** Outbound calls from Private Subnets—such as sending onboarding emails via **External Email Service (Gmail SMTP / SendGrid)** or calling the **Google Gemini API**—traverse the **NAT Gateway** to the public Internet.

##### Flow 2: Automated CI/CD Pipeline (Dark badges `1` → `2`)
1. **Step `1` (Build & Push):** Pushing code to `main` or `develop` triggers **GitHub Actions** (`.github/workflows/aws-ecs-deploy.yml`) to execute Maven tests, build the Docker image from `backend/gym-api/Dockerfile`, and push tagged images to **Amazon ECR**.
2. **Step `2` (Pull & Deploy):** GitHub Actions renders a new revision of the ECS Task Definition (`pulsefit-backend-task`) and updates the ECS service, causing **ECS Fargate** to pull the latest image from **ECR** and perform a zero-downtime rolling update.

---

#### 4. Cost Optimization Note for Lab Practice

{{% notice tip %}}
The diagram above represents a **Production-ready Multi-AZ architecture** (ALB, dual NAT Gateways, RDS Multi-AZ, and AWS WAF). If you are practicing on AWS Free Tier or limited educational credits, you can apply the cost-optimized setup described in **Section 2 (Proposal)**:
* Use a **single NAT Gateway** (or place the ECS task in a Public Subnet with a Public IP during short demo sessions to avoid NAT Gateway hourly charges).
* Use **RDS Single-AZ Free Tier (`db.t3.micro` / `db.t4g.micro`)** or **Aiven Cloud MySQL Free Tier** over SSL.
* Scale ECS **`Desired tasks = 0`** when idle and follow **Section 5.7 (Resource Cleanup)** immediately after completing verification.
{{% /notice %}}