![Azure Zero Trust Infrastructure](docs/assets/azure-zero-trust-banner.svg)

# Azure Zero Trust Infrastructure — Terraform & DevSecOps

![Azure](https://img.shields.io/badge/Cloud-Microsoft_Azure-0078D4)
![Terraform](https://img.shields.io/badge/IaC-Terraform-844FBA)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF)
![Docker](https://img.shields.io/badge/Containers-Docker-2496ED)

## Overview

An academic engineering project developed at ENET'Com Sfax (2025–2026), exploring Zero Trust principles, defense in depth and reproducible cloud infrastructure on Microsoft Azure.

The project combines infrastructure automation, network segmentation, application-layer protection, identity-based administrative access and controlled security evaluation using OWASP Juice Shop in a dedicated educational environment.

## Key features

- Seven Terraform modules separating infrastructure responsibilities.
- Azure Application Gateway WAF v2 and Azure Firewall Standard.
- Network segmentation and Network Security Groups (NSGs).
- Point-to-Site VPN with Microsoft Entra ID authentication.
- Azure Key Vault and managed identity integration.
- Ubuntu, Docker and Nginx application hosting.
- GitHub Actions application delivery using a self-hosted runner.

## Architecture

The following conceptual diagram groups components defined by the current seven Terraform modules. It illustrates security responsibilities rather than certifying the exclusivity of any network path.

```mermaid
flowchart TD
    U[Application users] --> W[Application Gateway WAF v2]
    A[Administrators] --> V[Point-to-Site VPN / Entra ID]
    subgraph Azure[Microsoft Azure]
        W --> C[Ubuntu application VM]
        V --> C
        C --> D[Docker / Nginx]
        C --- N[Network segmentation / NSGs]
        C --- F[Azure Firewall]
        C --- K[Azure Key Vault]
        C -. Data service .- DB[Azure Cosmos DB]
    end
    G[GitHub Actions] --> R[Self-hosted runner]
    R --> D
```

## Defense in depth

| Layer | Component | Purpose |
| --- | --- | --- |
| Application | Application Gateway WAF v2 | Inspect web requests and enforce WAF policies |
| Network | Azure Firewall | Centralize network filtering |
| Segmentation | VNet and NSGs | Restrict communication between network segments |
| Identity | VPN and Microsoft Entra ID | Authenticate administrative access |
| Secrets | Key Vault and managed identity | Manage access to sensitive configuration |
| Delivery | Terraform and GitHub Actions | Version infrastructure and automate application delivery |

These controls implement selected Zero Trust principles; they are not a certification of complete Zero Trust compliance.

## Technology stack

**Cloud:** Microsoft Azure, Application Gateway, Azure Firewall, VNet, NSG, VPN Gateway, Key Vault, Cosmos DB, Microsoft Entra ID.

**Automation:** Terraform, HCL, GitHub Actions, Bash, PowerShell.

**Application:** Ubuntu, Docker, Nginx, OWASP Juice Shop.

## Infrastructure as Code

| Module | Responsibility |
| --- | --- |
| `networking` | Virtual network, subnets, NSGs and routing |
| `firewall` | Azure Firewall and filtering policies |
| `vpn` | Point-to-Site VPN gateway |
| `vm` | Linux application VM and bootstrap configuration |
| `appgateway` | Application Gateway and WAF policy |
| `cosmosdb` | Data service and network access configuration |
| `keyvault` | Key Vault and access configuration |

Root Terraform files coordinate module dependencies, variables and outputs.

## CI/CD pipeline

The versioned workflow in [deploy.yml](.github/workflows/deploy.yml) uses a self-hosted runner to refresh the application container and check its availability. It supports manual dispatch and runs on pushes to `main` when at least one changed path is outside the configured documentation exclusions.

The application workflow is distinct from Terraform infrastructure provisioning. Documentation changes should be reviewed without triggering an unintended deployment.

## Deployment evidence

The following cropped screenshots are historical evidence from the French academic report. They document an earlier project iteration and do not establish the current deployment status. User paths, certificate identifiers and browser address information have been removed from the relevant images.

![Terraform validation output](docs/images/terraform-validation.png)

*Figure 3.2 — Terraform configuration validation in the historical lab.*

![Successful application delivery workflow](docs/images/github-actions-deployment.png)

*Figure 3.6 — Successful historical GitHub Actions application delivery and health-check workflow. Its steps differ from the workflow currently in this repository.*

![Certificate provider showing issued and active status](docs/images/tls-certificate-status.png)

*Figure 3.9 — Certificate provider reported issuance and active status at the time of the historical experiment. This image alone does not verify browser trust or present-day certificate validity.*

![OWASP Juice Shop demonstration interface](docs/images/juice-shop-demo.png)

*Figure 3.10 — OWASP Juice Shop interface in the historical lab, with browser details cropped out.*

## Security evaluation

The academic report describes controlled experiments in which standard SQL injection attempts were mostly blocked on the protected instance, while some XSS cases required further WAF tuning. It discusses centralized logging and iterative validation; those historical observations do not establish the effectiveness of the current configuration. No aggregate detection rate is claimed.

## Getting started

Prerequisites: Terraform, Azure CLI, an authorized Azure subscription and appropriate permissions.

For a local configuration review, inspect the root variables and module definitions, then run `terraform init -backend=false` and `terraform validate` in an isolated working copy. Initialization downloads the providers specified by the lock file and does not provision Azure resources. Review the provider requirements and configuration before any deployment.

Do not commit credentials, Terraform state, saved plans, private keys or certificate passwords. Azure services may incur significant costs; review estimated costs and cleanup requirements before provisioning. Use an isolated, explicitly authorized lab environment, not a production network.

## Repository structure

```text
.
├── .github/workflows/deploy.yml
├── docs/
│   ├── assets/
│   ├── images/
│   └── main.pdf
├── modules/
│   ├── appgateway/
│   ├── cosmosdb/
│   ├── firewall/
│   ├── keyvault/
│   ├── networking/
│   ├── vm/
│   └── vpn/
├── scripts/
├── main.tf
├── variables.tf
└── outputs.tf
```

## Limitations and roadmap

- The academic report and versioned infrastructure represent different iterations: the report describes an earlier module layout, SQL and observability components, while the current repository organizes seven modules including Cosmos DB and Key Vault.
- Review effective network exposure, data service access, TLS configuration and administrative access before deployment; intended security policies do not by themselves prove effective isolation.
- Validate WAF policies against authorized application-specific test cases.
- Improve automated configuration validation, monitoring and cost controls.
- Review self-hosted runner isolation and deployment workflow safeguards.

## Academic report

The original French academic report documents theoretical foundations, architecture evolution, deployment and experimental evaluation. The repository already contains a historical copy; its publication rights and the sensitive information in its screenshots require review by the authors.

## Authors

- Aymen Gharbi
- Seifeddine El Abed

Academic supervisor: Faouzi Zarai — ENET'Com Sfax.

## Ethical use

This project is intended for education and authorized security research. OWASP Juice Shop is deliberately vulnerable and should be operated only in an isolated, controlled environment.
