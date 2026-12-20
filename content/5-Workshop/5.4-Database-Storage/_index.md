---
title: "Database & Object Storage"
date: 2026-12-04
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

#### 1. Create a DB Subnet Group for Amazon RDS

Before provisioning RDS inside the Private Subnets, create a dedicated DB Subnet Group:

1. Open **Amazon RDS Console → Subnet groups → Create DB subnet group**.
2. Fill in the details:
   * **Name**: `pulsefit-db-subnet-group`
   * **Description**: `Private subnets for PulseFit MySQL RDS`
   * **VPC**: Select **`pulsefit-vpc`** (`10.0.0.0/16`).
3. Under **Add subnets**:
   * **Availability Zones**: Select both **`ap-southeast-2a`** and **`ap-southeast-2b`**.
   * **Subnets**: Select the two Private Subnets (`10.0.11.0/24` and `10.0.12.0/24`).
4. Click **Create**.

---

#### 2. Provision Amazon RDS for MySQL

1. Open **Amazon RDS Console → Databases → Create database**.
2. Configure the core parameters:
   * **Creation method**: `Standard create`
   * **Engine options**: **`MySQL`** (**`MySQL 8.0.x`**)
   * **Templates**: Choose **`Production`** (supports **Multi-AZ** as shown in the architecture diagram) or **`Free tier`** (Single-AZ for cost-saving lab practice).
   * **DB instance identifier**: `pulsefit-mysql-db`
   * **Credentials Settings**:
     * **Master username**: `admin`
     * **Master password**: Enter a strong password (matching the secret you will update below).
   * **Instance configuration**: Select `db.t3.small` (Production) or `db.t3.micro` / `db.t4g.micro` (Free Tier).
   * **Availability and durability**: Select **`Multi-AZ DB instance`** for HA or **`Single-AZ`** for lab practice.
   * **Connectivity**:
     * **Virtual private cloud (VPC)**: **`pulsefit-vpc`**
     * **DB subnet group**: **`pulsefit-db-subnet-group`**
     * **Public access**: **`No`** *(never expose the database publicly)*
     * **VPC security group**: Select **Choose existing** → **`pulsefit-rds-sg`** (remove the `default` SG if present).
   * **Additional configuration**:
     * **Initial database name**: **`gym_db`** *(must match PulseFit's expected database name)*.
3. Click **Create database** and wait 5–10 minutes until its status becomes **`Available`**.

![Provisioning Amazon RDS MySQL in Private Subnets](/images/5-Workshop/5.4-Database-Storage/rds-mysql.png)

{{% notice info %}}
**Schema Initialization:** The `gym-api` backend uses `spring.jpa.hibernate.ddl-auto: update` in `application.yml`, so Hibernate automatically creates all required tables on first startup against `gym_db`. For long-term production deployments, migrating to versioned schema migrations (e.g., Flyway or Liquibase) is recommended.
{{% /notice %}}

---

#### 3. Update RDS Endpoint in AWS Secrets Manager

1. Open the **`pulsefit-mysql-db`** instance details and copy the **Endpoint** (e.g., `pulsefit-mysql-db.xxxxxxxxxxxx.ap-southeast-2.rds.amazonaws.com`).
2. Open **AWS Secrets Manager → Secrets → `pulsefit/production/backend`**.
3. Click **Retrieve secret value → Edit**, and update:
   * `SPRING_DATASOURCE_URL`:
     ```text
     jdbc:mysql://<RDS_ENDPOINT>:3306/gym_db?sslMode=REQUIRED&serverTimezone=UTC&characterEncoding=UTF-8&useLocalSessionState=true&useLocalTransactionState=true&elideSetAutoCommits=true&cachePrepStmts=true&prepStmtCacheSize=250&prepStmtCacheSqlLimit=2048&useServerPrepStmts=true&tcpKeepAlive=true
     ```
   * `SPRING_DATASOURCE_USERNAME`: `admin`
   * `SPRING_DATASOURCE_PASSWORD`: `<Your_RDS_Password>`
4. Click **Save**.

{{% notice tip %}}
**Zero-Cost Alternative (as used in Section 2 - Proposal):** To avoid RDS charges during demos, you can provision a free **Aiven Cloud MySQL** service, keep `MYSQL_SSL_MODE=REQUIRED`, and point `SPRING_DATASOURCE_URL` in Secrets Manager to the Aiven endpoint instead.
{{% /notice %}}

---

#### 4. Create an Amazon S3 Bucket (Logs & Assets)

In the architecture, **Amazon S3** provides centralized storage for **AWS CloudTrail** logs, **ALB Access Logs**, and static application assets:

1. Open **Amazon S3 Console → Create bucket** (`ap-southeast-2`).
2. **Bucket name**: Enter a globally unique name, e.g., `pulsefit-logs-assets-<YOUR_SUFFIX>`.
3. **Object Ownership**: `ACLs disabled (recommended)`.
4. **Block Public Access settings**: Keep **`Block all public access`** enabled.
5. **Default encryption**: Keep **`Server-side encryption with Amazon S3 managed keys (SSE-S3)`**.
6. Click **Create bucket**.

*(Ensure the bucket ARN referenced in `ecsTaskRole` from Section 5.2 matches the exact bucket name created here).*

![Private Amazon S3 Bucket Configuration](/images/5-Workshop/5.4-Database-Storage/s3-bucket.png)