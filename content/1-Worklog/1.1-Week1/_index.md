---
title : "Week 1 Worklog"
date : 2026-12-02
weight : 1
chapter : false
pre : " <b> 1.1. </b> "
---

### Week 1 Objectives:
* Complete onboarding, connect with team members, and understand the core AWS services and global infrastructure.
* Secure the AWS account following best practices (IAM, MFA, and Billing Alarms).
* Become familiar with the AWS Management Console and configure AWS CLI locally.
* Provision and manage virtual servers using Amazon EC2 and block storage using Amazon EBS.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Attend the Onboarding session and review program milestones and evaluation criteria.<br>- Meet team members and align on GitHub workflow for Worklog and Workshop documentation. | DD/MM/YYYY | DD/MM/YYYY | FCAJ Onboarding Guide |
| 3 | - Study AWS Global Infrastructure (Regions, Availability Zones, Edge Locations).<br>- Secure the AWS account: enable MFA for Root User, create IAM User/Group with least privilege, and set up AWS Budgets cost alerts. | DD/MM/YYYY | DD/MM/YYYY | [AWS Study Group - Lab 000001](https://cloudjourney.awsstudygroup.com/) |
| 4 | - Install and configure AWS CLI v2 on Windows (`aws configure`).<br>- Practice verifying credentials and querying basic resources via CLI (`aws sts get-caller-identity`, `aws s3 ls`, `aws ec2 describe-instances`). | DD/MM/YYYY | DD/MM/YYYY | [AWS CLI Documentation](https://docs.aws.amazon.com/cli/) |
| 5 | - Launch an Amazon EC2 instance (selecting AMI, Instance Type, Key Pair, and Security Group).<br>- Connect via SSH, install a basic web server, and verify access through the Public IP. | DD/MM/YYYY | DD/MM/YYYY | [AWS Study Group - EC2 Lab](https://cloudjourney.awsstudygroup.com/) |
| 6 | - Create, attach, format, and mount an additional Amazon EBS volume to an EC2 instance.<br>- Create an EBS Snapshot for backup, clean up all lab resources (terminate EC2, delete volumes), and finalize Week 1 Worklog. | DD/MM/YYYY | DD/MM/YYYY | [Amazon EBS Documentation](https://docs.aws.amazon.com/ebs/) |

### Week 1 Achievements:
* **Onboarding & Documentation Workflow:** Understood the First Cloud AI Journey roadmap and set up Hugo locally on Windows (`hugo server -D`) to author and preview bilingual Worklog and Workshop pages.
* **AWS Account Security:**
  * Enabled MFA on the Root account and avoided using Root credentials for daily operations.
  * Created a dedicated IAM User and configured AWS Budgets alerts to monitor spending and prevent unexpected charges.
* **AWS Management Console & AWS CLI:**
  * Navigated AWS Console efficiently across regions and inspected resource configurations.
  * Configured AWS CLI v2 with IAM credentials and verified authentication using `aws sts get-caller-identity`.
* **Amazon EC2 & EBS Hands-on:**
  * Provisioned an EC2 instance with proper Security Group inbound rules (ports 22 and 80) and connected via SSH.
  * Attached, formatted (`mkfs`), and mounted an extra EBS volume, created a snapshot, and properly cleaned up all resources after completing the lab.