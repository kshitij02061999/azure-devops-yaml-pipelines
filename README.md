# Azure DevOps YAML Pipeline Templates

Reusable, production-ready Azure DevOps YAML pipeline templates for CI/CD across multiple project types.

## Architecture

```
├── templates/
│   ├── terraform-plan.yml       # Terraform plan with tfsec scanning
│   ├── terraform-apply.yml      # Terraform apply with approval gates
│   ├── docker-build-push.yml    # Docker build + ACR push
│   ├── aks-deploy.yml           # AKS deployment (Blue-Green / Canary)
│   ├── security-scan.yml        # Snyk + tfsec + Veracode scanning
│   └── notification.yml         # Teams/Slack notifications
├── stages/
│   ├── build.yml
│   ├── test.yml
│   ├── deploy-dev.yml
│   ├── deploy-staging.yml
│   └── deploy-prod.yml
├── jobs/
│   ├── dotnet-build.yml
│   ├── node-build.yml
│   └── python-build.yml
├── variables/
│   ├── dev.yml
│   ├── staging.yml
│   └── prod.yml
├── azure-pipelines.yml          # Main pipeline definition
└── README.md
```

## Features

- **Template Library** — Modular YAML templates for DRY pipeline code
- **Multi-Stage Deployments** — Dev → Staging → Prod with approval gates
- **Blue-Green & Canary** — Zero-downtime deployment strategies for AKS
- **Security Scanning** — Integrated tfsec, Snyk, and Veracode in CI stage
- **Infrastructure as Code** — Terraform plan/apply with drift detection
- **Multi-Stack Support** — .NET, Node.js, Python build templates
- **GitOps Ready** — ArgoCD/FluxCD sync triggers post-deployment

## Usage

Reference templates in your pipeline:

```yaml
trigger:
  branches:
    include:
      - main
      - develop

stages:
  - template: stages/build.yml
    parameters:
      buildType: 'dotnet'

  - template: stages/deploy-dev.yml
    parameters:
      environment: 'dev'
      strategy: 'rolling'

  - template: stages/deploy-prod.yml
    parameters:
      environment: 'prod'
      strategy: 'blue-green'
      approvalRequired: true
```

## Deployment Strategies

| Strategy | Use Case | Rollback |
|----------|----------|----------|
| Rolling | Dev/Staging environments | Automatic |
| Blue-Green | Production - zero downtime | Instant switch |
| Canary | Production - gradual rollout | Traffic shift back |

## Author

**Kshitij Gholap** — Azure DevOps Engineer  
[LinkedIn](https://www.linkedin.com/in/kshitij-gholap-58803317a/) | [GitHub](https://github.com/kshitij02061999)
