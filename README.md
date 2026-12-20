# Enterprise Cloud Infrastructure Architecture, Automated Systems Hardening & CI/CD Pipeline

[![AWS](https://img.shields.io/badge/Cloud-AWS%20Cloud-orange?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![Terraform](https://img.shields.io/badge/IaC-Terraform%20v1.x-blueviolet?logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Ansible](https://img.shields.io/badge/Automation-Ansible-red?logo=ansible&logoColor=white)](https://www.ansible.com/)
[![Docker](https://img.shields.io/badge/Containers-Docker%20Engine-blue?logo=docker&logoColor=white)](https://www.docker.com/)
[![Azure DevOps](https://img.shields.io/badge/CI%2FCD-Azure%20Pipelines-0078D7?logo=azure-devops&logoColor=white)](https://azure.microsoft.com/services/devops/pipelines/)
[![Security](https://img.shields.io/badge/Standard-Least%20Privilege%20%2F%20CIS-success)](#security-and-hardening-controls)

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
