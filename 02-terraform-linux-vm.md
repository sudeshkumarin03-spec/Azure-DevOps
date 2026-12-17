# Project 02 — Terraform Secure Linux VM

Provision an Ubuntu Linux VM from Terraform, configure Nginx with cloud-init, and deploy through an Azure DevOps pipeline using OIDC. SSH uses public key authentication and the NSG only allows TCP 22 from a caller-supplied administrator CIDR. HTTP is open to the Internet for the disposable web demo.

## Architecture

```mermaid
flowchart LR
  GitHub[GitHub repo] --> ADO[Azure DevOps pipeline]
  ADO -->|OIDC| Azure[Azure resource group]
  Azure --> PIP[Standard public IP]
  PIP --> NIC[VM network interface] --> NSG[NSG rules]
  NSG -->|SSH 22 from admin CIDR| VM[Ubuntu VM]
  NSG -->|HTTP 80 demo| VM
  VM --> CloudInit[cloud-init installs Nginx]
  ADO --> State[Azure Blob remote Terraform state]
```

## Prerequisites

- A non-production Azure subscription, Azure CLI, Git, Terraform `1.17.3`, and Azure DevOps.
- SSH key pair. The pipeline needs the **public** key only.
- A trusted administrator public IPv4 CIDR such as `198.51.100.25/32`. Do not use a broad SSH range.
- The default `Standard_B1s` VM size may not be available in every region or quota; adjust `vm_size` if needed.

## Step-by-step implementation

1. Copy the project folder contents to a new GitHub repository and clone it locally.
2. Create the workload resource group and a separate state store:

   ```bash
   az login
   az account set --subscription <subscription-id>
   az group create -n rg-linux-vm-dev -l eastus
   bash scripts/bootstrap-state.sh rg-tfstate-linuxvm-dev eastus
   ```

   Save the printed state backend values.
3. Create an Azure DevOps Azure Resource Manager service connection using workload identity federation. Grant Contributor on `rg-linux-vm-dev` and Storage Blob Data Contributor on only the state container. Restrict service connection use to this pipeline.
4. Create and authorize a Library variable group named `tf-azure-dev` with `subscriptionId`, `tenantId`, `location`, `resourceGroupName`, `tfStateResourceGroup`, `tfStateStorageAccount`, `tfStateContainer`, `adminSourceCidr`, and `adminSshPublicKey`. The SSH public key is not secret material; never place a private key in Azure DevOps.
5. Set `azureServiceConnection` in `azure-pipelines.yml`, and create the `terraform-dev` Azure DevOps Environment with approval and exclusive-lock checks. Protect `main` with required PR review.
6. Locally initialize providers and create the lock file:

   ```bash
   ./scripts/install-terraform.sh
   terraform init -backend=false
   terraform validate
   terraform providers lock -platform=linux_amd64
   git add .terraform.lock.hcl
   git commit -m "Pin Terraform provider dependencies"
   ```

7. Push a branch and open a pull request. The validation stage runs `terraform fmt`, init, and validate. Merge to `main` to produce a reviewed plan artifact; approve the Environment deployment to apply it.
8. Read the pipeline Terraform outputs (`vm_name`, `public_ip_address`, `web_url`). Open the web URL to verify the cloud-init Nginx page. SSH from the allowed source IP:

   ```bash
   ssh -i ~/.ssh/id_ed25519 azureadmin@<public-ip>
   ```

9. Verify SSH is denied from a source outside `adminSourceCidr`. Review effective NSG rules in Azure Portal.

## Security and cost

- The public IP, VM, and managed OS disk incur charges until removed. Delete after the lab.
- SSH is restricted; HTTP is intentionally public for demo access. Remove the HTTP rule or use private access for real workloads.
- State and plan artifacts may contain sensitive infrastructure data. Restrict access and retention in Azure DevOps.

## Cleanup

Sign in with `az login`, set `TFSTATE_RESOURCE_GROUP`, `TFSTATE_STORAGE_ACCOUNT`, and `TFSTATE_KEY=linux-vm-dev.tfstate` from bootstrap, then run `bash scripts/init-local.sh` and `terraform destroy -var="subscription_id=<id>" -var="resource_group_name=rg-linux-vm-dev" -var="location=eastus" -var="admin_source_cidr=<your-cidr>" -var="admin_ssh_public_key=<your-public-key>"`. Review the destroy plan before confirming. Keep the state store until the lab is fully removed and any state history is no longer required.

## Source files

- `main.tf` — VNet, subnet, NSG, IP, NIC, and Linux VM.
- `cloud-init.yaml` — installs Nginx and places a sample page.
- `azure-pipelines.yml` — PR validation, main plan, and approval-gated apply.
- `scripts/bootstrap-state.sh` — project-specific Azure Blob state backend.
- `scripts/init-local.sh` — initializes remote state for local review or cleanup with Azure CLI auth.
- `scripts/install-terraform.sh` — installs the pinned CLI and checks SHA256.

## References

- [Terraform AzureRM provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
- [Azure DevOps workload identity federation](https://learn.microsoft.com/en-us/azure/devops/pipelines/library/connect-to-azure)





