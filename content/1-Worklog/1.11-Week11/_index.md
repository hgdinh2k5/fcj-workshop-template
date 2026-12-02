---
title : "Week 11 Worklog"
date : 2026-12-11
weight : 11
chapter : false
pre : " <b> 1.11. </b> "
---

### Week 11 Objectives:
* Complete all technical deployment chapters in both English and Vietnamese for the personal Workshop website built with Hugo (`FCAJ-workshop-template`).
* Standardize high-resolution screenshots (annotated with numbered steps, callouts, and redacted sensitive credentials) alongside the official AWS Architecture Diagram.
* Package and attach reusable deployment artifacts (`Dockerfile`, `deploy.yml`, `task-definition.json`, and a CloudFormation template) for Workshop readers.
* Validate fault tolerance, Amazon ECS Fargate self-healing behavior, and AWS WAF threat mitigation under simulated test scenarios.

### Tasks Carried Out This Week:
| Day | Task | Start Date | Completion Date | Reference Material |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Review Week 10 worklog feedback with FCAJ mentors.<br>- Standardize AWS Console screenshots (adding numbered callouts `(1)`, `(2)`, `(3)` and masking AWS Account IDs/secrets) and place the high-resolution AWS Architecture Diagram (`ap-southeast-2`) into `static/images/`. | 07/12/2026 | 07/12/2026 | [FCAJ Workshop Style Guide](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Author **Section 3 (Docker Containerization, RDS MySQL Setup & ECS Fargate Deployment)** in both English and Vietnamese.<br>- Bundle the Multi-stage Java 21 `Dockerfile` and `task-definition.json` inside `static/files/` for direct download. | 08/12/2026 | 08/12/2026 | [Amazon ECS & Docker Documentation](https://docs.aws.amazon.com/ecs/) |
| 4 | - Author **Section 4 (Automated CI/CD with GitHub Actions & OIDC)** and **Section 5 (End-to-End Verification & CloudWatch Monitoring)** bilingually.<br>- Attach the `.github/workflows/deploy.yml` workflow and a reusable CloudFormation template (`infrastructure.yaml`) to the Workshop site. | 09/12/2026 | 09/12/2026 | [GitHub Actions & CloudFormation Docs](https://docs.aws.amazon.com/AWSCloudFormation/) |
| 5 | - Execute fault-tolerance, security, and performance validation on the PulseFit AWS deployment:<br>  + Simulate an unexpected container termination to verify ALB health checks and automatic task replacement by Amazon ECS Fargate.<br>  + Send simulated rate-limit spikes and SQL Injection test payloads to confirm AWS WAF Web ACL blocking.<br>  + Inspect CPU/Memory utilization metrics and query application logs in Amazon CloudWatch. | 10/12/2026 | 10/12/2026 | [AWS Well-Architected - Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/) |
| 6 | - Author **Section 6 (Dependency-Ordered AWS Resource Cleanup Guide)** in both languages.<br>- Preview the entire Workshop locally (`hugo server -D`) to verify 1-to-1 `EN / VI` page parity, attachment download links, code syntax highlighting, and push updates to GitHub. | 11/12/2026 | 11/12/2026 | [Hugo Documentation](https://gohugo.io/documentation/) |

### Week 11 Achievements:
* **Complete Bilingual Technical Workshop Content:** Authored all core walkthrough chapters—from architecture overview and infrastructure preparation to container deployment, CI/CD automation, verification, and cleanup—with full parity across English and Vietnamese.
* **Standardized Visual Assets & Downloadable Artifacts:** Delivered crisp, annotated screenshots with all sensitive identifiers redacted, and integrated working download links for `Dockerfile`, `deploy.yml`, `task-definition.json`, and `infrastructure.yaml`.
* **Validated High Availability & Edge Protection:** Confirmed that Amazon ECS Fargate automatically recovers failed tasks without service downtime and that AWS WAF blocks abnormal traffic patterns at the edge.
* **Verified Local Hugo Build Quality:** Audited Markdown formatting, table layouts, code blocks, and bilingual navigation switches across all Workshop pages prior to publishing.