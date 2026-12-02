---
title : "Week 4 Worklog"
date : 2026-10-23
weight : 4
chapter : false
pre : " <b> 1.4. </b> "
---

### Week 4 Objectives:
* Master cloud object storage concepts and practice managing data, permissions, and lifecycle policies using Amazon S3.
* Understand managed relational database architectures on AWS through Amazon RDS (MySQL).
* Secure sensitive credentials (database passwords and secret keys) using AWS Secrets Manager instead of hardcoding them in configuration files.
* Provision a VPC-isolated Amazon RDS instance in Private Subnets, verify database connectivity from an EC2 instance, and clean up lab resources properly.

### Tasks Carried Out This Week:
| Day | Task | Start Date | Completion Date | Reference Material |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Review Week 3 worklog on VPC and IAM with FCAJ team members.<br>- Study Amazon S3 fundamentals: Buckets, Objects, Storage Classes (S3 Standard, S3 Intelligent-Tiering, S3 Glacier), Versioning, and server-side encryption. | 19/10/2026 | 19/10/2026 | [AWS Study Group - Amazon S3 Overview](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Explore S3 access control and automation: Block Public Access, Bucket Policies, CORS configuration, and Lifecycle Management rules.<br>- Practice S3 operations via AWS CLI (`aws s3 mb`, `aws s3 cp`, `aws s3 sync`) and test Static Website Hosting on S3. | 20/10/2026 | 20/10/2026 | [Amazon S3 User Guide](https://docs.aws.amazon.com/s3/) |
| 4 | - Study managed relational databases with Amazon RDS (focusing on the MySQL engine):<br>  + DB Instance Classes, Storage Auto-scaling, DB Subnet Groups, and Parameter Groups.<br>  + High Availability (Multi-AZ Deployment), Read Replicas, Automated Backups, and Manual Snapshots. | 21/10/2026 | 21/10/2026 | [AWS Study Group - Amazon RDS Basics](https://cloudjourney.awsstudygroup.com/) |
| 5 | - Learn credential management best practices with AWS Secrets Manager (storing DB credentials, automatic secret rotation) and AWS Systems Manager Parameter Store.<br>- Design database network security: isolating RDS inside Private Subnets and configuring Security Group chaining (allowing port `3306` exclusively from the application/EC2 Security Group). | 22/10/2026 | 22/10/2026 | [Amazon RDS & Secrets Manager Docs](https://docs.aws.amazon.com/rds/) |
| 6 | - Complete hands-on lab integrating VPC, EC2, RDS, and Secrets Manager:<br>  + Create a DB Subnet Group spanning two Private Subnets across two Availability Zones.<br>  + Launch an Amazon RDS for MySQL instance inside the Private Subnet.<br>  + Store MySQL credentials in AWS Secrets Manager and retrieve them via AWS CLI (`aws secretsmanager get-secret-value`).<br>  + Connect from an EC2 instance to the RDS MySQL endpoint (`mysql -h <endpoint> -u admin -p`), create sample tables, and run test queries.<br>- Clean up all lab resources (delete RDS without a final snapshot, delete secrets, terminate EC2, delete NAT Gateway/VPC) to prevent ongoing charges. | 23/10/2026 | 23/10/2026 | [AWS Study Group - RDS & VPC Lab](https://cloudjourney.awsstudygroup.com/) |

### Week 4 Achievements:
* **Object Storage Management with Amazon S3:** Understood S3 storage tiers, versioning, lifecycle rules, and secure Bucket Policy configurations; practiced syncing files between local storage and S3 buckets using `aws s3` CLI commands.
* **Amazon RDS Architecture Proficiency:** Grasped the operational advantages of managed relational databases (automated backups, patching, Multi-AZ failover) compared to self-hosting MySQL on EC2.
* **Database Network Isolation & Security:** Configured DB Subnet Groups in Private Subnets and applied Security Group referencing to block all direct public internet access to MySQL port `3306`.
* **Secrets Management Best Practices:** Stored and retrieved database credentials securely via AWS Secrets Manager, eliminating plaintext secrets from application configuration files.
* **End-to-End Connectivity & Cost Hygiene:** Successfully tested private database connectivity from an EC2 instance to an RDS MySQL endpoint and decommissioned all lab resources immediately afterward to avoid unexpected charges.