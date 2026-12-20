## IAM (Identity & Access Management)
**Authentication** = Proving who you are → IAM Users
**Authorization** = What you can do → IAM Policies

---
### IAM Users

- Each person needing AWS access gets their own IAM user.
- Users authenticate individually (unique credentials).

---

### IAM Policies

Policies are JSON documents that define permissions.

#### Four Key Elements

```
| Element  | Purpose                                          |
|----------|--------------------------------------------------|
| Version  | Policy language version — always use 2012-10-17  |
| Effect   | Allow or Deny access                             |
| Action   | What action is permitted/denied (e.g. * = all)   |
| Resource | What resource it applies to (e.g. * = all)       |
```

> `*` is a wildcard meaning **everything** — all actions or all resources.

IAM policy example:
Admin- 
```JSON
{
"Version": "2012-10-17",
"Statement": [{
"Effect": "Allow",
"Action": "*",
"Resource": "*"
}]
}
```

a more granular Policy- 
```JSON
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyS3AccessOutsideMyBoundary",
      "Effect": "Deny",
      "Action": [
        "s3:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:ResourceAccount": [
            "222222222222"
          ]
        }
      }
    }
  ]
}
```



### IAM Roles

- Provide **temporary credentials** — no static username/password.
- Credentials are assumed programmatically and expire after a configurable duration.
- Automatically rotated on expiry.

**Use cases:**
- Give an AWS resource access to another resource
    - Example: EC2 instance assumes a role → accesses S3 bucket.
- Give **external users / contractors** access via an Identity Provider (federated users).

---
### IAM Identity Center

- Centralized way to manage access across multiple AWS accounts and applications.
- Replaces managing individual IAM users per account.

> Think of it as single sign-on (SSO) for AWS.

## Compute
### EC2 
EC2 -> pay per second or hour depending on instance

Amazon Machine Image (AMI) - how you want your EC2 instance to be configured 
- Root Volume template
	- Typically contains OS
	- Applications pre-installed on instance at boot
- Launch permissions
- Block device mapping


EC2 instance
![[Screenshot_23-5-2026_221012_skillbuilder.aws.jpeg]]![[Screenshot_24-5-2026_211141_skillbuilder.aws.jpeg]]
## EC2 Instance States

### Pending

- Instance is initializing (copying AMI to root device, setting up networking).
- **Billing has not started yet.**

### Running

- Instance is live and ready to use.
- **Billing starts here.**
- Available actions: reboot, stop, stop-hibernate, terminate.

### Reboot

- Equivalent to an OS restart — the instance stays on the **same host**.
- Retains: public DNS, public/private IPv4, IPv6, and instance store data.
- Instance is **still live** so you are still billed

### Stop / Stopped

- Instance shuts down. Can only be used on **EBS-backed instances**.
- On restart, the instance **may move to a different physical host**.
- Retains: private IPv4 and IPv6 addresses.
- **RAM contents are lost.**
- No compute charges while stopped, but **EBS storage is still billed.**
- You can modify instance attributes (e.g., instance type) while stopped.

### Terminate

- Instance is permanently destroyed.
- Instance store data is wiped.
- Both public and private IPs are released.


- **Billing stops when state changes to "shutting down."**

---

## Stop vs. Stop-Hibernate

|              | Stop        | Stop-Hibernate                                  |
| ------------ | ----------- | ----------------------------------------------- |
| RAM contents | Lost        | Saved to EBS root volume                        |
| Start time   | Normal boot | Faster (resumes from saved state)               |
| Requirement  | EBS-backed  | Hibernation must be enabled + prerequisites met |

**Key idea:** Hibernate = suspend-to-disk. The OS saves RAM to EBS so the instance can resume where it left off.


## Containers 

A container is a standardized unit that packages your code and its dependencies.
- portable + easy to deploy/run

Containers share the same operating system and kernel as the host that they exist on. But virtual machines contain their own operating system.

If you’re trying to manage your compute at a large scale (aka run a bunch of containers), you should consider the following:
- How to place your containers on your instances
- What happens if your container fails
- What happens if your instance fails
- How to monitor deployments of your containers

This coordination is handled by a container orchestration service.
### Orchestration
##### Amazon Elastic Container Service (Amazon ECS)
An ECS container is called a task.
Amazon ECS runs on AWS native technology.
 . With Amazon ECS, your containers are defined in a task definition that you use to run an individual task or a task within a service.You have the option to run your tasks and services on a serverless infrastructure that's managed by another AWS service called AWS Fargate. 
 Alternatively, for more control over your infrastructure, you can run your tasks and services on a cluster of EC2 instances that you manage. (you need to download ECS into your EC2 instance).This instance is called a container instance.

example task definition:
```JSON
{
"family": "webserver",
"containerDefinitions": [ {
"name": "web",
"image": "nginx",
"memory": "100",
"cpu": "99"
} ],
"requiresCompatibilities": [ "FARGATE" ],
"networkMode": "awsvpc",
"memory": "512",
"cpu": "256"
}
```

##### Amazon Elastic Kubernetes Service (Amazon EKS)
the machine that runs the containers is called a worker node or Kubernetes node.
An EKS container is called a pod.. Amazon EKS runs on Kubernetes.


## Serverless Compute
sometimes you want complete control (EC2)
while other times you just want convience (fargate/Lambda) 

serverless = you do not worry about underlying infra set up, only code.

##### AWS Fargate
Fargate abstracts the EC2 instance so that you’re not required to manage the underlying compute infrastructure.

##### AWS Lambda
Lambda allows you to package and upload your code to the Lambda service, creating what is called a Lambda function. Lambda functions run in response to triggers. You can configure a trigger for when you want your function to run





## Networking
Networking is how you connect computers around the world and allow them to communicate with one another.

---

### IP Addresses

- Every computer needs a unique IP address to communicate — like a mailing address.
- Usually is in Binary format
- Displayed in **decimal format (IPv4)** — e.g. `192.168.1.30`

---
### Classless Inter-Domain Routing (CIDR) 
- Represents a **range** of IP addresses.
- Example: `192.168.1.0/24`
    - `/24` = the first 24 bits are fixed.
    - Remaining 8 bits are flexible → 256 possible addresses (`192.168.1.0` to `192.168.1.255`).
![[Pasted image 20260525151556.png]]

---

### VPC (Virtual Private Cloud)

Your private, isolated network in AWS.

**To create a VPC you need:**

- Region
- IP Range (CIDR block)

**Console path:** `VPC → Your VPCs → Create VPC → name + CIDR`

---

### Subnets

Subdivisions of a VPC. Isolate resources within specific Availability Zones.

**To create a subnet you need:**

- VPC
- Availability Zone (AZ)
- IP Range (subset of the VPC CIDR)

**Console path:** `VPC → Subnets → Create Subnet → VPC ID + name + AZ + CIDR`

#### AWS Reserved IPs (per subnet)

AWS always reserves **5 IP addresses** per subnet for routing, DNS, and network management.

**Example:**

```
VPC: 10.0.0.0/22 = 1,024 total IPs
÷ 4 subnets = 256 IPs each
- 5 reserved = 251 usable per subnet
```

---

### Internet Gateway (IGW)

Connects your VPC to the internet.

**Console path — Create:** `VPC → Internet Gateways → Create Internet Gateway → name`

**Console path — Attach to VPC:** `Internet Gateways → Actions → Attach to VPC → select VPC`

---

### Route Tables


![[Pasted image 20260525154501.png]]

for AWS to configure VPC appropriately, AWS reserved 5 IP addresses in each subnet. 
These 5 are used for routing, DNS, and network management.
i.e. VPC w/ 10.0.0.0/22 = 1,024 IP addresses. 
1,024 / 4 subnets = 256 IP addresses per subnet
256 - 5 (reserved by AWS) = 251 per subnet 
![[Pasted image 20260525155952.png]]


Defines where network traffic is directed — at VPC or subnet level.

**Default (Main) Route Table rules:**
- Cannot be deleted.
- Cannot be replaced by a gateway route table.
- Can be replaced by a custom subnet route table.
- Routes can be added, removed, or modified.
- Subnets not explicitly associated default to the main route table.
- By default, allows local traffic between all subnets in the VPC.

it allows traffic between all subnets local to VPC, able to communicate locally by default
**Console path:** `VPC → Route Tables`

---
#### Public vs. Private Subnets

- The subnet itself doesn't determine public/private — **the associated route table does.**
- If the route table has a route to an IGW → **public subnet.**
- No IGW route → **private subnet.**

**To make a subnet public:**

`VPC → Route Tables → Create Route Table → name + VPC`

- Edit Routes → add `0.0.0.0/0` → target = Internet Gateway
- Subnet Associations → Edit → select public subnets → Save


![[Pasted image 20260525165130.png]]

---

### VPC Security
```
| Feature       | Level             | Default                    | Stateful?  |
|---------------|-------------------|----------------------------|------------|
| Network ACL   | VPC (all subnets) | Allow all in & out         | Stateless  |
| Security Group| Subnet/Instance   | Block all in, allow all out| Stateful   |
```

- **Stateless (ACL):** Every request and response is evaluated independently.
- **Stateful (Security Group):** If inbound traffic is allowed, the response is automatically allowed.



## Storage

#### File Storage
Organized in a tree-like hierarchy
usecases:
- web serving 
- analystics
- media & entertainment
- home directories

EFS = set and forget that grows and shrinks with amount of files.
only pay for storage used and can choose range of storage class (standard/multiAZ vs one zone)

FSx -> more broad with other file systems besides linux 
#### Block Storage
EC2 has an instance storage that is attached that acts as storage and is temporary (built-in drive)
block storage splits files into fixed-size chunks of data called blocks w/ their own addresses. Each block = individual piece of data storage. 

if you want to change 1 character in a file, you would just change the block/piece of file that contains character. 

optimized for low-latency operations (high performance workloads/transactions, I/O intensive)
- transactional workloads
- containers
- virtual machines

EBS directly replaces EC2 instance storage 
organized into two main categories: solid-state drives (SSDs) and hard-disk drives (HDDs).
SSDs are used for transactional workloads with frequent read/write operations with small I/O size. HDDs are used for large streaming workloads that need high throughput performance.  AWS offers two types of each.

auto replicated in AZ
when activated all EBS support encryption
persistent
EBS backups = incremental snapshots (uses S3 under the hood)

1:1 - most are connected to 1 EC2 instance at a time (can only attach to EC2)
size limitations
Meaning, you can run out of storage and u can't pull out whatever is stored that's already connected to 1 EC2 instance
#### Object Storage
Objects are treated as a single distinct unit of data when stored. 
stored in a flat structure (no folders/dir/hierarchies), each has unique identifiers

if u change a character in an object -> the entire object must be updated 

is unlimited, is high in availability (multi-AZ storage)
S3 -> does not need to be tied down to a compute 
-data archiving
-backup and recovery
-rich media


Actually using S3
- create a bucket (unique) for HTTP
- click on the bucket -> upload -> add files 
- click on the uploaded object -> has meta data + URL of the object

Accessing objects in S3 
- all object URLs are private by default

The object key (key name) uniquely identifies the object in an Amazon S3 bucket. When you create an object, you specify the key name
![[Pasted image 20260530151333.png]]


Can attach S3 bucket policy 
- JSON 
- specify what actions are allowed/denied on the bucket 
- can only be placed on buckets

You are able to manage lifecycle via 
1. manually changing the S3 bucket type
2. automate it 
		- **Transition actions** define when objects should transition to another storage class.
		- **Expiration actions** define when objects expire and should be permanently deleted.



**Relating back to traditional storage systems  

If you have worked with on-premises storage, you might already be familiar with block, file, and object storage. Consider the following technologies and how they relate to systems that you might have seen before:

-   **Block storage** in the cloud is analogous to direct-attached storage (DAS) or a storage area network (SAN).

- **File storage** systems are often supported with a network-attached storage (NAS) server.

Adding storage in a traditional data center is a rigid process—the storage solutions must be purchased, installed, and configured. With cloud computing, the process is more flexible. You can create, delete, and modify storage solutions within a matter of minutes.)

## Databases

Unmanaged databases = responsible for all aspects of operation, with AWS u manage everything but hardware and underlying infra

Managed databases = shift more work to AWS, 


Amazon RDS -> placed into a subnet (bound to 1 AZ), 
- supports most of the popular RDBMSs (Oracle, SQL Server, MySQL, PostgreSQL, MariaDB, Aurora)
- built from compute and storage (DB instance), underneath is an EC2 instance (however RDS manages it instead of EC2 console)
- RDS multi-AZ deployment, managed data replication & failover

Amazon Aurora = large amount of data, high availability, low latency (compatible w/ mysql and postgresql)
- data is stored in cluster volumes (single virtual columes that use solid state drives/SSDs)
- cluster volume contains copies of data accross 3 AZs in a region
- nonpersistent, temp files, Aurora uses local storage

RDS is charged per hour of runtime

Amazon DynamoDB (NoSQL DB) - key, value pairs

DynamoDB is charged by usable of table and amount of data you are reading from table.

DocumentDB = file DB w/ mongoDB feel
DocumentDB is good for content management, catalogs, user profiles 
need to define Partition key (primary key, that makes a item unique)
each item in table has attributes ie employee item has attributes name, age, position
encrypted at rest via AWS KMS

Nepttune = graph DB

Amazon ElastiCache = fully managed in-memory caching (Redis/Memcaches)
Amazon MemoryDB for Redis= Redis-compable, durable, in-memory DB service. Microsecond read latency, single-digit millisecond write latency, high throughput, multiAZ.

Amazon Keyspaces (for Apache Cassandra)= high-volume applications w/ pattern, mainly for Cassandra.

Amazon Timestream = fast scalable, serverless DB service for IoT
![[Pasted image 20260601230930.png]]

# Monitoring, load balancing, and Scaling
Monitoring- use metrics to monitor health and answer questions 
S3 metrics: size of objects in a bucket, # of objects stored in bucket, # HTTP request made to a bucket
RDS metrics: DB connections, CPU utilization of an instance, Disk space consumption
EC2 metrics: CPU utilization, network utilization, disk performance, status checks


At a high level client -> ELB -> one of the EC2 instance 
so the ELB looks like a single point of failure
however this is not the case 
ELB is highly available, automatically scalable, a region service

ELB supports 2 health checks 
- Establishing a connection to a backend EC2 instance using TCP and marking the instance as available if the connection is successful.
    
- •
    
    Making an HTTP or HTTPS request to a webpage that you specify and validating that an HTTP response code is returned.

types of Load balancers 
Application Load balancer Layer7: HTTP/HTTPS
need:
- Listener - client side, provide a port to listen to
- Target group - group of backend resource that u want to split incoming traffic
- Rule - associate a target group to listener. Made of 2 conditions: source IP address of client, decide which target group to send the traffic to

internet-facing :route internet -> backend service  
internal facing :  private IP -> private IP i.e. web tier to app tier


Network Load Balancer Layer 4: TCP/UDP/TLS
Gateway Load Balancer Layer 3+4 IP
![[Pasted image 20260603230606.png]]

AWS Cloud Adoption Framework (CAF)



