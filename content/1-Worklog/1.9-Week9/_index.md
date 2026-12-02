---
title : "Week 9 Worklog"
date : 2026-11-27
weight : 9
chapter : false
pre : " <b> 1.9. </b> "
---

### Week 9 Objectives:
* Provision an Amazon RDS for MySQL 8.0 database inside Private Subnets and initialize the schema for the PulseFit Gym Management System.
* Containerize the Spring Boot backend (Core REST API & Web Admin Portal) using a Multi-stage Dockerfile and push the image to Amazon ECR.
* Deploy an Application Load Balancer (ALB) in Public Subnets paired with an Amazon ECS Cluster and Fargate Service running inside Private Subnets.
* Verify database connectivity between ECS Fargate and RDS MySQL, runtime credential injection from AWS Secrets Manager, and centralized logging in Amazon CloudWatch Logs.

### Tasks Carried Out This Week:
| Day | Task | Start Date | Completion Date | Reference Material |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Review Week 8 progress with FCAJ mentors.<br>- Finalize numbered traffic and deployment flows on the AWS architecture diagram and configure the Spring Boot `application-prod.properties` profile to consume environment variables (`DB_HOST`, `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD`, `JWT_SECRET`, `VNPAY`). | 23/11/2026 | 23/11/2026 | [AWS Study Group - Workshop Architecture](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Create a DB Subnet Group across two Private Subnets (`ap-southeast-2a`, `ap-southeast-2b`) and provision an **Amazon RDS for MySQL 8.0** instance.<br>- Use a temporary Bastion Host with an SSH tunnel to connect to the RDS endpoint, execute schema migrations and seed data, then terminate the Bastion Host to maintain security and cost hygiene. | 24/11/2026 | 24/11/2026 | [Amazon RDS User Guide](https://docs.aws.amazon.com/rds/) |
| 4 | - Create a private repository in **Amazon ECR** (`pulsefit-backend`) with automated Scan-on-Push enabled.<br>- Author and optimize the **Multi-stage Dockerfile** (Maven builder stage + Eclipse Temurin 21 JRE Alpine runtime), build locally, and push the initial container image to Amazon ECR. | 25/11/2026 | 25/11/2026 | [Amazon ECR User Guide](https://docs.aws.amazon.com/ecr/) |
| 5 | - Provision an **Application Load Balancer (ALB)** across two Public Subnets and configure a Target Group (`ip` target type, `/actuator/health` health check path).<br>- Create an **Amazon ECS Cluster** (AWS Fargate) and register a Task Definition (1 vCPU, 2 GB RAM) injecting secrets directly from AWS Secrets Manager and streaming logs to CloudWatch Logs. | 26/11/2026 | 26/11/2026 | [Amazon ECS Fargate Documentation](https://docs.aws.amazon.com/ecs/) |
| 6 | - Launch the **ECS Fargate Service** inside Private Subnets registered with the ALB Target Group.<br>- Inspect container startup logs in CloudWatch Logs, verify the Thymeleaf Web Admin Portal and REST API endpoints (JWT authentication, member & membership management) via the ALB DNS name.<br>- Capture high-resolution configuration screenshots for Workshop documentation. | 27/11/2026 | 27/11/2026 | [AWS Study Group - Deploy ECS & RDS Lab](https://cloudjourney.awsstudygroup.com/) |

### Week 9 Achievements:
* **Relational Database Operational on Amazon RDS:** Provisioned MySQL 8.0 inside isolated Private Subnets protected by a dedicated Security Group (allowing port `3306` solely from ECS Fargate) and initialized the application schema.
* **Optimized Container Packaging & ECR Storage:** Built a lightweight, non-root Multi-stage Docker image for the Spring Boot application and published it to a private Amazon ECR repository.
* **Serverless Container Deployment on ECS Fargate:** Successfully deployed the Spring Boot backend across Multi-AZ Private Subnets behind a Public Application Load Balancer with automated health checks.
* **Zero-Hardcode Secrets & Centralized Observability:** Verified runtime injection of database, JWT, and VNPay credentials via AWS Secrets Manager alongside real-time log streaming to Amazon CloudWatch Logs.
* **End-to-End Service Verification & Workshop Assets:** Confirmed stable HTTP responses for both the Web Admin Portal and REST APIs through the ALB endpoint while gathering annotated screenshots for the bilingual Workshop guide.