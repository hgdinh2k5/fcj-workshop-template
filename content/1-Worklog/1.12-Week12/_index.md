---
title : "Week 12 Worklog"
date : 2026-12-18
weight : 12
chapter : false
pre : " <b> 1.12. </b> "
---

### Week 12 Objectives:
* Configure an automated build and deployment pipeline to publish the bilingual (English & Vietnamese) Hugo Workshop website onto **GitHub Pages**.
* Audit all static asset paths, architecture diagrams, language-switcher links, and downloadable configuration files on the live public site.
* Conduct peer reviews and gather feedback from FCAJ mentors and teammates regarding the clarity and accuracy of the PulseFit deployment guide.
* Refine documentation formatting and add a practical Troubleshooting section based on review findings.

### Tasks Carried Out This Week:
| Day | Task | Start Date | Completion Date | Reference Material |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Review Week 11 worklog progress with FCAJ mentors.<br>- Update `baseURL`, author metadata, and bilingual navigation settings in Hugo's `config.toml` in preparation for public hosting. | 14/12/2026 | 14/12/2026 | [Hugo Host on GitHub Pages](https://gohugo.io/hosting-and-deployment/hosting-on-github/) |
| 3 | - Configure a GitHub Actions workflow to build the Hugo Extended site and deploy automatically to **GitHub Pages** upon pushes to the main branch.<br>- Inspect the live Workshop site: verify architecture diagram rendering, code block formatting, and download links (`Dockerfile`, `deploy.yml`, `task-definition.json`, `infrastructure.yaml`). | 15/12/2026 | 15/12/2026 | [GitHub Pages Documentation](https://docs.github.com/en/pages) |
| 4 | - Conduct peer reviews with FCAJ team members: have peers follow the Workshop guide step-by-step to validate clarity and accuracy across CLI commands, VPC/Security Group configurations, and ECS Task Definitions. | 16/12/2026 | 16/12/2026 | [FCAJ Workshop Review Checklist](https://cloudjourney.awsstudygroup.com/) |
| 5 | - Consolidate feedback from mentors and peer review sessions:<br>  + Add a **Troubleshooting** section covering common deployment pitfalls (ALB health check port mismatches, IAM permissions for pulling ECR images, and Security Group rules to RDS MySQL).<br>  + Standardize `notice` callout blocks and align technical terminology across English and Vietnamese pages. | 17/12/2026 | 17/12/2026 | [AWS Study Group - Workshop Standards](https://cloudjourney.awsstudygroup.com/) |
| 6 | - Push all finalized revisions to GitHub, confirm a green GitHub Pages deployment build, and verify responsiveness across both desktop and mobile browsers.<br>- Sync bilingual Worklog entries from Week 1 through Week 12 on the live site. | 18/12/2026 | 18/12/2026 | [FCAJ Workshop Repository](https://cloudjourney.awsstudygroup.com/) |

### Week 12 Achievements:
* **Live Workshop Website Published on GitHub Pages:** Automated the Hugo build and deployment workflow, serving the bilingual Workshop site publicly with all images, syntax-highlighted snippets, and attachment links functioning properly.
* **Improved Guide Clarity Through Peer Review:** Identified and resolved potential ambiguities in networking setup, IAM role policies, and environment variable mappings based on hands-on teammate walkthroughs.
* **Added Practical Troubleshooting Guidance:** Documented real-world issues encountered while deploying Spring Boot onto Amazon ECS Fargate and RDS MySQL, enabling readers to diagnose and resolve common errors independently.
* **Full Bilingual & Worklog Synchronization:** Verified 1-to-1 content parity between English and Vietnamese across all Workshop sections and weekly worklogs up to Week 12.