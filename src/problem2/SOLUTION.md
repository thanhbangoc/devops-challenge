# Architect Over View
![Architect](./images/99Tech.jpg)

## 1.Architect
The proposed architecture follows a multi-tier, multi-AZ design within a dedicated AWS
environment. All components are isolated within a Virtual Private Cloud (VPC) with strict
network segmentation enforced via Security Groups and Network ACLs.
Architecture Principles:
- Defense in Depth: Multiple layers of security controls at network, application, and data tiers
- Least Privilege: IAM roles grant only minimum necessary permissions
- Encryption Everywhere: All data encrypted at rest (AES-256) and in transit (TLS 1.2+)
- High Availability: Multi-AZ deployment across at least 2 Availability Zones
- Immutable Infrastructure: Infrastructure managed as code via AWS CloudFormation /Terraform

## 2.Network Architecture
A dedicated VPC (Virtual Private Cloud) will be created with the following subnet structure:

| Subnet Tier | Purpose |
| :--- | :---: |
| Public Subnet (AZ-1a) | ALB, NAT Gateway, Bastion Host, VPN |
| Public Subnet (AZ-1b) | ALB (standby), NAT Gateway (standby) |
| Private App Subnet (AZ-1a) | App Servers, EKS |
| Private App Subnet (AZ-1b) | App Servers, EKS |
| Private Data Subnet (AZ-1a)| RDS, Redis, Kafka |
| Private Data Subnet (AZ-1b)| Data standby |

## 3.RDS Server – Amazon RDS for Postgres Server
Providing a
fully managed database service with built-in High Availability.

| Feature | Configuration |
| :--- | :---: |
| Service | Amazon RDS for Postgres (Multi-AZ) |
| Instance Type | Depends on budget of Business team. Maybe m6i.xlarge |
| Storage | GP3 SSD – 500 GB, auto-scaling enabled |
| Encryption | AWS KMS-managed encryption at rest |
| Backup | Automated daily backups, 35-day retention |
| Replication | Synchronous Multi-AZ standby in second AZ |
| Read Replicas | 1 Primary and 2 Replicas |

## 4. Application Servers – Amazon EKS
Applications will be containerized and orchestrated via Amazon EKS, providing a unified
Kubernetes control plane with enterprise-grade security, scalability compliance

| EKS Component | Configuration |
| :--- | :---: |
| EKS Cluster | Managed control plane – AWS handles API server, etcd, scheduler HA |
| Node Groups | Managed Node Groups using EC2 across 3 Availability Zones |
| Applications | Kubernetes Deployment – 3 replicas min, (separate namespace with system and monitoring) |
| Container Runtime | Containerd base on EKS-optimized Amazon Linux 2023 AMI |
| Ingress Controller | AWS Load Balancer Controller – provisions ALB per Ingress resource |
| Image Registry | Amazon ECR (private, KMS-encrypted, vulnerability scanning on push) |
| Node Access | No SSH – SSM Session Manager only; IMDSv2 enforced on all nodes |

## 5. Storage – Amazon S3
All sensitive medical files (images, documents, scanned records) will be stored in
Amazon S3 with the following configuration:

| Feature | Configuration |
| :--- | :---: |
| Bucket Policy | Private only – block all public access enabled |
| Encryption | KMS using AWS KMS |
| Versioning | Enabled – preserves all historical file versions |
| Lifecycle Policy | Standard → S3-IA (90 days) → Glacier (365 days) |
| Replication | Cross-Region Replication (CRR) to DR region |
| Access Logging | S3 Server Access Logs → CloudTrail |

## 6. SECURITY AND HIPAA COMPLIANCE
### 6.1 Security Services
#### 6.1.1 AWS Key Management Service (KMS) – Encryption
- All PHI data encrypted at rest using AES-256 via KMS Customer Managed Keys (CMKs)
- Separate CMKs per data classification: patient records, billing data, medical images
- Key rotation enabled automatically every 365 days
- CloudTrail logs every KMS API call for HIPAA audit requirements
- KMS integrated natively with RDS, S3, EBS, EFS, and CloudWatch Logs

#### 6.1.2 AWS Identity and Access Management (IAM) – Access Control
- Role-based access control (RBAC) with principle of least privilege
- IAM Roles for EC2 instances and Lambda functions (no hardcoded credentials)
- Multi-Factor Authentication (MFA) mandatory for all IAM users and root account
- IAM Access Analyzer continuously monitors for over-permissive policies
- Service Control Policies (SCPs) via AWS Organizations to enforce guardrails
- Regular access reviews via AWS IAM Access Advisor

#### 6.1.3 AWS Shield + AWS WAF – DDoS & Application Protection
- AWS Shield Standard: automatic DDoS protection at no extra cost for all AWS services
- AWS Shield Advanced: enhanced DDoS protection for ALB, Route 53, CloudFront
- AWS WAF deployed on Application Load Balancer with HIPAA-aligned rule sets
- WAF rules block OWASP Top 10 vulnerabilities (SQL injection, XSS, etc.)
- AWS WAF Bot Control prevents automated scraping of patient data
- Real-time attack visibility via AWS Shield Response Team (SRT) with Advanced

### 6.2 Network Security Architecture
All database and application servers reside in private subnets with no direct internet access.
Outbound internet traffic is routed through NAT Gateways. S3, KMS, and other AWS services
are accessed via VPC Endpoints to keep traffic off the public internet.

## 7. Event Bus
- Amazon MSK (Managed Kafka) handles order events because it provides: message ordering per partition (guaranteeing order book consistency), replay on consumer crash, and high throughput (> 100k msg/s). Alternatives: Amazon Kinesis — more AWS-native but partition limits (1MB/s/shard) make it hard to scale; RabbitMQ — lacks replay capability.
- Amazon SQS handles async tasks (email notifications, report generation, settlement) where at-least-once delivery is sufficient and simplicity is preferred over Kafka.

## 8.SCALABILITY
### 8.1 Auto Scaling Strategy
The architecture is designed to scale horizontally and vertically to accommodate future patient
volume growth without manual intervention.

| Component | Scaling Mechanism |
| :--- | :---: |
| Applications | Auto scaling with HPA, Kapenter base on CPU/ Memory |
| RDS | Vertical scaling via instance class change; Read Replicas for read scaling |
| S3 Storage | Unlimited storage – scales automatically; no capacity planning required |
| ALB | AWS-managed – scales automatically to handle any traffic volume |
| ElastiCache Redis | Cluster mode with automatic sharding for session/cache scaling |

### 8.2 Performance Optimization
- Amazon ElastiCache (Redis): In-memory caching for frequently accessed patient
scheduling data reduces RDS load by up to 70%
- Amazon CloudFront: CDN for static assets (scheduling portal UI) with HIPAA-eligible
configuration
- RDS Performance Insights: Real-time database performance monitoring and query
optimization recommendations
- Amazon CloudWatch: Custom dashboards, alarms, and automated runbooks for
operational excellence
- Observability: Tracing response time with some tool for observability like: Newrelic, Datatog, Signoz, Skywalking,... and send alerts when slow response.
- Alerts centralize: Opsgenie, PagerDuty with oncall schedule and escalation