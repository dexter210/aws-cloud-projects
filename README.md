# David Oso Cloud Engineering & Cloud Security Portfolio

Hands-on infrastructure, automation, observability, IAM, and security projects built to demonstrate how I approach real operational problems: **design, deploy, secure, validate, monitor, troubleshoot, and clean up**.

## Browse projects by engineering discipline

I group my projects by **the problem they solve**, not just by which tool I used. Each project has its own repository and README with setup notes, screenshots, and testing evidence when available.

### ☁️ AWS infrastructure, networking & automation

| Project | What I practiced |
| --- | --- |
| [Terraform & Ansible on AWS](https://github.com/dexter210/tech-challenge-3) | Provisioning a VPC, subnet, security groups, EC2, IAM, and S3; configuring Nginx with Ansible |
| [AWS 3-Tier Java Application](https://github.com/dexter210/aws-3-tier-java-app) | Web / application / database architecture; **work in progress** |
| [Legacy WordPress Migration](project-01-legacy-migration/README.md) | Migrating a web application to EC2 and validating service health |

### ⚙️ Containers, Kubernetes & CI/CD

| Project | What I practiced |
| --- | --- |
| [ECS Fargate CI/CD](https://github.com/dexter210/devops-ecs-tech-challenge) | Docker, Terraform, Application Load Balancer, autoscaling, GitHub Actions and OIDC |
| [EKS Application Deployment](https://github.com/dexter210/tech-challenge-2) | Kubernetes, Terraform, Helm, Jenkins, and Argo CD GitOps |
| [EKS WordPress Microservices](project-02-eks-deployment/README.md) | Helm, persistent storage, Metrics Server, and horizontal pod autoscaling |
| [Cloud Engineering Solutions](project-03-cloud-engineering-solutions/README.md) | Monitoring, Python data validation, operational workflows, and CI checks |

### 🤖 AI security & secure applications

| Project | What I practiced |
| --- | --- |
| [AI Model Supply Chain Security](https://github.com/dexter210/ai-model-supply-chain-security) | Hugging Face model intake, ModelScan, unsafe deserialization testing, SHA-256 and release gates |
| [AWS AI Agent Security Gateway](https://github.com/dexter210/aws-ai-agent-security-gateway) | Bedrock tool-use security, DynamoDB authorization, CloudWatch investigation and SNS alerts |

### 🔐 Identity, SOC & security operations

| Project | What I practiced |
| --- | --- |
| [Microsoft Entra ID Joiner/Mover/Leaver](https://github.com/dexter210/northstar-entra-jml-lab) | OIDC SSO, group authorization, provisioning and access revocation |
| [Microsoft Sentinel SOC Lab](https://github.com/dexter210/MS-soc-lab) | Azure telemetry ingestion, KQL detections and incident investigation |
| [Phishing Awareness Simulation](https://github.com/dexter210/Phishing-Campaign) | Authorized GoPhish awareness simulation |
 
### Repository naming convention

For new repositories, I use **lowercase kebab-case** names that start with the platform or focus and describe the outcome, such as `aws-terraform-ansible-infrastructure`, `aws-eks-cicd-deployment`, `ai-model-supply-chain-security`, and `entra-id-identity-lifecycle`.

I keep existing repository URLs for now so README references, shared links, and portfolio posts do not break. I can rename the older `tech-challenge-*` repositories separately after updating references.

---

## AWS projects

### [01 — Legacy Application Migration to AWS](project-01-legacy-migration/README.md)

Rehosted a traditional WordPress/LAMP workload on Ubuntu EC2 and documented the complete lifecycle from provisioning through cleanup.

**Demonstrated:**
- Amazon EC2 and EBS
- Ubuntu Linux administration
- Apache, PHP, MySQL, WordPress
- security groups and SSH restriction
- CloudWatch monitoring and CPU alerting
- logs, service health, and resource validation
- credential rotation and cleanup practices

### [02 — Deploying Microservices on Amazon EKS](project-02-eks-deployment/README.md)

Built and validated a managed Kubernetes application platform on Amazon EKS using Helm, persistent EBS storage, Metrics Server, and Horizontal Pod Autoscaling.

**Status:** completed.

**Demonstrated:**
- Amazon EKS 1.36 with a two-node managed node group
- Helm-based WordPress + MariaDB deployment
- MariaDB StatefulSet with encrypted gp3 EBS persistent storage
- public application access through an AWS Load Balancer
- Kubernetes Metrics Server
- CPU-based HPA with a 50% target
- successful scale-out from **1 → 5 WordPress replicas**
- successful scale-down from **5 → 1 replica**
- troubleshooting of CloudFormation node-group rollback, Free Tier instance eligibility, Git Bash path rewriting, readiness timeouts, Helm YAML errors, and an `OOMKilled` container

### [03 — Strategic Solutions for Cloud Engineering Challenges](project-03-cloud-engineering-solutions/README.md)

Built a practical cloud-operations strategy project covering five common engineering challenges: inconsistent data, reactive monitoring, team resource constraints, weak documentation, and limited CI/CD adoption.

**Status:** completed.

**Demonstrated:**
- Python-based data transformation and schema standardization
- data-quality validation with **8/8 records passing**
- proactive monitoring across CPU, memory, disk, HTTP 5xx, latency, and availability
- alert tuning that reduced simulated alert volume from **20 → 8 (60% reduction)**
- workload prioritization using impact × urgency scoring
- workload visibility and cross-training coverage planning
- reusable operational runbook and onboarding templates
- local CI validation plus successful GitHub Actions execution
- practical mappings to AWS Glue, S3, CloudWatch, and production observability workflows


### [04 — GitOps Deployment to Amazon ECS Fargate](https://github.com/dexter210/devops-ecs-tech-challenge)

I deployed a containerized React frontend and Express backend on Amazon ECS Fargate using Terraform, then automated deployments with GitHub Actions and AWS OIDC. I validated ALB routing, investigated container logs, and tested backend autoscaling from **1 → 4 → 1 tasks**.

[View the code, architecture, deployment steps, and screenshots →](https://github.com/dexter210/devops-ecs-tech-challenge)

### [05 — AWS Three-Tier Java Application](https://github.com/dexter210/aws-3-tier-java-app)

 A three-tier Java application deployment on AWS, covering the web, application, and database layers.

**Planned focus:**
- AWS networking and security
- Java application build and deployment
- Web, application, and database tiers
- Connectivity testing and troubleshooting
- Resource cleanup and cost review

### [06 — Amazon EKS CI/CD & GitOps Tech Challenge](https://github.com/dexter210/tech-challenge-2)

Built and validated a containerized **Python/Flask application on Amazon EKS**, provisioning AWS infrastructure with Terraform and deploying Kubernetes resources with Helm. Implemented two separate delivery workflows: **Jenkins → Amazon ECR → EKS** and **GitHub Actions (OIDC) → ECR → Argo CD GitOps synchronization**.

**Demonstrated:**
- Terraform-provisioned VPC, IAM roles, Amazon ECR, Amazon EKS, and managed worker nodes
- Docker containerization and Helm deployments exposed through an Application Load Balancer
- Jenkins CI/CD automation to build, push, and deploy versioned container images
- GitHub Actions and Argo CD synchronization on the separate [`gitops` branch](https://github.com/dexter210/tech-challenge-2/tree/gitops)
- Kubernetes Horizontal Pod Autoscaler testing with memory-based scale-out from **1 → 3 replicas** and scale-down to **1**
- Cluster Autoscaler validation and documented rollout evidence

[View the code, deployment architecture, walkthrough, and screenshots →](https://github.com/dexter210/tech-challenge-2)

### [07 — AWS Infrastructure with Terraform and Ansible](https://github.com/dexter210/tech-challenge-3)

Provisioned an Amazon EC2 web server and supporting AWS infrastructure with Terraform, then used Ansible to install Nginx and deploy a Hello World page.

**Demonstrated:**
- Terraform-managed VPC, public subnet, internet gateway, route table, and security group
- Amazon EC2 and a private, encrypted Amazon S3 bucket
- An EC2 IAM role with project bucket read access and IMDSv2 enforcement
- Ansible configuration of Nginx and a repeat run with no changes
- Verification of the webpage, IAM role, and S3 access
- Terraform teardown of the lab infrastructure after validation

[View the code, architecture, deployment steps, and screenshots →](https://github.com/dexter210/tech-challenge-3)

### [08 — AWS AI Agent Security Gateway (SecureBank)](https://github.com/dexter210/aws-ai-agent-security-gateway)

Built a ** Banking AI assistant security lab** using Amazon Bedrock, DynamoDB, and Python to demonstrate how an AI-requested account lookup can be protected by independent customer-level authorization. Added security telemetry, investigated simulated unauthorized requests, and validated an automatic CloudWatch-to-SNS email alert.

**Demonstrated:**
- Amazon Bedrock (Nova 2 Lite) tool calling integrated with a Python authorization gateway
- DynamoDB lookups restricted by simulated session-to-customer ownership checks
- Cross-customer access denial and prompt-injection testing
- **4 passing Python unit tests** covering authorized access, unauthorized access, invalid sessions, and missing customer IDs
- **5 blocked simulated unauthorized requests** with structured CloudWatch security logs
- CloudWatch Logs Insights investigation, metric filtering, and a threshold-based alarm
- Verified automatic **CloudWatch alarm → Amazon SNS email notification**
- Architecture diagram, source code, and screenshots documenting each stage of the lab

**Lab scope:** Synthetic data, simulated sessions, locally executed Python, and AWS resources configured manually. No production authentication or Terraform deployment is claimed.

[View the architecture, source code, security walkthrough, and screenshots →](https://github.com/dexter210/aws-ai-agent-security-gateway)

## Core technical areas

### Cloud
- AWS
- Amazon EC2
- Amazon EBS
- Amazon EKS
- VPC / subnet / route-table concepts
- IAM
- CloudWatch

### Containers & automation
- Kubernetes
- `kubectl`
- `eksctl`
- Ansible
- Helm
- Python automation
- GitHub Actions
- PowerShell
- Terraform
- Git / GitHub

### Systems & networking
- Linux administration
- Windows Server
- Active Directory
- DNS / HTTP / TLS fundamentals
- Security Groups
- SSH

### Security & observability
- Microsoft Sentinel
- Kusto Query Language (KQL)
- Windows Security Events
- Azure Monitor Agent / DCR
- MITRE ATT&CK
- Kubernetes Metrics Server
- proactive monitoring and threshold design
- alert tuning and alert-fatigue reduction
- monitoring, alerting, and troubleshooting
- incident triage and investigation

### Data, reliability & operations
- schema standardization and data contracts
- data-quality validation
- operational runbooks and onboarding design
- workload prioritization
- cross-training and backup ownership
- CI/CD adoption strategy

## Engineering principles demonstrated across the portfolio

- **Validate, don't assume.** A successful infrastructure API call is not the same as a healthy application.
- **Security is part of deployment.** Restrict administrative access, minimize privilege, protect credentials, and verify exposure.
- **Observability matters.** Metrics, logs, alerts, and service checks are used to prove system health.
- **Troubleshooting is part of the project.** Failed deployments are documented with the same rigor as successful ones.
- **Cloud resources have a lifecycle.** Cleanup and cost verification are treated as required engineering steps.
- **Portfolio claims must be verifiable.** Project documentation distinguishes completed work from planned or in-progress work.

## Repository roadmap

- [x] Legacy application migration to AWS
- [x] Complete Amazon EKS worker-node deployment
- [x] Deploy application through Helm
- [x] Validate Kubernetes Metrics Server and HPA
- [x] Add Infrastructure as Code project
- [x] Complete cloud engineering strategy / CI validation project
- [x] Add containerized GitOps / ECS Fargate deployment project
- [x] Link Amazon EKS CI/CD and GitOps Tech Challenge 2
- [x] Link AWS Terraform and Ansible Tech Challenge 3
- [x] Link AWS AI Agent Security Gateway and security monitoring lab
- [ ] Complete AWS three-tier Java application deployment
- [ ] Add disaster-recovery architecture and recovery validation


---

**Primary portfolio focus:** Cloud Engineering • Cloud Security • Systems / IAM • Observability
