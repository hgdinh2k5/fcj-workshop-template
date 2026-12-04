---
title: "Proposal"
date: 2026-12-04
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# PulseFit — Cloud-Native Smart Gym Management Platform on AWS
## A Containerized AWS ECS Fargate Solution Integrating Web Admin, Flutter Mobile App, and AI Assistant

### 1. Executive Summary
**PulseFit Gym Management System** is an end-to-end fitness center management platform built upon a **Modular Monolith** architecture using **Spring Boot 3.5 (Java 21)**, a **Thymeleaf** Web Admin portal, and a cross-platform **Flutter** mobile application. The platform serves four primary user roles: **Administrator (Admin)**, **Receptionist**, **Personal Trainer (PT)**, and **Member**.

The backend service and Web Admin portal are containerized with Docker and deployed on **Amazon ECS Fargate** (`ap-southeast-2` — Sydney Region), connected to an **Aiven Cloud MySQL** database over SSL. Sensitive credentials are secured via **AWS Secrets Manager**, application telemetry is centralized in **Amazon CloudWatch Logs**, and external integrations include **Google Gemini AI** for intelligent fitness coaching and **Gmail SMTP** for automated onboarding notifications.

---

### 2. Problem Statement

#### What’s the Problem?
* **Fragmented Manual Operations:** Small and mid-sized gyms often rely on spreadsheets or legacy local software at the front desk, making real-time synchronization among receptionists, trainers, and members difficult.
* **Membership Card Sharing & Slow Check-ins:** Physical membership cards or manual name lookups are prone to unauthorized sharing and cause bottlenecks at entrances during peak hours.
* **Lack of Personalized Engagement:** Members lack a streamlined way to book PT sessions, track body metrics, or receive instant workout and nutrition guidance.
* **High Maintenance of Traditional Servers:** Provisioning dedicated VMs or on-premise servers incurs continuous OS maintenance overhead and fixed costs even during idle periods.

#### The Solution
PulseFit resolves these challenges using a unified cloud-native architecture:
* **Unified Multi-Platform Architecture:** A single backend (`gym-api`) serves both the **Web Admin** interface and **RESTful API / WebSocket** endpoints for the **Flutter Mobile App**.
* **Dynamic 30-Second QR Check-in:** Members generate time-limited dynamic QR tokens on their mobile app (expiring every 30 seconds) for instant verification against active subscriptions.
* **AI Coaching & Automated Communication:** Integrates **Google Gemini AI** as a virtual fitness/nutrition advisor and **Gmail SMTP** to deliver temporary login credentials securely upon account creation.
* **Serverless Container Deployment:** Leverages **Amazon ECR**, **Amazon ECS Fargate**, and **GitHub Actions CI/CD** to eliminate server patching and automate build-and-deploy pipelines.

#### Benefits and Return on Investment (ROI)
* **Cost Optimization:** Combining AWS ECS Fargate pay-as-you-go compute (scaling `Desired tasks = 0` outside demo/active hours) with **Aiven Cloud MySQL (Free Tier)** minimizes cloud expenditure while maintaining real production cloud architecture.
* **60–70% Reduction in Front-Desk Workload:** Automates check-in validation, membership holds/renewals, PT scheduling, and credential distribution.
* **Future-Ready Scalability:** Explicit module boundaries (`auth`, `member`, `membership`, `trainer`, `booking`, `attendance`, `chatbot`) allow seamless scaling behind an Application Load Balancer or gradual extraction into microservices.

---

### 3. Solution Architecture

![PulseFit AWS Architecture Diagram](content\2-Proposal\ARCHITECTURE.png)



#### AWS & Cloud Services Used
* **Amazon ECS (Fargate):** Runs the containerized backend (`pulsefit-backend-task`) in serverless container mode (`512 CPU` units / `1024 MB` memory).
* **Amazon ECR:** Private container registry (`pulsefit-backend-repo`) storing versioned Docker images built via GitHub Actions.
* **Amazon VPC & Internet Gateway:** Isolated virtual network routing public traffic via Security Groups on port `8081`.
* **AWS Secrets Manager:** Securely stores and injects `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`, `AUTH_JWT_SECRET`, and `GEMINI_API_KEY` at container startup.
* **Amazon CloudWatch Logs:** Aggregates container logs under `/ecs/pulsefit-backend` for diagnostics and auditability.
* **AWS IAM:** Enforces least-privilege access via `ecsTaskExecutionRole` and `ecsTaskRole`.
* **External Services:** **Aiven Cloud MySQL** (TLS/SSL relational database), **Google Gemini API**, and **Gmail SMTP**.

#### Component Design
* **Web Admin Portal:** Spring MVC + Thymeleaf templates for Admin, Receptionist, and PT workflows (Analytics Dashboard, Packages, Members, Receptionists, Access Scan, Hold Requests).
* **Mobile App:** Flutter application (Riverpod) supporting real-time dynamic QR codes, PT booking, body metrics tracking, and AI chat.
* **Core API Backend:** Spring Boot `3.5.15` secured with Spring Security, stateless JWT (`jjwt 0.12.6`), and `BCrypt` password hashing.

---

### 4. Technical Implementation

#### Implementation Phases
1. **Requirements Analysis & Architecture Design:** Defined Use Case specifications across all 4 roles, modeled the MySQL schema, and designed the AWS container architecture.
2. **Application Development:** Implemented Spring Boot modular backend services, Thymeleaf Admin UI, Flutter mobile screens, dynamic QR validation, and Gemini AI integration.
3. **Containerization & CI/CD Automation:** Authored a multi-stage Java 21 `Dockerfile` and configured `.github/workflows/aws-ecs-deploy.yml` for automated unit testing, ECR image push, and ECS deployment.
4. **AWS Deployment & Optimization:** Provisioned VPC, Secrets Manager, CloudWatch, and ECS Fargate; resolved N+1 query bottlenecks and validated end-to-end cloud connectivity.

#### Deployment Snippet & Attachments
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

* **Attached Deployment Artifacts:**
  * [ECS Task Definition Template](/attachments/ecs-task-definition-template.json)
  * [GitHub Actions CI/CD Workflow](/attachments/aws-ecs-deploy.yml)
  * [Backend Dockerfile](/attachments/Dockerfile)

---

### 5. Timeline & Milestones

* **Month 1 (Foundation & Design):** Studied AWS core services (VPC, ECR, ECS Fargate, Secrets Manager, CloudWatch), finalized Use Case specifications, and designed the relational database schema.
* **Month 2 (Core Development):** Developed Spring Boot REST APIs, Thymeleaf Web Admin, Flutter Mobile App, dynamic QR access control, PT booking workflows, and Gemini AI chatbot.
* **Month 3 (AWS Deployment & Verification):** Containerized the backend, deployed to ECS Fargate connected with Aiven Cloud MySQL, automated CI/CD with GitHub Actions, optimized N+1 queries, and finalized workshop documentation.

---

### 6. Budget Estimation

Based on actual deployment metrics in **`ap-southeast-2` (Sydney)** and observed **AWS Cost Explorer** figures:

| Service / Resource | Specification | 24/7 Continuous Cost | Demo-Optimized Cost |
| :--- | :--- | :---: | :---: |
| **Amazon ECS Fargate** | 1 Task (0.5 vCPU, 1 GB RAM) | ~$20.50 / month | **$0.50 – $2.00 / month** *(Scale to Desired=0 when idle)* |
| **Amazon VPC (Public IPv4)** | 1 Public IPv4 attached to Task | ~$3.65 / month | **$0.10 – $0.30 / month** |
| **AWS Secrets Manager** | 1 Secret (`pulsefit/production/backend`) | $0.40 / month | $0.40 / month |
| **Amazon ECR** | Image storage (~300–500 MB) | $0.05 / month | $0.05 / month |
| **Amazon CloudWatch** | Log Group (`/ecs/pulsefit-backend` < 5 GB) | $0.00 (Free Tier) | $0.00 (Free Tier) |
| **Aiven Cloud MySQL** | Managed Cloud MySQL Free Tier (SSL) | $0.00 / month | $0.00 / month |
| **Estimated Total** | | **~$24.60 – $25.54 / month** | **~$1.05 – $2.75 / month** |

*(Note: Covered under AWS promotional credits, with tasks scaled down to `0` outside active demonstration periods to minimize credit burn).*

---

### 7. Risk Assessment

| Risk | Impact | Probability | Mitigation Strategy | Contingency Plan |
| :--- | :---: | :---: | :--- | :--- |
| **AWS Credit Depletion / Cost Overrun** | Medium | Medium | Configure AWS Billing alerts; avoid idle NAT Gateways or Multi-AZ RDS during dev; scale ECS `Desired tasks = 0` after testing. | Release unused EIPs/volumes via Console; fall back to local Docker Compose environment. |
| **Dynamic Public IP Change on Task Restart** | Medium | High | Retrieve current Task Public IP via ECS Console and pass via `--dart-define=API_BASE_URL` on Flutter. | Attach an Application Load Balancer (ALB) + Route 53 custom domain for production rollout. |
| **QR Expiration Due to Client Clock Skew** | Low | Medium | Enable automatic NTP time sync on client devices and enforce UTC server timestamps (`Instant.now()`). | Provide one-tap **Refresh QR** button on Mobile and manual phone-number lookup on Web Admin. |
| **External API / SMTP Outage** | Low | Low | Graceful fallback to `console` mail logging (`ConsoleEmailService`) and friendly error messages on Mobile UI. | Inspect generated temporary credentials directly in CloudWatch Logs (`/ecs/pulsefit-backend`). |

---

### 8. Expected Outcomes

* **Technical Improvements:** Delivers a fully digitalized, real-time gym management workflow spanning Web Admin, Mobile App, and Cloud Backend with automated GitHub Actions CI/CD and zero-server-management Fargate runtime—ready to scale into Multi-AZ ALB + Amazon RDS for commercial production.
* **Long-Term Value:** Establishes a reusable cloud-native reference blueprint (Spring Boot + Flutter + AWS ECS Fargate + AI integration) and well-structured documentation for future enterprise and academic software engineering projects.
