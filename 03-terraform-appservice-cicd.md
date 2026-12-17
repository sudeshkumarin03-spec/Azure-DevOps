# Project 03 — Terraform App Service + Azure DevOps CI/CD

Deploy a Linux App Service Plan and Node.js Web App with Terraform, then deliver the application ZIP from an Azure DevOps pipeline. Pull requests validate infrastructure and application source. A merge to `main` creates a Terraform plan and app artifact. The apply/deploy stage is gated by an Azure DevOps Environment approval.

## Architecture

```mermaid
flowchart LR
  GH[GitHub repository] --> PR[Pull request]
  PR --> CI[Azure Pipelines validation]
  GH --> Main[Merge to main]
  Main --> Plan[Terraform plan + ZIP package]
  Plan --> Gate[Environment approval]
  Gate --> Apply[Terraform apply]
  Apply --> AppService[Linux App Service]
  Apply --> Deploy[Azure CLI ZIP deployment]
  Deploy --> AppService
  AppService --> URL[HTTPS endpoint + healthz]
  Plan --> State[Azure Blob state using Entra OIDC]
```

## Resources

- Linux App Service Plan (default SKU `B1`, a paid Basic tier).
- Linux Web App configured for Node.js 24 LTS and HTTPS-only access.
- A tiny Node HTTP server with `/healthz` endpoint.

## Prerequisites

- Azure subscription, Azure CLI, Terraform `1.17.3`, GitHub repo, Azure DevOps project, and Azure DevOps access to that repo.
- Azure DevOps service connection using Microsoft Entra workload identity federation (OIDC).
- App name globally unique and valid for Azure App Service naming rules.
- Resource group created ahead of time. App Service plan and runtime incur charges until destroyed.

## Step-by-step implementation

1. Copy this project folder's files into a new GitHub repo and clone it locally.
2. Authenticate to Azure, create a resource group, and bootstrap a separate state store:

   ```bash
   az login
   az account set --subscription <subscription-id>
   az group create -n rg-appservice-dev -l eastus
   bash scripts/bootstrap-state.sh rg-tfstate-app-dev eastus
   ```

3. Save the bootstrap output values. Create an Azure Resource Manager service connection with workload identity federation. Give its identity Contributor on `rg-appservice-dev` and Storage Blob Data Contributor on the state container. Limit use of the connection to this pipeline.
4. Create an authorized Azure DevOps Library variable group `tf-azure-dev` with `subscriptionId`, `tenantId`, `location`, `resourceGroupName`, `tfStateResourceGroup`, `tfStateStorageAccount`, `tfStateContainer`, and `webAppName`. Use a unique web app name.
5. In `azure-pipelines.yml`, set `azureServiceConnection`. Create the `terraform-dev` Environment and configure an approval/check. Protect the `main` branch and require PR review.
6. Locally create and commit the Terraform dependency lock file:

   ```bash
   ./scripts/install-terraform.sh
   terraform init -backend=false
   terraform validate
   terraform providers lock -platform=linux_amd64
   git add .terraform.lock.hcl
   git commit -m "Pin Terraform provider dependencies"
   ```

7. Push a branch and open a pull request. Confirm the pipeline validates Terraform formatting, configuration, and JavaScript syntax. Merge to `main` to run the plan and package the application.
8. Review the plan artifact (`plan.txt`). Approve the `terraform-dev` deployment. The pipeline applies that exact saved plan and deploys `app.zip` using the Azure CLI.
9. Open the Terraform output `https_url` or run:

   ```bash
   curl -fsS https://<web-app-name>.azurewebsites.net/healthz
   ```

10. Make a small source change to `app/server.js`, raise a pull request, then merge to main and observe the next gated package deployment.

## CI/CD security notes

- The pipeline uses OIDC federated authentication rather than stored client secrets.
- Terraform remote state and saved plan artifacts can contain sensitive infrastructure data. Restrict variable group, service connection, environment, artifact, and state-container access.
- The sample app is intentionally public. Do not place secrets or personal data in the app source or logs.
- Use `B1` for a lab where Free tier limitations are insufficient; choose a SKU compatible with workload needs and budget.

## Cleanup

For cleanup, sign in with `az login`, export `TFSTATE_RESOURCE_GROUP`, `TFSTATE_STORAGE_ACCOUNT`, and `TFSTATE_KEY=appservice-dev.tfstate`, then run `bash scripts/init-local.sh`. Review and destroy the Terraform-managed plan and app resources:

```bash
terraform destroy -var="subscription_id=<subscription-id>" -var="resource_group_name=rg-appservice-dev" -var="location=eastus" -var="app_name=<web-app-name>"
```

Keep the state store until state history is no longer needed.
## Repository map

- `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf` — App Service infrastructure.
- `app/` — Node.js sample and health endpoint.
- `azure-pipelines.yml` — validation, plan/package, approval-gated apply and deploy.
- `scripts/bootstrap-state.sh` — project-specific remote state bootstrap.
- `scripts/init-local.sh` — initializes the backend locally using Azure CLI auth.
- `scripts/install-terraform.sh` — installs the pinned Terraform CLI and checks SHA256.

## References

- [AzureRM Linux Web App resource](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/linux_web_app)
- [Terraform AzureRM remote state backend](https://developer.hashicorp.com/terraform/language/backend/azurerm)
- [Azure DevOps workload identity federation](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/connect-to-azure)



