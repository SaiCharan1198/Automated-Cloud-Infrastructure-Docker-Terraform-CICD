# Enterprise Cloud Infrastructure Architecture, Automated Systems Hardening & CI/CD Pipeline

[![AWS](https://img.shields.io/badge/Cloud-AWS%20Cloud-orange?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![Terraform](https://img.shields.io/badge/IaC-Terraform%20v1.x-blueviolet?logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Ansible](https://img.shields.io/badge/Automation-Ansible-red?logo=ansible&logoColor=white)](https://www.ansible.com/)
[![Docker](https://img.shields.io/badge/Containers-Docker%20Engine-blue?logo=docker&logoColor=white)](https://www.docker.com/)
[![Azure DevOps](https://img.shields.io/badge/CI%2FCD-Azure%20Pipelines-0078D7?logo=azure-devops&logoColor=white)](https://azure.microsoft.com/services/devops/pipelines/)
[![Security](https://img.shields.io/badge/Standard-Least%20Privilege%20%2F%20CIS-success)](#1-infrastructure-as-code-aws--terraform)

> **Executive Summary:** A production-grade, zero-drift cloud provisioning and release automation framework. Implements Infrastructure as Code (IaC) via **Terraform** on AWS, automated host baseline hardening via **Ansible**, stateless microservice containerization via **Docker**, and continuous deployment pipelines via **Azure DevOps**.

---

## 📌 Executive Summary & Key Engineering Outcomes

| Metric / Objective | Manual Provisioning (Legacy) | Automated Pipeline (This Project) | Business Impact |
| :--- | :---: | :---: | :--- |
| **Deployment Time** | 2.5 – 4 Hours | **< 3.5 Minutes** | **98% faster** time-to-market |
| **Configuration Drift** | High (Ad-hoc changes) | **Zero Drift** | Immutable, reproducible environments |
| **Release Mechanism** | Manual SSH & Scripting | **Automated CI/CD Webhook** | Zero-touch production rollouts |
| **Security Hardening** | Inconsistent root usage | **Least-Privilege & SSH Keys** | Hardened against unauthorized ingress |

---

## 🏗️ End-to-End System Architecture

```mermaid
flowchart TD
    subgraph Phase1["1. Infrastructure as Code (Terraform)"]
        A[main.tf Manifest] -->|Provisions| B[AWS Virtual Private Cloud]
        B --> C[Public Subnets & Routing Tables]
        B --> D[Internet Gateway & Egress Rules]
        B --> E[EC2 Linux Compute Instance]
        B --> F[Security Groups: SSH 22, HTTP 80, HTTPS 443]
    end

    subgraph Phase2["2. Configuration & Hardening (Ansible)"]
        G[Ansible Playbook] -->|Idempotent Push| E
        G --> H[Kernel / OS Patching]
        G --> I[Secure Docker Daemon Setup]
        G --> J[Non-Root Service Accounts]
    end

    subgraph Phase3["3. Microservice Packaging (Docker)"]
        K[Python Application] --> L[Multi-Stage Dockerfile]
        L --> M[Stateless Microservice Container]
    end

    subgraph Phase4["4. Continuous Integration & Delivery (Azure DevOps)"]
        N[Developer Push to Git] --> O[Azure Pipeline Webhook]
        O --> P[Build & Tag Docker Image]
        P --> Q[Push to Container Registry]
        Q -->|Zero-Downtime Deployment| M
    end
```

---

## ⚙️ Technical Deep Dive

### 1. Infrastructure as Code (AWS & Terraform)
* **Directory:** `/terraform/`
* **VPC Architecture:** Architected a custom Amazon Virtual Private Cloud (VPC) with segregated CIDR block allocation (`10.0.0.0/16`), ensuring deterministic network routing and logical isolation.
* **Ingress/Egress Perimeter:** Configured AWS Security Groups restricting SSH access strictly to authorized administrative keypairs while routing web traffic across HTTP (80) and HTTPS (443).
* **Automated Teardown/Spin-up:** Complete environment recreation is achievable via a single `terraform apply` or `terraform destroy` command.

### 2. Idempotent Systems Hardening (Ansible)
* **Directory:** `/ansible/`
* **Automated Base-Lining:** Replaced manual runbooks with idempotent Ansible playbooks (`dockersetup.yml`) ensuring identical server state regardless of initial OS conditions.
* **Security Hardening:** Enforces non-root user execution policies for container engines and manages secure socket bindings for daemon processes.
* **Inventory Management:** Centralized target host management (`inventory.ini`) supporting dynamic scaling across staging and production clusters.

### 3. Application Containerization (Docker)
* **Directory:** `/docker/`
* **Lightweight Microservice:** Encapsulated Python Flask service inside an optimized Linux Alpine base image to minimize attack surface and image transfer latency.
* **Dependency Isolation:** Strict package pinning in `requirements.txt` to eliminate supply-chain vulnerabilities and runtime environment drift.

### 4. Continuous Integration & Continuous Deployment (Azure Pipelines)
* **Directory:** `/cicd-pipeline/`
* **Automated CI/CD Trigger:** Automated pipeline invocation triggered on code changes committed to the `main` branch.
* **Automated Verification:** The pipeline validates dependencies, compiles container assets, pushes immutable tags to the container registry, and orchestrates live host restarts.
* **Execution Verification:** Real-world pipeline execution proofs and container uptime verifications are documented with screenshots in the `/cicd-pipeline/` folder.

---

## 📂 Repository File Structure

```text
├── README.md                                                       # Enterprise documentation & architecture
├── Enterprise-Cloud-Infrastructure-Architecture-Presentation.pdf   # Executive architecture slide deck (8 slides)
├── Enterprise-Cloud-Infrastructure-Architecture-Report.pdf         # 16-page technical specification report
├── terraform/
│   └── main.tf                                                     # Terraform AWS VPC & infrastructure code
├── ansible/
│   ├── dockersetup.yml                                             # Ansible automated host hardening playbook
│   ├── inventory.ini                                               # Target infrastructure host mapping
│   └── Readme.md                                                   # Playbook execution runbook
├── docker/
│   ├── Dockerfile                                                  # Microservice container definition
│   ├── app.py                                                      # Application backend service
│   ├── requirements.txt                                            # Pinned package dependencies
│   └── deploy_docker.yml                                           # Deployment orchestration playbook
└── cicd-pipeline/
    ├── azurepipelines.yml                                          # Azure DevOps CI/CD pipeline definition
    ├── Screenshot (1020).png                                       # Verified pipeline execution proof
    └── Screenshot (1021).png                                       # Cloud deployment validation proof
```

---

## 📑 Project Artifacts & Executive Deliverables

* 📄 **[16-Page Technical Engineering Report](./Enterprise-Cloud-Infrastructure-Architecture-Report.pdf):** Complete documentation of subnetting, routing tables, cloud security groups, and automation logs.
* 📊 **[Executive Presentation Deck](./Enterprise-Cloud-Infrastructure-Architecture-Presentation.pdf):** Concise slide deck outlining the technical pipeline and cloud deployment topology.
---

## 📸 Deployment Verification & Live Proof

### Azure DevOps CI/CD Pipeline Execution
![Azure Pipeline Execution](./cicd-pipeline/Screenshot%20(1020).png)

### Docker Host Verification on AWS
![Docker Host Verification](./cicd-pipeline/Screenshot%20(1021).png)
---

## 👥 Engineering Team & Authorship

* **Sai Charan** — Lead Systems & Cloud Architect *(Student ID: 20041614)*
* **Mahesh Tata Rao Gundra** *(Student ID: 20031107)*
* **Nazneen** *(Student ID: 20035676)*
* **Sagi Tharun** *(Student ID: 20028465)*

*Faculty of Computing & Information Systems · Cloud Systems Architecture*
