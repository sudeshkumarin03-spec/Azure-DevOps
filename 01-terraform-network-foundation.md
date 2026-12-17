# Project 01 — Terraform Azure Network Foundation

Build a reusable, segmented Azure network foundation with Terraform and deploy it through Azure DevOps Pipelines. A pull request runs formatting and validation. A merge to `main` creates a remote-state plan artifact; the apply job uses an Azure DevOps Environment approval gate.

## Architecture

```mermaid
flowchart TB
  subgraph Azure[Azure subscription]
    RG[Pre-created resource group]
    subgraph VNet[Terraform VNet 10.40.0.0/16]
      APP[App subnet 10.40.1.0/24]
      DATA[Data subnet 10.40.2.0/24]
      NSGA[App NSG]
      NSGD[Data NSG: allow app to TCP 443; deny other VNet inbound]
      APP --- NSGA
      DATA --- NSGD
    end
    State[Blob remote Terraform state]
  end
  GitHub[GitHub repository] --> ADO[Azure DevOps Pipelines]
  ADO -->|OIDC service connection| RG
  ADO -->|Entra data-plane access| State
```

## What it deploys

- VNet with app and data subnets.
- Separate NSGs associated at subnet scope.
- Data ingress rule allowing TCP 443 from the app subnet, followed by a deny for other VNet-sourced inbound flows.
- No VM or gateway resources. Network resources have no hourly compute charge.

## Prerequisites

- Azure subscription, Azure CLI, Terraform `1.17.3`, Git, and an Azure DevOps organization/project.
- Permissions to create the resource group and assign RBAC roles during one-time bootstrap.
- A GitHub repo containing these files and Azure DevOps connected to that GitHub repo.

## Step-by-step: local setup and remote state

1. Copy this folder's contents to a new GitHub repository and clone it locally.
2. Sign in with an Azure identity that can create storage resources and role assignments:

   ```bash
   az login
   az account set --subscription <subscription-id>
   ```

3. Bootstrap this project's isolated state store (choose a globally unique resource group name):

   ```bash
   bash scripts/bootstrap-state.sh rg-tfstate-network-dev eastus
   ```

   Save the printed subscription, resource group, storage account, and container names. The script enables HTTPS, disables public blob access and shared keys, grants your signed-in user Blob Data Contributor for container creation, enables blob versioning, and creates a `tfstate` container.
4. Create the workload resource group (Terraform intentionally does not have subscription-wide permission to create it):

   ```bash
   az group create --name rg-network-dev --location eastus
   ```

5. Create an Azure Resource Manager service connection in Azure DevOps using workload identity federation. Assign its identity `Contributor` on `rg-network-dev` and `Storage Blob Data Contributor` on the state storage account or (preferably) just the state container. Authorize only this pipeline to use that connection.
6. In Azure DevOps Library, create variable group `tf-azure-dev`, authorize this pipeline, and add non-secret values: `subscriptionId`, `tenantId`, `location`, `resourceGroupName`, `tfStateResourceGroup`, `tfStateStorageAccount`, and `tfStateContainer`.
7. In `versions.tf`, the exact Terraform and provider versions are pinned. Locally run `./scripts/install-terraform.sh`, then `terraform init -backend=false`, `terraform validate`, and `terraform providers lock -platform=linux_amd64`. Commit `.terraform.lock.hcl`; CI uses `-lockfile=readonly`.
8. In `azure-pipelines.yml`, set `azureServiceConnection` to the service connection name. Create an Azure DevOps Environment named `terraform-dev`, configure an approval/check, and add an exclusive lock check under **Pipelines > Environments**. Protect `main` with PR and reviewer policies.
9. Create a pipeline pointing to `azure-pipelines.yml`. A PR runs validation. After merge, inspect the plan artifact (`plan.txt`), then approve the environment deployment to apply it.

## Step-by-step: validate the network

1. Review the outputs after apply:

   ```bash
   terraform output
   ```

2. Attach test NICs or VMs to the app and data subnets in a lab. Verify app-to-data TCP 443 is allowed and another inbound VNet flow is denied using Network Watcher and effective security rules.
3. Update the rule to match a real workload only through a reviewed pull request; keep source prefixes narrow.

## Cleanup

Sign in with `az login`, then set `TFSTATE_RESOURCE_GROUP` and `TFSTATE_STORAGE_ACCOUNT` to the bootstrap output and `TFSTATE_KEY=network-foundation-dev.tfstate`. Run `bash scripts/init-local.sh`. Review and destroy the Terraform-managed network:

```bash
terraform destroy -var="subscription_id=<subscription-id>" -var="resource_group_name=rg-network-dev" -var="location=eastus"
```

After confirming the workload resource group contains only lab resources, remove it if desired. Keep the state store until you no longer need the state history.
## Repository map

- `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf` — network definition.
- `azure-pipelines.yml` — PR validation, main branch plan, approval-gated apply.
- `scripts/bootstrap-state.sh` — creates a project-specific state store.
- `scripts/init-local.sh` — initializes the backend with local Azure CLI sign-in for review and cleanup.
- `scripts/install-terraform.sh` — installs the pinned CLI and checks its published SHA256 checksum.

## References

- [Terraform AzureRM backend authentication](https://developer.hashicorp.com/terraform/language/backend/azurerm)
- [Azure DevOps workload identity federation service connections](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/connect-to-azure)



