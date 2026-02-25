# 📚 AWS Certified Cloud Practitioner (CLF-C02) — Flashcard Study Guide

> **Exam:** CLF-C02 | **Level:** Foundational | **Format:** 65 questions, 90 min, 700/1000 to pass
> **Domains:** Cloud Concepts (24%), Security & Compliance (30%), Cloud Technology & Services (34%), Billing, Pricing & Support (12%)

---

## ☁️ Section 3: Cloud Computing Fundamentals

### ☁️ What is Cloud Computing?
- **Definition:** On-demand delivery of IT resources (compute, storage, networking, databases) over the Internet with **pay-as-you-go** pricing.
- Eliminates the need to buy/manage physical data centers and servers.

### ✅ 5 Characteristics of Cloud Computing
| # | Characteristic |
|---|----------------|
| 1 | On-demand self-service |
| 2 | Broad network access |
| 3 | Multi-tenancy & resource pooling |
| 4 | Rapid elasticity & scalability |
| 5 | Measured service (pay for what you use) |

### 🏢 3 Cloud Deployment Models
| Model | Description |
|-------|-------------|
| **Public Cloud** | Resources owned & operated by a provider (AWS, Azure, GCP) delivered over the Internet |
| **Private Cloud** | Cloud infrastructure used exclusively by one organization (e.g., on-premises with virtualization) |
| **Hybrid Cloud** | Combination of public + private; keep some servers on-premises and extend to the cloud |

### 📐 3 Types of Cloud Computing (Service Models)
| Model | You Manage | Provider Manages | Examples (AWS Services) | Examples (Other Companies) |
|-------|-----------|-----------------|------------------------|---------------------------|
| **IaaS** (Infrastructure as a Service) | OS, apps, data | Networking, storage, servers, virtualization | EC2, VPC, EBS, EFS | Azure VMs, Google Compute Engine, DigitalOcean |
| **PaaS** (Platform as a Service) | Apps, data | Everything else | Elastic Beanstalk, RDS, Lambda, Fargate | Heroku, Google App Engine, Azure App Service |
| **SaaS** (Software as a Service) | Nothing (just use it) | Everything | Amazon WorkSpaces, Amazon Chime, QuickSight, Amazon Connect | Gmail, Dropbox, Zoom, Salesforce, Microsoft 365 |

### 🌎 AWS Global Infrastructure
- **Regions** → Geographic areas (e.g., us-east-1). Each has **2+ Availability Zones**.
- **Availability Zones (AZs)** → One or more discrete data centers with redundant power, networking. Isolated from each other.
- **Edge Locations** → Endpoints for caching content closer to users (used by CloudFront). **More edge locations than regions.**
- **How to choose a region:** Compliance, proximity to users, service availability, pricing.

### 🤝 Shared Responsibility Model (HIGH-FREQUENCY EXAM TOPIC)
| AWS Responsibility ("Security **OF** the Cloud") | Customer Responsibility ("Security **IN** the Cloud") |
|--------------------------------------------------|------------------------------------------------------|
| Physical security of data centers | Customer data & encryption |
| Hardware, software, networking infrastructure | IAM (users, groups, roles, policies) |
| Managed services patching | OS patching & configuration (on EC2) |
| Global infrastructure (Regions, AZs, Edge) | Firewall & network configuration (Security Groups, NACLs) |
| Hypervisor | Application security |

---

## 🔐 Section 4: IAM — Identity and Access Management

### 👁️ IAM Overview
- **Global service** (not region-scoped).
- **Root account** → Created by default. **Never use for daily tasks.** Use only for account-level tasks.
- **Users** → Represent people in your organization. One user = one person.
- **Groups** → Contain users only (not other groups). A user can belong to multiple groups.
- **Policies** → JSON documents that define permissions (Allow/Deny actions on resources).

### 📜 IAM Policies
- **Inline Policy** → Attached directly to a single user.
- **Managed Policy** → Can be attached to multiple users/groups/roles (AWS-managed or customer-managed).
- **Policy Structure:** Version, Statement (Effect, Action, Resource, Condition).
- **Least Privilege Principle** → Give only the permissions a user needs.

### 🔑 IAM MFA (Multi-Factor Authentication)
- Password + MFA device = strong security.
- MFA devices: Virtual MFA (Google Authenticator, Authy), Universal 2nd Factor (U2F) security key, Hardware key fob.
- **Always enable MFA for the root account.**

### 🔌 AWS Access Methods
| Method | How |
|--------|-----|
| **AWS Management Console** | Browser, protected by password + MFA |
| **AWS CLI** | Terminal/command line, protected by access keys |
| **AWS SDK** | Code/programmatic access, protected by access keys |

- **Access Keys** = Access Key ID (like username) + Secret Access Key (like password). **Never share them.**

### 💻 AWS CloudShell
- Browser-based shell in the AWS Console. Free. Pre-authenticated with your credentials. Not available in all regions.

### 🎭 IAM Roles
- Assigned to **AWS services** (not users). E.g., an EC2 instance that needs to access S3.
- Common roles: EC2 Instance Role, Lambda Function Role, CloudFormation Role.

### 🔧 IAM Security Tools
| Tool | Scope |
|------|-------|
| **IAM Credentials Report** | Account-level. Lists all users and status of their credentials. |
| **IAM Access Advisor** | User-level. Shows permissions granted and when last accessed. Helps refine least privilege. |

### ⭐ IAM Best Practices
- Don't use root account except for setup.
- One physical user = one AWS user.
- Assign users to groups, assign policies to groups.
- Use strong password policy + enforce MFA.
- Use Roles for AWS services.
- Use Access Keys for CLI/SDK.
- Audit with Credentials Report & Access Advisor.
- **Never share IAM users or access keys.**

---

## 🖥️ Section 5: EC2 — Elastic Compute Cloud

### 📋 EC2 Overview
- **IaaS** — Rent virtual machines (instances) in the cloud.
- You choose: OS (Linux, Windows, Mac), CPU, RAM, storage, network, firewall rules, bootstrap script.
- **EC2 User Data** → Script that runs **once** at instance first start (bootstrap). Used to install software, download files, etc.

### 🏷️ EC2 Instance Types
| Type | Optimized For | Use Case Example |
|------|--------------|-----------------|
| **General Purpose (t, m)** | Balanced compute, memory, networking | Web servers, code repositories |
| **Compute Optimized (c)** | High-performance processors | Batch processing, ML, gaming servers |
| **Memory Optimized (r, x, z)** | Large datasets in memory | In-memory databases, real-time big data |
| **Storage Optimized (i, d, h)** | High sequential read/write to local storage | Data warehousing, distributed file systems |
| **Accelerated Computing (p, g)** | GPU-based | Machine learning training, graphics |

- **Naming:** e.g., `m5.2xlarge` → m = instance class, 5 = generation, 2xlarge = size.

### 🔥 Security Groups
- **Virtual firewall** for EC2 instances. Control **inbound** and **outbound** traffic.
- Security Groups only contain **ALLOW** rules. Everything is **denied by default** (inbound). All outbound is **allowed by default**.
- Can reference by IP or by other Security Groups.
- **Stateful** — if traffic is allowed in, the response is automatically allowed out.
- Operate at the **instance level**.

### 🚪 Classic Ports to Know
| Port | Protocol | Use |
|------|----------|-----|
| 22 | SSH | Log into Linux |
| 21 | FTP | File Transfer |
| 22 | SFTP | Secure File Transfer (over SSH) |
| 80 | HTTP | Unsecured web |
| 443 | HTTPS | Secured web |
| 3389 | RDP | Remote Desktop (Windows) |

### 🔌 SSH / EC2 Instance Connect
- SSH from terminal (Linux/Mac/Windows 10+) or PuTTY (older Windows).
- **EC2 Instance Connect** → Browser-based SSH. No keys needed. Works with Amazon Linux 2.

### 💳 EC2 Purchasing Options (HIGH-FREQUENCY EXAM TOPIC)
| Option | Discount | Commitment | Use Case |
|--------|----------|-----------|----------|
| **On-Demand** | None (full price) | None | Short, unpredictable workloads |
| **Reserved Instances (1 or 3 yr)** | Up to 72% | 1 or 3 years | Steady-state usage (databases, web servers) |
| **Convertible Reserved** | Up to 66% | 1 or 3 years | Flexible instance types |
| **Savings Plans (1 or 3 yr)** | Up to 72% | Commit to $/hr usage | Flexible across instance families, regions, OS |
| **Spot Instances** | Up to 90% | None (can be interrupted) | Fault-tolerant: batch jobs, data analysis, image processing |
| **Dedicated Hosts** | Full price (or reserved) | 1 or 3 years | Compliance/licensing (bring your own license) |
| **Dedicated Instances** | Higher price | None | Hardware not shared with other accounts |
| **Capacity Reservations** | Full price | None | Reserve capacity in a specific AZ |

> **Analogy:** On-Demand = hotel. Reserved = lease. Spot = last-minute hotel deal (can be kicked out). Dedicated Host = rent the entire building.

---

## 💾 Section 6: EC2 Instance Storage

### 📀 EBS — Elastic Block Store
- **Network-attached** storage (like a virtual USB stick). Persists after instance termination (if configured).
- **Bound to a specific AZ.** To move → create a **snapshot** → restore in another AZ.
- One EBS volume can be attached to one EC2 instance at a time (except io1/io2 with Multi-Attach).
- **Delete on Termination** → Root volume: ON by default. Additional volumes: OFF by default.

### 📸 EBS Snapshots
- Backup of an EBS volume at a point in time. Stored in S3 (AWS-managed).
- Can copy snapshots across AZs or Regions.
- **EBS Snapshot Archive** → Move to cheaper tier (75% cheaper), 24-72 hrs to restore.
- **Recycle Bin** → Protect against accidental deletion. Set retention rules (1 day to 1 year).

### 🖼️ AMI — Amazon Machine Image
- **Customized EC2 image** → Pre-packaged OS + software + configuration.
- **Region-specific** (can be copied across regions).
- Types: Public (AWS-provided), Your own (custom), AWS Marketplace AMI.
- Faster boot because software is pre-packaged.

### 🏗️ EC2 Image Builder
- **Automates** the creation, testing, and distribution of AMIs. Free service (pay for underlying resources).
- Can run on a schedule (weekly, on updates, etc.).

### ⚡ EC2 Instance Store
- **High-performance hardware disk** physically attached to the host.
- **Ephemeral** — data is lost if instance is stopped/terminated.
- Use for: buffer, cache, temporary content. Not for long-term storage.

### 📂 EFS — Elastic File System
- **Managed NFS (Network File System).** Can be mounted on **many EC2 instances across AZs**.
- **Linux only** (POSIX file system).
- **Pay per use** (no capacity planning). Scales automatically.
- More expensive than EBS, but shared access.
- **EFS Infrequent Access (EFS-IA)** → Cost-optimized for infrequently accessed files (up to 92% cheaper).

### 📁 Amazon FSx
| Service | File System | Use Case |
|---------|------------|----------|
| **FSx for Windows File Server** | SMB protocol, Windows NTFS | Windows-based applications |
| **FSx for Lustre** | High-performance computing | Machine learning, analytics, HPC |

### 📊 Storage Comparison Summary
| | EBS | EFS | Instance Store |
|---|-----|-----|----------------|
| Scope | Single AZ | Multi-AZ | Single host |
| Persistence | Yes | Yes | No (ephemeral) |
| Shared | No (usually) | Yes (many instances) | No |
| OS | Any | Linux only | Any |

---

## ⚖️ Section 7: ELB & ASG — Elastic Load Balancing & Auto Scaling Groups

### 📈 Scalability & High Availability
| Concept | Definition |
|---------|-----------|
| **Vertical Scaling** (scale up/down) | Increase/decrease instance size (e.g., t2.micro → t2.large) |
| **Horizontal Scaling** (scale out/in) | Increase/decrease the number of instances |
| **High Availability** | Run in at least 2 AZs to survive data center failure |
| **Elasticity** | Auto-scale based on demand (scale out when needed, scale in when not) |
| **Agility** | Quickly provision resources (minutes instead of weeks) |

### ⚖️ Elastic Load Balancer (ELB)
- **Managed** load balancer by AWS. Distributes traffic across multiple instances.
- Health checks → Routes traffic only to healthy instances.

| Type | Layer | Protocol | Use Case |
|------|-------|----------|----------|
| **Application LB (ALB)** | Layer 7 | HTTP/HTTPS/gRPC | Web apps, microservices, containers |
| **Network LB (NLB)** | Layer 4 | TCP/UDP | Ultra-high performance, low latency |
| **Gateway LB (GWLB)** | Layer 3 | IP | 3rd-party virtual appliances (firewalls, IDS) |

### 📈 Auto Scaling Group (ASG)
- Automatically **add or remove** EC2 instances based on demand.
- Set **minimum**, **desired**, and **maximum** capacity.
- Works with ELB to register/deregister instances.
- **Free** (you only pay for the EC2 instances).
- Replaces unhealthy instances automatically.

### 🎯 ASG Scaling Strategies
| Strategy | Description |
|----------|-------------|
| **Manual Scaling** | You update the desired capacity manually |
| **Dynamic Scaling — Simple/Step** | React to CloudWatch alarms (e.g., CPU > 70% → add 2 instances) |
| **Dynamic Scaling — Target Tracking** | Keep a metric at a target (e.g., average CPU at 40%) |
| **Scheduled Scaling** | Scale based on known patterns (e.g., scale up at 5 PM on Fridays) |
| **Predictive Scaling** | Uses ML to forecast traffic and schedules scaling ahead of time |

---

## 🪣 Section 8: Amazon S3

### 📋 S3 Overview
- **Object storage** service. Infinitely scalable. Stores files (objects) in **buckets**.
- **Bucket names must be globally unique** (across all AWS accounts).
- Objects have a **key** (full path), **value** (content), **metadata**, and optional **version ID**.
- **Max object size: 5 TB.** Use **multi-part upload** for files > 5 GB.
- **Universal namespace** — not region-specific naming, but buckets are created in a specific region.

### 🔒 S3 Security
- **Bucket Policies** → JSON-based. Control access at the bucket level. Can grant public access or cross-account access.
- **IAM Policies** → Control which API calls are allowed for a specific IAM user/role.
- **Access Control Lists (ACLs)** → Object-level or bucket-level. Less common.
- **Block Public Access** → Account-level setting to prevent public access. Enabled by default.
- Encryption → Objects can be encrypted at rest.

### 🌐 S3 Static Website Hosting
- Host a static website (HTML, CSS, JS) directly from an S3 bucket.
- URL format: `http://<bucket-name>.s3-website-<region>.amazonaws.com`
- Must enable public access + bucket policy.

### 🔄 S3 Versioning
- Enabled at the **bucket level**. Protects against unintended deletes and allows rollback.
- Any file not versioned prior to enabling will have version "null."
- Deleting a versioned object adds a **delete marker** (file can be restored).

### 📞 S3 Replication
| Type | Description |
|------|-------------|
| **CRR (Cross-Region Replication)** | Replicate to a bucket in a different region. Use for compliance, lower latency. |
| **SRR (Same-Region Replication)** | Replicate within the same region. Use for log aggregation, live replication between accounts. |
- Versioning must be enabled on both source and destination.

### 🏷️ S3 Storage Classes (EXAM FAVORITE)
| Class | Availability | Min Duration | Use Case |
|-------|-------------|-------------|----------|
| **S3 Standard** | 99.99% | None | Frequently accessed data |
| **S3 Standard-IA** | 99.9% | 30 days | Infrequent access, rapid retrieval |
| **S3 One Zone-IA** | 99.5% (1 AZ) | 30 days | Secondary backups, re-creatable data |
| **S3 Glacier Instant Retrieval** | 99.9% | 90 days | Archive with millisecond retrieval |
| **S3 Glacier Flexible Retrieval** | 99.9% | 90 days | Archive: Expedited (1-5 min), Standard (3-5 hr), Bulk (5-12 hr) |
| **S3 Glacier Deep Archive** | 99.9% | 180 days | Cheapest. Standard (12 hr), Bulk (48 hr) retrieval |
| **S3 Intelligent-Tiering** | 99.9% | None | Auto-moves objects between tiers based on access patterns. Small monitoring fee. |
| **S3 Express One Zone** | Single AZ | None | Ultra-low latency (single-digit ms). For ML, analytics. |

- **Lifecycle Rules** → Automate transitions between storage classes.

### 🔐 S3 Encryption
- **Server-Side Encryption (SSE)** → Always ON by default for new objects.
- Types: SSE-S3 (AWS-managed keys), SSE-KMS (KMS keys), SSE-C (customer-provided keys).
- **Client-Side Encryption** → You encrypt before uploading.

### 🔍 IAM Access Analyzer for S3
- Monitors which S3 buckets are publicly accessible or shared with other AWS accounts.

### ❄️ AWS Snow Family (Offline Data Transfer)
| Device | Storage | Use Case |
|--------|---------|----------|
| **Snowcone** | 8 TB HDD / 14 TB SSD | Small, portable. Edge computing + data transfer. |
| **Snowball Edge Storage Optimized** | 80 TB | Large data migrations (TB to PB scale) |
| **Snowball Edge Compute Optimized** | 42 TB | Edge computing with optional GPU |
| **Snowmobile** | 100 PB | Exabyte-scale transfer (a literal truck!) |

- Use when network transfer would take > 1 week.
- **OpsHub** → GUI software to manage Snow devices.

### 🌉 Storage Gateway
- **Hybrid cloud storage** — Bridge between on-premises data and AWS cloud storage.
- Types: S3 File Gateway, FSx File Gateway, Volume Gateway, Tape Gateway.
- Use case: On-prem apps need seamless access to cloud storage.

---

## 🗄️ Section 9: Databases & Analytics

### 📊 Database Types
| Type | Service(s) |
|------|-----------|
| Relational (SQL) | RDS, Aurora |
| NoSQL (Key-Value) | DynamoDB |
| In-Memory Cache | ElastiCache |
| Document | DocumentDB |
| Graph | Neptune |
| Time-Series | Timestream |
| Ledger / Blockchain | Managed Blockchain (QLDB retired) |
| Data Warehouse | Redshift |

### 🗃️ RDS — Relational Database Service
- **Managed** SQL database. Supports: PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, **Aurora**.
- AWS handles: provisioning, patching, backups, Multi-AZ, read replicas, scaling.
- **You CANNOT SSH into RDS instances.**

### 🚀 RDS Deployments
| Deployment | Purpose |
|-----------|---------|
| **Read Replicas** | Scale read workloads. Up to 15 replicas. |
| **Multi-AZ** | High Availability (failover). Standby in another AZ. Not for scaling reads. |
| **Multi-Region** | Disaster recovery + local performance. Read replicas in other regions. |

### ✨ Amazon Aurora
- **AWS proprietary** database. Compatible with MySQL and PostgreSQL.
- **5x faster** than MySQL, **3x faster** than PostgreSQL on RDS.
- Auto-scales storage (10 GB → 128 TB). 6 copies across 3 AZs.
- **~20% more expensive** than RDS but more efficient.
- **Aurora Serverless** → Auto-scales compute. Pay per second. Good for unpredictable workloads.

### ⚡ ElastiCache
- **Managed in-memory** cache (Redis or Memcached).
- Reduces load on databases for read-intensive workloads. **Sub-millisecond latency.**

### ⚡ DynamoDB (EXAM FAVORITE)
- **Fully managed, serverless NoSQL** database. Key-value & document.
- **Single-digit millisecond** latency at any scale.
- Auto-scales. **Millions of requests/sec, trillions of rows, TBs of storage.**
- **DynamoDB Global Tables** → Multi-region, active-active replication. Low-latency access globally.
- **DynamoDB Accelerator (DAX)** → In-memory cache specifically for DynamoDB. **Microsecond** latency.

### 📊 Redshift
- **Data warehouse** (OLAP — Online Analytical Processing). Based on PostgreSQL.
- For **analytics and BI queries**, not transaction processing.
- Columnar storage. Massively parallel query execution (MPP).
- Load data once, run complex queries. Integrates with BI tools (QuickSight, Tableau).
- **Redshift Serverless** → No cluster management needed.

### 🔬 EMR — Elastic MapReduce
- **Managed Hadoop clusters** (big data). Supports Spark, HBase, Presto, Flink.
- Use for data processing, ML, web indexing, big data.
- Made of hundreds of EC2 instances. Auto-scaling.

### 🔍 Athena
- **Serverless** query service. Analyze data in **S3 using SQL**.
- Pay per query ($5/TB scanned). Built on Presto.
- Use with: CSV, JSON, Parquet, ORC.
- Use case: BI, analytics, reports, query CloudTrail/VPC Flow Logs/ELB logs.

### 📈 QuickSight
- **Serverless, ML-powered BI visualization** service.
- Creates dashboards. Connects to RDS, Aurora, Athena, Redshift, S3, etc.

### 📄 DocumentDB
- **AWS implementation of MongoDB** (NoSQL document DB). Fully managed.
- Auto-scales storage. Highly available with replication across 3 AZs.

### 🔗 Neptune
- Fully managed **graph database**.
- Use for: social networks, knowledge graphs, fraud detection, recommendation engines.
- Highly available across 3 AZs with up to 15 read replicas.

### ⏱️ Timestream
- Fully managed, serverless **time-series** database.
- For IoT apps, operational metrics, real-time analytics. Auto-scales.

### ⛓️ Managed Blockchain
- Join or create **public or private blockchain** networks (Hyperledger Fabric, Ethereum).

### 🧩 Glue
- **Managed ETL (Extract, Transform, Load)** service. Serverless.
- Prepares and transforms data for analytics.
- **Glue Data Catalog** → Central metadata repository. Used by Athena, Redshift, EMR.

### 🚚 DMS — Database Migration Service
- Migrate databases to AWS. Source DB stays available during migration.
- **Homogeneous** (same engine) or **Heterogeneous** (different engines — use **Schema Conversion Tool** first).

---

## ⚙️ Section 10: Other Compute Services

### 🐳 Docker & Containers on AWS
| Service | Description |
|---------|-------------|
| **ECS (Elastic Container Service)** | Run Docker containers on EC2 instances (you manage the infrastructure) |
| **Fargate** | Run Docker containers **serverless** (AWS manages infrastructure). No EC2 to manage. |
| **ECR (Elastic Container Registry)** | Private Docker image repository on AWS |
| **EKS (Elastic Kubernetes Service)** | Managed Kubernetes. Open-source. Can run on EC2 or Fargate. |

### ⚡ Lambda (EXAM FAVORITE)
- **Serverless compute** — Run code without provisioning servers.
- **Event-driven** — Runs in response to triggers (API Gateway, S3, DynamoDB, etc.).
- Pay per **request + compute time** (in 1 ms increments).
- **Free tier:** 1 million requests + 400,000 GB-sec per month.
- Max execution time: **15 minutes**. Auto-scales.
- Supports: Python, Node.js, Java, C#, Go, Ruby, custom runtimes.

### 🚪 API Gateway
- **Serverless** fully managed API service. Create REST and WebSocket APIs.
- Acts as a front door for Lambda functions. Supports throttling, caching, authentication.

### 📦 Batch
- **Fully managed batch processing** at any scale.
- Runs on EC2 or Spot Instances (managed by AWS).
- Unlike Lambda: no time limit, any runtime, relies on EBS/instance storage.

### 💡 Lightsail
- **Simplified cloud** — Virtual servers, storage, databases, networking at low, predictable price.
- For people with **little cloud experience**. Web apps, simple websites, dev/test environments.
- **Not on the main AWS console** — has its own simpler console.

---

## 🚀 Section 11: Deployments & Managing Infrastructure at Scale

### 📝 CloudFormation (EXAM FAVORITE)
- **Infrastructure as Code (IaC).** Define AWS resources in **JSON/YAML templates**.
- Declarative — you describe WHAT you want, CloudFormation figures out HOW.
- Free (pay for resources created). Supports almost all AWS resources.
- Benefits: version control, repeatable, automated, diagram of infrastructure.

### 💻 CDK — Cloud Development Kit
- Define infrastructure using **familiar programming languages** (Python, TypeScript, Java, etc.).
- Code is compiled into CloudFormation templates.

### 🌱 Elastic Beanstalk
- **PaaS** — Deploy applications without worrying about infrastructure.
- Manages EC2, ASG, ELB, RDS, etc. automatically. You just upload code.
- **Developer-centric view**. Free (pay for underlying resources).
- Supports: Java, .NET, Node.js, Python, Ruby, Go, Docker.
- Health monitoring dashboard included.
- Full control of underlying resources if needed.

### 🚀 CodeDeploy
- **Automate code deployments** to EC2 instances or on-premises servers.
- Works with any server (not Beanstalk-specific). **Hybrid service** (cloud + on-prem).

### 📂 CodeCommit (Deprecated — migrated to 3rd party)
- **AWS-managed Git repository** (similar to GitHub). Private, scalable.
- *Note: AWS announced migration toward third-party Git solutions.*

### 🔨 CodeBuild
- **Managed build service.** Compiles code, runs tests, produces artifacts.
- Serverless. Scales automatically. Pay per build time.

### 🔄 CodePipeline
- **Managed CI/CD pipeline.** Orchestrates code → build → test → deploy.
- Integrates with CodeCommit/GitHub, CodeBuild, CodeDeploy, Beanstalk, CloudFormation.

### 📦 CodeArtifact
- **Managed artifact repository** (like npm, Maven, PyPI, NuGet).
- Store and share software packages. Works with common package managers.

### 🛠️ Systems Manager (SSM)
- **Manage EC2 and on-premises** systems at scale. **Hybrid service.**
- Patching, configuration, run commands across a fleet.
- **SSM Session Manager** → Secure shell access to instances. **No SSH, no port 22, no bastion host needed.** Works through an agent.
- **SSM Parameter Store** → Secure storage for configuration and secrets (plaintext or encrypted with KMS).

---

## 🌍 Section 12: Leveraging the AWS Global Infrastructure

### 🧭 Route 53
- **Managed DNS** (Domain Name System). Domain registration + routing + health checks.
- Routes users to the closest/healthiest deployment.

| Routing Policy | Description |
|---------------|-------------|
| **Simple** | Route to a single resource. No health checks. |
| **Weighted** | Split traffic by percentage across multiple resources. |
| **Latency-based** | Route to the region with lowest latency for the user. |
| **Failover** | Active-passive. Route to backup if primary fails health check. |
| **Geolocation** | Route based on user's geographic location. |
| **Geoproximity** | Route based on geographic location of users and resources (with bias). |
| **Multi-Value** | Return multiple healthy endpoints. Client-side load balancing. |

### ⚡ CloudFront
- **Content Delivery Network (CDN).** Caches content at **Edge Locations** worldwide (400+).
- **DDoS protection** (integrates with Shield & WAF).
- Origins: S3 bucket, HTTP backend (ALB, EC2, any HTTP server).
- **S3 + CloudFront** → Distribute files globally with low latency.
- **Origin Access Control (OAC)** → Restricts S3 access to CloudFront only.

### 🏃 S3 Transfer Acceleration
- Speed up **uploads** to S3 by routing via nearest Edge Location → optimized AWS network.

### 🚀 AWS Global Accelerator
- Improves **global application availability and performance** using AWS global network.
- Routes traffic through Edge Locations → AWS backbone (not the public Internet).
- **Difference from CloudFront:** CloudFront caches content; Global Accelerator proxies packets at the edge (no caching).

### 🏠 AWS Outposts
- **AWS-managed infrastructure in YOUR data center** (on-premises).
- Fully managed by AWS but physically in your DC. Use for low-latency or data residency needs.
- Extends AWS services to on-premises.

### 📡 AWS WaveLength
- Infrastructure deployed at **5G telecom carriers' edge**. Ultra-low latency for mobile/edge apps.

### 📍 AWS Local Zones
- Extend a Region **closer to end users** in a specific geographic area.
- For latency-sensitive applications. Fewer services than a full region.

---

## 🔗 Section 13: Cloud Integrations

### 📬 SQS — Simple Queue Service (EXAM FAVORITE)
- **Fully managed message queue.** Decouple applications.
- **Default retention: 4 days** (max 14 days). Unlimited throughput. Unlimited messages in queue.
- **Consumers delete messages** after processing.
- **FIFO queues** available for ordered processing.

### 🌊 Kinesis
- **Real-time streaming data** collection, processing, analysis.
- For: application logs, metrics, website clickstreams, IoT telemetry.
- Sub-services: Kinesis Data Streams, Data Firehose, Data Analytics, Video Streams.

### 📢 SNS — Simple Notification Service
- **Pub/Sub messaging.** One message to many subscribers.
- Publishers send to a **Topic**. Subscribers (email, SMS, SQS, Lambda, HTTP) receive the message.

### 📨 Amazon MQ
- **Managed message broker** for ActiveMQ and RabbitMQ.
- For: migrating existing applications that use open protocols (MQTT, AMQP, STOMP, OpenWire).
- Not serverless. Runs on servers. Use SQS/SNS for cloud-native.

### ⚔️ SQS vs SNS
| SQS | SNS |
|-----|-----|
| Queue model (pull) | Pub/Sub model (push) |
| Consumer processes & deletes | Broadcast to all subscribers |
| No fan-out | Fan-out (one-to-many) |

---

## 📊 Section 14: Cloud Monitoring

### 📏 CloudWatch Metrics
- **Monitor every AWS service.** Metrics = variable to monitor (CPU, NetworkIn, etc.).
- **Billing metric** only available in **us-east-1**.
- **Custom Metrics** → Push your own metrics (e.g., RAM usage).

### 🚨 CloudWatch Alarms
- Trigger notifications based on metrics. States: OK, INSUFFICIENT_DATA, ALARM.
- Actions: Auto Scaling, EC2 actions (stop, terminate, reboot), SNS notifications.
- **Billing Alarms** → Monitor estimated charges.

### 📝 CloudWatch Logs
- Collect, monitor, and store log files from: EC2 (with agent), Lambda, CloudTrail, Route 53, ECS, Beanstalk, etc.
- **CloudWatch Logs Agent** must be installed on EC2 for log collection.
- Real-time monitoring with filters and insights.

### 🌉 EventBridge (formerly CloudWatch Events)
- **Serverless event bus.** React to events in AWS.
- Schedule: **Cron jobs** (e.g., trigger a Lambda every hour).
- Event rules: React to a service event (e.g., IAM root login → send SNS).
- **Schema Registry** → Model event schema. Supports third-party SaaS events.

### 👣 CloudTrail (HIGH-FREQUENCY EXAM TOPIC)
- **Governance, compliance, audit** for your AWS account.
- **Records ALL API calls** (Console, CLI, SDK, service) as events. Enabled by default.
- Logs stored in S3 or sent to CloudWatch Logs.
- A trail = one Region or all Regions (default).
- **If something happened in your AWS account, check CloudTrail first.**
- **CloudTrail Insights** → Detect unusual activity automatically.

### 🔬 X-Ray
- **Distributed tracing** for microservices. Analyze and debug production applications.
- Visualize request flow. Find performance bottlenecks. Understand dependencies.

### 🧠 CodeGuru
- **ML-powered code reviews** and application performance recommendations.
- **CodeGuru Reviewer** → Automated code review (static analysis).
- **CodeGuru Profiler** → Application runtime performance analysis. Find expensive code.

### 🏥 AWS Health Dashboard
| Dashboard | Description |
|-----------|-------------|
| **Service Health** | General status of all AWS services across all regions. |
| **Your Account Health** | Events and alerts **specific to your account** and resources. Proactive notifications. |

---

## 🌐 Section 15: VPC & Networking

### 🏰 VPC — Virtual Private Cloud
- **Private network** to deploy resources. Regional resource.
- **Subnets** → Partition your VPC. Tied to an AZ.
  - **Public subnet** → Accessible from the Internet (has route to Internet Gateway).
  - **Private subnet** → NOT accessible from the Internet.
- **Route Tables** → Define how traffic is routed between subnets and the internet.

### 🚪 Internet Gateway & NAT Gateway
| Component | Purpose |
|-----------|---------|
| **Internet Gateway (IGW)** | Connects VPC to the Internet. Used for public subnets. |
| **NAT Gateway / NAT Instance** | Allows private subnet instances to access the Internet (for updates) while remaining private. **NAT Gateway** = AWS-managed. **NAT Instance** = self-managed EC2. |

### 🏷️ IP Addresses in AWS
| Type | Description |
|------|-------------|
| **IPv4 Public** | Changes when instance stops/starts |
| **Elastic IP** | Fixed public IPv4. Limited to 5 per account. Avoid if possible — use load balancer. |
| **IPv6** | Every IP is public. Free. |

### 🔥 Security Group vs NACL
| | Security Group | Network ACL (NACL) |
|---|---------------|-------------------|
| Level | Instance-level | Subnet-level |
| Rules | ALLOW only | ALLOW and DENY |
| Stateful/Stateless | Stateful | Stateless |
| Applies to | Only associated instances | All instances in the subnet |

### 📝 VPC Flow Logs
- Capture **IP traffic** information going to/from network interfaces.
- VPC Flow Logs, Subnet Flow Logs, ENI Flow Logs.
- Monitor connectivity issues. Send to S3, CloudWatch Logs, Kinesis Data Firehose.

### 🤝 VPC Peering
- Connect two VPCs privately using AWS network. Must not have overlapping CIDRs.
- **Not transitive** (A↔B & B↔C does NOT mean A↔C).

### 🔌 VPC Endpoints (EXAM FAVORITE)
- Connect to AWS services **privately** (without going through the Internet).
- **VPC Endpoint Gateway** → For **S3 and DynamoDB** only.
- **VPC Endpoint Interface (PrivateLink)** → For all other AWS services.

### 🔗 PrivateLink (VPC Endpoint Services)
- Expose a service privately to **thousands of VPCs** (your own or other accounts).
- Requires: Network Load Balancer (service side) + ENI (consumer side).
- Most secure & scalable way to expose a service to other VPCs.

### 🔌 Site-to-Site VPN & Direct Connect
| | Site-to-Site VPN | Direct Connect (DX) |
|---|-----------------|---------------------|
| Connection | Encrypted over **public Internet** | **Private, physical** dedicated connection |
| Setup Time | Minutes | 1+ month |
| Cost | Lower | Higher |
| Bandwidth | Limited by Internet | Up to 100 Gbps |

### 💻 Client VPN
- Connect from your computer to your private AWS VPC using OpenVPN. Over the Internet.

### 🔀 Transit Gateway
- **Hub-and-spoke** model. Connects thousands of VPCs, on-premises networks, VPNs through a single gateway.
- Simplifies complex network topologies. Works across regions (peering). Supports IP multicast.

---

## 🛡️ Section 16: Security & Compliance

### 🛡️ DDoS Protection
| Service | Protection Level |
|---------|-----------------|
| **AWS Shield Standard** | Free. Automatic. Protects against common DDoS (Layer 3/4). |
| **AWS Shield Advanced** | $3,000/month. 24/7 support from DDoS Response Team (DRT). Protects against sophisticated attacks. EC2, ELB, CloudFront, Global Accelerator, Route 53. |
| **AWS WAF (Web Application Firewall)** | Layer 7 (HTTP). Filter by IP, headers, body, SQL injection, XSS. Uses **Web ACLs**. Deploy on ALB, API Gateway, CloudFront, AppSync. |

### 🔥 AWS Network Firewall
- Protect your **entire VPC** from Layer 3 to Layer 7. Managed service with IDS/IPS.

### 👮 AWS Firewall Manager
- **Manage security rules across multiple accounts** (in an Organization).
- Centrally manage WAF rules, Shield Advanced, Security Groups, Network Firewall, Route 53 Resolver DNS Firewall.

### 🧪 Penetration Testing
- **Allowed without approval** on 8 services: EC2, NAT Gateways, ELB, RDS, CloudFront, Aurora, API Gateway, Lambda, Lightsail, Beanstalk.
- **Prohibited:** DDoS, port flooding, DNS zone walking, protocol flooding.

### 🔐 Encryption
| Service | Description |
|---------|-------------|
| **KMS (Key Management Service)** | **AWS manages** encryption keys. Automatic for most services. Customer-managed or AWS-managed keys. |
| **CloudHSM** | **You manage** your own encryption keys. Dedicated hardware (Hardware Security Module). FIPS 140-2 Level 3 compliance. |

- **Encryption at rest** → Data encrypted on disk (EBS, S3, RDS, etc.).
- **Encryption in transit** → Data encrypted during transfer (HTTPS/TLS/SSL).

### 📜 AWS Certificate Manager (ACM)
- **Provision, manage, and deploy SSL/TLS certificates.** Free for public certificates.
- Integrates with ELB, CloudFront, API Gateway. **Auto-renewal.**

### 🤫 Secrets Manager
- Store **secrets** (DB credentials, API keys) with **automatic rotation**.
- Integrates natively with RDS, Redshift, DocumentDB.
- Difference from SSM Parameter Store: Secrets Manager has mandatory encryption + auto-rotation.

### 📋 Artifact
- **Portal for AWS compliance documentation.** Download AWS security & compliance reports (SOC, PCI, ISO).
- Also access AWS agreements (BAA, NDA).

### 🕵️ GuardDuty
- **Intelligent threat detection** using ML. Analyzes CloudTrail logs, VPC Flow Logs, DNS logs, EKS Audit logs.
- Can detect cryptocurrency mining attacks. One-click enable. Findings → EventBridge → Lambda/SNS.

### 🔍 Inspector
- **Automated security assessments.**
- For **EC2 instances** (using SSM agent): OS vulnerabilities, unintended network accessibility.
- For **Container images** in ECR: scans when pushed.
- For **Lambda functions**: code vulnerabilities at deployment.
- Reports findings to Security Hub. Integrates with EventBridge.

### ⚙️ Config
- **Audit and record compliance** of AWS resources against rules.
- Per-region service. Record configuration changes over time.
- See: "Was the Security Group ever unrestricted?" or "Does my S3 bucket have public access?"
- Can trigger remediation actions via SSM Automation.
- **Config is NOT free.**

### 🔎 Macie
- **ML-powered service to discover and protect sensitive data (PII)** in S3.
- Detects personally identifiable information. Notifications via EventBridge.

### 🏢 Security Hub
- **Central security dashboard** across multiple accounts.
- Aggregates findings from GuardDuty, Inspector, Macie, IAM Access Analyzer, Firewall Manager, etc.
- Automated checks against AWS security best practices and standards (CIS, PCI DSS).

### 🕵️ Amazon Detective
- **Investigate security findings.** Uses ML and graph analysis.
- Automatically collects data from VPC Flow Logs, CloudTrail, GuardDuty.
- Use when GuardDuty/Security Hub finds something → Detective helps find the root cause.

### 🚫 AWS Abuse
- Report suspected abuse of AWS resources (spam, DDoS, malware, etc.).
- Contact: **AWS Trust & Safety Team** via abuse report form.

### 👑 Root User Privileges (EXAM FAVORITE)
- Actions ONLY the root user can perform:
  - Change account settings (name, email, root password)
  - Close the AWS account
  - Restore IAM permissions
  - Change or cancel support plan
  - Register as a seller in Reserved Instance Marketplace
  - Enable MFA on S3 bucket delete
  - Configure S3 bucket with MFA delete
  - Sign up for GovCloud

### 🔬 IAM Access Analyzer
- Identifies resources shared with **external entities** (S3, IAM roles, KMS, Lambda, SQS).
- **Zone of trust** = your account or organization. Anything outside = flagged.

---

## 🤖 Section 17: Machine Learning

| Service | What It Does |
|---------|-------------|
| **Rekognition** | Image & video analysis (objects, people, text, scenes, faces, celebrities) |
| **Transcribe** | Speech → Text (automatic speech recognition). Supports auto-redaction of PII. |
| **Polly** | Text → Speech (opposite of Transcribe) |
| **Translate** | Natural language **translation** |
| **Lex** | Build **chatbots** with voice and text (same tech as Alexa). Automatic Speech Recognition + NLU. |
| **Connect** | Cloud-based **contact center.** Receive calls, create flows. Integrates with Lex. |
| **Comprehend** | **Natural Language Processing (NLP).** Sentiment analysis, entity recognition, topic modeling. |
| **SageMaker AI** | **Build, train, and deploy ML models.** Fully managed. For developers and data scientists. |
| **Kendra** | **Intelligent search** service. ML-powered document search. Natural language queries. |
| **Personalize** | Real-time **personalized recommendations** (like Amazon.com). |
| **Textract** | **Extract text, forms, and tables** from scanned documents (OCR + ML). |

---

## 💰 Section 18: Account Management, Billing & Support

### 🏢 AWS Organizations
- **Manage multiple AWS accounts** centrally. One **management account** + member accounts.
- **Consolidated Billing** → Single payment. Volume discounts across all accounts. Share Reserved Instances & Savings Plans.
- **Service Control Policies (SCPs)** → Restrict what services/actions accounts can use. Applied at OU or account level. Do NOT apply to the management account.
- **Organizational Units (OUs)** → Group accounts (e.g., Dev OU, Prod OU, Finance OU).

### 🗔️ AWS Control Tower
- **Easy setup of a secure, compliant multi-account environment** based on best practices.
- Built on top of Organizations. Automates account setup.
- **Guardrails** → Rules for governance. Preventive (via SCPs) or Detective (via Config).

### 🤝 AWS Resource Access Manager (RAM)
- **Share AWS resources** with other accounts or within your Organization.
- Shareable: VPC Subnets, Transit Gateways, Route 53 Resolver rules, etc.

### 📖 AWS Service Catalog
- Pre-approved **self-service portal** for users to launch authorized products/resources.
- Control what is deployed. Based on CloudFormation templates.

### 💲 Pricing Models
| Model | Description |
|-------|-------------|
| **Pay-as-you-go** | Pay for what you consume |
| **Save when you reserve** | Reserve for 1-3 years for discounts |
| **Pay less with volume** | Tiered pricing (the more you use, the cheaper per unit) |
| **Pay less as AWS grows** | AWS passes savings from economies of scale |

### 🆓 Free Tier (3 Types)
| Type | Example |
|------|---------|
| **Always Free** | Lambda (1M requests), DynamoDB (25 GB), SQS |
| **12 Months Free** | EC2 t2/t3.micro, S3 (5 GB), RDS |
| **Trials** | Short-term. SageMaker, Inspector, GuardDuty |

### 💰 Savings Plan
| Plan | Scope |
|------|-------|
| **Compute Savings Plan** | Up to 66%. Any instance family, region, OS, tenancy. Applies to EC2, Fargate, Lambda. |
| **EC2 Instance Savings Plan** | Up to 72%. Locked to instance family + region. Flexible OS and size. |
| **SageMaker Savings Plan** | Up to 64%. For SageMaker. |

### 📐 Compute Optimizer
- **ML-powered recommendations** to right-size compute resources (EC2, ASG, Lambda, EBS).
- Reduce cost and improve performance. Uses CloudWatch metrics.

### 🧾 Billing & Cost Tools
| Tool | Purpose |
|------|---------|
| **Pricing Calculator** | **Estimate** costs before using AWS |
| **Billing Dashboard** | Overview of current month's charges |
| **Cost Allocation Tags** | Track costs by project, department, etc. (user-defined or AWS-generated tags) |
| **Cost and Usage Reports (CUR)** | Most detailed billing data. Granular (hourly). Sent to S3. |
| **Cost Explorer** | **Visualize and forecast** costs in graphs. Filter by service, region, account. Savings Plan recommendations. |
| **Billing Alarms** | CloudWatch alarm in us-east-1 for actual charges |
| **AWS Budgets** | Set **budgets** with alerts (actual or forecast). For cost, usage, reservations, Savings Plans. Up to 5 SNS notifications. |

### 🔍 AWS Cost Anomaly Detection
- Uses ML to **detect unusual spending** automatically. Sends alerts.

### 📏 AWS Service Quotas
- **View and manage** your service limits. Request quota increases. Set CloudWatch alarms when nearing limits.

### 🧙 AWS Trusted Advisor
- **Account-wide recommendations** across 5 pillars:
  1. **Cost Optimization** (idle resources, Reserved Instance optimization)
  2. **Performance** (high-utilization instances, CDN usage)
  3. **Security** (MFA on root, IAM, SG rules, public S3 buckets)
  4. **Fault Tolerance** (Multi-AZ, backups)
  5. **Service Limits** (approaching quotas)

- **Basic & Developer Support:** 7 core checks (S3 bucket permissions, SG rules, EBS Public Snapshots, RDS snapshots, IAM use, root MFA, service limits).
- **Business & Enterprise Support:** Full set of checks + programmatic access via API.

### 🎫 AWS Support Plans
| Plan | Price | Response Times | Features |
|------|-------|---------------|----------|
| **Basic** | Free | None (no tech support cases) | Trusted Advisor (7 core), Health Dashboard, Documentation |
| **Developer** | $29+/mo | Business hours email: < 24 hr (general), < 12 hr (impaired) | 1 primary contact |
| **Business** | $100+/mo | 24/7 phone, chat, email: < 24 hr, < 12 hr, < 4 hr (impaired), < 1 hr (production down) | Full Trusted Advisor, Infrastructure Event Management ($), unlimited contacts |
| **Enterprise On-Ramp** | $5,500+/mo | Above + < 30 min (business-critical) | Pool of Technical Account Managers (TAMs), Concierge Support Team |
| **Enterprise** | $15,000+/mo | Above + < 15 min (business-critical) | **Designated TAM**, Concierge, Infrastructure Event Management (included), Well-Architected reviews |

---

## 🪪 Section 19: Advanced Identity

### 🎫 STS — Security Token Service
- **Create temporary, limited-privilege** credentials. Used for: cross-account access, federation, assume roles.

### 👤 Cognito
- **Identity for external/web/mobile app users** (not IAM users).
- Gives them a username/password or federated login (Google, Facebook, SAML).
- **User Pools** → Sign-in. Authentication.
- **Identity Pools** → Grant temporary AWS credentials. Authorization.

### 📒 Directory Services
| Service | Description |
|---------|-------------|
| **AWS Managed Microsoft AD** | Full Microsoft Active Directory in the cloud. Trust with on-premises AD. |
| **AD Connector** | Proxy to redirect to on-premises AD. No caching. |
| **Simple AD** | Simple, low-cost AD-compatible directory (no on-premises). |

### 🔑 IAM Identity Center (formerly SSO)
- **Single Sign-On** for all your AWS accounts in an Organization + SAML-compatible business apps.
- One login portal for multiple accounts and applications.
- Identity sources: IAM Identity Center built-in store, Active Directory, SAML 2.0 IdP.

---

## 📦 Section 20: Other Services

| Service | What It Does |
|---------|-------------|
| **WorkSpaces** | Managed **virtual desktop (DaaS/VDI)**. Windows or Linux. Replaces traditional desktops. |
| **AppStream 2.0** | **Desktop application streaming** to any browser. No infrastructure. |
| **IoT Core** | Connect **IoT devices** to the cloud. Serverless. |
| **AppSync** | **Managed GraphQL & Pub/Sub** API service. Real-time data sync for mobile/web apps. Backed by DynamoDB, Lambda. |
| **Amplify** | **Full-stack web & mobile app** development platform. Frontend & backend. CI/CD included. Think "Beanstalk for web/mobile." |
| **Infrastructure Composer** | Visual tool to **design infrastructure** using drag-and-drop. Generates CloudFormation/SAM templates. |
| **Device Farm** | **Test** web and mobile apps on real devices (phones, tablets) in the cloud. |
| **AWS Backup** | **Centrally manage and automate backups** across services (EC2, EBS, S3, RDS, DynamoDB, FSx, EFS). Cross-region and cross-account. |
| **Elastic Disaster Recovery (DRS)** | Continuous replication of servers to AWS for fast **disaster recovery**. Minutes RTO. |
| **DataSync** | **Move large amounts of data** to/from AWS. On-premises (via agent) or between AWS services. Automatic, scheduled. |
| **Step Functions** | **Serverless workflow orchestration.** Visual workflow for Lambda functions and AWS services. State machines. |
| **Ground Station** | **Control satellite communications.** Download satellite data to AWS. |
| **Pinpoint** | **Marketing communications** — email, SMS, push, voice campaigns at scale. |

### 🚚 Cloud Migration Strategies — The 7Rs
| Strategy | Description |
|----------|-------------|
| **Retire** | Decommission (turn off) |
| **Retain** | Keep as-is (not ready to migrate) |
| **Relocate** | Move to AWS as-is with VMware Cloud on AWS (lift-and-shift at hypervisor level) |
| **Rehost** | "Lift and shift" — move to AWS without changes |
| **Replatform** | "Lift, tinker, and shift" — minor optimizations (e.g., migrate to RDS) |
| **Repurchase** | "Drop and shop" — move to a SaaS product |
| **Refactor / Re-architect** | Re-design using cloud-native features (most expensive, most benefit) |

### 🚛 Migration Services
| Service | Purpose |
|---------|---------|
| **Application Discovery Service** | Plan migrations by gathering info about on-premises servers |
| **Application Migration Service (MGN)** | Lift-and-shift migration of servers to AWS (replaces Server Migration Service) |
| **Migration Evaluator** | Build a business case for migration with cost projections |
| **Migration Hub** | Central place to track migration progress across multiple tools |

### 💥 AWS Fault Injection Simulator (FIS)
- Run **chaos engineering** experiments. Inject faults (CPU stress, network disruption) to test resilience.

---

## 🏗️ Section 21: AWS Architecting & Ecosystem

### 🏛️ AWS Well-Architected Framework — 6 Pillars
| Pillar | Focus | Key Concepts |
|--------|-------|-------------|
| **1. Operational Excellence** | Run & monitor systems, improve processes | IaC, frequent small changes, anticipate failure, learn from failures |
| **2. Security** | Protect data, systems, assets | Least privilege, traceability, security at all layers, automate security |
| **3. Reliability** | Recover from failures, meet demand | Auto-scaling, distributed design, recover from failure, DR testing |
| **4. Performance Efficiency** | Use resources efficiently | Right-size, use managed services, go global in minutes, experiment often |
| **5. Cost Optimization** | Avoid unnecessary costs | Pay for what you use, measure efficiency, stop spending on data centers |
| **6. Sustainability** | Minimize environmental impact | Right-size, efficient code, minimize data movement, use managed services |

### 🛠️ AWS Well-Architected Tool
- Free tool in the console. Review workloads against the 6 pillars. Get improvement recommendations.

### 🌱 AWS Customer Carbon Footprint Tool
- Track, report, and forecast the carbon emissions from your AWS usage.

### 📚 AWS Cloud Adoption Framework (CAF) — 6 Perspectives
| Perspective | Focus Area |
|-------------|-----------|
| **Business** | Strategy, benefits realization |
| **People** | Culture, organizational change, skills |
| **Governance** | Governance, risk, compliance |
| **Platform** | Infrastructure, architecture |
| **Security** | Security controls, compliance |
| **Operations** | Service management, monitoring |

### 📐 Right Sizing
- Match instance types/sizes to workload needs at the **lowest possible cost**.
- Do it **before** migration and **continuously** after. Use CloudWatch + Cost Explorer + Compute Optimizer.

### 🌐 AWS Ecosystem — Free Resources
| Resource | What It Is |
|----------|-----------|
| **AWS Blogs** | Technical articles |
| **AWS Forums / re:Post** | Community Q&A (replaced old forums) |
| **AWS Whitepapers & Guides** | Technical whitepapers |
| **AWS Partner Solutions (Quick Starts)** | Automated deployments from partner solutions |
| **AWS Solutions Library** | Vetted reference architectures |
| **AWS Knowledge Center** | FAQs and troubleshooting articles |

### 💬 AWS IQ & re:Post
- **AWS IQ** → Connect with AWS-certified experts for on-demand project work.
- **re:Post** → Community-driven Q&A. AWS-managed. Replaces old forums. Earn reputation by answering.

### 🤝 AWS Managed Services (AMS)
- AWS team **manages your infrastructure** for you. Operates AWS on your behalf (patching, monitoring, security, backups).

---

## ⚡ Quick-Fire Cheat Sheet: Most Confused Services

| If The Exam Says... | The Answer Is... |
|---------------------|-----------------|
| "Serverless SQL queries on S3" | **Athena** |
| "Serverless NoSQL database" | **DynamoDB** |
| "Serverless compute (run code)" | **Lambda** |
| "Serverless message queue" | **SQS** |
| "Serverless workflow orchestration" | **Step Functions** |
| "Serverless event bus" | **EventBridge** |
| "Serverless containers" | **Fargate** |
| "Infrastructure as Code (JSON/YAML)" | **CloudFormation** |
| "Infrastructure as Code (programming languages)" | **CDK** |
| "Deploy app without managing infra (PaaS)" | **Elastic Beanstalk** |
| "Record ALL API calls / audit" | **CloudTrail** |
| "Monitor metrics & set alarms" | **CloudWatch** |
| "Investigate security findings (root cause)" | **Detective** |
| "Intelligent threat detection (ML)" | **GuardDuty** |
| "Automated vulnerability scans (EC2/ECR/Lambda)" | **Inspector** |
| "Find sensitive data (PII) in S3" | **Macie** |
| "Compliance & resource config history" | **Config** |
| "Central security dashboard" | **Security Hub** |
| "Manage encryption keys (AWS-managed)" | **KMS** |
| "Manage encryption keys (customer-managed hardware)" | **CloudHSM** |
| "Store secrets with auto-rotation" | **Secrets Manager** |
| "Store config/parameters (can be encrypted)" | **SSM Parameter Store** |
| "Private connection to S3/DynamoDB from VPC" | **VPC Gateway Endpoint** |
| "Private connection to other AWS services from VPC" | **VPC Interface Endpoint (PrivateLink)** |
| "Expose a service to other VPCs privately" | **PrivateLink** |
| "Physical private connection to AWS" | **Direct Connect** |
| "Connect thousands of VPCs + on-premises" | **Transit Gateway** |
| "CDN — cache content at edge" | **CloudFront** |
| "DNS service" | **Route 53** |
| "Move large data offline (physical devices)" | **Snow Family** |
| "Hybrid cloud storage bridge" | **Storage Gateway** |
| "Move data online (on-prem ↔ AWS)" | **DataSync** |
| "Migrate databases" | **DMS** |
| "Migrate servers (lift & shift)" | **Application Migration Service (MGN)** |
| "Track migration progress" | **Migration Hub** |
| "Visual dashboards / BI" | **QuickSight** |
| "ETL (Extract, Transform, Load)" | **Glue** |
| "Build chatbots" | **Lex** |
| "Speech to text" | **Transcribe** |
| "Text to speech" | **Polly** |
| "Image/video analysis" | **Rekognition** |
| "Build/train/deploy ML models" | **SageMaker AI** |
| "Intelligent document search" | **Kendra** |
| "Extract text from documents (OCR)" | **Textract** |
| "Multi-account management" | **Organizations** |
| "Set up multi-account environment with guardrails" | **Control Tower** |
| "SSO across multiple AWS accounts" | **IAM Identity Center** |
| "Identity for web/mobile app users" | **Cognito** |
| "Estimate future cost" | **Pricing Calculator** |
| "Visualize past/present cost & forecast" | **Cost Explorer** |
| "Set cost/usage budgets with alerts" | **AWS Budgets** |
| "Recommendations (cost, security, performance, fault tolerance, limits)" | **Trusted Advisor** |
| "Anomaly in spending detected by ML" | **Cost Anomaly Detection** |
| "Optimize compute resource size" | **Compute Optimizer** |
| "Run chaos engineering experiments" | **FIS** |
| "Test apps on real mobile devices" | **Device Farm** |
| "Centrally manage backups" | **AWS Backup** |
| "Fast disaster recovery (minutes RTO)" | **Elastic Disaster Recovery (DRS)** |

---

> **Tip:** The exam loves asking about the Shared Responsibility Model, pricing/purchasing options, "which service does X?", and security services. Focus on the tables above and you'll cover ~80% of the questions.
