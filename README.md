# 🚀 Terraform with Harness AI

### AI-Assisted Infrastructure Automation & DevSecOps Pipeline

![Terraform](https://img.shields.io/badge/Terraform-IaC-844FBA?logo=terraform&logoColor=white)
![Harness](https://img.shields.io/badge/Harness-CI%2FCD-00ADE4)
![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazonwebservices&logoColor=white)
![Checkov](https://img.shields.io/badge/Checkov-Security-green)
![Ollama](https://img.shields.io/badge/Ollama-Local%20AI-black)
![Python](https://img.shields.io/badge/Python-Automation-3776AB?logo=python&logoColor=white)
![Slack](https://img.shields.io/badge/Slack-Notifications-4A154B?logo=slack&logoColor=white)

## 📌 Project Overview

An AI-assisted Infrastructure as Code (IaC) project that integrates Terraform, Harness, Checkov and local Ollama AI to automate AWS infrastructure validation, security scanning, plan analysis, approval-based deployment and cleanup.

The pipeline uses an AWS EC2-hosted Harness Linux Delegate and EC2 IAM role authentication, avoiding the need to hardcode AWS access keys. Human approval is required before infrastructure deployment and destruction.

## 🏗️ Architecture Diagram

![Terraform with Harness AI Architecture](Architucture/architecture.png.png)

## 📸 Pipeline Execution

![Harness Pipeline Execution](Architucture/Screenshot%202026-11-28%20174002.png)

## ✨ Key Features

- 🚀 Automated infrastructure provisioning with Terraform.
- 🔄 Harness pipeline orchestration using Shell Runtime.
- 🖥️ Native Harness Linux Delegate v3.9.0 hosted on AWS EC2.
- 🔐 EC2 IAM role authentication through IMDSv2.
- 🗄️ Amazon S3 remote Terraform state backend.
- 🛡️ Checkov security scanning using CKV_AWS_24 and CKV_AWS_8.
- 🤖 Local Ollama AI review using the `llama3.2:1b` model.
- 📋 Terraform plan JSON analysis and AI review report.
- 🔍 SHA-256 checksum verification of the saved Terraform plan.
- 👨‍💻 Manual approval before Terraform Apply and Destroy.
- 🔔 Slack deployment notifications.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| AWS EC2 | Delegate host and infrastructure |
| AWS IAM | Role-based authentication |
| Amazon S3 | Remote Terraform state |
| Terraform | Infrastructure as Code |
| Harness | Pipeline orchestration and approvals |
| Harness Linux Delegate | Self-hosted execution |
| Checkov | Infrastructure security scanning |
| Ollama | Local AI inference |
| Python | AI review automation |
| Bash | Pipeline scripting |
| GitHub | Source code management |
| Slack | Deployment notifications |

## 🔄 Pipeline Workflow

```mermaid
flowchart TD
    A[GitHub Repository] --> B[Harness Pipeline]
    B --> C[Linux Delegate on AWS EC2]
    C --> D[Terraform Init and Validate]
    D --> E[Checkov Security Scan]
    E --> F[Terraform Plan]
    F --> G[Ollama AI Review]
    G --> H{Manual Apply Approval}
    H -->|Approved| I[Verify Checksum and Apply Saved Plan]
    H -->|Rejected| X[Stop Deployment]
    I --> J[Slack Notification]
    J --> K{Manual Destroy Approval}
    K -->|Approved| L[Create and Apply Destroy Plan]
    K -->|Not Approved| M[Retain Infrastructure]
```

## ⚙️ Pipeline Stages

| Step | Description |
|---|---|
| 1. Validate Checkov Plan AI Review | Verify tools and IAM connectivity, clone the repository, validate Terraform, scan security policies, generate a plan and run AI review. |
| 2. Approve Terraform Apply | Human review and approval of deployment. |
| 3. Terraform Apply | Verify the saved plan checksum and apply the reviewed plan. |
| 4. Slack Apply Notification | Send deployment details to Slack. |
| 5. Approve Terraform Destroy | Explicit approval before infrastructure cleanup. |
| 6. Terraform Destroy | Generate and apply a destroy plan after approval. |

## 📂 Repository Structure

```text
Terraform-with-Harness-AI/
├── Architucture/
│   ├── architecture.png
│   └── Screenshot 2026-11-28 174002.png
├── scripts/
│   └── ai_terraform_review_ollama.py
├── terraform/
│   └── ec2-secure/
├── .gitignore
├── state-bucket.txt
└── README.md
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/abhisheksaste31-source/Terraform-with-Harness-AI.git
cd Terraform-with-Harness-AI
```

### 2. Prepare the execution environment

Install Terraform, Python 3, Checkov, Git, jq, curl and Ollama in the appropriate execution environment. Configure an EC2 IAM role with the required infrastructure and S3 backend permissions.

```bash
terraform version
python3 --version
checkov --version
ollama pull llama3.2:1b
aws sts get-caller-identity
```

### 3. Configure Harness

Install and connect a Linux Delegate using the account-specific installation instructions from Harness. Configure the pipeline with Shell Runtime and the delegate selector:

```yaml
runtime:
  shell:
    connector: account.harnessImage
  delegate:
    - terraform-linux-delegate
```

Configure the S3 backend for your own AWS account, and create a Harness secret named `SLACK_WEBHOOK_URL`. Ensure the execution environment can access the EC2 IAM role, Ollama endpoint and saved plan directory across steps.

### 4. Execute the pipeline

Run the pipeline, inspect the Terraform plan, Checkov results and AI report, then approve deployment only if the changes are acceptable. Approve destruction only when cleanup is intended.

## 🤖 AI-Powered Terraform Review

The pipeline exports the Terraform plan as JSON and invokes `scripts/ai_terraform_review_ollama.py` to generate an AI review report at `reports/ai-review.md`.

| Setting | Value |
|---|---|
| Model | `llama3.2:1b` |
| API | Ollama `/api/generate` |
| Input | `plan.json` |
| Output | `reports/ai-review.md` |
| AI enforcement | `false` (advisory review) |

AI recommendations assist human reviewers; they do not replace security controls or manual approval.

## 🔐 Security & Operational Considerations

- Use least-privilege IAM permissions and protect remote state with appropriate access controls and encryption.
- Keep delegate tokens, Slack webhooks and credentials out of GitHub.
- Do not expose the delegate's port 3000 or Ollama API publicly.
- The configured Checkov scan covers two selected policies, not a comprehensive security audit.
- The current pipeline uses a fixed working directory; avoid concurrent executions until per-run isolation is implemented.
- Terraform plans and JSON reports may contain sensitive data; restrict access to generated artifacts.

## 🎯 Project Outcomes

This project demonstrates practical integration of Infrastructure as Code, CI/CD orchestration, DevSecOps security scanning, local AI-assisted review, approval-based infrastructure lifecycle management and automated notifications.

## 👨‍💻 Author

**Abhishek Saste**  
Cloud & DevOps Enthusiast | AWS | Terraform | AI Automation

- 💼 [LinkedIn](https://www.linkedin.com/in/abhisheksaste/)
- 🐙 [GitHub](https://github.com/abhisheksaste31-source)
- 📦 [Project Repository](https://github.com/abhisheksaste31-source/Terraform-with-Harness-AI)

---

⭐ If you find this project useful, consider starring the repository!
