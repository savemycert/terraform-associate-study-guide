# Domain 5: Terraform modules (11%)

This domain covers where module code comes from, how values cross the module boundary, which meta-arguments a module block accepts, and how module releases are pinned and installed. The weight is an estimate, because HashiCorp publishes none.

## Sourcing, using, and versioning modules

- **Module = one directory of `.tf` files that are used together.** Terraform loads every `.tf` file in the directory. `main.tf`, `variables.tf` and `outputs.tf` are conventions, not requirements.
- **Root vs child:**
  - The root module is the directory you run Terraform in, and every configuration has one.
  - A child module is any module called by a `module` block.
  - The same code can be either, depending on how it is called. HashiCorp recommends keeping the module tree shallow.
- **`source` is mandatory and takes only a fixed string.** No variables are allowed, since `init` resolves sources before any expression is evaluated.

| Source type                      | Example                                                  | `version` argument?        |
| -------------------------------- | -------------------------------------------------------- | -------------------------- |
| Local path                       | `./modules/network`, `../shared/vpc`                     | No (uses the code on disk) |
| Public registry                  | `terraform-aws-modules/s3-bucket/aws`                    | Yes                        |
| Private registry / HCP Terraform | `app.terraform.io/example-org/network/azurerm`           | Yes                        |
| GitHub shorthand                 | `github.com/example-org/terraform-dns`                   | Pin with `?ref=` instead   |
| Generic Git                      | `git::https://git.example.com/infra/dns.git?ref=v2.0.1`  | Pin with `?ref=` instead   |
| HTTP archive                     | `https://downloads.example.com/dns-module.zip`           | No                         |
| S3                               | `s3::https://s3-eu-west-1.amazonaws.com/bkt/vpc.zip`     | No                         |
| GCS                              | `gcs::https://www.googleapis.com/storage/v1/bkt/vpc.zip` | No                         |

- **Source string rules:**
  - A local path must start with `./` or `../`. That prefix is what separates it from a registry address.
  - Registry format: `NAMESPACE/NAME/PROVIDER`. A private registry puts a hostname in front.
  - For a module in a subdirectory of the package, use a double slash: `git::https://example.com/repo.git//modules/vpc`.
- **Calling a module:** the label is your local name, and every argument other than `source`, `version` and the meta-arguments sets one of the child's input variables.

```hcl
module "network" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.2"

  name = "staging"           # sets variable "name" declared in the child
  cidr = "10.20.0.0/16"
}
```

- Passing an argument the module doesn't declare is an error. So is leaving out a required variable (one with no default).
- **Scope:**
  - Variables, locals and resources belong to the module that declares them, and nothing is global.
  - Inputs go in through `variable` blocks set on the `module` block. Results come out only through `output` blocks, read as `module.NAME.OUTPUT`.
  - A child cannot see the caller's values, and the caller cannot reach inside the child.

```hcl
subnet_id = module.network.private_subnets[0]

output "network_id" {        # root must re-export to surface it
  value = module.network.vpc_id
}
```

- A child module's outputs don't appear in `terraform output` until the root module re-declares them.
- **Module meta-arguments:**
  - `count` gives instances such as `module.net[0].vpc_id`. `for_each` gives instances such as `module.net["eu"].vpc_id`.
  - `depends_on` makes every resource in the module wait for the listed objects. Prefer input/output references, which keep ordering fine-grained.
  - `providers` passes provider configurations from caller to child, for example `providers = { aws = aws.secondary }`. This is how one module is deployed to two regions.
- **Provider placement:** once a module is called with `count` or `for_each`, it may not declare `provider` blocks inside itself. Configure providers in the root module and pass them down, either implicitly by name or through `providers`. A child that expects an aliased configuration declares `configuration_aliases` in its `required_providers`.
- **Versioning:**
  - `version` works only with registry sources. Any other source type (local, Git, HTTP, S3, GCS) rejects it with an error.
  - It uses the same operators as providers: `=`, `!=`, `>`, `>=`, `<`, `<=`, `~>`.
  - `~> 5.1` accepts 5.2 but not 6.0. `~> 5.1.0` accepts 5.1.x only.
  - Combined constraints such as `">= 5.0.0, < 6.0.0"` must all hold.
- **Why pin modules:**
  - An unpinned registry module installs whatever is newest at `init`, so a new major release can break a plan even though your code did not change.
  - The lock file doesn't record module versions, so the `version` constraint is the only thing holding a module steady.

| Task                                         | Command                                              |
| -------------------------------------------- | ---------------------------------------------------- |
| Install modules (plus providers and backend) | `terraform init` → `.terraform/modules`              |
| Download modules only                        | `terraform get`                                      |
| Move to newer allowed versions               | `terraform init -upgrade` or `terraform get -update` |

- Rerun `init` after adding a module block or changing its `source` or `version`. Until you do, `plan` refuses to run.
- **Trap:** plain `init` keeps the versions already installed. Only `-upgrade` / `-update` picks up newer releases.

📖 Full lesson: [Terraform Modules: Sourcing, Using, and Versioning Explained](https://www.savemycert.com/revision/terraform-associate/terraform-modules-sourcing-versioning/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

[← Back to the study guide](../README.md)
