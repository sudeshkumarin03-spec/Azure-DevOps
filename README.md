# Terraform + Azure DevOps: Three Practical Azure Projects

A portfolio of three independent, repo-ready projects for an Azure DevOps Engineer working with Terraform. Each repo includes an Azure DevOps YAML pipeline, workload identity federation setup, remote Terraform state bootstrap, Terraform source, and GitHub-renderable architecture diagram.

| Project | What it demonstrates | Cost profile |
| --- | --- | --- |
| [01 — Network foundation](01-terraform-network-foundation.md/) | Terraform network modules, segmented subnets, NSG rules, remote state, CI/CD plan/apply | Network resources have no direct hourly charge |
| [02 — Secure Linux VM](02-terraform-linux-vm/) | Linux VM, SSH key authentication, constrained ingress, cloud-init, pipeline provisioning | VM, disk, and public IP incur charges while allocated |
| [03 — App Service CI/CD](03-terraform-appservice-cicd/) | Terraform App Service infrastructure plus application package deployment from Azure Pipelines | App Service Plan incurs charges while provisioned |

## Important prerequisites and security

- Use a non-production Azure subscription and a dedicated resource group per project.
- Each project bootstraps an Azure Storage remote state account. State files can contain sensitive values; protect the storage account and pipeline artifacts.
- Create an Azure Resource Manager service connection with Microsoft Entra workload identity federation (OIDC). Grant only the permissions required for the target resource group and the state container.
- Pipeline YAML uses named placeholders for the service connection, Azure DevOps variable group, and environment. Configure these as described in each README before enabling the pipeline.
- Terraform/provider versions are pinned and a dependency lock file should be generated locally and committed before the first CI run. Avoid automated dependency upgrades; review official security notices before updating versions.
- These are reference labs, not production landing zones. Add policy, private networking, logging, backup, approvals, naming standards, and recovery controls before production use.

## Suggested publishing steps

Create one GitHub repository per numbered project. Copy that project's folder contents into the repository root, update the author and environment placeholders, follow its README, then add sanitized screenshots or run evidence after deploying it yourself.

## Current upstream notes

The examples use pinned Terraform and AzureRM versions and remote Azure Blob state with Microsoft Entra authentication. The pipeline pattern follows Azure DevOps workload identity federation and Terraform's AzureRM backend guidance. HashiCorp's [December 15, 2026 security advisory](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-15-2026/78844) recommends pinning dependencies, using official distribution channels, and avoiding automated upgrades while its broader investigation continues.

