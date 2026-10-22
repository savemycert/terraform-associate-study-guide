# Domain 8: HCP Terraform (10%)

Objective 8 is new in the 004 exam. It covers HashiCorp's managed platform: remote runs, CLI integration, workspaces and projects, collaboration and governance. The weight is an estimate, because HashiCorp publishes none.

## HCP Terraform: workspaces, collaboration, and governance

- **Names:**

| Product                     | What it is                                                              |
| --------------------------- | ----------------------------------------------------------------------- |
| HCP Terraform               | Managed SaaS at `app.terraform.io`, formerly called **Terraform Cloud** |
| Terraform Enterprise        | The same application, self-hosted                                       |
| Terraform Community Edition | The open-source CLI alone                                               |

- **Why teams use it:** it answers the questions the plain CLI leaves open.
  - State is stored centrally and locked during every run.
  - Credentials live in the workspace instead of on laptops.
  - Every plan and apply records who triggered it and who approved it.
  - HCL and CLI commands stay the same. Only where runs execute and state lives changes.
- **Connecting the CLI, step 1:** `terraform login` opens a browser, creates a user API token and saves it in `~/.terraform.d/credentials.tfrc.json`. By default it targets `app.terraform.io`, or you can pass a hostname for Terraform Enterprise.
- **Connecting the CLI, step 2:** add a `cloud` block, then run `terraform init`. If local state already exists, `init` offers to migrate it into the workspace.

```hcl
terraform {
  cloud {
    organization = "acme-corp"
    workspaces {
      name = "networking-prod"    # or: tags = ["networking"]
    }
  }
}
```

- With `tags` instead of `name`, `terraform workspace select` picks among the matching workspaces. In CI, `TF_CLOUD_ORGANIZATION` and `TF_WORKSPACE` can supply these.
- **`cloud` block vs `remote` backend:** HashiCorp now recommends the `cloud` block (added in 1.1) over the legacy `remote` backend. It is not a backend, and a configuration can't contain both a `cloud` block and a `backend` block.
- **Run triggers:**

| Workflow   | How it starts                                                                                                                                                                   |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CLI-driven | `terraform plan` / `apply` in your terminal. The config is uploaded, the run executes remotely, and output streams back to you                                                  |
| VCS-driven | A merge to the tracked branch starts a full run. Each pull request gets a **speculative plan**, which is a preview-only run that cannot be applied, reported back as a PR check |
| API-driven | CI or other tooling creates runs through the API with a token                                                                                                                   |

- **Execution modes:**
  - **Remote** (default): runs execute on HCP Terraform.
  - **Local**: runs execute on your machine while state stays in the workspace.
  - **Agent**: self-hosted agents in a private network fetch jobs over outbound traffic only, so nothing needs to be opened inbound.
- **CLI workspace vs HCP Terraform workspace:** the most frequently tested trap in this domain.
  - A CLI workspace (`terraform workspace new dev`) is only another state file for one configuration.
  - An HCP Terraform workspace holds state, variables, credentials, run history, VCS connection, permissions and notifications together.
- **Workspace pattern:** one per component per environment (`networking-dev`, `networking-prod`), often sharing a repo but not variables or permissions.
- **Hierarchy:** organization → projects → workspaces.
  - Each workspace belongs to exactly one project, and a new organization starts with a Default Project.
  - Access granted on a project applies to every workspace in it, including ones added later.
- **State in HCP Terraform:** stored remotely, encrypted and versioned, with each version linked to the run that produced it. It is locked automatically for every run, with nothing to configure. A workspace can explicitly share its outputs with other workspaces.
- **Variables:**
  - Two kinds: **Terraform variables** (input values, like a `.tfvars` file) and **environment variables** (for the run's shell, where cloud credentials such as `AWS_ACCESS_KEY_ID` usually go).
  - A variable marked **sensitive** is write-only. It is never shown again in the UI, the API or run logs.
  - **Variable sets** define values once and apply them to chosen workspaces, to projects, or to the whole organization. When the same variable is set at more than one scope, the more specific scope wins.
- **Collaboration:**
  - **VCS integration** with GitHub, GitLab, Bitbucket and Azure DevOps: plans on pull requests, applies on merge.
  - **Teams:** users are grouped into teams, and teams are granted access to projects and workspaces. The predefined workspace permission sets are **read**, **plan** (queue plans), **write** (approve and apply, edit variables) and **admin** (settings, team access). Custom permissions are also available. The built-in **owners** team manages the organization itself.
  - **Private registry:** the organization's own registry of modules and providers, referenced like `source = "app.terraform.io/acme-corp/vpc/aws"` with a `version`. No-code modules let people who don't write Terraform deploy approved infrastructure from the UI.
- **Governance:** **Sentinel** is policy as code. Policy sets are attached to workspaces and evaluated **after plan, before apply**.

| Enforcement level | When the policy fails                                   |
| ----------------- | ------------------------------------------------------- |
| Advisory          | A warning is logged and the run continues               |
| Soft mandatory    | The run is blocked, but an authorized user can override |
| Hard mandatory    | The run is blocked with no override                     |

- **Other governance features:**
  - **OPA** (Open Policy Agent) is supported as a second policy framework.
  - **Run tasks** call outside services (security scanners, compliance checks) at set stages of a run, such as after the plan. Each result can be advisory or mandatory.
  - **Cost estimation** shows the projected monthly cost of supported AWS, Azure and Google Cloud resources, and the change from current cost, before apply. Sentinel can enforce spending rules based on it.
- **Scenario → feature:** secrets on laptops → sensitive variables or variable sets. Concurrent applies → run locking. Review before merge → speculative plans. "Who may apply to prod" → team permissions. Spend control → cost estimation plus Sentinel. Private network → agents.

📖 Full lesson: [HCP Terraform: Workspaces, Collaboration, and Governance](https://www.savemycert.com/revision/terraform-associate/hcp-terraform-workspaces-collaboration-governance/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

[← Back to the study guide](../README.md)
