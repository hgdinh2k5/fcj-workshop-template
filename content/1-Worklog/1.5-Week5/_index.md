---
title : "Week 5 Worklog"
date : 2026-10-30
weight : 5
chapter : false
pre : " <b> 1.5. </b> "
---

### Week 5 Objectives:
* Master application containerization concepts and optimize Docker image builds using Multi-stage Dockerfiles.
* Manage container image lifecycles and secure storage using Amazon Elastic Container Registry (ECR).
* Understand serverless container orchestration architectures with Amazon ECS and AWS Fargate.
* Combine an Application Load Balancer (ALB) and AWS Secrets Manager to deploy containerized applications securely inside Private Subnets.

### Tasks Carried Out This Week:
| Day | Task | Start Date | Completion Date | Reference Material |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Review Week 4 worklog on S3, RDS, and Secrets Manager with FCAJ team members.<br>- Study containerization fundamentals and Docker architecture: comparing Containers vs. Virtual Machines (VMs), image layers, and container lifecycles.<br>- Explore **Multi-stage Dockerfile** patterns to minimize image size and separate build-time dependencies from the runtime environment. | 26/10/2026 | 26/10/2026 | [AWS Study Group - Docker & Containers](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Author and test a Multi-stage `Dockerfile` locally for a Java 21 (Spring Boot) backend application.<br>- Study **Amazon ECR**: configuring Private Repositories, IAM repository permissions, automated vulnerability scanning (Image Scanning), and Lifecycle Policies to clean up untagged or older images. | 27/10/2026 | 27/10/2026 | [Amazon ECR User Guide](https://docs.aws.amazon.com/ecr/) |
| 4 | - Study container orchestration with **Amazon ECS**:<br>  + Compare **AWS Fargate** (serverless compute) vs. **EC2 Launch Type**.<br>  + Understand core components: ECS Clusters, Task Definitions (CPU, Memory, Port Mappings, Log Drivers), and ECS Services.<br>  + Distinguish between **Task Execution Role** (pulling images from ECR, pushing logs to CloudWatch) and **Task Role** (granting permissions to application code inside containers). | 28/10/2026 | 28/10/2026 | [AWS Study Group - Amazon ECS Basics](https://cloudjourney.awsstudygroup.com/) |
| 5 | - Study **Application Load Balancer (ALB)** routing concepts: Listeners, Target Groups (`ip` target type for Fargate tasks), and Health Check endpoints.<br>- Explore integrating **AWS Secrets Manager** directly into ECS Task Definitions to inject sensitive environment variables securely at container startup. | 29/10/2026 | 29/10/2026 | [Elastic Load Balancing & ECS Docs](https://docs.aws.amazon.com/ecs/) |
| 6 | - Complete end-to-end containerized deployment lab on AWS:<br>  + Create a Private Repository in Amazon ECR, authenticate Docker CLI (`aws ecr get-login-password`), build, and push the Docker image.<br>  + Provision an ECS Cluster on AWS Fargate and register a Task Definition referencing secrets from AWS Secrets Manager.<br>  + Configure an Application Load Balancer in Public Subnets and launch an ECS Service inside Private Subnets.<br>  + Verify application availability via the ALB DNS endpoint and inspect runtime logs in Amazon CloudWatch Logs.<br>- Clean up all lab resources (delete ECS Service, Cluster, ALB, Target Group, ECR images, and NAT Gateway) to avoid ongoing charges. | 30/10/2026 | 30/10/2026 | [AWS Study Group - ECS Fargate & ALB Lab](https://cloudjourney.awsstudygroup.com/) |

### Week 5 Achievements:
* **Standardized Application Packaging with Docker:** Understood container internals and implemented Multi-stage Dockerfiles to reduce image footprint, improve runtime security (non-root execution), and ensure environment parity across local and cloud setups.
* **Container Registry Management on Amazon ECR:** Practiced authenticating Docker CLI with ECR, tagging image releases, pushing images to private repositories, and configuring Lifecycle Policies to control storage costs.
* **Amazon ECS & AWS Fargate Proficiency:** Learned how to run scalable containers without managing underlying EC2 servers, clearly separating IAM responsibilities between Task Execution Roles and Task Roles.
* **Secure, Load-Balanced Service Deployment:** Deployed ECS Fargate tasks inside Private Subnets behind a Public Application Load Balancer, configuring health checks for automatic task replacement and injecting credentials safely via Secrets Manager.
* **Observability & Cost Hygiene:** Monitored container startup and application logs through CloudWatch Logs and decommissioned all lab resources in dependency order immediately after testing.