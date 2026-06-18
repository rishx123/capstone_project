# Terraform + Azure DevOps Project Architecture

# Project Overview

This project uses:

- Terraform for Infrastructure as Code (IaC)
- Azure DevOps for CI/CD
- Azure as the cloud provider
- Multi-environment deployment strategy
- Modular Terraform architecture
- Separate pipelines for DEV, QA, and PROD

---

# Environment Strategy

The project uses:

## Non-Production Shared Configuration

DEV and QA environments share the same Terraform configuration because:

- infrastructure architecture is identical
- only values differ
- reduces code duplication
- improves maintainability

DEV and QA are separated using:

- different `.tfvars` files
- different backend state files

---

## Production Dedicated Configuration

PROD has a separate Terraform configuration because production environments usually differ in:

- security
- monitoring
- scaling
- governance
- approvals
- disaster recovery
- performance requirements

---

# Final Terraform Folder Structure

```text
terraform-project/
│
├── modules/
│   ├── resource-group/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   └── webapp/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
│
├── envs/
│   │
│   ├── nonprod/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── provider.tf
│   │   │
│   │   ├── dev.tfvars
│   │   ├── qa.tfvars
│   │   │
│   │   ├── backend-dev.hcl
│   │   └── backend-qa.hcl
│   │
│   └── prod/
│       ├── main.tf
│       ├── variables.tf
│       ├── provider.tf
│       │
│       ├── prod.tfvars
│       └── backend-prod.hcl
│
├── pipelines/
│   ├── dev-pipeline.yml
│   ├── qa-pipeline.yml
│   └── prod-pipeline.yml
│
└── README.md
```

---

# Terraform Module Architecture

## Resource Group Module

Responsible for:
- creating Azure Resource Groups

### Files

```text
modules/resource-group/
```

Contains:
- `main.tf`
- `variables.tf`
- `outputs.tf`

---

## Web App Module

Responsible for:
- App Service Plan
- Azure Linux Web App

### Files

```text
modules/webapp/
```

Contains:
- `main.tf`
- `variables.tf`
- `outputs.tf`

---

# Environment Isolation Strategy

Terraform environment isolation is achieved using:

- separate backend state files
- separate variable files

NOT necessarily separate folders.

---

# State File Separation

## DEV

```text
dev.tfstate
```

## QA

```text
qa.tfstate
```

## PROD

```text
prod.tfstate
```

This ensures:
- safe deployments
- infrastructure isolation
- independent redeployments

---

# Non-Production Deployment Strategy

The same Terraform code is reused for DEV and QA.

Only these change:

## DEV

```text
dev.tfvars
backend-dev.hcl
```

## QA

```text
qa.tfvars
backend-qa.hcl
```

This creates different:
- resource groups
- web apps
- tags
- naming

while using the same reusable Terraform code.

---

# Example Resources

## DEV

```text
Resource Group: dev-rg
Web App:        dev-webapp
```

## QA

```text
Resource Group: qa-rg
Web App:        qa-webapp
```

---

# Production Deployment Strategy

PROD uses separate Terraform configuration because production may include:

- monitoring
- Redis cache
- autoscaling
- WAF
- private networking
- backup
- DR setup

This allows production-specific customization.

---

# Git Branching Strategy

The project uses environment-based branches.

## Branches

```text
feature/*
dev
qa
prod
```

---

# Branch Purpose

| Branch | Purpose |
|---|---|
| feature/* | development work |
| dev | DEV environment |
| qa | QA environment |
| prod | PROD environment |

---

# Promotion Flow

```text
feature/*
    ↓
dev
    ↓
qa
    ↓
prod
```

Infrastructure promotion is performed through Git merges.

---

# Development Workflow

## Step 1 - Create Feature Branch

```bash
git checkout dev
git checkout -b feature/add-monitoring
```

---

## Step 2 - Development

Developer performs changes in feature branch.

---

## Step 3 - Merge into DEV

```text
feature/add-monitoring → dev
```

This triggers the DEV pipeline.

---

## Step 4 - DEV Deployment

DEV pipeline deploys infrastructure using:

```text
envs/nonprod
dev.tfvars
backend-dev.hcl
```

---

## Step 5 - Promote to QA

After DEV validation:

```text
dev → qa
```

This triggers QA deployment.

---

## Step 6 - QA Deployment

QA pipeline deploys infrastructure using:

```text
envs/nonprod
qa.tfvars
backend-qa.hcl
```

---

## Step 7 - Promote to PROD

After QA approval:

```text
qa → prod
```

This triggers PROD deployment.

---

## Step 8 - PROD Deployment

PROD pipeline deploys infrastructure using:

```text
envs/prod
prod.tfvars
backend-prod.hcl
```

Production deployment may require manual approval.

---

# Azure DevOps Pipeline Strategy

The project uses:

## Three Separate Pipelines

| Pipeline | Branch | Environment |
|---|---|---|
| DEV Pipeline | dev | DEV |
| QA Pipeline | qa | QA |
| PROD Pipeline | prod | PROD |

---

# Why Separate Pipelines Were Used

Separate pipelines provide:

- environment isolation
- independent deployments
- easier troubleshooting
- separate approvals
- simpler governance
- independent reruns
- cleaner audit history
- environment-specific permissions

---

# Independent Environment Deployment

Environments can be redeployed independently.

Example:

- rerun QA pipeline only
- redeploy DEV only
- rerun PROD only

without affecting other environments.

This is possible because:
- each environment uses separate Terraform state

---

# Example QA Rerun

QA can be rerun independently without:

- recreating feature branch
- merging again
- redeploying DEV

Terraform safely reconciles QA state only.

---

# CI/CD Pipeline Flow

Each pipeline performs:

```text
terraform fmt
terraform validate
tflint
checkov
terraform init
terraform plan
terraform apply
```

---

# DEV Pipeline Flow

```text
Checkout dev branch
    ↓
Terraform validation
    ↓
terraform init (dev backend)
    ↓
terraform plan (dev.tfvars)
    ↓
terraform apply
```

---

# QA Pipeline Flow

```text
Checkout qa branch
    ↓
Terraform validation
    ↓
terraform init (qa backend)
    ↓
terraform plan (qa.tfvars)
    ↓
terraform apply
```

---

# PROD Pipeline Flow

```text
Checkout prod branch
    ↓
Terraform validation
    ↓
terraform init (prod backend)
    ↓
terraform plan (prod.tfvars)
    ↓
Approval
    ↓
terraform apply
```

---

# Key Terraform Concepts Used

## Modules

Reusable Terraform components.

Examples:
- resource-group module
- webapp module

---

## tfvars Files

Used to provide environment-specific values.

Examples:
- names
- SKUs
- tags
- locations

---

## Backend Files

Used to configure:
- remote state storage
- state isolation

---

## State Isolation

Critical Terraform best practice.

Each environment must have:
- separate state file

---

# Real-World Design Decisions

## Why DEV and QA Share Configuration

Because:
- infrastructure architecture is identical
- only values differ

This reduces:
- code duplication
- maintenance overhead

---

## Why PROD Is Separate

Because production environments typically require:
- additional governance
- enhanced security
- monitoring
- scalability
- approval workflows

---

# Final Architecture Summary

```text
Reusable Terraform Modules
            +
Shared Nonprod Configuration
            +
Dedicated Production Configuration
            +
Separate State Files
            +
Environment-Based Branching
            +
Independent Azure DevOps Pipelines
            =
Scalable Enterprise-Style Infrastructure Deployment
```