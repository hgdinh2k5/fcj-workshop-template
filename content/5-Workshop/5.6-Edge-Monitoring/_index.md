---
title: "Edge Security, Monitoring & Verification"
date: 2026-12-04
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

#### 1. Protect the Network Edge with AWS WAF

To filter application-layer attacks (SQL Injection, XSS, request floods) before they reach the Spring Boot backend:

1. Open **AWS WAF & Shield Console → Web ACLs → Create web ACL**.
2. Choose **Resource type**: **`Regional resources`** and region **`Asia Pacific (Sydney) — ap-southeast-2`**.
3. Name the Web ACL **`pulsefit-waf-acl`**.
4. Under **Associated AWS resources**, click **Add AWS resources** → **Application Load Balancer** → select **`pulsefit-alb`**.
5. Under **Add rules**, configure:
   * **AWS managed rule groups**:
     * Enable **`Core rule set`** (`AWSManagedRulesCommonRuleSet`) for general OWASP protections.
     * Enable **`SQL database`** (`AWSManagedRulesSQLiRuleSet`) to block SQL injection payloads.
   * **Rule builder (Custom rule)**:
     * Create a **Rate-based rule** named `pulsefit-rate-limit` (e.g., **`500` requests per 5-minute window** per IP, Action: **`Block`**) to mitigate brute-force attempts on `/login` and `/api/v1/auth/login`.
6. Click **Next → Create web ACL**.

![AWS WAF Web ACL Associated with ALB](/images/5-Workshop/5.6-Edge-Monitoring/aws-waf.png)

---

#### 2. Custom Domain Routing with Amazon Route 53 *(Optional)*

If you own a custom domain hosted in **Amazon Route 53**:

1. Open **Route 53 Console → Hosted zones → select your domain**.
2. Click **Create record**:
   * **Record name**: `api` (or leave empty for the root domain).
   * **Record type**: **`A – Routes traffic to an IPv4 address and some AWS resources`**.
   * Toggle **`Alias`** ON → **`Alias to Application and Classic Load Balancer`** → `ap-southeast-2` → select **`pulsefit-alb`**.
3. Click **Create records**.

{{% notice note %}}
If you are not using a custom domain during this lab, skip Route 53 and connect directly using the **ALB DNS Name** (e.g., `http://pulsefit-alb-xxxxxxxxx.ap-southeast-2.elb.amazonaws.com`).
{{% /notice %}}

---

#### 3. Centralized Monitoring & Auditing (CloudWatch & CloudTrail)

##### Step 3.1: Inspect Application Logs in Amazon CloudWatch
1. Open **Amazon CloudWatch Console → Logs → Log groups**.
2. Select **`/ecs/pulsefit-backend`** (created automatically by the ECS Task Definition).
3. Open the latest log stream to confirm Spring Boot startup and database connectivity; look for **`Started GymApiApplication`**.
4. Use **CloudWatch Logs Insights** on `/ecs/pulsefit-backend` to query `ERROR` or `Exception` entries.

##### Step 3.2: Create CloudWatch Alarms
1. Go to **CloudWatch → Alarms → Create alarm → Select metric**.
2. Select **`ECS → ClusterName, ServiceName → CPUUtilization`** for `pulsefit-backend-service` (e.g., threshold `> 80%` over two 5-minute periods).
3. Configure an **Amazon SNS** topic to notify your email address on breach (optionally add another alarm on ALB `HTTPCode_Target_5XX_Count`).

##### Step 3.3: Enable API Auditing with AWS CloudTrail
1. Open **AWS CloudTrail Console → Trails → Create trail**.
2. Name the trail **`pulsefit-audit-trail`**.
3. Under **Storage location**, select **`Use existing S3 bucket`** and choose **`pulsefit-logs-assets-<YOUR_SUFFIX>`** created in Section 5.4.
4. Keep **Management events** (Read & Write) enabled and click **Create trail**.

![CloudWatch Logs and CloudTrail Setup](/images/5-Workshop/5.6-Edge-Monitoring/cloudwatch-cloudtrail.png)

---

#### 4. Cost Governance with AWS Budgets & Cost Explorer

1. Open **AWS Billing and Cost Management → Cost Explorer** to inspect daily spend per service (`ECS`, `RDS`, `ELB`, `EC2-Other`/NAT Gateway).
2. Open **Budgets → Create budget → Customize (advanced) → Cost budget**:
   * Name: `pulsefit-monthly-budget`.
   * Set a monthly threshold (e.g., **`$10.00`**) with an **Alert threshold** at `80%` of actual spend sent to your email.

![AWS Budgets Alert Configuration](/images/5-Workshop/5.6-Edge-Monitoring/aws-budgets.png)

---

#### 5. End-to-End System Verification

Replace `<ENDPOINT>` below with your **ALB DNS Name** or **Route 53 domain**:

##### 5.1. Health Check & REST API
```powershell
curl http://<ENDPOINT>/actuator/health
```
Expected response:
```json
{"status":"UP"}
```

##### 5.2. Web Admin (Thymeleaf) & Swagger UI
Open in your browser:
* **Web Admin Portal**: [http://pulsefit-alb-607758148.ap-southeast-2.elb.amazonaws.com/login](http://pulsefit-alb-607758148.ap-southeast-2.elb.amazonaws.com/login) *(test admin/receptionist login, member management, and dynamic QR check-in)*.
* **Swagger UI**: [http://pulsefit-alb-607758148.ap-southeast-2.elb.amazonaws.com/swagger-ui.html](http://pulsefit-alb-607758148.ap-southeast-2.elb.amazonaws.com/swagger-ui.html) *(verify REST API v1 documentation)*.

##### 5.3. Connect the Flutter Mobile App (`mobile-app`) to AWS
From `mobile-app/` on your workstation, pass the AWS endpoint via `--dart-define`:

```powershell
cd mobile-app
flutter pub get
flutter run --dart-define=API_BASE_URL=http://<ENDPOINT>
```
Verify key end-to-end workflows: JWT login (Member/PT), 30-second dynamic QR code generation, PT session booking, and the Gemini AI fitness chatbot.

##### 5.4. Verify AWS WAF Blocking Behavior
Send a simulated SQL Injection payload:

```powershell
curl -i "http://<ENDPOINT>/api/v1/auth/login?username=admin'%20OR%20'1'='1"
```
AWS WAF blocks the request at the edge and returns **`HTTP/1.1 403 Forbidden`**.

![End-to-End Verification of Web Admin, Mobile App, and WAF](/images/5-Workshop/5.6-Edge-Monitoring/e2e-verification.png)