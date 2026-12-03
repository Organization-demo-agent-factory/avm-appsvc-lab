# avm-appsvc-lab: Terraform + Azure Verified Modules, delivered with GitHub Actions

A private-by-default web workload built entirely from [Azure Verified Modules (AVM)](https://aka.ms/avm), with a GitHub Actions pipeline that plans on pull request and applies after an approval. No secrets are stored anywhere: GitHub authenticates to Azure with OIDC, the app authenticates with a managed identity, and Azure SQL uses Entra-only sign-in.

This repository is the **finished state** of the lab and the **Part 4 (delivery) demo**. The step-by-step lab that builds it up part by part is in [rebmid/avm-appsvc-lab](https://github.com/rebmid/avm-appsvc-lab).

## What it deploys

```
Resource group  rg-app-dev-wus3-001
├─ Log Analytics workspace          ◄── diagnostic settings from every resource that supports them
├─ User-assigned managed identity   ──► Key Vault Secrets User on the vault
├─ Spoke VNet (10.50.0.0/24)
│   ├─ snet-app-integration    delegated to Microsoft.Web/serverFarms (web app outbound)
│   └─ snet-private-endpoints  (Key Vault, SQL and web app private endpoints)
├─ Private DNS zones, linked to the VNet
│   ├─ privatelink.vaultcore.azure.net
│   ├─ privatelink.database.windows.net
│   └─ privatelink.azurewebsites.net
├─ Key Vault: Azure RBAC, public access off, private endpoint, one demo secret
├─ Azure SQL server: Entra-only auth, public access off, private endpoint, Basic database
└─ App Service plan (Linux, B1) + Linux web app (.NET 8)
     ├─ VNet integration (outbound, route all traffic) + private endpoint (inbound)
     ├─ DEMO_API_KEY = Key Vault reference, resolved with the managed identity
     └─ Passwordless SQL connection string (Authentication=Active Directory Managed Identity)
```

Defaults in [config/dev.tfvars](config/dev.tfvars): `workload = "app"`, `environment = "dev"`, `location = "westus3"`.

## Pinned versions

Every AVM module is pinned to an **exact** version. Nothing floats. Upgrades happen only through a pull request (Dependabot opens it, CI shows the plan).

### AVM modules

| Module (registry) | Pinned | Used for | File |
|---|---|---|---|
| [`Azure/avm-res-resources-resourcegroup/azurerm`](https://registry.terraform.io/modules/Azure/avm-res-resources-resourcegroup/azurerm/0.5.0) | `0.5.0` | Resource group | [avm.foundation.tf](avm.foundation.tf) |
| [`Azure/avm-res-operationalinsights-workspace/azurerm`](https://registry.terraform.io/modules/Azure/avm-res-operationalinsights-workspace/azurerm/0.7.0) | `0.7.0` | Log Analytics workspace (30 day retention) | [avm.foundation.tf](avm.foundation.tf) |
| [`Azure/avm-res-managedidentity-userassignedidentity/azurerm`](https://registry.terraform.io/modules/Azure/avm-res-managedidentity-userassignedidentity/azurerm/0.6.0) | `0.6.0` | App identity (created up front so RBAC exists before the app) | [avm.foundation.tf](avm.foundation.tf) |
| [`Azure/avm-res-network-virtualnetwork/azurerm`](https://registry.terraform.io/modules/Azure/avm-res-network-virtualnetwork/azurerm/0.23.0) | `0.23.0` | VNet and the two subnets | [avm.network.tf](avm.network.tf) |
| [`Azure/avm-res-network-privatednszone/azurerm`](https://registry.terraform.io/modules/Azure/avm-res-network-privatednszone/azurerm/0.6.0) | `0.6.0` | Three private DNS zones with VNet links (`for_each`) | [avm.network.tf](avm.network.tf) |
| [`Azure/avm-res-keyvault-vault/azurerm`](https://registry.terraform.io/modules/Azure/avm-res-keyvault-vault/azurerm/0.13.2) | `0.13.2` | Key Vault, RBAC, private endpoint | [avm.key_vault.tf](avm.key_vault.tf) |
| [`Azure/avm-res-sql-server/azurerm`](https://registry.terraform.io/modules/Azure/avm-res-sql-server/azurerm/0.3.0) | `0.3.0` | SQL server, database, private endpoint | [avm.sql_server.tf](avm.sql_server.tf) |
| [`Azure/avm-res-web-serverfarm/azurerm`](https://registry.terraform.io/modules/Azure/avm-res-web-serverfarm/azurerm/2.1.0) | `2.1.0` | App Service plan | [avm.app_service.tf](avm.app_service.tf) |
| [`Azure/avm-res-web-site/azurerm`](https://registry.terraform.io/modules/Azure/avm-res-web-site/azurerm/0.25.0) | `0.25.0` | Linux web app, VNet integration, private endpoint | [avm.app_service.tf](avm.app_service.tf) |

All nine are **resource** modules (`avm-res-*`). No pattern or utility modules are used.

### Terraform and providers

Set in [terraform.tf](terraform.tf). Constraints are ranges; the exact builds are recorded in the committed [.terraform.lock.hcl](.terraform.lock.hcl) so every laptop and every pipeline run gets the same providers.

| Component | Constraint | Locked version |
|---|---|---|
| Terraform | `>= 1.16` | CI uses `~> 1.16` |
| `hashicorp/azurerm` | `~> 4.21` | 4.81.0 |
| `Azure/azapi` | `~> 2.4` | 2.14.0 |
| `hashicorp/random` | `~> 3.6` | 3.9.1 |
| `Azure/modtm` | `~> 0.3` | 0.4.0 |
| `hashicorp/time` | (pulled in by modules) | 0.14.2 |

`azapi` is here because AVM modules use it, and because this repo writes the demo secret through ARM (see [Design notes](#design-notes)). `modtm` is the AVM telemetry provider.

### Standard AVM interfaces used

The same shape on every module is the point of AVM:

| Interface | Where |
|---|---|
| `private_endpoints` | Key Vault, SQL server, web app |
| `role_assignments` | Key Vault (`Key Vault Secrets User` for the app identity) |
| `diagnostic_settings` | VNet, Key Vault (shared `local.diagnostic_settings`); plan and web app use the older `logs`/`metrics` shape |
| `managed_identities` | Web app (user-assigned identity) |
| `tags` | Every module |

## Security defaults

- Key Vault, SQL and (optionally) the web app are reachable **only through private endpoints**. Key Vault and SQL have public access disabled.
- **Azure RBAC** on Key Vault, not access policies. The app can read secrets and nothing else.
- **Entra-only authentication** on SQL: no SQL login, no password to store or rotate.
- **Managed identity** for the app. The `DEMO_API_KEY` setting is a Key Vault reference, so the secret value is never in app settings, outputs or the pipeline.
- Web app: HTTPS only, TLS 1.2 minimum, FTPS disabled, HTTP/2 on.
- State is in Azure Storage with Entra-only access (shared keys disabled) and blob versioning.
- `web_public_network_access_enabled` defaults to `true` for the lab. Set it to `false` to make the site private-only (the site then returns 403 from the internet).

## Inputs

Defined in [variables.tf](variables.tf). Non-secret values live in [config/dev.tfvars](config/dev.tfvars); the SQL admin values come from GitHub repository variables (in CI) or `terraform.tfvars` (locally).

| Variable | Default | Purpose |
|---|---|---|
| `workload` | `app` | Short workload name used in resource names |
| `environment` | `dev` | `dev`, `test`, `stg`, `qa` or `prod` |
| `location` / `location_short` | `eastus` / `eus` (overridden to `westus3` / `wus3` in `config/dev.tfvars`) | Region and the short code used in names |
| `tags` | `{}` | Applied to every resource that supports tags |
| `vnet_address_space` | `10.50.0.0/24` | Spoke address space. In a landing zone this comes from IPAM |
| `existing_private_dns_zone_ids` | `{}` | Pass hub zone IDs (keys `key_vault`, `sql`, `web_app`) to skip creating zones |
| `sql_entra_admin_login` | (required) | Entra user or group that administers SQL |
| `sql_entra_admin_object_id` | (required) | Object ID of that user or group |
| `sql_database_sku_name` | `Basic` | Cheapest SKU. Production example: `GP_Gen5_2` |
| `app_service_plan_sku` | `B1` | Cheapest plan that supports private endpoints and VNet integration |
| `app_service_plan_worker_count` | `1` | Zone balancing needs 2 or more |
| `app_service_plan_zone_balancing` | `false` | Turn on for production on Premium v3 |
| `web_public_network_access_enabled` | `true` | The one-line hardening switch |
| `enable_telemetry` | `false` | AVM telemetry. The module default is on; see [Design notes](#design-notes) |

### Naming

Built in [locals.tf](locals.tf) from `workload`, `environment` and `location_short`. Key Vault, SQL server and web app carry a 4 character random suffix, because those names are global and deleted names stay reserved.

| Resource | Pattern | Example |
|---|---|---|
| Resource group | `rg-<workload>-<env>-<region>-001` | `rg-app-dev-wus3-001` |
| VNet | `vnet-...-001` | `vnet-app-dev-wus3-001` |
| Log Analytics | `law-...-001` | `law-app-dev-wus3-001` |
| Managed identity | `id-...-001` | `id-app-dev-wus3-001` |
| Key Vault | `kv-<workload>-<env>-<suffix>` | `kv-app-dev-xxxx` |
| SQL server / database | `sql-...-<suffix>` / `sqldb-<workload>` | `sql-app-dev-wus3-xxxx` |
| App Service plan | `asp-...-001` | `asp-app-dev-wus3-001` |
| Web app | `app-...-<suffix>` | `app-app-dev-wus3-xxxx` |

### Outputs

`resource_group_name`, `virtual_network_id`, `private_dns_zone_ids`, `key_vault_uri`, `sql_server_fqdn`, `web_app_name`, `web_app_default_hostname`, `app_identity_name` (see `outputs.part1.tf` to `outputs.part3.tf`).

## Repository layout

| Path | Purpose |
|---|---|
| `terraform.tf`, `variables.tf`, `locals.tf` | Versions and providers, inputs, naming and subnet maths (`cidrsubnet()`) |
| `avm.foundation.tf`, `avm.network.tf`, `avm.key_vault.tf`, `avm.sql_server.tf`, `avm.app_service.tf` | One AVM area per file |
| `outputs.part*.tf` | Outputs |
| `backend.tf` | Remote state in Azure Storage (partial config: no environment values committed) |
| `config/dev.tfvars` | Non-secret settings shared by local runs and the workflows |
| `terraform.tfvars.example` | Template for local values (the real `terraform.tfvars` is git-ignored) |
| `.terraform.lock.hcl` | Locked provider builds (committed on purpose) |
| `bootstrap.ps1` | One-time setup of state storage, identities and GitHub variables |
| `.github/workflows/` | CI and CD pipelines |
| `.github/dependabot.yml` | Weekly upgrade pull requests |
| `.github/copilot-instructions.md` | House rules for GitHub Copilot |

## Delivery pipeline

```
Pull request ──► Format, validate, scan ──► Plan (read-only identity) ──► plan posted as a PR comment
Merge to main ─► Plan (dev-plan) ──► saved plan ──► Approval (dev) ──► Apply the exact saved plan
```

| Workflow | Trigger | What it does |
|---|---|---|
| [terraform-ci.yml](.github/workflows/terraform-ci.yml) | Pull request to `main` touching `*.tf`, `*.tfvars`, the lock file or workflows | `terraform fmt -check`, `init -backend=false`, `validate`, Checkov (report-only for now), then a plan with the **read-only** identity posted as a PR comment |
| [terraform-cd.yml](.github/workflows/terraform-cd.yml) | Push to `main` with the same path filter, or manual run | Plan job (`dev-plan` environment, no approval) uploads the plan; apply job (`dev` environment, **required reviewer**) applies that exact plan with the **write** identity |

Documentation-only changes (for example this README) do not trigger either workflow.

**Controls**

- **OIDC, no secrets.** Federated credentials are tied to this repo and to the `dev-plan` and `dev` environments, so another repo cannot use them.
- **Two identities.** `id-tfplan` is Reader plus state access. `id-tfapply` is Contributor plus Role Based Access Control Administrator plus state access, used only by the approved apply job.
- **Approval gate.** Required reviewers are configured on the `dev` environment only.
- **Concurrency.** `terraform-deploy-dev` serializes deployments (`cancel-in-progress: false`), so runs queue instead of racing on state.
- **Remote state.** Storage account with a `tfstate` container, key `app-dev.tfstate`, Entra auth only, no shared keys, versioning and 14 day delete retention.

**GitHub repository variables the workflows read:** `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, `AZURE_CLIENT_ID_PLAN`, `AZURE_CLIENT_ID_APPLY`, `TF_STATE_RG`, `TF_STATE_SA`, `SQL_ENTRA_ADMIN_LOGIN`, `SQL_ENTRA_ADMIN_OBJECT_ID`. They hold IDs only, no secrets. `bootstrap.ps1 -ConfigureGitHub` sets them.

**Lab scope.** `bootstrap.ps1` scopes the apply identity to the subscription because Terraform creates the resource group here. In production, have the platform team pre-create the group (or use subscription vending) and scope both identities to it instead.

Private repositories need GitHub Team or higher for environment approval gates.

## Use this in your own organization

**Which repo to start from**

| Your situation | Start from |
|---|---|
| A shared dev subscription where your platform team **pre-creates the resource group** and you have rights on that group only | The **`solution`** folder of [rebmid/avm-appsvc-lab](https://github.com/rebmid/avm-appsvc-lab). Its `bootstrap.ps1` has `-ResourceGroup`, and `config/dev.tfvars` has a `resource_group_name` setting, so nothing is granted at subscription level |
| A sandbox subscription where you can create the resource group and grant subscription-level roles | This repository. Its `bootstrap.ps1` scopes the apply identity to the subscription |

This repository's `bootstrap.ps1` does **not** accept `-ResourceGroup`. If you only have rights on one group, use the lab repo.

**Steps** (PowerShell, signed in with `az login` and `gh auth login`; `gh` needs the `workflow` scope to push workflow files)

```powershell
# 1. Create an empty repo in YOUR organization and clone it.
#    Private repos need GitHub Team or higher for environment approvals. Public repos work on Free.
gh repo create <org>/<repo> --private --clone
cd <repo>

# 2. Copy the code into it (robocopy keeps hidden folders such as .github; exit codes below 8 mean success).
git clone https://github.com/rebmid/avm-appsvc-lab.git $env:TEMP\avm-lab
robocopy $env:TEMP\avm-lab\solution . /E /XD .terraform

# 3. Edit config/dev.tfvars: workload, environment, region, tags, and uncomment resource_group_name.

# 4. Deploy once from your laptop so the pipeline's first plan has nothing to create.
Copy-Item terraform.tfvars.example terraform.tfvars    # set the SQL admin values and resource_group_name
$env:ARM_SUBSCRIPTION_ID = (az account show --query id -o tsv)
terraform init; terraform plan -var-file=config/dev.tfvars -out tfplan; terraform apply tfplan

# 5. One-time bootstrap: state storage, two OIDC identities, GitHub variables and the approval gate.
./bootstrap.ps1 -GitHubOrg <org> -GitHubRepo <repo> -ResourceGroup <rg> -ConfigureGitHub `
  -ApproverGitHubUser <your-github-user> `
  -SqlEntraAdminLogin '<upn-or-group>' -SqlEntraAdminObjectId '<object-id>'

# 6. Move local state to the remote backend. Run the exact command the script prints:
#    terraform init -migrate-state -backend-config=...

# 7. Commit and push main. The CD workflow runs, plans, and waits for approval.
#    With state migrated correctly the plan shows "No changes".
git add .; git commit -m "Initial Terraform and pipeline"; git push -u origin main
```

Then in GitHub: add required reviewers on the `dev` environment (the script does this for the user you pass), protect `main` (require a pull request and the `Terraform CI` checks), and make a first change through a pull request.

**Before you start, confirm**

- GitHub Actions and environments are allowed in your organization, and which plan you are on (approval gates on private repos need Team or higher).
- Your tenant allows the workload identity federation the script creates (Entra app registrations or managed identities with federated credentials).
- `config/dev.tfvars` matches your local `terraform.tfvars` (workload, environment, region, tags, resource group). Different names make the first plan replace every resource.
- The pipeline uses GitHub-hosted runners and only talks to Azure Resource Manager, so it works with private-only resources. A self-hosted runner in the VNet is needed only for data-plane work such as creating the SQL database user.

## Re-create this demo repo (subscription-scoped)

```powershell
./bootstrap.ps1 -GitHubOrg <org> -GitHubRepo <repo> -ConfigureGitHub `
  -ApproverGitHubUser <your-github-user> `
  -SqlEntraAdminLogin '<upn-or-group>' -SqlEntraAdminObjectId '<object-id>'
```

Then edit `config/dev.tfvars`, migrate local state with the command the script prints, and push `main`.

## About the `cost_center` tag

`cost_center = "ede-lab"` in [config/dev.tfvars](config/dev.tfvars) is not part of the architecture. It was added through pull request #1 as the **live demo change**: a harmless, tag-only edit that shows the whole loop (pull request, plan comment, merge, approval, apply) without touching anything that matters. Remove or replace it with your own tagging standard.

## Run it locally

```powershell
az login
$env:ARM_SUBSCRIPTION_ID = (az account show --query id -o tsv)
Copy-Item terraform.tfvars.example terraform.tfvars   # set the SQL admin values
terraform init
terraform plan -var-file=config/dev.tfvars -out tfplan
terraform apply tfplan
```

Requires Terraform 1.16 or later, the Azure CLI and Contributor plus Role Based Access Control Administrator on the target subscription (Terraform creates the resource group). The subscription is never committed; it comes from `ARM_SUBSCRIPTION_ID`.

## Keeping versions current

1. Dependabot opens a weekly pull request for newer `Azure/avm-*` modules (grouped as `avm-modules`) and for GitHub Actions versions.
2. CI runs the plan on that pull request. Read what changes before merging.
3. Merging to `main` starts the CD workflow, which waits for approval before applying.

To bump a pin by hand, edit the `version` in the module block, run `terraform init -upgrade`, and review `terraform plan`.

## Design notes

- **AVM telemetry is off** (`enable_telemetry = false`). The module default is on. The telemetry record embeds a timestamp, so leaving it on makes every plan show many in-place changes. Turn it on if your policy allows.
- **The demo secret is written through ARM** (`azapi_resource_action`), not the Key Vault data plane. The vault has public access off and the pipeline runner is not in the VNet, so ARM is the only path. The action runs only on apply; ARM cannot delete secrets, so the secret is removed with the vault.
- **`vnet_route_all_traffic` is on.** Linux apps must route all outbound traffic through the VNet to reach the private-endpoint-only vault. The related routing flags are declared explicitly because Azure switches them on with it, and omitting them shows drift on every plan.
- **Two directions of private networking.** Outbound is VNet integration into the delegated subnet. Inbound is the web app private endpoint.
- **The database user is a manual T-SQL step.** Terraform creates the identity and the database; creating the contained user for the app identity needs network access to the SQL private endpoint (VPN, jump box or a self-hosted runner).
- **Key Vault reference check.** In the portal, the web app > Environment variables shows `DEMO_API_KEY` with a green **Key Vault Reference** status when the identity, RBAC role, private endpoint, DNS zone and VNet routing all work together.

## Adapting this to a real landing zone

| This repo | Production change |
|---|---|
| Creates its own VNet from a lab address space | Take the spoke VNet from your vending process and peer it to the hub |
| Creates three private DNS zones | Pass hub zone IDs in `existing_private_dns_zone_ids` |
| Apply identity scoped to the subscription | Scope both identities to the resource group; plan identity stays Reader |
| One environment | One state key, tfvars file and GitHub environment pair per subscription (dev, test, staging, QA, prod) |
| B1 plan, Basic SQL | Premium v3 with zone balancing, a General Purpose or higher SQL SKU, geo backups |
| Direct egress, GitHub-hosted runner | UDR to the hub firewall; a self-hosted runner in the VNet for data-plane access to private resources |

## Cost and clean-up

About $1.34 a day while it runs at list prices (B1 plan, Basic SQL, three private endpoints; the private endpoints are the largest line). Remove it when you are done:

```powershell
terraform destroy -var-file=config/dev.tfvars
```

The Key Vault stays soft-deleted for a while and the Log Analytics workspace stays recoverable; both cost nothing. Names carry a random suffix, so a redeploy is never blocked. The state storage account and the two identities created by `bootstrap.ps1` are separate and are removed separately.
