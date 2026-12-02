---
title : "Week 3 Worklog"
date : 2026-10-16
weight : 3
chapter : false
pre : " <b> 1.3. </b> "
---

### Week 3 Objectives:
* Master cloud networking fundamentals on AWS using Amazon VPC.
* Understand subnet segmentation (Public vs. Private Subnets) and traffic routing through Internet Gateways and NAT Gateways.
* Distinguish and configure two layers of network security: Security Groups and Network ACLs (NACLs).
* Manage identities and permissions effectively using AWS IAM (Users, Groups, Policies, and Roles) following the Principle of Least Privilege.

### Tasks Carried Out This Week:
| Day | Task | Start Date | Completion Date | Reference Material |
| :--- | :--- | :--- | :--- | :--- |
| 2 | - Review Week 2 feedback with FCAJ team members.<br>- Study Amazon VPC fundamentals: IP addressing (CIDR blocks), Default VPC vs. Custom VPC, and distributing subnets across Availability Zones. | 12/10/2026 | 12/10/2026 | [AWS Study Group - Amazon VPC Overview](https://cloudjourney.awsstudygroup.com/) |
| 3 | - Study VPC routing and internet connectivity components:<br>  + **Internet Gateway (IGW):** Enable bidirectional internet access for Public Subnets.<br>  + **NAT Gateway:** Allow resources in Private Subnets to initiate outbound traffic (updates, external APIs) while blocking inbound internet connections.<br>  + **Route Tables:** Configure routing rules associated with each subnet tier. | 13/10/2026 | 13/10/2026 | [Amazon VPC Routing Documentation](https://docs.aws.amazon.com/vpc/) |
| 4 | - Explore network security controls within a VPC:<br>  + **Security Groups (Stateful):** Instance-level virtual firewalls.<br>  + **Network ACLs (Stateless):** Subnet-level traffic filtering with explicit Allow and Deny rules.<br>- Review VPC Peering and VPC Endpoints for private communication between AWS services without traversing the public internet. | 14/10/2026 | 14/10/2026 | [AWS Study Group - VPC Security](https://cloudjourney.awsstudygroup.com/) |
| 5 | - Deep dive into AWS IAM:<br>  + JSON policy structure (`Effect`, `Action`, `Resource`, `Condition`).<br>  + Differences between AWS Managed Policies, Customer Managed Policies, and Inline Policies.<br>  + Using **IAM Roles** to grant temporary credentials to AWS services (EC2, ECS) instead of hardcoding static Access Keys. | 15/10/2026 | 15/10/2026 | [AWS IAM User Guide](https://docs.aws.amazon.com/iam/) |
| 6 | - Complete hands-on lab building a Multi-AZ VPC architecture:<br>  + Create a Custom VPC (`10.0.0.0/16`) with 2 Public Subnets and 2 Private Subnets across 2 Availability Zones.<br>  + Provision an Internet Gateway and a NAT Gateway, and configure corresponding Route Tables.<br>  + Deploy a Bastion Host in a Public Subnet to SSH into an EC2 instance residing in a Private Subnet.<br>  + Attach an IAM Role to an EC2 instance to query AWS resources via CLI without storing local credentials.<br>- Clean up all lab resources (delete NAT Gateway, release Elastic IP, terminate EC2 instances, delete VPC) to avoid ongoing charges. | 16/10/2026 | 16/10/2026 | [AWS Study Group - VPC & Bastion Lab](https://cloudjourney.awsstudygroup.com/) |

### Week 3 Achievements:
* **Multi-Tier Network Architecture Design:** Understood how to isolate public-facing components (Public Subnets) from internal application and database tiers (Private Subnets) across multiple Availability Zones for high availability.
* **VPC Routing & Gateway Configuration:** Gained hands-on proficiency in setting up Internet Gateways, NAT Gateways, and custom Route Tables to control inbound and outbound traffic flows accurately.
* **Layered Network Security Implementation:** Distinguished stateful Security Groups from stateless NACLs, applying restrictive inbound rules (SSH, HTTP/HTTPS) scoped to specific CIDR ranges.
* **Secure Access Management with AWS IAM:** Learned to read and author JSON IAM Policies and utilized IAM Roles on EC2 instances to eliminate static credential exposure.
* **End-to-End Lab Execution & Cost Hygiene:** Successfully built and tested a Multi-AZ VPC with Bastion Host access, and properly decommissioned cost-bearing resources (especially the NAT Gateway and Elastic IP) immediately after testing.