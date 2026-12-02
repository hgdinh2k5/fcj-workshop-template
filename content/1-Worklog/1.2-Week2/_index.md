---
title : "Week 2 Worklog"
date : 2026-10-09
weight : 2
chapter : false
pre : " <b> 1.2. </b> "
---

### Week 2 Objectives:
* Connect and get acquainted with members of First Cloud AI Journey (FCAJ) and review internship regulations.
* Understand core AWS cloud concepts and primary service categories.
* Set up an AWS Free Tier account and practice managing resources across both the AWS Management Console and AWS CLI.
* Master Amazon EC2 fundamentals and complete hands-on practice with EC2 instances, SSH connections, Elastic IP, and Amazon EBS volumes.

### Tasks Carried Out This Week:
| Day | Task | Start Date | Completion Date | Reference Material |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Meet and connect with FCAJ team members and align on communication channels.<br>- Read and take notes on internship unit policies, Worklog formatting standards, and GitHub submission workflows. | 05/10/2026 | 05/10/2026 | FCAJ Internship Policy Guide |
| 3 | - Study AWS cloud fundamentals and categorize core service groups:<br>  + **Compute:** Amazon EC2, AWS Lambda, Amazon ECS<br>  + **Storage:** Amazon S3, Amazon EBS, Amazon EFS<br>  + **Networking:** Amazon VPC, Subnets, Security Groups, Route Tables<br>  + **Database:** Amazon RDS, Amazon DynamoDB<br>  + **Security & Identity:** AWS IAM, MFA, AWS Secrets Manager | 06/10/2026 | 06/10/2026 | [AWS Study Group - AWS Overview](https://cloudjourney.awsstudygroup.com/) |
| 4 | - Register an AWS Free Tier account, enable MFA for the Root User, and configure billing alerts.<br>- Explore the AWS Management Console interface and region selection (`ap-southeast-1`, `ap-southeast-2`).<br>- Install and configure AWS CLI v2 on Windows (`aws configure`) and practice basic CLI operations. | 07/10/2026 | 07/10/2026 | [AWS Study Group - Console & CLI](https://cloudjourney.awsstudygroup.com/) |
| 5 | - Study Amazon EC2 fundamentals:<br>  + Instance types and sizing (`t2.micro`, `t3.micro`)<br>  + Amazon Machine Images (AMI) and Key Pairs<br>  + Security Group rules and EBS storage volume types<br>- Review SSH connection methods for EC2 instances and Elastic IP concepts. | 08/10/2026 | 09/10/2026 | [AWS Study Group - EC2 Basics](https://cloudjourney.awsstudygroup.com/) |
| 6 | - Complete hands-on lab on Amazon EC2:<br>  + Launch an EC2 instance with a Key Pair and Security Group allowing SSH (port 22)<br>  + Connect to the instance via SSH<br>  + Allocate and associate an Elastic IP address<br>  + Create, attach, format, and mount an additional Amazon EBS volume<br>- Terminate lab resources (EC2 instance, EBS volume, Elastic IP) after verification. | 09/10/2026 | 09/10/2026 | [AWS Study Group - EC2 & EBS Lab](https://cloudjourney.awsstudygroup.com/) |

### Week 2 Achievements:
* **Mastered Core AWS Service Groups:** Understood AWS cloud architecture fundamentals and distinguished the functions of primary service categories:
  * Compute (Amazon EC2, ECS, Lambda)
  * Storage (Amazon S3, EBS, EFS)
  * Networking (Amazon VPC, Security Groups, Route Tables)
  * Database (Amazon RDS, DynamoDB)
  * Security & Management (AWS IAM, CloudWatch, AWS Budgets)
* **AWS Free Tier Account & Security Configuration:** Successfully created and configured an AWS Free Tier account, secured the Root User with MFA, and set up a dedicated IAM User for daily hands-on labs.
* **AWS Management Console Proficiency:** Became familiar with navigating the web console, searching for services, switching AWS Regions, and monitoring resource states.
* **AWS CLI Installation & Configuration:** Installed AWS CLI v2 locally and configured authentication and output parameters:
  * Access Key ID
  * Secret Access Key
  * Default Region (`ap-southeast-1`)
  * Default Output Format (`json`)
* **AWS CLI Operational Commands:** Executed essential command-line tasks including:
  * Verifying account identity and configuration (`aws sts get-caller-identity`, `aws configure list`).
  * Retrieving the list of available AWS Regions (`aws ec2 describe-regions`).
  * Viewing EC2 service details and running instances (`aws ec2 describe-instances`).
  * Creating and managing EC2 Key Pairs (`aws ec2 create-key-pair`, `aws ec2 describe-key-pairs`).
  * Checking information about active security groups and storage services (`aws ec2 describe-security-groups`, `aws s3 ls`).
* **Parallel Web Console & CLI Management:** Acquired the ability to provision EC2 instances, connect via SSH, attach EBS volumes, and clean up AWS resources seamlessly across both the web interface and CLI.