# Cloud Computing — Exam Revision Notes (12 Important Topics)

> **Tip:** Click any arrow (`▸`) below to expand or collapse the answer while revising!

---

- ▸ **1. Introduction to Cloud Computing**
  **Cloud Computing** is the on-demand delivery of computing resources (servers, storage, databases, networking, software) over the internet ("the cloud") with pay-as-you-go pricing.
  * **Key Characteristics (NIST):** On-demand self-service, broad network access, resource pooling, rapid elasticity, and measured service.
  * **Benefits:** Low upfront capital cost, global scalability, high availability, and automatic software updates.
  * 💡 **Memory Trick:** Renting power from a grid instead of buying your own generator.

- ▸ **2. Grid Computing**
  **Grid Computing** is a distributed computing model that links geographically dispersed, heterogeneous computers (often across different organizations) over a network to work together on a single large-scale task.
  * **Key Traits:** Loosely coupled nodes, volunteer or shared institutional resources, middleware-managed scheduling, and high throughput for scientific/research workloads (e.g., protein folding, climate modeling).

- ▸ **3. Cloud Services**
  Cloud services are categorized by the level of abstraction and control provided to the user:
  * **Compute & Containers:** Virtual machines, serverless functions, Kubernetes clusters.
  * **Storage & Databases:** Object storage, block volumes, managed SQL/NoSQL databases.
  * **Networking & Security:** VPCs, load balancers, CDN, IAM, KMS.
  * **AI & Analytics:** Data warehouses, ML pipelines, managed APIs.

- ▸ **4. Virtualization in Cloud**
  **Virtualization** creates virtual versions of physical hardware (servers, storage, networks) so multiple isolated Virtual Machines (VMs) can share one physical host.
  * **Hypervisor (VMM):** Software layer that manages VMs.
    * **Type 1 (Bare-Metal):** Runs directly on hardware (e.g., VMware ESXi, KVM, Hyper-V).
    * **Type 2 (Hosted):** Runs on top of a host OS (e.g., VirtualBox, VMware Workstation).
  * **Value in Cloud:** Multi-tenancy, hardware utilization, live migration, and instant provisioning.

- ▸ **5. Types of Cloud Security**
  Cloud security spans multiple layers of the stack:
  * **Identity & Access Management (IAM):** Authentication, MFA, RBAC, least privilege.
  * **Data Security:** Encryption at rest/in transit, key management, DLP, backups.
  * **Network Security:** Firewalls, security groups, VPC isolation, DDoS protection, WAF.
  * **Compute & Workload Security:** OS patching, container scanning, runtime monitoring.
  * **Governance & Compliance:** Audit logging, posture management (CSPM), regulatory controls.

- ▸ **6. Grid Computing vs. Cluster Computing**

  | Feature | Grid Computing | Cluster Computing |
  | :--- | :--- | :--- |
  | **Hardware** | Heterogeneous (different OS/hardware). | Homogeneous (identical or closely matched nodes). |
  | **Location** | Geographically distributed (WAN/Internet). | Tightly coupled in one location (high-speed LAN). |
  | **Ownership** | Multi-organizational / federated. | Usually single organization. |
  | **Management** | Decentralized middleware. | Centralized cluster scheduler. |

- ▸ **7. Security Challenges in Cloud Computing**
  * **Shared Responsibility Confusion:** Unclear boundaries between provider and customer duties.
  * **Multi-Tenancy Risks:** Data isolation flaws, side-channel risks, or noisy-neighbor impacts.
  * **Misconfiguration & IAM Abuse:** Exposed storage buckets, overly permissive roles, leaked keys.
  * **Data & Compliance:** Cross-border residency laws, supply-chain dependencies, API vulnerabilities.
  * **Mitigation:** Zero Trust, strong IAM/MFA, encryption, automated posture checks, incident response.

- ▸ **8. NIST Architecture for Cloud Computing**
  The NIST reference architecture defines **5 core actors** and their interactions:
  1. **Cloud Consumer:** Uses cloud services and manages SLAs.
  2. **Cloud Provider:** Builds and delivers IaaS/PaaS/SaaS, service orchestration, and security.
  3. **Cloud Auditor:** Independently assesses security, compliance, and performance.
  4. **Cloud Broker:** Manages, aggregates, or intermediates cloud services.
  5. **Cloud Carrier:** Provides network connectivity and transport between consumers and providers.

- ▸ **9. Cloud Deployment Models (Public, Private, Hybrid, Community)**

  | Model | Ownership & Access | Best For |
  | :--- | :--- | :--- |
  | **Public Cloud** | Owned by a third-party provider; open to the public (e.g., AWS, Azure, GCP). | Elastic web apps, startups, variable workloads. |
  | **Private Cloud** | Dedicated to one organization (on-prem or hosted). | Strict compliance, sensitive internal systems. |
  | **Hybrid Cloud** | Combines public and private clouds with data/app portability. | Bursting capacity, gradual migrations. |
  | **Community Cloud** | Shared by organizations with common goals (e.g., healthcare, government). | Sector-specific compliance and shared costs. |

- ▸ **10. Service Models: SaaS, PaaS, and IaaS**

  | Model | What You Manage | Provider Manages | Examples |
  | :--- | :--- | :--- | :--- |
  | **IaaS** (Infrastructure) | OS, runtime, apps, data | Servers, storage, networking, virtualization | Amazon EC2, Azure VMs |
  | **PaaS** (Platform) | Apps, data | OS, runtime, middleware, scaling | Google App Engine, Heroku |
  | **SaaS** (Software) | User config & data only | Entire app, infrastructure, updates | Gmail, Microsoft 365, Notion |

- ▸ **11. Google App Engine & Amazon EC2**
  * **Google App Engine (PaaS):** Managed platform where developers deploy code without managing underlying VMs or OS patching; features automatic scaling and traffic splitting.
  * **Amazon EC2 (IaaS):** Resizable virtual servers in AWS where you choose instance types, AMIs, networking, storage, and scaling policies for full OS-level control.
  * **Core Difference:** EC2 gives maximum infrastructure control; App Engine minimizes operational overhead.

- ▸ **12. Hadoop Framework in Cloud Computing**
  **Apache Hadoop** is an open-source framework for distributed storage and processing of big data across commodity clusters, often deployed on cloud infrastructure (e.g., EMR, Dataproc).
  * **Core Components:**
    * **HDFS:** Distributed file system splitting large files into replicated blocks.
    * **MapReduce:** Parallel batch-processing model (Map filters/sorts, Reduce aggregates).
    * **YARN:** Cluster resource manager and job scheduler.
  * **Cloud Advantage:** Elastic cluster sizing, separation of compute and object storage, and pay-per-job economics.
