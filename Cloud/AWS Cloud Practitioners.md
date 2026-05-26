# AWS Cloud Practitioner (CLF-C02) — Complete Study Notes

---

## **Cloud Fundamentals (Module 1)**

### Cloud Basics

- **Cloud computing** = on-demand IT resources over the internet
    
- Pay-as-you-go pricing
    
- Global infrastructure:
    
    - **Region** = geographic area
    - **Availability Zone (AZ)** = isolated data centers inside a region

```text
Region
├── Availability Zone A
├── Availability Zone B
└── Availability Zone C
```

> [!important]  Multiple AZs = high availability   Multiple Regions = disaster recovery 

---

### Cloud Deployment Models

|Model|Meaning|
|---|---|
|**Public Cloud**|Everything runs in AWS|
|**Private Cloud**|On-prem infrastructure you manage|
|**Hybrid Cloud**|Mix of on-prem + AWS|

> [!important]  Hybrid = on-prem + cloud working together 

---

### 6 Benefits of Cloud

- Trade capital expense for variable expense
- Benefit from massive economies of scale
- Stop guessing capacity
- Increase speed and agility
- Stop spending money running data centers
- Go global in minutes

> [!important]  Directly tested in CLF questions 

---

### Shared Responsibility Model

- **AWS** = security **of** the cloud
    
    - Physical infrastructure
    - Hardware
    - Networking
    - Managed service infrastructure
- **You** = security **in** the cloud
    
    - Data
    - IAM permissions
    - OS patching (depends on service)
    - Application security

> [!important]  AWS secures the infrastructure. You secure what you run/configure.   EC2 OS patching = you. RDS OS patching = AWS. 

---

## **Compute (Modules 2–3)**

### Compute Basics

- Compute = resources that run applications/code

---

### **EC2**

- Virtual machine in AWS
- Full control

You manage:

- OS
- Software
- Security config
- Scaling config
- Patching

> [!tip] Think: **Renting a computer**

---

### EC2 Pricing Models

|Type|When to Use|Key Detail|
|---|---|---|
|**On-Demand**|Unpredictable workloads|Pay as you go|
|**Reserved Instances**|Steady workloads|1–3 year commitment, up to 72% savings|
|**Spot Instances**|Flexible workloads|Cheapest, but AWS can reclaim anytime|
|**Savings Plans**|Flexible long-term usage|Commit to spend, not instance type|

> [!important]  On-Demand = flexibility   Reserved = savings   Spot = cheapest but interruptible   Savings Plans = flexible commitment 

---

### **Lambda**

- Serverless compute
- ==Max runtime = 15 minutes==
- Event-driven

AWS manages:

- Infrastructure
- Scaling
- Availability

You manage:

- Code

> [!important]  Lambda is serverless and event-driven 

---

### EC2 vs Lambda

|Feature|**EC2**|**Lambda**|
|---|---|---|
|Server management|You manage|AWS manages|
|Runtime|Long-running|==Max 15 mins==|
|Scaling|Manual / Auto Scaling|Automatic|
|Billing|Per instance/runtime|Per execution|

---

### Containers

```text
Store → Manage → Run

ECR → ECS / EKS → EC2 / Fargate
```

### **ECR** — Container image registry

### **ECS** — AWS-native container orchestration, easier setup

### **EKS** — Managed Kubernetes, portable/scalable

### **Fargate** — Serverless containers, you define CPU/memory, AWS manages the rest

---

### **AMI**

- **Amazon Machine Image** — template for launching EC2
- Contains: OS, software, base config

---

### EC2 User Data

- Startup script when instance launches
- Use cases: install software, pull code, configure environment

---

### Scaling

### **Auto Scaling**

- Automatically adjusts number of EC2 instances

### **Load Balancer**

- Distributes traffic across resources

---

### Scaling Types

#### Vertical Scaling

- Resize server (e.g. t2.micro → t2.medium)

#### Horizontal Scaling

- Add/remove servers

---

### Session Management

- Sessions may be stored in: server memory, database, cache (**Redis**)
- Problem: user may hit different servers
- Solution: sticky sessions

> [!important]  Sessions can break horizontal scaling 

---

### Additional Compute Services

### **Batch** — Run batch computing jobs

### **Elastic Beanstalk** — PaaS, upload code → AWS handles deployment

### **Lightsail** — Simplified EC2, best for small apps and websites

### **Outposts** — AWS hardware installed in your on-prem datacenter

---

## **Infrastructure as Code**

### **CloudFormation**

- Write templates (JSON or YAML) → AWS automatically creates resources
- **Stack** = deployed set of resources from a template

```text
Template (JSON/YAML)
        ↓
  CloudFormation
        ↓
      Stack
        ↓
  AWS Resources
```

Benefits:

- Repeatable deployments
- Automated infrastructure
- Consistent environments

> [!important]  CloudFormation = Infrastructure as Code 

---

## **Messaging & Application Integration**

### **SQS** — Message queue, decouples applications

> [!tip] Think: inbox — one consumer pulls messages

### **SNS** — Pub/Sub, broadcasts to all subscribers at once

> [!tip] Think: shout — pushes to many at once

### **EventBridge** — Event routing, IF this event happens → DO that action

### **Step Functions** — Serverless workflow orchestration, handles retries, errors, branching, parallel execution

> [!important]  SQS = decouple one worker · SNS = fan out to many · EventBridge = if-this-then-that routing 

---
## **Networking (Modules 4–5)**

### **VPC** — Your private AWS network

```text
VPC
 └── Subnet
      └── EC2 / RDS / ELB / ElastiCache
```
![[vpc_networking_structure.svg|672]]

---

### Public vs Private Subnets

| Type    | Purpose            |
| ------- | ------------------ |
| Public  | Internet access    |
| Private | No direct internet |

---

### Gateways

### **Internet Gateway (IGW)** — Internet access in/out

### **NAT Gateway** — Outbound internet only for private subnets

### **VPC Endpoint** — Private access to AWS services, no internet required

> [!important]  NAT = outbound only 

---

### **VPC Peering**

- Connect two VPCs privately

> [!important]  VPC Peering is NOT transitive 

```text
VPC A ↔ VPC B
VPC B ↔ VPC C
Does NOT mean VPC A ↔ VPC C (need a separate peering connection)
```

---

### **Transit Gateway**

- Central hub connecting multiple VPCs + on-prem networks
- Hub-and-spoke — connect once, reach everything

```text
Without TGW (VPC Peering):       With Transit Gateway:
A ↔ B  (1 connection)            A ──┐
B ↔ C  (1 connection)            B ──┤── Transit Gateway ──── On-prem
A ↔ C  (1 connection needed)     C ──┘
= gets messy fast                = clean, one hub
```

> [!important]  VPC Peering = two VPCs, not transitive   Transit Gateway = many VPCs + on-prem through one hub 

![[transit_gateway_vs_vpc_peering.svg|692]]

---

### Connectivity

|Use Case|Service|Notes|
|---|---|---|
|Remote users|**Client VPN**|Secure user access|
|Office/on-prem|Site-to-Site VPN|On-prem → AWS|
|Private service access|**PrivateLink**|Private service-to-service|
|Dedicated connection|**Direct Connect**|Private fiber, no internet|

---

### ENI — Elastic Network Interface, holds private IPs, attached to resources

### Routing

```text
Route Table → Subnet → ENI → Resource
```

---

### Security Groups vs NACLs

|Feature|**Security Groups**|**NACLs**|
|---|---|---|
|Scope|Instance|Subnet|
|Stateful|==Yes==|==No==|
|Rules|Allow only|Allow + Deny|

> [!important]  Security Groups are stateful   NACLs are stateless 

---

### Private IP Ranges

- `10.x.x.x`
- `172.16.x.x – 172.31.x.x`
- `192.168.x.x`

---

### CIDR

`10.0.0.0/16` — smaller `/number` = bigger network, larger `/number` = smaller network

> [!tip] `/16` = larger network than `/24`

---

## **Load Balancers**

### **Application Load Balancer (ALB)** — Layer 7 (HTTP/HTTPS), inspects URL path, headers, hostnames

### **Network Load Balancer (NLB)** — Layer 4 (TCP/UDP), ultra-high performance, low latency

### Gateway Load Balancer — Security appliances, rarely tested

### Classic Load Balancer — Legacy, ignore for exam

> [!important]  ALB = Layer 7 · NLB = Layer 4 

---

### OSI Model

|Layer|Name|Example|
|---|---|---|
|7|Application|HTTP, HTTPS|
|6|Presentation|SSL/TLS|
|5|Session|Session mgmt|
|4|Transport|TCP, UDP|
|3|Network|IP|
|2|Data Link|MAC|
|1|Physical|Cables|

---

## **Edge Services**

### **CloudFront** — CDN, caches content closer to users (images, video, websites)

### **Route 53** — DNS + routing

### **Global Accelerator** — Routes users to closest healthy region

### Edge Locations

- Physical AWS locations worldwide, more than Regions or AZs
- Used by CloudFront, Route 53, Global Accelerator

> [!important]  AWS has more Edge Locations than Regions or AZs 

---

## **Storage (Module 6)**

### Storage Types

|Type|Service|Use Case|
|---|---|---|
|Object|**S3**|Files/media|
|Block|**EBS**|EC2 disks|
|File|**EFS / FSx**|Shared storage|

> [!important]  S3 = object storage, NOT block storage 

---

### **S3**

- Virtually unlimited storage
- URL access
- Storage classes for cost optimization

---

### S3 Storage Classes

|Class|Use Case|Retrieval|
|---|---|---|
|**S3 Standard**|Frequent access|Milliseconds|
|**S3 Intelligent-Tiering**|Unknown access patterns|Milliseconds|
|**S3 Standard-IA**|Infrequent access|Milliseconds|
|**S3 Glacier Instant**|Archive|==Milliseconds==|
|**S3 Glacier Flexible**|Archive|==Minutes to 12 hrs==|
|**S3 Glacier Deep Archive**|Long-term archive|==Up to 48 hrs==|

> [!important]  Intelligent-Tiering auto moves data based on access patterns 

---

### EBS vs Instance Store

|Feature|**EBS**|Instance Store|
|---|---|---|
|Persistence|Durable|Temporary|

### EFS vs FSx

|Feature|**EFS**|**FSx**|
|---|---|---|
|Use|Linux/general|Specialized workloads|

---

### Storage Gateway — Hybrid storage connecting on-prem to cloud (File / Volume / Tape)

---

### Snow Family

|Device|Use Case|
|---|---|
|**Snowcone**|Small portable device|
|**Snowball Edge**|Storage + compute, can run Lambda|
|**Snowmobile**|Exabyte-scale migration (truck)|

---

### **Elastic Disaster Recovery (DRS)** — Continuously replicates servers for fast recovery

### Recovery Metrics

|Metric|Meaning|
|---|---|
|**RTO**|How fast you recover|
|**RPO**|How much data you lose|

> [!important]  RTO = recovery time · RPO = data loss tolerance 

---

## **Databases (Module 7)**

### Database Types

|Type|Service|
|---|---|
|Relational|**RDS**|
|NoSQL|**DynamoDB**|

---

### RDS vs Aurora

|Feature|**RDS**|**Aurora**|
|---|---|---|
|Architecture|Managed DB on server|Cloud-native distributed DB|
|Storage|Provisioned|Auto-scales up to 128TB|
|Copies|Depends on config|==6 copies across 3 AZs==|
|Read replicas|Up to 5|Up to 15|
|Failover|~1–2 min|~30 sec|
|Engines|MySQL/Postgres/Oracle/SQL Server/MariaDB|MySQL/Postgres compatible|
|Cost|Lower|~20% higher|
|Performance|Standard|==Up to 5x MySQL==|

> [!tip] **RDS** = managed DB on a server **Aurora** = AWS rebuilt the database engine from scratch for the cloud Pick Aurora when: high performance, high availability, MySQL/Postgres at scale Pick RDS when: Oracle/SQL Server required, simpler/cheaper setup

---

### RDS Replication

### Multi-AZ

- Standby replica for failover
- Automatic — DNS flips to standby on failure
- ==NOT for read scaling — standby is not readable==

### Read Replica

- Copy of DB for read traffic
- ==NOT automatic failover — must be manually promoted==
- Up to 5 (RDS) / 15 (Aurora), can be cross-region

> [!important]  Multi-AZ = survive failure (HA) · Read Replica = handle more reads (performance) 

![[rds_multiaz_vs_read_replica.svg|697]]

---

### **DynamoDB**

- Serverless NoSQL — no EC2 to manage
- Single-digit millisecond performance at any scale
- Key-value + document store
- Scales automatically — no capacity planning needed
- Multi-region replication with **Global Tables**

> [!important]  DynamoDB = serverless, single-digit ms, infinitely scalable 

---

### Other Database Services

### **ElastiCache** — In-memory cache (RAM), extreme speed

### **DAX** — DynamoDB Accelerator, in-memory cache for DynamoDB

> [!important]  DAX = eventually consistent, data can be stale 

### **DocumentDB** — MongoDB-compatible document DB

### **Neptune** — Graph database, best for social networks, fraud detection

---

## **AI/ML & Data Services**

### **SageMaker** — Build, train, deploy ML models

---

### Prebuilt AI Services

|Use Case|Service|
|---|---|
|Text → Speech|**Polly**|
|Speech → Text|**Transcribe**|
|Translation|**Translate**|
|Text analysis|**Comprehend**|
|Image/video analysis|**Rekognition**|
|Extract text from docs|**Textract**|
|Intelligent search|**Kendra**|
|Recommendations|**Personalize**|
|Chatbot|**Lex**|

---

### **Bedrock** — Use foundation models / LLMs via API (no training needed)

> [!important]  Bedrock = use existing LLMs via API 

### **Amazon Q Developer** — AI coding assistant

### **Amazon Q Business** — AI assistant for enterprise/company knowledge

---

## **Data Analytics**

ETL = Extract → Transform → Load

|Use Case|Service|
|---|---|
|Data lake|**S3**|
|Data warehouse|**Redshift**|
|Query S3|**Athena**|
|ETL|**Glue**|
|Real-time streaming|**Kinesis**|
|Big data / Hadoop|**EMR**|
|Search/log analytics|**OpenSearch**|
|Dashboards / BI|**QuickSight**|

> [!important]  EMR = batch processing · Kinesis = real-time streaming 

---

## **Security (Module 9)**

### Authentication vs Authorization

- Authentication = verify identity (who are you?)
- Authorization = what you're allowed to do

---

### **IAM**

> [!important]  IAM is global, not regional 

Components: Root user · Users · Groups · Roles (temporary access)

|Access Type|Credentials|
|---|---|
|Console|Username + Password + MFA|
|Programmatic|Access Key + Secret Key|

---

### Root User — Exclusive Tasks

> [!important]  These can ONLY be done by the root user — commonly tested 

- Change account name or root email
- Close the AWS account
- Change the support plan
- Restore IAM administrator access
- Enable MFA delete on S3 buckets
- Sign up for GovCloud

**Best practice**: Enable MFA on root, then never use it day-to-day

---

### **Cognito** — Login for external users (no IAM user needed)

---

### Secrets

### **Secrets Manager** — Store + auto-rotate secrets

### **Systems Manager Parameter Store** — Store configs/secrets

> [!important]  Parameter Store does NOT auto-rotate 

---

### **Systems Manager**

- Manage EC2 + on-prem servers centrally
- **Session Manager** — connect to EC2 without SSH or bastion host

> [!important]  Systems Manager = manage servers centrally, no SSH required 

---

### Security Services

|Service|What it does|
|---|---|
|**Shield**|DDoS protection (Standard = free)|
|**WAF**|Web application firewall|
|**GuardDuty**|Continuous threat detection|
|**Inspector**|Vulnerability scanning (passive)|
|**Macie**|Detect sensitive data in S3|
|**Detective**|Investigate security incidents|
|**Security Hub**|Central security findings dashboard|
|**IAM Access Analyzer**|Detect excessive/unused permissions|
|**Firewall Manager**|Centrally manage WAF + Shield rules|
|**IAM Identity Center**|SSO across accounts|
|**Directory Service**|Integrate company identity systems|
|**RAM**|Share resources across accounts|

---

## **Encryption**

### At Rest — stored data · In Transit — moving data (SSL/TLS → HTTPS)

### **KMS** — Manage encryption keys

### **CloudHSM** — Dedicated hardware encryption keys

### **ACM** — Manage SSL/TLS certificates

---

## **Monitoring, Compliance & Governance (Module 10)**

### **CloudWatch** — Metrics, logs, alarms, dashboards

### **CloudTrail** — WHO did WHAT (API call history)

### **Config** — WHAT is the resource state + compliance tracking

### **Artifact** — Download compliance reports

### **Audit Manager** — Automates compliance evidence collection

### **Trusted Advisor** — Checks cost, security, performance, fault tolerance, service limits

### **Compute Optimizer** — Recommends better resource sizing

### **Health Dashboard** — Account-specific AWS health events

---

### Organizations vs IAM

```text
Organizations  →  Account  →  IAM
(global rules)    (holds      (who can do
                  resources)   what inside)
```

- **Organizations** = account-level governance, SCPs set the ceiling
- **IAM** = permissions within an account, can't exceed SCP

### Consolidated Billing

- One bill for all accounts in an org
- Volume discounts apply across all accounts combined

> [!important]  SCP overrides IAM — SCP is the max permission ceiling 

---

### **Control Tower** — Multi-account governance with pre-built guardrails

### **Service Catalog** — Curated approved AWS resources for your org

### **License Manager** — Manage software licenses

---

## **Pricing & Support (Module 11)**

### Cost Model

- Pay as you go · Save with commitment · Pay less with scale

Main cost drivers: Compute · Storage · Data transfer

---

### AWS Free Tier Types

|Type|Duration|Examples|
|---|---|---|
|**Always Free**|Forever|Lambda 1M req/mo, DynamoDB 25GB|
|**12 Months Free**|1 year from signup|EC2 t2.micro 750hr/mo, S3 5GB|
|**Short-term Trial**|30–60 days|Some services offer limited trials|

> [!important]  Always Free never expires · 12-Month Free does expire 

---

### Billing Tools

### **Billing Dashboard** — Central spending overview

### **Budgets** — Spending alerts

### **Cost Explorer** — Trends + forecasting

### **Cost and Usage Report (CUR)** — Most detailed billing data, delivered to S3

### **Pricing Calculator** — Estimate costs before deploying

> [!important]  CUR = deepest billing analysis available 

---

### Support Plans

|Plan|Key Detail|
|---|---|
|Basic|Docs, community only|
|Developer|Dev/testing support|
|**Business**|==First plan with phone/call support==|
|Enterprise On-Ramp|~30 min response, some proactive guidance|
|Enterprise|~15 min response, dedicated TAM|

---

## **Migration (Module 12)**

### Migration Flow

```text
Assess → Mobilize → Migrate & Modernize
```

---

### 7 R's

| Strategy   | Meaning                                                                               |
| ---------- | ------------------------------------------------------------------------------------- |
| Rehost     | Lift and shift (as-is) {Rebuild the same thing on a new AWS VM}                       |
| Relocate   | Move infrastructure as-is {Move the VMware platform that's already managing your VMs} |
| Replatform | Lift, tinker, shift {Rehost, but swap one piece for a managed AWS service}            |
| Refactor   | Rewrite the application {for the Cloud}                                               |
| Repurchase | Replace with a new product                                                            |
| Retain     | Keep as-is for now                                                                    |
| Retire     | Delete/decommission                                                                   |

---

### Cloud Adoption Framework (CAF) — 6 perspectives

**Business:** Business · People · Governance

**Technical:** Platform · Security · Operations

> [!important]  CAF = 6 perspectives (3 business + 3 technical) 

---

### Migration Services

- **Migration Hub** — Central dashboard
- **Application Migration Service (MGN)** — Lift-and-shift servers
- **DMS** — Moves database data
- **SCT** — Converts database schema

> [!tip] Same DB type → DMS only Different DB type → SCT (convert schema) then DMS (move data)

---

### Data Transfer

**Online:** DataSync (bulk) · Transfer Family (FTP/SFTP) · Direct Connect (dedicated)

**Offline:** Snow Family (Snowcone / Snowball Edge / Snowmobile)

---

## **Development Services**

### **CodeBuild** — Build + test code

### **CodeDeploy** — Deploy to EC2, Lambda, or on-prem

### **CodePipeline** — CI/CD automation (orchestrates build, test, deploy)

### **X-Ray** — Debugging + distributed tracing

### **Amplify** — Full-stack web/mobile app development

### **AppSync** — GraphQL APIs

---

## **Business Applications**

### **Amazon Connect** — Cloud call center

### **SES** — Email sending service

---

## **End User Computing**

### **AppStream 2.0** — Stream applications to browser

### **WorkSpaces** — Virtual desktops

---

## **IoT Services**

### **IoT Core** — Connect and manage physical devices

---

## **AWS Marketplace & Partner Network**

### **AWS Marketplace** — Buy third-party SaaS, AI/ML tools, analytics tools

### **AWS Partner Network (APN)** — Consulting and vendor partners

---

## **Well-Architected Framework — 6 Pillars**

- Operational Excellence — monitor, automate, improve
- Security — protect and follow best practices
- Reliability — recover and adapt
- Performance Efficiency — right resource for the job
- Cost Optimization — control and reduce costs
- Sustainability — energy-efficient design

> [!important]  Very high-yield exam topic 

---

## **High Yield Exam Facts**

> [!important]  IAM is global 

> [!important]  Lambda max runtime = 15 mins 

> [!important]  CloudTrail = WHO did WHAT 

> [!important]  Config = WHAT is configured 

> [!important]  S3 = object storage 

> [!important]  Security Groups are stateful · NACLs are stateless 

> [!important]  NAT Gateway = outbound only 

> [!important]  Spot = cheapest but interruptible 

> [!important]  CloudFormation = Infrastructure as Code 

> [!important]  VPC Peering is NOT transitive 

> [!important]  Transit Gateway = hub for many VPCs + on-prem 

> [!important]  Multi-AZ = survive failure (HA) — standby is NOT readable 

> [!important]  Read Replica = performance — NOT automatic failover 

> [!important]  Aurora = cloud-native relational DB, up to 5x faster than MySQL RDS 

> [!important]  DynamoDB = serverless, single-digit ms, auto-scales 

> [!important]  High Availability = minimal downtime (active + standby)

> [!important] Fault Tolerance = zero downtime (multiple active)

> [!important] Disaster Recovery = survive regional failure (multiple regions)

> [!important] Business support = first plan with phone access

> [!important] Root user only: close account, change support plan, restore IAM admin

> [!important] SCP sets the ceiling — IAM cannot exceed it