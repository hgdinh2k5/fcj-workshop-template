---
title : "Week 6 Worklog"
date : 2026-11-06
weight : 6
chapter : false
pre : " <b> 1.6. </b> "
---

### Week 6 Objectives:
* Understand Continuous Integration and Continuous Deployment (CI/CD) workflows for containerized applications on AWS.
* Establish secure, keyless authentication between GitHub Actions and AWS using OpenID Connect (OIDC) and IAM Roles.
* Build an automated pipeline that compiles source code, runs unit tests, builds Docker images, pushes to Amazon ECR, and updates Amazon ECS Services.
* Master operational monitoring and security auditing using Amazon CloudWatch and AWS CloudTrail.

### Tasks Carried Out This Week:
| Day | Task | Start Date | Completion Date | Reference Material |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Review Week 5 worklog on Docker, ECR, and ECS Fargate with FCAJ team members.<br>- Study modern CI/CD pipeline design: GitHub Actions YAML workflow syntax (`on`, `jobs`, `steps`, `secrets`), branch-based triggers (`main`/`develop`), and zero-downtime Rolling Updates on Amazon ECS. | 02/11/2026 | 02/11/2026 | [AWS Study Group - CI/CD on AWS](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Study **GitHub OIDC (OpenID Connect)** federation with AWS IAM:<br>  + Configure an IAM Identity Provider for `token.actions.githubusercontent.com`.<br>  + Author a restrictive Trust Policy scoped to the specific repository and branch.<br>  + Attach least-privilege permissions (`ecr:GetAuthorizationToken`, `ecr:BatchCheckLayerAvailability`, `ecr:PutImage`, `ecs:RegisterTaskDefinition`, `ecs:UpdateService`). | 03/11/2026 | 03/11/2026 | [GitHub & AWS OIDC Documentation](https://docs.github.com/en/actions) |
| 4 | - Explore observability and alerting with **Amazon CloudWatch**:<br>  + Query and filter container logs using CloudWatch Logs Insights.<br>  + Monitor key metrics (ECS Service CPU/Memory Utilization, ALB Request Count, and HTTP 5xx error rates).<br>  + Create CloudWatch Alarms integrated with Amazon SNS to send email notifications on threshold breaches. | 04/11/2026 | 04/11/2026 | [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/cloudwatch/) |
| 5 | - Study governance and API auditing with **AWS CloudTrail**: understand how API calls across the AWS account are logged, distinguish Management Events from Data Events, and inspect Event History to trace infrastructure changes. | 05/11/2026 | 05/11/2026 | [AWS CloudTrail User Guide](https://docs.aws.amazon.com/cloudtrail/) |
| 6 | - Complete hands-on lab building an end-to-end CI/CD pipeline from GitHub to AWS ECS Fargate:<br>  + Author `.github/workflows/deploy.yml` to execute `mvn test`, build a Multi-stage Docker image tagged with `GITHUB_SHA`, and push it to Amazon ECR.<br>  + Register a new ECS Task Definition revision and trigger a rolling deployment on the ECS Service.<br>  + Push a test commit to GitHub, monitor workflow execution in the Actions tab, and verify zero-downtime updates via the ALB endpoint.<br>- Clean up all lab resources (ECS Service, Cluster, ALB, ECR images, CloudWatch Alarms, and NAT Gateway) after testing to avoid ongoing charges. | 06/11/2026 | 06/11/2026 | [AWS Study Group - ECS CI/CD Lab](https://cloudjourney.awsstudygroup.com/) |

### Week 6 Achievements:
* **Automated Build–Test–Deploy Pipeline with GitHub Actions:** Built a fully automated CI/CD workflow that runs unit tests, builds Docker images, pushes artifacts to Amazon ECR, and deploys updates to Amazon ECS Fargate upon every push to the main branch.
* **Keyless CI/CD Security via OIDC:** Configured IAM OIDC federation between GitHub Actions and AWS, eliminating static `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` credentials from repository secrets.
* **Zero-Downtime Rolling Deployments:** Gained hands-on understanding of how Amazon ECS gradually replaces running tasks with updated containers only after passing Application Load Balancer health checks.
* **Proactive Monitoring & Alerting with CloudWatch:** Learned to query structured logs with CloudWatch Logs Insights and configure CloudWatch Alarms with Amazon SNS notifications for resource utilization and error spikes.
* **Account Governance & Auditing with AWS CloudTrail:** Understood how to audit user and service API activity across an AWS account to strengthen security visibility and troubleshoot configuration changes.