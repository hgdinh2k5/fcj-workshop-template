---
title: "Resource Cleanup"
date: 2026-12-04
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

#### Workshop Summary

Congratulations on deploying the **PulseFit Gym Management System** on **Amazon ECS Fargate** with a Multi-AZ VPC, RDS MySQL, GitHub Actions CI/CD, AWS WAF, and CloudWatch/CloudTrail monitoring.

{{% notice warning %}}
**Cost Warning:** Resources such as **NAT Gateways**, **Application Load Balancers**, **ECS Fargate Tasks**, **Amazon RDS instances**, and **unattached Elastic IPs** incur continuous hourly charges. Follow the exact dependency order below to cleanly tear down everything without errors or lingering bills.
{{% /notice %}}

---

#### Resource Deletion Order

##### Step 1: Stop and Delete the Amazon ECS Service & Cluster
1. Open **Amazon ECS Console → Clusters → `pulsefit-production-cluster`**.
2. Select **`pulsefit-backend-service`** → **Update service** → set **Desired tasks** to **`0`** and save (remove any auto-scaling policy if enabled).
3. Once all running tasks stop, click **Delete service**.
4. Return to the cluster view and click **Delete cluster** (`pulsefit-production-cluster`).
5. Go to **Task definitions → `pulsefit-backend-task`**, select the revisions, and choose **Actions → Deregister**.

##### Step 2: Disassociate and Delete AWS WAF & Route 53 Records
1. Open **AWS WAF & Shield Console → Web ACLs → `pulsefit-waf-acl`**.
2. Under **Associated AWS resources**, select `pulsefit-alb` and click **Disassociate**.
3. Return to Web ACLs, select `pulsefit-waf-acl`, and click **Delete**.
4. *(If created in 5.6)*: Open **Route 53 → Hosted zones** and delete the `A (Alias)` record you created.

##### Step 3: Delete the Application Load Balancer & Target Group
1. Open **EC2 Console → Load Balancers** → select **`pulsefit-alb`** → **Actions → Delete load balancer**.
2. Open **EC2 Console → Target Groups** → select **`pulsefit-tg`** → **Actions → Delete**.

##### Step 4: Delete NAT Gateway & Release Elastic IPs *(Do Not Skip!)*
1. Open **VPC Console → NAT gateways**.
2. Select the NAT Gateway(s) under `pulsefit-vpc` → **Actions → Delete NAT gateway**.
3. Wait 1–2 minutes until the state changes to **`Deleted`**.
4. Open **EC2 Console → Elastic IPs**, select the Elastic IP(s) previously attached to the NAT Gateway, and click **Actions → Release Elastic IP addresses**. *(Unassociated Elastic IPs still incur hourly charges).*

![Deleting NAT Gateway and Releasing Elastic IPs](/images/5-Workshop/5.7-Cleanup/cleanup-nat-eip.png)

##### Step 5: Delete Amazon RDS & DB Subnet Group
1. Open **Amazon RDS Console → Databases** → select **`pulsefit-mysql-db`** → **Actions → Delete**.
2. Uncheck **Create final snapshot** and **Retain automated backups** (for lab environments), type `delete me`, and confirm **Delete**.
3. Once the DB instance disappears, go to **RDS → Subnet groups**, select **`pulsefit-db-subnet-group`**, and click **Delete**.

##### Step 6: Delete Amazon ECR & Empty/Delete the S3 Bucket
1. Open **Amazon ECR Console → Repositories** → select **`pulsefit-backend-repo`** → **Delete** (force delete or remove images first).
2. Open **Amazon S3 Console** → select **`pulsefit-logs-assets-<YOUR_SUFFIX>`**:
   * Click **Empty**, type `permanently delete`, and confirm to remove all objects first.
   * Return to the bucket list, select the bucket, and click **Delete**.

![Emptying and Deleting the S3 Bucket](/images/5-Workshop/5.7-Cleanup/cleanup-s3.png)

##### Step 7: Delete CloudTrail, CloudWatch, Secrets Manager, IAM & VPC
1. **CloudTrail**: Open **CloudTrail → Trails** → select `pulsefit-audit-trail` → **Delete**.
2. **CloudWatch**: Delete any alarms created and remove the **`/ecs/pulsefit-backend`** Log Group under **CloudWatch → Log groups**.
3. **Secrets Manager**: Open `pulsefit/production/backend` → **Actions → Delete secret** (minimum 7-day recovery window).
4. **IAM**: Delete the `pulsefit-github-cicd` user (or OIDC role) and `ecsTaskExecutionRole` / `ecsTaskRole` if created exclusively for this lab.
5. **VPC**: Finally, go to **VPC Console → Your VPCs** → select **`pulsefit-vpc`** → **Actions → Delete VPC**. AWS will automatically remove the associated Subnets, Internet Gateway, Route Tables, and Security Groups.

![Deleting the VPC to Complete Cleanup](/images/5-Workshop/5.7-Cleanup/cleanup-vpc.png)

---

#### Final Billing Check
Wait 24 hours and inspect **AWS Billing and Cost Management → Bills** to verify no hourly resources remain active.