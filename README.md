# ☁️ Lesson 01 — Introduction to Cloud Computing and AWS

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazonwebservices&logoColor=white) ![Level](https://img.shields.io/badge/Level-Beginner-brightgreen) ![Exam](https://img.shields.io/badge/Certification-SAA--C03-blue)

> A beginner-friendly guide to cloud computing, its service and deployment models, benefits, and AWS fundamentals.

## 📑 Table of Contents

1. [What is Cloud Computing?](#1-what-is-cloud-computing)
2. [Why Cloud Computing?](#2-why-cloud-computing)
3. [Hosted Services vs Cloud Services](#3-hosted-services-vs-cloud-services)
4. [Cloud Service Models](#4-cloud-service-models)
5. [Cloud Deployment Models](#5-cloud-deployment-models)
6. [Benefits of Cloud Computing](#6-benefits-of-cloud-computing)
7. [What is AWS?](#7-what-is-aws)
8. [Important AWS Services](#8-important-aws-services)
9. [Why AWS?](#9-why-aws)
10. [Real-world Architecture](#10-real-world-architecture)
11. [Exam Focus](#11-exam-focus)
12. [Knowledge Check](#12-knowledge-check)
13. [Quick Revision](#13-quick-revision)

## 1. What is Cloud Computing?

Cloud computing is the **on-demand delivery of IT resources over a network, typically the internet, with pay-as-you-go pricing**. Instead of purchasing and maintaining physical infrastructure, you obtain resources from a Cloud Service Provider (CSP) when needed.

| Resource | Examples |
|---|---|
| Compute | Virtual servers, CPU, RAM |
| Storage | Files, disks, backups |
| Database | SQL and NoSQL |
| Networking | Virtual networks, DNS |
| Security | Firewalls, encryption, access control |
| AI and analytics | Machine learning, data processing |

### 🌍 Real-life analogy: Electricity

| Own a generator | Use an electricity provider |
|---|---|
| Buy equipment upfront | Pay according to consumption |
| Maintain equipment yourself | Provider maintains supply infrastructure |
| Fixed generation capacity | Access additional capacity when available |

Cloud computing follows a similar utility model: rent computing resources instead of buying servers.

```mermaid
flowchart TD
 subgraph Cloud[Cloud Service Provider]
 A[Compute servers] --- B[Storage] --- C[Databases]
 end
 Cloud <--> N[Internet or private network]
 N <--> L[Laptop]
 N <--> M[Mobile]
 N <--> P[Office PC]
```

> **Remember:** The cloud consists of real physical servers, storage, networking equipment, cables and data centers.

## 2. Why Cloud Computing?

Imagine an e-commerce startup purchasing ten servers for ₹10 lakh. If it needs only two, eight are underutilized. If it needs twenty, capacity is insufficient. Hardware failures require repairs, and upfront investment may not be recoverable.

![Server infrastructure](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1000&auto=format&fit=crop)

*Illustrative data center photograph (externally hosted).* 

| Parameter | On-premises | Cloud |
|---|---|---|
| Ownership | Organization | Provider |
| Initial investment | Usually high | Usually lower |
| Deployment | Days to months | Often minutes |
| Scaling | Buy hardware | Provision resources |
| Hardware maintenance | Customer | Provider |
| Payment | Purchase and maintenance | Usage or commitments |
| Physical security | Customer | Provider |
| Global expansion | Difficult | Relatively easy |

## 3. Hosted Services vs Cloud Services

### Hosted service

An application running on a server and accessed remotely through a network. It may be hosted internally or by a third party.

```mermaid
flowchart TD
 S[Internal HR application on physical server] --- SW[LAN switch]
 SW --- E1[Employee 1]
 SW --- E2[Employee 2]
 SW --- V[Corporate VPN / WAN]
```

**Scenario:** A bank hosts its HR application in its head office. Employees access it via LAN, WAN or VPN.

### Cloud service

A service delivered through a cloud environment with capabilities such as on-demand self-service, resource pooling, elasticity and measured usage. Examples: Amazon EC2, S3, Google Drive and Microsoft 365.

| Traditional hosting | Cloud service |
|---|---|
| Often fixed capacity | Elastic capacity |
| Manual provisioning | On-demand provisioning |
| Often fixed charges | Frequently usage-based |
| Manual scaling | Automated scaling possible |

> Internet accessibility alone does not make a service a cloud service. Cloud services can also be accessed privately using VPN, Direct Connect and VPC endpoints.

## 4. Cloud Service Models

The main difference is how much infrastructure and software the customer manages.

| Layer | On-premises | IaaS | PaaS | SaaS |
|---|---|---|---|---|
| Application | Customer | Customer | Customer | Provider |
| Data management | Customer | Customer | Customer | Shared responsibilities |
| Runtime / middleware | Customer | Customer | Provider | Provider |
| Operating system | Customer | Customer | Provider | Provider |
| Virtualization | Customer | Provider | Provider | Provider |
| Physical servers, storage, networking | Customer | Provider | Provider | Provider |

*Simplified model: customers retain responsibilities for data handling, identities, permissions and configurations. Exact boundaries vary by service.*

### 4.1 IaaS — Infrastructure as a Service

Rent virtual servers, storage and networking. You manage the guest OS, applications and patches. **Example: Amazon EC2.** Launch Ubuntu, install Apache and deploy your website.

### 4.2 PaaS — Platform as a Service

Use a managed application platform and focus on code and deployment. **Example: AWS Elastic Beanstalk.** Deploy a Python application while the platform orchestrates infrastructure provisioning. Customers still manage code, data and relevant platform settings.

### 4.3 SaaS — Software as a Service

Consume a ready-to-use application without managing its underlying infrastructure. **Examples:** Gmail, Microsoft 365, Salesforce.

### 🍕 Pizza analogy

| Model | Analogy | Memory trick |
|---|---|---|
| On-premises | Make pizza from scratch | Manage everything |
| IaaS | Ready-to-bake pizza | Host |
| PaaS | Pizza delivery | Build |
| SaaS | Eat at a restaurant | Consume |

```mermaid
flowchart LR
 A[On-premises] --> B[IaaS] --> C[PaaS] --> D[SaaS]
 D --> E[Less infrastructure management by customer]
```

## 5. Cloud Deployment Models

Service models describe what you manage; deployment models describe how and where the environment is deployed.

### Public cloud

Provider-operated infrastructure available to multiple customers, with logically isolated resources. Examples: AWS, Azure, Google Cloud.

### Private cloud

Cloud infrastructure dedicated to one organization, hosted internally or externally. Example: an organization using OpenStack to provide self-service VMs. A conventional data center is not automatically a private cloud.

### Hybrid cloud

Integrates public cloud and private cloud or on-premises infrastructure.

```mermaid
flowchart LR
 subgraph DC[Bank data center]
 DB[Core banking database] --- FW[Firewall]
 end
 FW <-->|IPsec Site-to-Site VPN| GW
 subgraph AWS[AWS Cloud]
 GW[AWS VPN gateway] --- EC2[Application servers]
 end
```

**Scenario:** A bank retains its database on-premises and hosts customer-facing applications on AWS. Services for hybrid connectivity include AWS Site-to-Site VPN, Direct Connect, Transit Gateway and Outposts.

### Multi-cloud

Using multiple cloud providers, e.g. AWS for applications, Azure for enterprise workloads and Google Cloud for analytics. Multi-cloud and hybrid cloud are distinct concepts.

> **Exam trap:** Public cloud does not mean publicly accessible data.

## 6. Benefits of Cloud Computing

### 6.1 Flexibility, Scalability and Elasticity

An e-commerce site may need more servers during a festival sale and fewer afterward.

| Condition | Concurrent users | Servers needed |
|---|---:|---:|
| Normal | 2,000 | 2 |
| Sale | 10,000 | 10 |
| Peak | 20,000 | 20 |
| After sale | 2,000 | 2 |

*Hypothetical assumption: one server handles 1,000 users.*

```mermaid
flowchart TD
 U[Customers] --> LB[Load Balancer]
 LB --> A[EC2 1]
 LB --> B[EC2 2]
 LB -. During peak demand .-> C[Additional EC2 instances]
 ASG[Auto Scaling Group] -. adjusts capacity .-> C
```

| Scalability | Elasticity |
|---|---|
| Ability to handle growth | Adjust capacity to changing demand |
| Manual or automatic | Typically dynamic and automated |
| 2 to 20 servers | 2 to 20 to 2 servers |

```mermaid
flowchart LR
 A[4 GB RAM server] -->|Vertical: scale up| B[16 GB RAM server]
 C[2 servers] -->|Horizontal: scale out| D[8 servers]
```

Vertical scaling increases individual machine capacity; horizontal scaling increases machine count. Scale down and scale in are their respective reverse operations. Vertical scaling may require downtime; horizontal scaling can avoid downtime with proper design.

### 6.2 Controlled Capital Expenditure

**CapEx:** Upfront spending on long-term assets. **OpEx:** Ongoing expenses such as electricity, maintenance and cloud usage.

| Hypothetical cost | On-premises | Cloud |
|---|---:|---:|
| Upfront | ₹5,00,000 | ₹0 |
| Monthly | ₹10,000 | ₹25,000 |
| 12 months | ₹6,20,000 | ₹3,00,000 |
| 60 months | ₹11,00,000 | ₹15,00,000 |

These are illustrative costs, not AWS prices. Cloud is not always cheaper; utilization, architecture and pricing matter.

### 6.3 Stop Guessing Capacity

- **Over-provisioning:** Buying excess capacity, wasting money.
- **Under-provisioning:** Insufficient capacity, causing slowdowns or outages.

```mermaid
xychart-beta
 title "Illustrative demand versus fixed capacity"
 x-axis [Mon, Tue, Wed, Thu, Fri, Sat, Sun]
 y-axis "Capacity units" 0 --> 20
 line [4, 5, 8, 18, 16, 7, 4]
 line [10, 10, 10, 10, 10, 10, 10]
```

The fluctuating line represents demand; the flat line represents fixed capacity. Elasticity helps match resources to demand, subject to quotas and scaling delays.

### 6.4 Disaster Recovery (DR)

If a primary data center is damaged by flooding, a properly designed recovery solution can restore services elsewhere.

```mermaid
flowchart LR
 P[Primary Region] -->|Replication / backups| R[Recovery Region]
 F[Primary failure] --> R
 R --> S[Restore or fail over services]
```

| Metric | Meaning | Example |
|---|---|---|
| RTO | Maximum acceptable recovery time | 30 minutes |
| RPO | Maximum acceptable data loss measured in time | 5 minutes |

AWS services: AWS Backup, S3, Elastic Disaster Recovery, Route 53.

### 6.5 Software Updates and Maintenance

Traditional environments may require WSUS and dedicated staff for patching. Managed cloud services reduce this burden, but AWS does not patch everything.

| Component | Responsibility |
|---|---|
| Physical hardware and virtualization | AWS |
| EC2 guest OS and installed software | Customer |
| RDS underlying OS | AWS |
| Application code | Customer |

AWS Systems Manager Patch Manager can automate supported EC2 patching tasks.

### 6.6 Data Accessibility

Authorized employees can access cloud-hosted documents from different locations and devices. For example, a distributed project team uploads site photographs to S3 and authorized reviewers access them remotely. Authentication and permissions remain necessary.

### 6.7 Security

| Mechanism | AWS service |
|---|---|
| Identity and permissions | IAM |
| Encryption keys | KMS |
| Packet filtering | Security Groups, Network ACLs |
| Network firewall | AWS Network Firewall |
| Web application protection | WAF |
| DDoS protection | Shield |
| Threat detection | GuardDuty |
| API activity auditing | CloudTrail |

#### Shared Responsibility Model

```mermaid
flowchart TD
 subgraph Customer[Customer: Security IN the cloud]
 C[Data, IAM permissions, applications, EC2 guest OS, security configurations]
 end
 subgraph Provider[AWS: Security OF the cloud]
 A[Physical servers, networking, facilities, virtualization, power and cooling]
 end
 Customer --- Provider
```

**Scenario:** An EC2 Security Group accidentally permits SSH from the entire internet. The customer is responsible for correcting this configuration. Responsibilities vary by service.

### 6.8 Competitiveness and Agility

A startup can provision servers and networks in minutes instead of waiting for hardware delivery, allowing faster experimentation and product launches.

### 6.9 Virtually Unlimited Storage

Amazon S3 is object storage for files, photographs, videos, logs and backups. Organizations can grow from megabytes to petabytes without purchasing disks. Storage is virtually unlimited in aggregate, subject to service-specific limits and charges.

### 6.10 Speed, Performance and Global Reach

Deploy workloads closer to customers to reduce latency. An Indian company may deploy in Mumbai and expand to a European Region. CloudFront caches supported content closer to users.

## 7. What is AWS?

**Amazon Web Services (AWS)** is Amazon's cloud computing platform, offering compute, storage, networking, database, security and other services. AWS launched its foundational cloud services in 2006.

| Term | Meaning |
|---|---|
| Cloud computing | Technology and service delivery model |
| CSP | Cloud Service Provider |
| AWS | Amazon's cloud platform |
| EC2 | Compute service |
| S3 | Object storage service |

Other providers include Microsoft Azure, Google Cloud, Oracle Cloud Infrastructure and IBM Cloud.

## 8. Important AWS Services

| Service | Category | Purpose |
|---|---|---|
| EC2 | Compute | Virtual servers |
| S3 | Storage | Object storage |
| EBS | Storage | Virtual block disks |
| VPC | Networking | Logically isolated networks |
| RDS | Database | Managed relational databases |
| IAM | Security | Identities and permissions |
| ELB | Networking | Distribute traffic |
| EC2 Auto Scaling | Compute | Adjust instance capacity |
| Route 53 | DNS | DNS resolution and routing |
| Lambda | Serverless | Execute code without managing servers |
| CloudWatch | Monitoring | Metrics, logs and alarms |
| CloudFront | CDN | Global content delivery |

## 9. Why AWS?

### Six major advantages

1. Trade fixed expense for variable expense.
2. Benefit from massive economies of scale.
3. Stop guessing capacity.
4. Increase speed and agility.
5. Stop spending money running data centers.
6. Go global in minutes.

### Global infrastructure

```mermaid
flowchart TD
 subgraph Region[AWS Region]
 direction LR
 subgraph AZ1[Availability Zone A]
 D1[Data center infrastructure]
 end
 subgraph AZ2[Availability Zone B]
 D2[Data center infrastructure]
 end
 subgraph AZ3[Availability Zone C]
 D3[Data center infrastructure]
 end
 D1 --- D2 --- D3
 end
 U[Users] --> E[CloudFront edge location]
 E --> Region
```

- **Region:** Separate geographic area.
- **Availability Zone:** Isolated infrastructure location within a Region, comprising one or more data centers.
- **Edge location:** Used by services such as CloudFront to deliver content closer to users.

A properly designed Multi-AZ application can continue operating when one AZ fails.

### Other advantages

Managed services such as RDS reduce administration. AWS offers encryption, auditing and compliance capabilities, while customers remain responsible for their workloads. Automation is possible through the Console, CLI, SDKs, APIs, CloudFormation and Terraform.

AWS is not universally the best provider; evaluate cost, compliance, service availability, existing technology and expertise.

## 10. Real-world Architecture

### 🛒 Highly available e-commerce application

```mermaid
flowchart TD
 U[Customers] -. DNS lookup .-> DNS[Route 53]
 U --> CF[CloudFront]
 CF --> ALB
 CF --> S3[Amazon S3 product images]
 subgraph Region[AWS Region]
 subgraph VPC[Amazon VPC]
 ALB[Application Load Balancer]
 subgraph AZ1[Availability Zone A]
 E1[EC2 application server]
 R1[(RDS primary)]
 end
 subgraph AZ2[Availability Zone B]
 E2[EC2 application server]
 R2[(RDS standby)]
 end
 ALB --> E1 & E2
 E1 & E2 --> R1
 R1 -. replication .-> R2
 ASG[EC2 Auto Scaling] -. manages .-> E1 & E2
 end
 end
```

| Requirement | Solution |
|---|---|
| Host application | EC2 |
| Private network | VPC |
| Distribute traffic | Application Load Balancer |
| Festival sale demand | Auto Scaling |
| Orders and customer data | RDS |
| Product images | S3 |
| Domain resolution | Route 53 |
| Faster delivery | CloudFront |
| Application protection | WAF, Security Groups |
| Monitoring | CloudWatch |
| Permissions | IAM |

*Conceptual architecture, not a complete deployment blueprint. Route 53 resolves DNS rather than forwarding application traffic. The traditional RDS Multi-AZ standby is for failover, not read scaling.*

## 11. Exam Focus

| Concept | Key distinction |
|---|---|
| Scalability | Handle growth |
| Elasticity | Adjust capacity with demand |
| High availability | Minimize downtime |
| Fault tolerance | Continue despite component failure |
| Disaster recovery | Restore after disaster |
| Durability | Protect against data loss |
| Agility | Deploy quickly |
| CapEx / OpEx | Upfront investment / ongoing expenses |

> [!IMPORTANT]
> Cloud is not automatically cheaper, secure, highly available or disaster-proof. These outcomes depend on architecture and configuration. Public cloud does not imply public data. AWS does not patch every guest OS. Private cloud connectivity is possible without public internet access.

## 12. Knowledge Check

### Q1. A startup needs virtual servers without purchasing hardware. Which service model?
A. SaaS · B. IaaS · C. PaaS · D. Traditional hosting only
<details><summary>Answer and explanation</summary>

**B — IaaS.** Rent infrastructure while managing the guest OS and applications.
</details>

### Q2. Servers automatically increase from 3 to 15 during a sale and return to 3 afterward. Which characteristic?
A. Durability · B. DR · C. Elasticity · D. Vertical scaling
<details><summary>Answer and explanation</summary>

**C — Elasticity.** Capacity increases and decreases dynamically with demand.
</details>

### Q3. A bank retains its database on-premises and runs applications in AWS via VPN. Which model?
A. Public only · B. Private only · C. SaaS · D. Hybrid
<details><summary>Answer and explanation</summary>

**D — Hybrid cloud.** It integrates on-premises and public cloud environments.
</details>

### Q4. Who patches the EC2 guest OS?
A. AWS · B. Customer · C. ISP · D. Hardware manufacturer
<details><summary>Answer and explanation</summary>

**B — Customer.** AWS manages the underlying infrastructure.
</details>

### Q5. Which benefit avoids large upfront server purchases?
A. Trade fixed expense for variable expense · B. Encryption · C. Fault tolerance · D. Packet filtering
<details><summary>Answer and explanation</summary>

**A.** Usage-based pricing reduces upfront infrastructure investment.
</details>

### Q6. A developer wants a managed platform for application code. Which model?
A. On-premises · B. IaaS · C. PaaS · D. Colocation
<details><summary>Answer and explanation</summary>

**C — PaaS.** The provider manages much of the application platform.
</details>

### Q7. Which service provides object storage?
A. EC2 · B. VPC · C. Route 53 · D. S3
<details><summary>Answer and explanation</summary>

**D — Amazon S3.** It stores objects such as files and backups.
</details>

### Q8. A company can tolerate losing at most 10 minutes of data. Which metric?
A. RTO · B. RPO · C. Latency · D. Availability
<details><summary>Answer and explanation</summary>

**B — RPO.** Recovery Point Objective measures acceptable data loss in time.
</details>

## 13. Quick Revision

| Question | Answer |
|---|---|
| What is cloud computing? | On-demand IT resources with usage-based pricing |
| What is AWS? | Amazon's cloud computing platform |
| Why cloud? | Flexibility, agility, elasticity and global reach |
| Why AWS? | Global infrastructure, managed services, security and integration |
| IaaS? | Rent infrastructure |
| PaaS? | Deploy on a managed platform |
| SaaS? | Consume ready-to-use software |
| Public cloud? | Provider-operated cloud for multiple customers |
| Private cloud? | Cloud dedicated to one organization |
| Hybrid cloud? | Integrated public and private/on-premises environments |
| Elasticity? | Adjust capacity to demand |
| Shared responsibility? | AWS secures the cloud; customers secure their workloads |

### 📚 Further reading

- [AWS — What is cloud computing?](https://aws.amazon.com/what-is-cloud-computing/)
- [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [AWS Solutions Architect Associate](https://aws.amazon.com/certification/certified-solutions-architect-associate/)

---

**Key takeaway:** AWS provides the building blocks. A Solutions Architect combines them to design secure, resilient, high-performing and cost-optimized solutions.

*Based on Lesson 1 lecture material and the accompanying expanded learning explanation. Diagrams and numerical examples are illustrative. External image and reference links require internet access.*
