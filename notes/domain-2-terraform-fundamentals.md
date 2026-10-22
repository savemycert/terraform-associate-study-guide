# Domain 2: Terraform fundamentals (11%)

This domain covers how Terraform finds, installs, pins and configures providers, and why it keeps state at all. Expect short HCL snippets that ask what `init` will install, which versions a constraint allows, or how to put a resource in a second region. The weight is an estimate, because HashiCorp publishes none.

## Providers, multi-provider configuration, and state basics

- **Providers are the only bridge to real APIs.** Each provider is a separate plugin binary that supplies resource types and data sources and handles create, read, update and delete for its platform. Terraform core handles config, the graph and state.
- **Read the provider from the type prefix:** `aws_instance` → `aws`, `azurerm_resource_group` → `azurerm`, `google_compute_instance` → `google`, `random_pet` → `random`.
- **Registry tiers:** official (maintained by HashiCorp), partner (maintained by the vendor) and community. Providers are released separately from Terraform, so a new cloud feature needs only a new provider release.

| Task                                           | Where / command                            |
| ---------------------------------------------- | ------------------------------------------ |
| Declare which plugins and versions             | `required_providers` inside `terraform {}` |
| Constrain the Terraform CLI version            | `required_version` inside `terraform {}`   |
| Say how to connect (region, project, endpoint) | `provider "aws" { ... }` block             |
| Download plugins                               | `terraform init` → `.terraform/providers`  |
| Move to newer allowed versions                 | `terraform init -upgrade`                  |
| Record hashes for other OS/CPU platforms       | `terraform providers lock -platform=...`   |

```hcl
terraform {
  required_version = ">= 1.5.0"            # the CLI
  required_providers {
    aws = {
      source  = "hashicorp/aws"            # = registry.terraform.io/hashicorp/aws
      version = "~> 5.0"                   # the plugin
    }
  }
}
```

- **Source address** format: `[hostname/]namespace/type`, with the hostname defaulting to `registry.terraform.io`. The map key (`aws`) is the local name used everywhere else in the configuration.
- If a provider is left out of `required_providers`, Terraform assumes `hashicorp/<name>`. Any provider outside the `hashicorp` namespace must be declared explicitly.
- **Trap:** a wrong answer swaps `version` (the plugin) with `required_version` (the CLI).
- **`terraform init` installs providers.** `plan` and `apply` never do, and they stop and ask you to run `init` if a plugin is missing. Rerun `init` whenever you add a provider or change a constraint. It is safe to repeat and never touches infrastructure.
- **Version constraint operators** (seven in total): `=` (the default when you write no operator), `!=`, `>`, `>=`, `<`, `<=` and `~>`. Separate several with commas and every one must hold: `">= 3.5.0, < 4.0.0"`.
- **Pessimistic `~>`:** only the rightmost component you wrote may increase.
  - `~> 5.1` → at least 5.1 and below 6.0.
  - `~> 5.1.0` → at least 5.1.0 and below 5.2.0.
  - This is the recommended way to accept compatible updates while blocking major-version jumps.
- **`.terraform.lock.hcl`:**
  - Written by `init`. It records the exact provider versions chosen plus their checksums.
  - It covers providers only, never modules.
  - Commit it to version control. Do not commit `.terraform/`, which is a disposable local cache.
  - `init` keeps the locked versions even after newer matching releases appear. Selections change only with `-upgrade` or when you edit a constraint so the locked version no longer fits.
- **Multiple configurations of one provider (`alias`):** use it for two regions, two accounts, or the same provider with different settings.

```hcl
provider "aws" { region = "eu-west-1" }               # default
provider "aws" {
  region = "eu-central-1"
  alias  = "frankfurt"
}

resource "aws_s3_bucket" "backup" {
  provider = aws.frankfurt                             # unquoted <name>.<alias>
  bucket   = "acme-backup-fra"
}
```

- Any resource without a `provider` argument uses the default, unaliased configuration. A module gets an aliased configuration through the `providers` map on its `module` block.
- **Several different providers** need no special syntax. Declare each one, and a single `init` installs them all. A provider with no required settings (such as `random`) works without a `provider` block. Each provider authenticates on its own, and none share credentials.
- Keep credentials in environment variables or CLI/instance credentials, never as literal values in `provider` blocks.
- **Why state exists** (default file `terraform.tfstate`, JSON):
  - **Mapping:** ties `aws_instance.web` to a real ID such as `i-0abc123`, which is how an apply updates a resource instead of creating a duplicate.
  - **Metadata:** stores dependencies, so resources removed from config are still destroyed in the right order.
  - **Performance:** caches attribute values. Large setups can plan with `-refresh=false`.
  - **Syncing:** remote state gives a team one shared record.
- **State warnings:** it can hold secrets in plain text, so restrict access and keep it out of Git. Change it only through Terraform commands, never by editing the file.

📖 Full lesson: [Terraform Providers, Version Constraints, and State Basics](https://www.savemycert.com/revision/terraform-associate/terraform-providers-configuration-state/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

[← Back to the study guide](../README.md)
