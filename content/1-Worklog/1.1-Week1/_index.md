---
title : "Week 1 Worklog"
date : 2026-10-04
weight : 1
chapter : false
pre : " <b> 1.1. </b> "
---

### Week 1 Objectives:
* Connect and get acquainted with First Cloud AI Journey (FCAJ) members, and review internship rules and GitHub reporting workflows.
* Understand core AWS cloud computing concepts and primary service categories.
* Set up a secure AWS Free Tier account, explore the AWS Management Console, and configure AWS CLI locally.
* Master foundational Amazon EC2 concepts and complete hands-on labs with EC2 instances, SSH connections, Elastic IP, and Amazon EBS volumes.

### Tasks Carried Out This Week:
| Day | Task | Start Date | Completion Date | Reference Material |
| :--- | :--- | :--- | :--- | :--- |
| Thursday | - Attend the Onboarding session, meet FCAJ team members and mentors.<br>- Review internship regulations, the 3-month roadmap (01/10/2026 – 01/01/2027), and bilingual Worklog/Workshop standards.<br>- Install Hugo Extended on Windows, initialize the personal repository from `FCAJ-workshop-template`, and preview the site locally. | 01/10/2026 | 01/10/2026 | FCAJ Onboarding & Policy Guide |
| Friday | - Study AWS cloud fundamentals and categorize core service groups:<br>  + **Compute:** Amazon EC2, AWS Lambda, Amazon ECS<br>  + **Storage:** Amazon S3, Amazon EBS, Amazon EFS<br>  + **Networking:** Amazon VPC, Subnets, Security Groups, Route Tables<br>  + **Database:** Amazon RDS, Amazon DynamoDB<br>  + **Security & Identity:** AWS IAM, MFA<br>- Register and verify an AWS Free Tier account, enable MFA on the Root User, and set up AWS Budgets cost alerts. | 02/10/2026 | 02/10/2026 | [AWS Study Group - AWS Fundamentals](https://cloudjourney.awsstudygroup.com/) |
| Saturday | - Explore the AWS Management Console interface, service navigation, and region selection (`ap-southeast-1`, `ap-southeast-2`).<br>- Install AWS CLI v2 on Windows and configure authentication credentials (`aws configure`).<br>- Practice basic AWS CLI commands to inspect account identity, regions, and EC2 resources. | 03/10/2026 | 03/10/2026 | [AWS CLI User Guide](https://docs.aws.amazon.com/cli/) |
| Sunday | - Study Amazon EC2 core components (Instance Types, AMI, Key Pairs, Security Groups, EBS volume types), SSH connection methods, and Elastic IP allocation.<br>- Complete end-to-end hands-on practice:<br>  + Launch an EC2 instance (`t2.micro` / `t3.micro`) with a Key Pair and Security Group allowing SSH (port 22)<br>  + Connect to the EC2 instance via SSH from Windows Terminal<br>  + Allocate and associate an Elastic IP address<br>  + Create, attach, format (`mkfs`), and mount an additional Amazon EBS volume<br>- Clean up all lab resources (terminate EC2, delete EBS volumes, release Elastic IP) to avoid unexpected charges. | 04/10/2026 | 04/10/2026 | [AWS Study Group - EC2 & EBS Lab](https://cloudjourney.awsstudygroup.com/) |

### Week 1 Achievements:
* **Onboarding & Environment Setup:** Aligned on FCAJ internship policies, team communication workflows, and successfully set up the local Hugo bilingual documentation site on Windows.
* **AWS Core Service Foundations:** Understood AWS cloud architecture fundamentals and distinguished the roles of core service groups across Compute, Storage, Networking, Database, and Security.
* **AWS Free Tier Account & Security Setup:**
  * Registered and verified an AWS Free Tier account for hands-on labs.
  * Enabled MFA on the Root User, created a dedicated IAM User for daily operations, and configured AWS Budgets alerts.
* **AWS Management Console Proficiency:** Became comfortable navigating the web console, searching for services, switching AWS Regions, and monitoring resource states.
* **AWS CLI Installation & Operations:** Configured AWS CLI v2 locally with `Access Key`, `Secret Key`, `Default Region`, and output format settings, and executed essential commands including:
  * Checking account identity and active configuration (`aws sts get-caller-identity`, `aws configure list`).
  * Retrieving the list of AWS Regions (`aws ec2 describe-regions`).
  * Creating and managing EC2 Key Pairs for SSH access (`aws ec2 create-key-pair`, `aws ec2 describe-key-pairs`).
  * Inspecting running EC2 instances and service metadata (`aws ec2 describe-instances`).
* **Parallel Console & CLI Resource Management:** Acquired the ability to provision, connect via SSH, configure Elastic IPs, attach EBS volumes, and clean up AWS resources seamlessly across both the web console and CLI.