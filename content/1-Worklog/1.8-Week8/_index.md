---
title : "Week 8 Worklog"
date : 2026-11-20
weight : 8
chapter : false
pre : " <b> 1.8. </b> "
---

### Week 8 Objectives:
* Define the scope and finalize the personal Workshop topic: deploying the PulseFit Gym Management System on AWS.
* Design a comprehensive AWS Architecture Diagram aligned with the AWS Well-Architected Framework.
* Estimate operational infrastructure costs using the AWS Pricing Calculator and establish a cost-optimization plan for testing phases.
* Provision foundational networking, security, and secrets infrastructure (VPC, Subnets, Security Groups, IAM Roles, AWS Secrets Manager, and S3) for the project environment.

### Tasks Carried Out This Week:
| Day | Task | Start Date | Completion Date | Reference Material |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Review Week 7 worklog feedback with FCAJ mentors and team members.<br>- Finalize the personal Workshop topic: deploying a Modular Monolith backend (Spring Boot, Thymeleaf Web Admin, and REST APIs for a Flutter mobile client) onto AWS.<br>- Map application requirements to corresponding AWS managed services. | 16/11/2026 | 16/11/2026 | [AWS Study Group - Workshop Guidelines](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Design the end-to-end AWS Architecture Diagram (`ap-southeast-2` region) in Draw.io using official AWS Architecture Icons:<br>  + **Edge & Load Balancing:** Amazon Route 53, AWS WAF, Application Load Balancer (ALB).<br>  + **Compute & Storage:** Amazon ECS (AWS Fargate), Amazon ECR, Amazon RDS (MySQL 8.0), Amazon S3.<br>  + **Security, Observability & CI/CD:** AWS IAM, AWS Secrets Manager, Amazon CloudWatch, AWS CloudTrail, GitHub Actions.<br>- Annotate numbered traffic flows for both end-user requests and automated CI/CD deployments. | 17/11/2026 | 17/11/2026 | [AWS Architecture Center](https://aws.amazon.com/architecture/) |
| 4 | - Evaluate the architecture design against **AWS Well-Architected Framework** pillars (Security, Reliability, Cost Optimization).<br>- Use the **AWS Pricing Calculator** to estimate running costs for Fargate, RDS MySQL, ALB, and NAT Gateway, establishing cost-hygiene rules for lab testing windows. | 18/11/2026 | 18/11/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 5 | - Provision foundational networking and IAM resources for the project:<br>  + Create a Custom VPC (`10.0.0.0/16`) with 2 Public Subnets and 2 Private Subnets across 2 Availability Zones.<br>  + Configure an Internet Gateway, NAT Gateway, and dedicated Route Tables.<br>  + Set up tiered Security Groups (ALB SG → ECS Fargate SG → RDS MySQL SG).<br>  + Create least-privilege IAM Roles (`ecsTaskExecutionRole` and `ecsTaskRole`). | 19/11/2026 | 19/11/2026 | [Amazon VPC & IAM Documentation](https://docs.aws.amazon.com/vpc/) |
| 6 | - Configure **AWS Secrets Manager** to securely store sensitive application credentials (MySQL connection details, JWT signing secret, VNPay sandbox keys).<br>- Create a private Amazon S3 bucket for static assets/backups with Block All Public Access enabled.<br>- Audit routing tables, firewall rules, and capture high-resolution screenshots for Workshop documentation. | 20/11/2026 | 20/11/2026 | [AWS Secrets Manager User Guide](https://docs.aws.amazon.com/secretsmanager/) |

### Week 8 Achievements:
* **Workshop Scope & Service Mapping Finalized:** Established clear architectural boundaries for deploying the Gym Management System on AWS, separating public edge entry points from internal compute and data tiers.
* **Standard AWS Architecture Diagram Completed:** Produced a clear Multi-AZ architecture diagram illustrating both client request flows (Mobile/Web) and automated CI/CD pipelines from GitHub Actions to Amazon ECS Fargate.
* **Infrastructure Cost Estimation & Governance:** Learned to forecast cloud expenses with the AWS Pricing Calculator and implemented strict scheduling practices to minimize hourly resource costs during development.
* **Foundational Network & Security Ready:** Provisioned a Multi-AZ Custom VPC, configured chained Security Groups and least-privilege IAM Roles, and centralized all sensitive environment variables inside AWS Secrets Manager.