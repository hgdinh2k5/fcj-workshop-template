---
title : "Week 7 Worklog"
date : 2026-11-13
weight : 7
chapter : false
pre : " <b> 1.7. </b> "
---

### Week 7 Objectives:
* Understand DNS management and traffic routing policies using Amazon Route 53.
* Master SSL/TLS certificate provisioning and lifecycle management with AWS Certificate Manager (ACM) to enforce HTTPS encryption.
* Protect web applications and APIs at the network edge against common exploits (SQL Injection, XSS, and application-layer DDoS) using AWS WAF.
* Explore global content delivery with Amazon CloudFront and secure private Amazon S3 origins using Origin Access Control (OAC).

### Tasks Carried Out This Week:
| Day | Task | Start Date | Completion Date | Reference Material |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Review Week 6 worklog on CI/CD pipelines and CloudWatch/CloudTrail monitoring with FCAJ team members.<br>- Study **Amazon Route 53**: Public vs. Private Hosted Zones, DNS record types (`A`, `CNAME`, `Alias`), and Routing Policies (Simple, Weighted, Latency, and Failover Routing). | 09/11/2026 | 09/11/2026 | [AWS Study Group - Amazon Route 53 Overview](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Study **AWS Certificate Manager (ACM)**:<br>  + Requesting public SSL/TLS certificates and completing domain ownership verification via DNS Validation.<br>  + Configuring HTTPS Listeners (port `443`) on an Application Load Balancer with automatic HTTP (`80`) to HTTPS redirection. | 10/11/2026 | 10/11/2026 | [AWS Certificate Manager User Guide](https://docs.aws.amazon.com/acm/) |
| 4 | - Explore edge security with **AWS WAF (Web Application Firewall)**:<br>  + Web ACL structure, Rule Groups, and rule evaluation priority.<br>  + Applying AWS Managed Rule Groups (Core Rule Set, SQLi, Known Bad Inputs) and Rate-based Rules to mitigate abnormal traffic spikes. | 11/11/2026 | 11/11/2026 | [AWS Study Group - Edge Security with AWS WAF](https://cloudjourney.awsstudygroup.com/) |
| 5 | - Study **Amazon CloudFront**: Edge Location architecture, caching behaviors, TTL settings, cache invalidation, and configuring **Origin Access Control (OAC)** to restrict S3 bucket access exclusively through CloudFront. | 12/11/2026 | 12/11/2026 | [Amazon CloudFront Developer Guide](https://docs.aws.amazon.com/cloudfront/) |
| 6 | - Complete hands-on lab for secure content delivery and edge protection:<br>  + Create a private S3 bucket and configure a CloudFront Distribution using OAC.<br>  + Create an AWS WAF Web ACL with SQLi/XSS managed rules and rate-limiting rules, associating it with CloudFront/ALB.<br>  + Verify HTTPS access via the CloudFront domain and send simulated malicious requests to confirm WAF blocking.<br>- Clean up all lab resources (delete Web ACL, disable and delete CloudFront Distribution, empty and delete S3 bucket) after testing to avoid ongoing charges. | 13/11/2026 | 13/11/2026 | [AWS Study Group - CloudFront & WAF Lab](https://cloudjourney.awsstudygroup.com/) |

### Week 7 Achievements:
* **DNS Management & Traffic Routing with Route 53:** Distinguished standard `CNAME` records from AWS-specific `Alias` records and learned how to select appropriate routing policies for high availability and low-latency workloads.
* **End-to-End HTTPS Encryption with ACM:** Understood SSL/TLS certificate lifecycles, automated renewals via ACM, and direct integration with Application Load Balancers to secure client-server communication.
* **Web Application & API Protection with AWS WAF:** Configured Web ACLs combining AWS Managed Rules and Rate-based Rules to filter malicious payloads, prevent brute-force attempts, and safeguard public endpoints.
* **Content Acceleration & S3 Origin Security with CloudFront:** Gained hands-on experience serving assets through Edge Locations while keeping underlying S3 buckets completely private via Origin Access Control (OAC).
* **End-to-End Multi-Layer Security Perspective:** Connected edge security layers (Route 53 → WAF → CloudFront/ALB) with internal compute and database tiers (ECS Fargate → RDS), while maintaining strict resource cleanup discipline after every lab.