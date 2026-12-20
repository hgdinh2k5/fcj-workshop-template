---
title: "VPC Networking & Security"
date: 2026-12-04
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

#### 1. Multi-AZ Network IP Planning

To give **PulseFit** both high availability across two Availability Zones and strict network isolation from the public Internet, provision a custom VPC (`10.0.0.0/16`) in `ap-southeast-2`:

| Network Component | CIDR Block | Availability Zone | Purpose |
| :--- | :--- | :--- | :--- |
| **VPC (`pulsefit-vpc`)** | `10.0.0.0/16` | `ap-southeast-2` | Isolated virtual network for PulseFit |
| **`pulsefit-public-subnet-1`** | `10.0.1.0/24` | `ap-southeast-2a` | Hosts Application Load Balancer & NAT Gateway (AZ1) |
| **`pulsefit-public-subnet-2`** | `10.0.2.0/24` | `ap-southeast-2b` | Hosts Application Load Balancer & NAT Gateway (AZ2) |
| **`pulsefit-private-subnet-1`** | `10.0.11.0/24` | `ap-southeast-2a` | Hosts ECS Fargate Tasks & Amazon RDS (AZ1) |
| **`pulsefit-private-subnet-2`** | `10.0.12.0/24` | `ap-southeast-2b` | Hosts ECS Fargate Tasks & RDS Standby (AZ2) |

---

#### 2. Provision VPC, Subnets, IGW & NAT Gateways

Use the **VPC and more** wizard to provision the entire network topology cleanly:

1. Open **VPC Console → Your VPCs → Create VPC**.
2. Choose **Resources to create**: **`VPC and more`**.
3. Configure the following settings:
   * **Name tag auto-generation**: `pulsefit`
   * **IPv4 CIDR block**: `10.0.0.0/16`
   * **Number of Availability Zones (AZs)**: **`2`**
   * **Number of public subnets**: **`2`** (`10.0.1.0/24`, `10.0.2.0/24`)
   * **Number of private subnets**: **`2`** (`10.0.11.0/24`, `10.0.12.0/24`)
   * **NAT gateways**: Select **`1 per AZ`** (matches the Multi-AZ diagram) or **`In 1 AZ`** to reduce lab costs.
   * **VPC endpoints**: `None` *(optional S3 Gateway Endpoint can be added later)*
   * **DNS options**: Check both **`Enable DNS hostnames`** and **`Enable DNS resolution`**.
4. Click **Create VPC** and wait 1–2 minutes for AWS to provision the VPC, Internet Gateway, NAT Gateway(s), and Route Tables.

{{% notice tip %}}
**NAT Gateway Cost Tip:** Each NAT Gateway incurs hourly charges (~$0.045–$0.059/hour depending on region) plus data processing fees. For personal lab practice, choose **`In 1 AZ`** instead of `1 per AZ`, and remember to delete the NAT Gateway and release its Elastic IP in Section 5.7 right after testing.
{{% /notice %}}

5. Verify the **Route Tables**:
   * **Public Route Table** (associated with both Public Subnets): routes `0.0.0.0/0` to **`igw-...` (Internet Gateway)**.
   * **Private Route Table** (associated with both Private Subnets): routes `0.0.0.0/0` to **`nat-...` (NAT Gateway)** so ECS Fargate tasks can pull images from ECR, reach Secrets Manager, and call Gmail SMTP / Gemini API.

![VPC Resource Map in AWS Console](/images/5-Workshop/5.3-Network-Security/vpc-resource-map.png)

---

#### 3. Configure Tiered Security Groups

To enforce defense-in-depth, create three chained Security Groups so public traffic cannot directly reach ECS containers or the RDS database.

##### Step 3.1: Application Load Balancer Security Group (`pulsefit-alb-sg`)
1. Go to **VPC Console → Security Groups → Create security group**.
2. Name it **`pulsefit-alb-sg`** under `pulsefit-vpc`.
3. Add **Inbound rules**:
   * Type: `HTTP` | Port: `80` | Source: `0.0.0.0/0`
   * Type: `HTTPS` | Port: `443` | Source: `0.0.0.0/0`
4. Keep the default Outbound rule (or restrict outbound to port `8081` targeting `pulsefit-ecs-sg` after Step 3.2).

##### Step 3.2: ECS Fargate Security Group (`pulsefit-ecs-sg`)
1. Create a Security Group named **`pulsefit-ecs-sg`** in `pulsefit-vpc`.
2. Add an **Inbound rule**:
   * Type: **`Custom TCP`** | Port range: **`8081`** | Source: **`Custom` → select `pulsefit-alb-sg`**.
   *(Ensures only the ALB can send traffic to the Spring Boot container port `8081`).*
3. Keep the **Outbound rule** as `All traffic` → `0.0.0.0/0` for database access, ECR pulls, Secrets Manager, CloudWatch, Gemini API, and SMTP.

##### Step 3.3: Amazon RDS MySQL Security Group (`pulsefit-rds-sg`)
1. Create a Security Group named **`pulsefit-rds-sg`** in `pulsefit-vpc`.
2. Add an **Inbound rule**:
   * Type: **`MYSQL/Aurora`** | Port range: **`3306`** | Source: **`Custom` → select `pulsefit-ecs-sg`**.
   *(Restricts database access exclusively to containers running inside `pulsefit-ecs-sg`).*

| Security Group | Tier | Inbound (Port ← Source) |
| :--- | :--- | :--- |
| **`pulsefit-alb-sg`** | Public Subnets (ALB) | `80`, `443` ← `0.0.0.0/0` |
| **`pulsefit-ecs-sg`** | Private Subnets (ECS Fargate) | `8081` ← `pulsefit-alb-sg` |
| **`pulsefit-rds-sg`** | Private Subnets (RDS MySQL) | `3306` ← `pulsefit-ecs-sg` |

![Tiered Security Groups Configuration](/images/5-Workshop/5.3-Network-Security/security-groups.png)

---

#### 4. Verification

Verify via AWS CLI (or VPC Console) that the VPC and Security Groups are ready:

```powershell
aws ec2 describe-vpcs --filters "Name=tag:Name,Values=pulsefit-vpc" --region ap-southeast-2 --query "Vpcs[*].[VpcId,CidrBlock,State]" --output table
aws ec2 describe-security-groups --filters "Name=group-name,Values=pulsefit-*" --region ap-southeast-2 --query "SecurityGroups[*].[GroupName,GroupId]" --output table
```