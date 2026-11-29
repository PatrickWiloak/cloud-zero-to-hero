# IBM Cloud Advocate - RETIRED

## Important Notice

**This exam was retired: IBM withdrew the certification on December 31, 2025, and the credential expired on September 30, 2026** ([IBM certification page](https://www.ibm.com/training/certification/ibm-certified-advocate-cloud-v2-C9003700), read 2026-11-22). This guide now describes a withdrawn exam and is kept as IBM Cloud background reading; there is no exam to book. IBM's other entry credential, Technical Advocate - Cloud v5 (exam C1000-170: 64 questions, 42 to pass, 90 minutes), was withdrawn on the same date. This guide's earlier codes C1000-176 and C1000-170 were both wrong for the Advocate exam.

The IBM Cloud Advocate certification validates foundational knowledge of IBM Cloud services, solutions, and use cases. This entry-level certification demonstrates understanding of cloud computing concepts and the ability to advocate for IBM Cloud solutions to business and technical stakeholders.

## 📋 Quick Links

- [**Fact Sheet**](fact-sheet.md) - Exam logistics and objectives
- [**Practice Plan**](practice-plan.md) - Structured study schedule

## 📚 Study Materials

### Core Notes
- [Cloud Fundamentals And IBM Cloud Overview](notes/01-cloud-fundamentals-and-ibm-cloud-overview.md)
- [Core Services](notes/02-core-services.md)
- [AI Devops And Security](notes/03-ai-devops-and-security.md)
## 🎯 Exam Details (IBM page, read 2026-11-22)

- **Certification**: IBM Certified Advocate - Cloud v2
- **Exam Code**: C1000-142 (IBM Cloud Advocate v2)
- **Status**: Withdrawn 2025-12-31; credential expired 2026-09-30
- **Duration**: 90 minutes
- **Number of Questions**: 65
- **Passing Score**: 39 of 65 correct
- **Cost, validity, languages, delivery**: Not stated on the IBM page read

## 📖 Exam Topics

### 1. Cloud Computing Fundamentals (15%)

#### Cloud Computing Basics
- **Cloud Service Models**
  - Infrastructure as a Service (IaaS)
  - Platform as a Service (PaaS)
  - Software as a Service (SaaS)
  - Function as a Service (FaaS)

- **Cloud Deployment Models**
  - Public cloud
  - Private cloud
  - Hybrid cloud
  - Multicloud strategies

- **Cloud Benefits**
  - Cost efficiency and pay-as-you-go
  - Scalability and elasticity
  - Global reach and availability
  - Innovation and agility

#### IBM Cloud Overview
- **IBM Cloud Platform**
  - Global infrastructure (regions and zones)
  - Account types and pricing models
  - IBM Cloud catalog organization
  - Resource groups and tagging

- **IBM Cloud Differentiation**
  - Enterprise focus and security
  - Hybrid cloud with Red Hat OpenShift
  - AI leadership with Watson
  - Industry-specific solutions

### 2. Compute Services (15%)

#### Virtual Servers and Bare Metal
- **Virtual Servers for VPC**
  - Instance profiles and families
  - Public vs reserved virtual servers
  - Auto Scale for VPC
  - Custom images

- **Bare Metal Servers**
  - High-performance dedicated servers
  - GPU servers for AI/ML workloads
  - SAP-certified servers

- **VMware Solutions**
  - VMware as a Service
  - VMware Cloud Foundation
  - Hybrid cloud scenarios

#### Serverless Compute
- **Code Engine**
  - Fully managed serverless platform
  - Deploy containerized apps and batch jobs
  - Auto-scaling and scale-to-zero
  - Event-driven workloads

- **IBM Cloud Functions**
  - Apache OpenWhisk-based serverless
  - Function triggers and actions
  - Integration with IBM Cloud services

### 3. Storage and Data Services (12%)

#### Storage Solutions
- **Cloud Object Storage**
  - S3-compatible object storage
  - Storage classes (Standard, Vault, Cold Vault, Flex)
  - Immutable Object Storage for compliance
  - Aspera for high-speed transfer

- **Block Storage for VPC**
  - Persistent block storage for VPC
  - Performance tiers (3 IOPS/GB, 5 IOPS/GB, 10 IOPS/GB, Custom)
  - Snapshots and encryption

- **File Storage for VPC**
  - NFS-based shared file storage
  - Integration with VPC compute

#### Database Services
- **Databases for IBM Cloud**
  - IBM Cloud Databases for PostgreSQL
  - IBM Cloud Databases for MongoDB
  - IBM Cloud Databases for MySQL
  - IBM Cloud Databases for Redis
  - IBM Cloud Databases for Elasticsearch

- **Db2 on Cloud**
  - Managed SQL database
  - High availability and disaster recovery
  - Oracle compatibility features

- **Cloudant**
  - NoSQL JSON database (CouchDB-based)
  - Global replication
  - Serverless pricing

### 4. Networking (10%)

#### VPC Networking
- **Virtual Private Cloud**
  - Subnets and IP addressing (CIDR)
  - Security groups and network ACLs
  - Public gateways and floating IPs
  - VPN for VPC

- **Load Balancers**
  - Application Load Balancer for VPC
  - Network Load Balancer for VPC
  - Health checks and SSL termination

#### Global Networking
- **Cloud Internet Services (CIS)**
  - Cloudflare-powered CDN and security
  - DDoS protection
  - Web Application Firewall (WAF)
  - Global load balancing

- **Transit Gateway**
  - Connect multiple VPCs
  - On-premises connectivity
  - Cross-region routing

- **Direct Link**
  - Dedicated private connectivity
  - Direct Link Connect and Direct Link Dedicated

### 5. Containers and Kubernetes (15%)

#### Kubernetes Service
- **IBM Kubernetes Service (IKS)**
  - Managed Kubernetes clusters
  - Worker pools and zones
  - Persistent storage with IBM Cloud
  - Cluster autoscaling

#### Red Hat OpenShift
- **Red Hat OpenShift on IBM Cloud**
  - Enterprise Kubernetes platform
  - Developer productivity tools
  - Built-in security and compliance
  - Hybrid cloud with OpenShift

- **OpenShift Features**
  - S2I (Source-to-Image) builds
  - Operators for application management
  - OpenShift Pipelines (Tekton)
  - OpenShift Service Mesh (Istio)

#### Container Registry
- **IBM Cloud Container Registry**
  - Private container image registry
  - Vulnerability Advisor for security
  - Image retention policies
  - Multi-region support

### 6. AI, Machine Learning, and Data Analytics (12%)

#### Watson AI Services

> **Renamed (read 2026-11-29):** Watson Studio is now watsonx.ai Studio and Watson Machine Learning is now watsonx.ai Runtime ([IBM watsonx FAQ](https://www.ibm.com/docs/en/SSYOK8/wsj/getting-started/faq.html)); Watson Assistant is now watsonx Assistant ([IBM docs](https://cloud.ibm.com/docs/watson-assistant?topic=watson-assistant-getting-started)).

- **Watson Studio**
  - Data science and ML platform
  - Jupyter notebooks
  - AutoAI for automated ML
  - Model deployment

- **Watson Assistant**
  - Conversational AI chatbots
  - Natural language understanding
  - Multi-channel deployment

- **Watson Discovery**
  - AI-powered search and text analytics
  - Document understanding
  - Knowledge extraction

- **Other Watson Services**
  - Watson Speech to Text
  - Watson Text to Speech
  - Watson Language Translator
  - Watson Natural Language Understanding

#### Analytics and Data
- **IBM Cloud Pak for Data**
  - Unified data and AI platform
  - Data virtualization
  - Data governance
  - Multi-cloud data fabric

- **Analytics Engine**
  - Apache Spark and Hadoop as a service
  - Serverless Spark
  - Integration with Object Storage

### 7. DevOps and Application Development (10%)

#### Continuous Delivery
- **IBM Cloud Continuous Delivery**
  - Toolchains for DevOps
  - Delivery pipelines (classic and Tekton)
  - Git repositories
  - Integration with third-party tools

- **DevOps Insights**
  - Quality gates and deployment risk
  - Test analytics
  - Code coverage tracking

#### Application Runtimes
- **Cloud Foundry** (retired; IBM's [migration guide](https://cloud.ibm.com/docs/codeengine?topic=codeengine-migrate-cf-ce-getstart) moves apps to Code Engine)
  - Platform for deploying apps
  - Buildpacks for multiple languages
  - Auto-scaling and health management

- **IBM Cloud Paks**
  - Cloud Pak for Applications
  - Cloud Pak for Integration
  - Cloud Pak for Security
  - Cloud Pak for Data

### 8. Security, Compliance, and Resiliency (11%)

#### Identity and Access Management
- **IBM Cloud IAM**
  - Users, service IDs, and access groups
  - Policies and roles
  - API keys and service credentials
  - Multi-factor authentication (MFA)

- **IBM Cloud Identity**
  - Enterprise SSO
  - Adaptive access and risk-based authentication

#### Security Services
- **Key Protect**
  - Managed encryption key service
  - FIPS 140-2 Level 3 certified
  - Envelope encryption
  - Key rotation

- **Hyper Protect Crypto Services**
  - FIPS 140-2 Level 4 HSM
  - "Keep Your Own Key" (KYOK)
  - Highest security for regulated workloads

- **Security and Compliance Center**
  - Posture management
  - Configuration and compliance scanning
  - Built-in and custom profiles
  - Remediation guidance

#### Resiliency and Compliance
- **High Availability**
  - Multi-zone regions (MZRs)
  - Zone deployment strategies
  - Load balancing across zones

- **Disaster Recovery**
  - Backup strategies
  - Cross-region replication
  - Business continuity planning

## 🎓 Prerequisites & Target Audience

### No Prerequisites Required
This is an entry-level certification with no formal prerequisites. However, beneficial background includes:
- Basic understanding of cloud computing
- Familiarity with IT infrastructure
- Interest in IBM Cloud technologies
- Basic knowledge of enterprise solutions

### Target Audience
- **Cloud enthusiasts**: Learning about cloud technologies
- **Sales and marketing professionals**: Advocating for IBM Cloud
- **Business analysts**: Evaluating cloud solutions
- **Students**: Starting cloud career path
- **IT professionals**: Expanding to cloud technologies
- **Technical consultants**: Advising on IBM Cloud

## 🌟 IBM Cloud Key Differentiators

### Enterprise Focus
- **Security and Compliance**: Industry-leading certifications
- **Hybrid Cloud Leadership**: Red Hat OpenShift integration
- **AI Capabilities**: Watson AI across all services
- **Industry Solutions**: Banking, healthcare, retail, etc.

### Unique Offerings
- **Hyper Protect Services**: FIPS 140-2 Level 4 security
- **Red Hat OpenShift**: Fully managed enterprise Kubernetes
- **Watson AI**: Embedded AI across platform
- **Cloud Paks**: Pre-integrated solutions for specific use cases
- **IBM Z and LinuxONE**: Mainframe integration for hybrid

### Global Infrastructure
- **Multi-Zone Regions (MZRs)**: High availability by default
- **60+ Data Centers**: Global presence
- **Financial Services Cloud**: Dedicated for regulated industries
- **Satellite**: Deploy IBM Cloud anywhere

## Study Strategy

### Recommended Timeline: 4-6 Weeks

**Week 1: Cloud Fundamentals and IBM Cloud Basics**
- Cloud computing concepts
- IBM Cloud platform overview
- Account management and catalog
- Basic compute and storage services
- Hands-on: Create IBM Cloud account, explore catalog

**Week 2: Core Services (Compute, Storage, Networking)**
- Virtual servers and bare metal
- Object storage and databases
- VPC networking
- Load balancers
- Hands-on: Deploy VPC environment with compute and storage

**Week 3: Containers, Kubernetes, and AI**
- Kubernetes Service and OpenShift
- Container Registry
- Watson AI services overview
- Code Engine for serverless
- Hands-on: Deploy application to Kubernetes

**Week 4: DevOps, Security, and Integration**
- Continuous Delivery and toolchains
- IAM and security services
- Cloud Paks overview
- Integration patterns
- Hands-on: Create CI/CD pipeline, configure IAM

**Weeks 5-6: Review and Practice (if needed)**
- Practice exams and quizzes
- Review incorrect answers
- Explore additional services
- Final hands-on labs

### Essential Hands-on Practice
- Create and configure VPC with subnets, security groups
- Deploy virtual server and attach block storage
- Upload objects to Cloud Object Storage
- Deploy application to Kubernetes Service or OpenShift
- Create a DevOps toolchain with Continuous Delivery
- Configure IAM policies for access control
- Experiment with Watson AI services (Watson Assistant or Discovery)
- Set up load balancer for high availability

## 📚 Study Resources

### Official IBM Resources (FREE)
- **[IBM Cloud Training](https://www.ibm.com/training/cloud)** - Official learning paths
- **[IBM Cloud Documentation](https://cloud.ibm.com/docs)** - Comprehensive service docs
- **[IBM Developer](https://developer.ibm.com/)** - Tutorials, code patterns, articles
- **[IBM Cloud Lite Account](https://www.ibm.com/cloud/free)** - Free tier with no time limits
- **[IBM Cloud YouTube Channel](https://www.youtube.com/IBMTechnology)** - Video tutorials

### Recommended Study Materials
1. **IBM Training**: Official IBM Cloud Advocate learning path (FREE)
2. **IBM Cloud Docs**: Service-specific documentation
3. **Practice Tests**: IBM official practice exam
4. **Hands-on Labs**: IBM Cloud Lite account (required!)
5. **IBM Developer Tutorials**: Real-world scenarios

### IBM Cloud Lite (Free Tier)
**Always Free Services:**
- 256 MB Cloud Foundry runtime
- 512 MB Kubernetes cluster (1 worker node)
- 25 GB Cloud Object Storage
- Lite plan for 40+ services (Watson AI, databases, etc.)
- No credit card required for Lite services
- No time limit on Lite services

## Exam Tips

### Question Strategy
- Focus on understanding use cases for services
- Identify when to use specific IBM Cloud services
- Understand hybrid cloud and OpenShift benefits
- Know IBM Cloud security and compliance advantages
- Multiple answers may work, choose the BEST option

### Common Question Themes
- Service selection for specific workloads
- Hybrid cloud scenarios with OpenShift
- Security and compliance requirements
- Watson AI use cases
- VPC networking and security configuration
- Container vs serverless vs traditional compute
- Storage tier selection
- DevOps and CI/CD workflows
- High availability and disaster recovery

### IBM Cloud Concepts to Master
- **VPC**: Virtual Private Cloud networking
- **MZR**: Multi-Zone Region for high availability
- **Cloud Paks**: Pre-integrated solutions
- **OpenShift**: Enterprise Kubernetes
- **Watson**: AI services integrated across platform
- **Hyper Protect**: Highest security level (FIPS 140-2 Level 4)
- **Code Engine**: Serverless containers
- **Satellite**: Deploy IBM Cloud anywhere

### Time Management
- 90 minutes for 60 questions = 1.5 minutes per question
- Don't spend more than 2 minutes on any question
- Flag uncertain questions for review
- Leave 10-15 minutes for final review

## 📈 Success Criteria

- Understand cloud computing fundamentals
- Explain IBM Cloud platform capabilities
- Identify appropriate compute, storage, and networking services
- Describe Watson AI and analytics services
- Understand containers and Kubernetes on IBM Cloud
- Explain security and compliance features
- Advocate for IBM Cloud solutions to stakeholders
- Understand hybrid and multicloud strategies

## Career Path and Next Steps

### After IBM Cloud Advocate
1. **IBM Cloud Solution Architect** - Design solutions on IBM Cloud
2. **IBM Cloud Developer** - Application development on IBM Cloud
3. **IBM Cloud Security Engineer** - Security and compliance
4. **Industry-Specific Certifications** - Banking, healthcare, etc.

### Related IBM Certifications
- **IBM Certified Solution Architect** - Cloud Architect v6
- **IBM Certified Application Developer** - Cloud Platform v4
- **IBM Cloud for Financial Services** - Industry certification
- **Red Hat Certifications** - OpenShift, Ansible

---

**Start your IBM Cloud journey and become an advocate for cloud innovation!** ☁️
