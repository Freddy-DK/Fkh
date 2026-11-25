# Step 5 — Configure Your Environment

> **Performed by:** GitHub Organization Administrator, using values collected in earlier steps

In this step you complete the deployment configuration and create the GitHub Secrets required by the workflows.

All work in this step happens in the private deployment repository you created in Step 1.

## What you will configure

| Item | Stored in | Contains secrets? |
|---|---|---|
| Deployment settings | `config/deployment.tfvars` | No |
| SQL Server SA password | GitHub Secret | Yes |
| GitHub App private key | GitHub Secret | Yes |

---

## 5.1 — Edit deployment.tfvars

Open `config/deployment.tfvars` in your deployment repository. Use the sections below as a checklist.

### Deployment name

```hcl
fkhDeploymentName = "contoso"
```

This is a short identifier for the deployment. It is used in Azure resource names, for example:

```text
fkh-contoso-aks
fkh-contoso-backend
```

Use lowercase letters and numbers only. Uppercase letters, hyphens, and other special characters are not allowed because Azure storage account names derived from this value have the same restrictions.

### Registration (required)

```hcl
registration = {
  company    = "Contoso"
  name       = "Jane Doe"
  githubUser = "janedoe"
  email      = "jane@contoso.com"
  phone      = "+45 12345678"
  address    = ""
  country    = "Denmark"
  website    = "https://contoso.com"
  notes      = ""
}
```

The registration lets the Fkh author contact the people running Fkh about security patches and important updates. The deploy workflow sends it (plus deployment name, region, backend/web URLs and Fkh version) to the central fkh-usage service on every deployment, where it is linked to your deployment's anonymous usage data.

| Setting | Required | What to enter |
|---|---|---|
| `company` | Yes | Company or organization running this deployment |
| `name` | Yes | Contact person |
| `githubUser` | Yes | Contact person's GitHub username (without `@`) |
| `email` | Yes | Contact email |
| `phone` | Yes | Contact phone number |
| `address`, `country`, `website`, `notes` | No | Leave empty if not needed |

The deployment fails if a required field is empty. Keep the contact details up to date — changes are sent on the next deployment.

### Azure settings

```hcl
subscription_id        = "00000000-0000-0000-0000-000000000000"
tenant_id              = "00000000-0000-0000-0000-000000000000"
azure_deploy_client_id = "00000000-0000-0000-0000-000000000000"
location               = "westeurope"
state_location         = ""
```

| Setting | What to enter | Where to find it |
|---|---|---|
| `subscription_id` | Azure subscription ID | Azure Portal → **Subscriptions** → target subscription → **Subscription ID** |
| `tenant_id` | Entra ID tenant ID | Azure Portal → **Microsoft Entra ID** → **Overview** → **Tenant ID** |
| `azure_deploy_client_id` | Client ID of the deployment identity from Step 2 | Managed Identity: Azure Portal → MI → **Overview** → **Client ID**. App Registration: Azure Portal → **App registrations** → app → **Overview** → **Application (client) ID** |
| `location` | Azure region for Fkh resources | Choose a region close to your users, for example `westeurope`, `eastus`, or `swedencentral` |
| `state_location` | Azure region for the Terraform state resource group and storage account | Leave empty to use the same region as `location`. Set explicitly only if your organization requires Terraform state to live in a different region. |

If you use Azure CLI, you can also find these values with:

```pwsh
az account show --query id -o tsv
az account show --query tenantId -o tsv
```

### Kubernetes settings

These settings have safe defaults for a first deployment. You can tune them later.

| Setting | Default | Guidance |
|---|---|---|
| `aks_sku_tier` | `"Free"` | Use `Free` for dev/test. Use `Standard` or `Premium` when you need an SLA. |
| `linux_vm_size` | `"Standard_D4s_v5"` | Linux system node pool. D4s is the minimum recommended size for SQL Server. |
| `windows_vm_size` | `"Standard_D4s_v5"` | Windows node pool for Business Central containers. |
| `windows_min_node_count` | `0` | Use `0` to scale to zero when idle. Use `1` to keep a warm node. |
| `windows_max_node_count` | `10` | Maximum Windows nodes the autoscaler can create. |

> **Cost tip:** with `windows_min_node_count = 0`, you pay for Windows nodes only when containers are running. The tradeoff is that the first container starts more slowly because AKS must provision a Windows node.

The spot pool, overprovision, and prepull settings are optional optimizations. Leave them unchanged for your first deployment unless you already know you need them.

### SQL Server settings

```hcl
namespace        = "app"
sql_storage_size = "128Gi"
sql_version      = "2022"
```

Keep these defaults unless you have a specific reason to change them.

`sql_version` can be `"2022"`, `"2025"` (each uses the latest CU), or a specific SQL Server image tag starting with `2022-` or `2025-`, such as `"2025-CU9-ubuntu-24.04"`. Upgrading from 2022 to 2025 converts all databases on the persistent disk and cannot be undone.

The SQL Server SA password is not stored in this file. You will create it as a GitHub Secret later in this step.

### Contact email for certificates

```hcl
contact_email_for_letsencrypt = "admin@example.com"
```

Enter a real email address. Let's Encrypt uses this address for certificate expiry notifications.

### Generic Business Central image

```hcl
base_image = "freddyk/businesscentral:ltsc2022-nosql"
```

Keep this default unless you have a specific reason to change it. The image is used in two places:

- The **Create Images** workflow reads it from `config/deployment.tfvars` and uses it as the base image for the Business Central images it builds.
- `CreateContainer` runs it directly when `doNotCreateImage` is set. Business Central is then installed from the artifact URL when the container starts, so no image is built, but the container starts more slowly.

The backend picks up a changed value on the next **Deploy Full Stack** run; the **Create Images** workflow picks it up immediately.

### AAD container authentication

```hcl
enable_aad_container_auth = false
```

Set this to `true` only if users should sign in to Business Central containers with their Microsoft 365 accounts.

If you set it to `true`, the deployment identity must have the **`Application.ReadWrite.OwnedBy`** Microsoft Graph permission. See Step 2, section A.5 or B.4.

### AAD multi-tenant

```hcl
aad_auth_is_multitenant = false
```

Set this to `true` to create AAD App Registrations as multi-tenant, allowing users from other Entra ID tenants to sign in to containers. Only takes effect when `enable_aad_container_auth` is `true`.

### GitHub teams

Use the teams created or selected in Step 4.

```hcl
allowed_org_teams = [
  { org = "my-company", team = "Fkh-members" }
]

admin_org_teams = [
  { org = "my-company", team = "Fkh-admins" }
]

support_org_teams = [
  # { org = "my-company", team = "Fkh-support" }
]

allowed_users = [
  # { user = "octocat", role = "member" }
]

common_containers = [
  # "common-*"
]
```

| Setting | What it controls |
|---|---|
| `allowed_org_teams` | Teams whose members can provision Business Central containers |
| `admin_org_teams` | Teams whose members get admin access and normal access |
| `support_org_teams` | Teams whose members get support access |
| `allowed_users` | Explicit GitHub usernames and roles (`admin`, `member`, or `support`) |
| `common_containers` | Container app name patterns that all members can access |

> **Important:** organization and team names are case-sensitive.

`common_containers` patterns are matched against the full sanitized container app name. Use `*` to match any number of characters and `?` to match exactly one character. For example, `common-*` matches `common-bc` and `common-demo`, while `demo-??` matches `demo-us`.

### OIDC repositories

```hcl
allowed_oidc_repos = [
  # "my-company/my-bc-app"
]
```

Use this only when another GitHub repository needs to authenticate to the Fkh Function App through OIDC, for example a CI/CD pipeline that creates containers.

Leave this list empty if you do not need that scenario.

### GitHub App settings

```hcl
github_app_id              = "123456"
github_app_client_id       = "Iv1.0000000000000000"
github_app_installation_id = "12345678"
```

| Setting | Where to find it |
|---|---|
| `github_app_id` | Step 3.4 → GitHub App settings page |
| `github_app_client_id` | Step 3.4 → GitHub App settings page |
| `github_app_installation_id` | Step 3.4 → final number in the GitHub App installation URL |

Do not put the GitHub App private key in `deployment.tfvars`. You will store it as a GitHub Secret.

### Default user settings

```hcl
default_user_settings = <<-EOT
  {
    "_members": {
      "MaxContainers": 3
    },
    "_admins": {
      "MaxContainers": 10
    }
  }
EOT
```

This controls default limits, such as how many simultaneous containers a user can have. Adjust the numbers to match your environment.

#### Optional: scheduled cluster uptime

To automatically stop the cluster outside working hours (and start it again) to save cost, add a `Uptime` block under `_admins`:

```hcl
default_user_settings = <<-EOT
  {
    "_members": { "MaxContainers": 3 },
    "_admins": {
      "MaxContainers": 10,
      "Uptime": {
        "TimeZone": "Central European Standard Time",
        "Weekdays": {
          "Mon": "06:00-18:00",
          "Tue": "06:00-18:00",
          "Wed": "06:00-18:00",
          "Thu": "06:00-18:00",
          "Fri": "06:00-18:00"
        },
        "UseNagerHolidays": { "Countries": "DK,DE,DE-BE", "Types": "Public,Bank" }
      }
    }
  }
EOT
```

- `Weekdays` — uptime rule per day; a missing day means the cluster stays off all day. Each value is one of:
  - `HH:mm-HH:mm` — auto-start at the first time, auto-stop at the second.
  - `HH:mm-` — start-only: auto-start at the time, never auto-stop (requires a manual stop).
  - `-HH:mm` — stop-only: auto-stop at the time, never auto-start (requires a manual start).
- `TimeZone` — a Windows time-zone id; times above are wall-clock in this zone. Defaults to UTC if omitted.
- `UseNagerHolidays` — a day is excluded (cluster off) only when **every** listed country has a matching holiday, so if anyone is working the cluster stays on. `Types` supports `*` wildcards; subdivision codes like `DE-BE` are supported. Uses the public [Nager.Date](https://date.nager.at) API.

This is the **default** schedule. Admins can override it at runtime with `setsettings --username _admins --property Uptime ...`, and one-off overrides are available via `startfkh --autostop <time>` and `stopfkh --autostart <time>` (values are clamped to a minimum of 2h from now). Runtime values are preserved across `terraform apply`.

---

## 5.2 — Commit deployment.tfvars

Commit and push `config/deployment.tfvars` to the `main` branch of the deployment repository.

This file should contain only non-secret settings. Sensitive values belong in GitHub Secrets.

---

## 5.3 — Create GitHub Secrets

In the deployment repository, go to:

```text
Settings → Secrets and variables → Actions → New repository secret
```

Create the following repository secrets.

### SQL_SA_PASSWORD

Value: the SA password for the SQL Server that runs in AKS.

You choose this password. It must be at least 8 characters and meet SQL Server complexity requirements, including uppercase, lowercase, and a number or special character.

> **Important:** changing this password after deployment requires manual intervention. Choose a strong password and store it in a password manager.

### GH_APP_PRIVATE_KEY

Value: the PEM-encoded private key for the GitHub App from Step 3.

Paste the full contents of the `.pem` file, including these lines:

```text
-----BEGIN RSA PRIVATE KEY-----
...
-----END RSA PRIVATE KEY-----
```

---

## Step summary

After completing this step, your deployment repository should contain:

| Item | Location | Source |
|---|---|---|
| Completed configuration file | `config/deployment.tfvars` | Values collected in Steps 1–4 |
| `SQL_SA_PASSWORD` | GitHub Secret | Password you choose |
| `GH_APP_PRIVATE_KEY` | GitHub Secret | GitHub App private key from Step 3 |

> The deployment identity client ID (`azure_deploy_client_id`) and Azure IDs (`tenant_id`, `subscription_id`) are all in `config/deployment.tfvars` — no secrets needed for these.

You are ready to deploy.

---

*Previous: [Step 4 — Set Up GitHub Teams](Step4-GitHubTeams.md)*  
*Next: [Step 6 — Deploy](Step6-Deploy.md)*
