---
title : "Week 10 Worklog"
date : 2026-12-04
weight : 10
chapter : false
pre : " <b> 1.10. </b> "
---

### Week 10 Objectives:
* Build a fully automated CI/CD pipeline for the PulseFit project repository from GitHub Actions to Amazon ECR and Amazon ECS Fargate using keyless OIDC authentication.
* Harden edge security and traffic routing by integrating AWS WAF and Amazon Route 53 with the Application Load Balancer (ALB).
* Configure centralized operational monitoring, automated alerting (Amazon CloudWatch), and API governance auditing (AWS CloudTrail) for the project environment.
* Execute end-to-end integration testing across the Flutter mobile app, Thymeleaf Web Admin Portal, and cloud-hosted Spring Boot REST APIs.

### Tasks Carried Out This Week:
| Day | Task | Start Date | Completion Date | Reference Material |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Review Week 9 ECS Fargate and RDS MySQL deployment milestones with FCAJ mentors.<br>- Configure an IAM OIDC Identity Provider and a scoped IAM Role for the PulseFit GitHub repository to enable keyless automated deployments. | 30/11/2026 | 30/11/2026 | [AWS Study Group - GitHub OIDC & ECS](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Finalize `.github/workflows/deploy.yml` to run Maven unit tests, build the Multi-stage Docker image, push tagged artifacts to Amazon ECR, and update the ECS Fargate Service.<br>- Push a test commit to the main branch and verify zero-downtime Rolling Updates behind the ALB. | 01/12/2026 | 01/12/2026 | [GitHub Actions & Amazon ECS Docs](https://docs.aws.amazon.com/ecs/) |
| 4 | - Strengthen edge protection and DNS routing:<br>  + Create an **AWS WAF Web ACL** (enabling SQLi, XSS managed rule groups, and rate-based throttling) and associate it with the Application Load Balancer.<br>  + Configure **Amazon Route 53** DNS records pointing to the ALB endpoint.<br>  + Set up CloudWatch Alarms for Fargate CPU/Memory thresholds and audit API calls in **AWS CloudTrail**. | 02/12/2026 | 02/12/2026 | [AWS WAF & Route 53 Documentation](https://docs.aws.amazon.com/waf/) |
| 5 | - Conduct end-to-end full-stack integration testing:<br>  + Connect the **Flutter** mobile application and **Web Admin Portal** to the live AWS endpoint.<br>  + Validate core workflows: JWT authentication, membership package management, dynamic QR code check-in/check-out, VNPay Sandbox payment callbacks, and real-time log inspection in CloudWatch Logs Insights. | 03/12/2026 | 03/12/2026 | [AWS Study Group - Workshop Verification](https://cloudjourney.awsstudygroup.com/) |
| 6 | - Begin authoring the bilingual (English & Vietnamese) Workshop website using Hugo (`FCAJ-workshop-template`):<br>  + Finalize the official AWS Architecture Diagram (`ap-southeast-2` region) with clearly numbered data and deployment flows.<br>  + Draft the Homepage, Section 1 (Introduction & Architecture), and Section 2 (Network & Security Preparation), previewing locally via `hugo server -D`. | 04/12/2026 | 04/12/2026 | [FCAJ Workshop Template Guide](https://cloudjourney.awsstudygroup.com/) |

### Week 10 Achievements:
* **Automated Project CI/CD Pipeline Operational:** Every push to the main branch now automatically triggers unit testing, Docker image packaging to Amazon ECR, and rolling deployments on Amazon ECS Fargate secured via OIDC federation.
* **Multi-Layered Edge & Governance Protection:** Safeguarded public endpoints using AWS WAF Web ACLs and Route 53 routing while maintaining continuous visibility into performance metrics and API activity through CloudWatch and CloudTrail.
* **Full-Stack Cloud Integration Verified:** Confirmed seamless communication between the Flutter mobile app, Thymeleaf Web Admin Portal, Spring Boot REST APIs, and RDS MySQL 8.0 on AWS across authentication, QR check-in, and payment workflows.
* **Bilingual Workshop Documentation Underway:** Completed the standardized AWS architecture diagram and initial chapters of the Hugo Workshop guide, establishing a solid foundation for finalizing all technical walkthroughs in the remaining weeks.