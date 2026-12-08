# AWS Healthcare Cloud Security & Hybrid Architecture

A multi-region, fault-tolerant AWS cloud architecture and migration strategy designed for **CloudFusion Healthcare Analytics Ltd (CHA)**—modernizing a single-site 220-VM on-premises healthcare environment to support **100,000+ concurrent users**, **99.99% availability**, **GDPR-aligned security**, and **81.9% infrastructure cost reduction** ($5,036.10/month vs. ~$27,800/month on-premises baseline).

## Architecture Diagrams

### 1. Multi-Region Primary (Mumbai) & Warm-Standby DR (UAE) Architecture
![Main AWS Multi-Region Architecture](Architecture.png)

### 2. Hybrid Connectivity & Hospital Edge IoT Integration
![Hybrid Connectivity and Edge Architecture](Hybrid.png)

---

## Key Architectural Pillars

### 1. Multi-Region High Availability & Disaster Recovery
- **Primary Region (`ap-south-1` — Mumbai):** Multi-AZ VPC isolating public subnets (ALB, NAT Gateways) from private application subnets (Amazon ECS on AWS Fargate, ARM64) and private database subnets (Amazon Aurora MySQL Writer/Reader).
- **Warm-Standby DR Region (`me-central-1` — UAE):** Minimal standby ECS Fargate capacity, Application Load Balancer, Aurora MySQL Global Database cross-region replica, and S3 Cross-Region Replication (CRR).
- **Automated Failover:** Amazon Route 53 health checks monitor primary endpoints and redirect traffic to UAE upon regional failure while Fargate capacity scales out.

### 2. Defense-in-Depth Security & Governance
- **Perimeter Protection:** Route 53, Amazon CloudFront, **AWS WAF** (Managed Rules + rate limiting), and **AWS Shield** against DDoS and Layer-7 attacks.
- **Network Isolation:** Multi-AZ public/private subnets, stateful **Security Groups** (`SG-ALB` $\rightarrow$ `SG-ECS` $\rightarrow$ `SG-Aurora`), and stateless **Network ACLs**.
- **Identity & Encryption:** Least-privilege **IAM** roles (`IAMPolicyExample.json`), MFA for administrators, TLS 1.2+ in transit, and Customer-Managed **AWS KMS** keys at rest.
- **Auditing & Observability:** **AWS CloudTrail**, **AWS Config**, **AWS Security Hub**, **Amazon CloudWatch**, **AWS X-Ray** distributed tracing, and **AWS Backup**.

### 3. Hybrid Connectivity & Edge IoT Pipeline
- **On-Premises & Hospital Branches:** Dedicated private link via **AWS Direct Connect** (Transit VIF + Direct Connect Gateway) backed by redundant IPsec **Site-to-Site VPN** tunnels terminating on **AWS Transit Gateway**, with **Route 53 Resolver** inbound/outbound endpoints for hybrid DNS.
- **Wearable Telemetry Pipeline:** Medical wearables $\rightarrow$ Hospital Edge Gateway (**AWS IoT Greengrass** local filtering/buffering) $\rightarrow$ **AWS IoT Core** (MQTT over TLS + X.509 certificates) $\rightarrow$ **Amazon SQS** $\rightarrow$ **AWS Lambda** $\rightarrow$ **Amazon DynamoDB** & **S3 Data Lake** (cataloged with **AWS Glue**, queried via **Amazon Athena**, and analyzed with **Amazon SageMaker**).

### 4. Phased Migration & Infrastructure-as-Code
- **Zero/Low-Downtime Migration:** Phased 6-wave rollout using **AWS DMS** (initial full load + Change Data Capture) for SQL Server/MySQL-to-Aurora migration with pre-cutover checksum validation and DNS rollback runbooks.
- **IaC Starter:** Repeatable VPC/ALB/ECS provisioning defined via **AWS CloudFormation** (`Samplecode.yaml`).

---

## Cost Estimation Summary (AWS Pricing Calculator)

| Domain | Key Services | Estimated Monthly Cost (USD) |
| :--- | :--- | ---: |
| **Compute & Serverless** | ECS Fargate (Mumbai + UAE DR), AWS Lambda | $1,512.77 |
| **Databases & Storage** | Aurora MySQL (Mumbai + UAE), DynamoDB, S3 (CRR) | $1,223.83 |
| **Networking & Edge** | CloudFront, API Gateway, VPC/NAT Gateways, ALBs, Route 53 | $888.03 |
| **IoT, Messaging & Analytics** | SQS, SNS, AWS IoT Core, SageMaker, Glue, Athena | $641.64 |
| **Security, Backup & Ops** | AWS Backup, WAF, CloudWatch, Config, Security Hub, KMS, X-Ray | $769.83 |
| **Total Estimated AWS Cost** | **Primary + Warm-Standby DR** | **$5,036.10 / mo ($60,433.20 / yr)** |

*(Further post-deployment savings identified via Compute Savings Plans for steady-state Fargate tasks, Fargate Spot for non-production environments, and S3 Lifecycle policies.)*

---

## Repository Contents
- `Architecture.png & Hybrid.png` — High-resolution multi-region and hybrid connectivity architecture diagrams.
- `Samplecode.yaml` — Sample AWS CloudFormation template for ECS cluster, ALB, and Security Groups.
- `IAMPolicyExample.json` — Least-privilege IAM policy scoping DynamoDB, SQS, and S3 access.

## Author
**Sashmitha Jayaseelan**  
GitHub: [github.com/Sashmitha2](https://github.com/Sashmitha2)
