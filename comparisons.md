# Terraform 004 Commonly Confused Services and Concepts

Side-by-side comparisons of the Terraform 004 services and ideas that exam questions most often set against each other. Each table ends with the one thing to remember.

- [Domain 1: Infrastructure as Code (IaC) with Terraform](#domain-1-infrastructure-as-code-iac-with-terraform)
- [Domain 2: Terraform fundamentals](#domain-2-terraform-fundamentals)
- [Domain 3: Core Terraform workflow](#domain-3-core-terraform-workflow)
- [Domain 4: Terraform configuration](#domain-4-terraform-configuration)
- [Domain 5: Terraform modules](#domain-5-terraform-modules)
- [Domain 6: Terraform state management](#domain-6-terraform-state-management)
- [Domain 7: Maintain infrastructure with Terraform](#domain-7-maintain-infrastructure-with-terraform)
- [Domain 8: HCP Terraform](#domain-8-hcp-terraform)

## Domain 1: Infrastructure as Code (IaC) with Terraform

### Declarative vs Imperative

|                    | Declarative (Terraform)                                  | Imperative (scripts, raw CLI/SDK calls)                 |
| ------------------ | -------------------------------------------------------- | ------------------------------------------------------- |
| You write          | The end state you want                                   | Each command, in order                                  |
| Ordering           | Inferred from references in a dependency graph           | Written by hand and breaks when the topology changes    |
| Running it twice   | The second run reports no changes                        | Duplicates resources or errors                          |
| Existing resources | Compared with state, and only the difference is acted on | Your script has to detect and handle them               |
| Examples           | Terraform, CloudFormation, Kubernetes manifests          | Shell scripts full of `aws ec2 run-instances` calls     |
| Exam cue           | "desired end state", "what, not how"                     | "step-by-step", "sequence of commands", "specifies how" |

**Remember:** running a command like `terraform apply` does not make Terraform imperative. The configuration declares the result and Terraform works out the steps.

### Terraform vs Configuration Management (Ansible, Chef, Puppet)

|              | Terraform                                                                 | Configuration management                                        |
| ------------ | ------------------------------------------------------------------------- | --------------------------------------------------------------- |
| Layer        | Provisions the infrastructure itself: VMs, networks, managed services     | Installs and configures software on machines that already exist |
| Change style | Leans immutable: replaces a resource when a change can't be made in place | Leans mutable: updates long-lived servers in place              |
| Drift risk   | Low, because each resource is rebuilt from code                           | Higher, because servers that should match slowly diverge        |
| Relationship | Builds the machine                                                        | Configures what runs on it                                      |
| Exam cue     | "provisions infrastructure lifecycle", "immutable"                        | "installs software on existing servers", "in-place", "mutable"  |

**Remember:** the tools complement each other. Any answer that says Terraform replaces Ansible, or the reverse, is wrong.

### Multi-cloud vs Hybrid Cloud vs Service-Agnostic

|                   | Multi-cloud                               | Hybrid cloud                             | Service-agnostic                            |
| ----------------- | ----------------------------------------- | ---------------------------------------- | ------------------------------------------- |
| Spans             | Several public clouds                     | Public cloud plus on-premises            | Any platform with an API                    |
| Example providers | `aws` + `azurerm` + `google`              | `aws` + `vsphere`                        | `github`, `datadog`, `cloudflare`, `random` |
| Mechanism         | Providers under one platform-neutral core | Same                                     | Same                                        |
| Portable?         | The workflow is. Resource blocks are not  | The workflow is. Resource blocks are not | The workflow is. Resource blocks are not    |
| Exam cue          | "AWS and Azure in one workflow"           | "data center and cloud together"         | "manage DNS, monitoring, or source control" |

**Remember:** all three rely on the same mechanism, with providers carrying the platform knowledge. None of them lets an `aws_instance` run on another cloud.

## Domain 2: Terraform fundamentals

### `version` in required_providers vs `required_version`

|                        | `version` (inside a `required_providers` entry)          | `required_version` (directly in `terraform {}`) |
| ---------------------- | -------------------------------------------------------- | ----------------------------------------------- |
| Constrains             | One provider plugin                                      | The Terraform CLI binary                        |
| Example                | `aws = { source = "hashicorp/aws", version = "~> 5.0" }` | `required_version = ">= 1.5.0"`                 |
| Recorded in lock file? | Yes, the selected version and checksums                  | No                                              |
| Exam cue               | "pin the AWS provider"                                   | "require a minimum Terraform version"           |

**Remember:** the setting inside the provider entry is for the plugin, and the one at the top level of `terraform {}` is for the CLI. Wrong answers often swap them.

### `~> 5.1` vs `~> 5.1.0`

|                             | `~> 5.1`                                    | `~> 5.1.0`         |
| --------------------------- | ------------------------------------------- | ------------------ |
| Rightmost component written | Minor                                       | Patch              |
| Lower bound                 | 5.1                                         | 5.1.0              |
| Upper bound (excluded)      | 6.0                                         | 5.2.0              |
| Accepts 5.2?                | Yes                                         | No                 |
| Accepts 6.0?                | No                                          | No                 |
| Exam cue                    | "allow minor updates, block the next major" | "patch fixes only" |

**Remember:** `~>` lets only the last component you wrote go up. Adding a component to the constraint narrows what it accepts.

### Default provider configuration vs Aliased configuration

|                     | Default (no `alias`)                       | Aliased (`alias = "west"`)                                         |
| ------------------- | ------------------------------------------ | ------------------------------------------------------------------ |
| How many            | One per provider local name                | As many as needed                                                  |
| Used by             | Every resource with no `provider` argument | Only resources that set `provider = aws.west`                      |
| Reference form      | Implicit                                   | `<local_name>.<alias>`, unquoted                                   |
| Passing to a module | Inherited implicitly by name               | Through the `providers` map on the `module` block                  |
| Exam cue            | "single region"                            | "two regions", "two accounts", "same provider, different settings" |

**Remember:** a resource without a `provider` argument always uses the default configuration, even when aliased ones exist.

### `.terraform/` directory vs `.terraform.lock.hcl`

|                 | `.terraform/`                                  | `.terraform.lock.hcl`                                                  |
| --------------- | ---------------------------------------------- | ---------------------------------------------------------------------- |
| Contains        | Downloaded provider binaries and module copies | Selected provider versions and their checksums                         |
| Created by      | `terraform init`                               | `terraform init`                                                       |
| Commit to Git?  | No, it is a disposable local cache             | Yes, as HashiCorp recommends                                           |
| Covers modules? | Stores module copies                           | No, providers only                                                     |
| Changed by      | Any `init`                                     | `init -upgrade`, or a constraint edit that excludes the locked version |
| Exam cue        | "where are plugins installed"                  | "make every teammate and CI run use identical providers"               |

**Remember:** commit the lock file and ignore the directory. The lock file is why `init` won't move to a newer release until you run `-upgrade`.

## Domain 3: Core Terraform workflow

### `terraform plan` vs `terraform apply` vs `terraform plan -refresh-only`

|                         | `plan`                                                | `apply`                                          | `plan -refresh-only`                            |
| ----------------------- | ----------------------------------------------------- | ------------------------------------------------ | ----------------------------------------------- |
| Purpose                 | Preview the actions needed to match the configuration | Carry out the actions                            | Preview how state would change to match reality |
| Changes infrastructure? | No                                                    | Yes                                              | No                                              |
| Writes state?           | No, the refresh stays in memory                       | Yes, as each operation completes                 | No (`apply -refresh-only` writes it)            |
| Prompts?                | No                                                    | Yes, unless `-auto-approve` or a saved plan file | No                                              |
| Exam cue                | "preview", "review before changing"                   | "provision", "make it real"                      | "see drift without changing anything"           |

**Remember:** only `apply` touches infrastructure. `plan` never saves anything to state, even though it refreshes first.

### `terraform fmt` vs `terraform validate`

|                      | `fmt`                                                   | `validate`                                   |
| -------------------- | ------------------------------------------------------- | -------------------------------------------- |
| Checks               | Style: indentation, `=` alignment, spacing              | Syntax, argument names, references, types    |
| Rewrites files?      | Yes by default. With `-check`, no                       | Never                                        |
| Needs `init` first?  | No                                                      | Yes, it needs provider schemas               |
| Contacts cloud APIs? | No                                                      | No                                           |
| CI flags             | `-check` (non-zero exit), `-recursive`, `-diff`         | `-json`                                      |
| Exam cue             | "canonical style", "fail the build on unformatted code" | "catch typos and bad references before plan" |

**Remember:** `fmt` doesn't validate and `validate` doesn't format. Neither one would catch a nonexistent AMI ID.

### `terraform init -migrate-state` vs `terraform init -reconfigure`

|                           | `-migrate-state`                                                           | `-reconfigure`                                                            |
| ------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| When                      | The backend configuration changed                                          | The backend configuration changed                                         |
| Existing state            | Copied to the new backend                                                  | Left behind and not migrated                                              |
| Previous backend settings | Used as the migration source                                               | Ignored entirely                                                          |
| Typical scenario          | Moving a laptop project from local state to S3 while keeping its resources | Adopting a new backend configuration without bringing the old state along |
| Exam cue                  | "keep existing resources", "move state"                                    | "ignore the old backend"                                                  |

**Remember:** if the stem wants to keep the mapping to existing infrastructure, the answer is `-migrate-state`.

### `terraform apply` vs `terraform apply tfplan` (saved plan)

|                               | Plain `apply`                        | `apply tfplan`                                                |
| ----------------------------- | ------------------------------------ | ------------------------------------------------------------- |
| Plan used                     | A fresh plan computed at that moment | The plan saved earlier with `plan -out`                       |
| Approval prompt               | Yes (unless `-auto-approve`)         | No, because the review happened at plan time                  |
| Variables                     | Supplied now                         | Already stored in the plan file, so don't pass `-var` again   |
| If state changed since review | Plans against the new state          | Refuses the stale plan                                        |
| Exam cue                      | "interactive run"                    | "apply exactly what was reviewed", "CI plan and apply stages" |

**Remember:** a saved plan guarantees that what was reviewed is what runs. Auto-approving a fresh plan gives no such guarantee.

## Domain 4: Terraform configuration

### Data sources vs Resources

|                          | `resource`                              | `data`                                                     |
| ------------------------ | --------------------------------------- | ---------------------------------------------------------- |
| What it does             | Creates, updates and destroys an object | Reads an object that already exists                        |
| Who owns the object      | This configuration                      | Someone else: another workspace, a person, or the provider |
| In state                 | Managed object                          | Cached read result only                                    |
| Reference                | `aws_instance.web.id`                   | `data.aws_ami.ubuntu.id`                                   |
| Plan symbol when it acts | `+`, `~`, `-`, `-/+`                    | `<=` (read during apply)                                   |
| Exam cue                 | "provision", "manage"                   | "look up", "existing VPC", "latest AMI"                    |

**Remember:** a data source can never change infrastructure, and its reference must carry the `data.` prefix.

### `count` vs `for_each`

|                        | `count`                                             | `for_each`                                                             |
| ---------------------- | --------------------------------------------------- | ---------------------------------------------------------------------- |
| Accepts                | An integer                                          | A map or a `set(string)`                                               |
| Per-instance values    | `count.index`                                       | `each.key`, `each.value`                                               |
| Instance address       | `aws_instance.worker[0]`                            | `aws_instance.service["api"]`                                          |
| Result shape           | List (splat works)                                  | Map (use `values()` or a `for` expression)                             |
| Removing a middle item | Later items are renumbered, destroyed and recreated | Only that key is destroyed                                             |
| Best for               | Identical copies, 0/1 toggles                       | Distinct, named instances that change over time                        |
| Exam cue               | "create N identical", "enable only in prod"         | "one per named environment/user/bucket", "avoid recreation on removal" |

**Remember:** you can't use both on one block, and `for_each` keys must be known at plan time.

### Implicit dependency vs `depends_on`

|                              | Implicit                                    | Explicit (`depends_on`)                                                         |
| ---------------------------- | ------------------------------------------- | ------------------------------------------------------------------------------- |
| Created by                   | Referencing another object's attribute      | Listing resources or modules in `depends_on = [...]`                            |
| Visible to Terraform because | The expression names the other object       | You declared it                                                                 |
| Maintenance                  | Automatic, because it follows the reference | Manual, and it goes stale if forgotten                                          |
| Downside                     | None                                        | Extra ordering constraints that hide the real relationships                     |
| Exam cue                     | "subnet_id = aws_subnet.app.id"             | "software needs the policy attached before boot, but no argument references it" |

**Remember:** use a reference wherever one exists. `depends_on` is only for dependencies that no expression reveals.

### Variable validation vs Precondition vs Postcondition

|               | `validation`                            | `precondition`                                       | `postcondition`                                      |
| ------------- | --------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| Lives in      | A `variable` block                      | The `lifecycle` of a resource, data source or output | The `lifecycle` of a resource, data source or output |
| Checks        | Input values                            | An assumption before the object is acted on          | A guarantee once the object is planned or applied    |
| Can reference | The variable (other variables from 1.9) | Anything in scope, such as data source results       | The object's own result through `self`               |
| On failure    | The run stops with `error_message`      | The run stops with `error_message`                   | The run stops with `error_message`                   |
| Exam cue      | "reject an invalid environment name"    | "the looked-up AMI must be x86_64"                   | "the instance must end up with a public DNS name"    |

**Remember:** all three stop the run. A standalone `check` block is the one that only warns.

## Domain 5: Terraform modules

### Root module vs Child module

|                                     | Root module                                                   | Child module                            |
| ----------------------------------- | ------------------------------------------------------------- | --------------------------------------- |
| What it is                          | Whatever configuration sits in your current working directory | Any module called by a `module` block   |
| How many                            | Exactly one per run                                           | Zero or more, and they can nest         |
| Receives input from                 | tfvars files, `-var`, `TF_VAR_`                               | Arguments on the calling `module` block |
| Outputs shown by `terraform output` | Yes                                                           | Only if the root re-exports them        |
| Exam cue                            | "the working directory"                                       | "called from another configuration"     |

**Remember:** the same code can play either role. Which one it is depends only on how it is being used in the current run.

### Registry `version` vs Git `?ref=`

|                             | Registry source (public, private, HCP Terraform) | Git source                                         |
| --------------------------- | ------------------------------------------------ | -------------------------------------------------- |
| Example                     | `terraform-aws-modules/vpc/aws`                  | `git::https://example.com/net.git?ref=v1.2.0`      |
| How to pin                  | `version = "~> 5.0"` argument                    | `?ref=` branch, tag or commit in the source string |
| Constraint operators        | `=`, `!=`, `>`, `>=`, `<`, `<=`, `~>`            | None, the ref is a single fixed pointer            |
| `version` argument allowed? | Yes                                              | No, it is an error                                 |
| Exam cue                    | "pin a registry module release"                  | "use tag v1.2.0 from our repository"               |

**Remember:** `version` only works with registry sources. Local paths can't be versioned at all.

### `terraform init` vs `terraform get` vs `terraform init -upgrade`

|                                         | `init`                                             | `get`                     | `init -upgrade`                       |
| --------------------------------------- | -------------------------------------------------- | ------------------------- | ------------------------------------- |
| Installs modules                        | Yes                                                | Yes                       | Yes                                   |
| Installs providers / configures backend | Yes                                                | No                        | Yes                                   |
| Upgrades already-installed modules      | No                                                 | No (`get -update` does)   | Yes, to the newest allowed version    |
| When to use                             | Every new clone, and after changing a module block | Downloading modules alone | Deliberately moving to newer releases |
| Exam cue                                | "new module block added"                           | "download modules only"   | "pick up the latest allowed version"  |

**Remember:** plain `init` keeps what is installed. Newer module and provider versions arrive only with `-upgrade`.

## Domain 6: Terraform state management

### Local backend vs Remote backend vs HCP Terraform

|                   | Local backend                           | Remote backend (s3, gcs, azurerm, ...)                  | HCP Terraform (`cloud` block)                           |
| ----------------- | --------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| Where state lives | `terraform.tfstate` on one machine      | Shared storage you run yourself                         | HashiCorp-managed, encrypted, versioned                 |
| Configured by     | Nothing (default), or `backend "local"` | `backend "<type>" {}`                                   | `cloud {}`                                              |
| Locking           | On that machine only                    | Depends on the backend (s3 needs `use_lockfile = true`) | Automatic during every run                              |
| Team sharing      | No                                      | Yes                                                     | Yes, plus remote runs, stored variables and permissions |
| Exam cue          | "solo experiment", "default"            | "shared state in our own bucket"                        | "remote runs, policy, team access"                      |

**Remember:** a configuration can have one backend or a `cloud` block, never both. Changing either one means running `terraform init` again.

### `plan -refresh-only` vs `apply -refresh-only` vs `terraform refresh`

|                        | `plan -refresh-only`                 | `apply -refresh-only`                 | `terraform refresh`                                            |
| ---------------------- | ------------------------------------ | ------------------------------------- | -------------------------------------------------------------- |
| Shows the drift        | Yes                                  | Yes, before approval                  | No review step                                                 |
| Writes state           | No                                   | Yes, after approval                   | Yes, immediately                                               |
| Changes infrastructure | No                                   | No                                    | No                                                             |
| Status                 | Current                              | Current                               | Deprecated (equivalent to `apply -refresh-only -auto-approve`) |
| Exam cue               | "see what changed outside Terraform" | "accept the manual change into state" | "legacy command, unsafe default"                               |

**Remember:** none of the three touches real infrastructure. To undo drift, run a normal `terraform apply`.

### `terraform taint` vs `terraform apply -replace`

|              | `taint`                                                        | `apply -replace=ADDR`                                         |
| ------------ | -------------------------------------------------------------- | ------------------------------------------------------------- |
| Status       | Deprecated                                                     | Current                                                       |
| How it works | Marks the resource in state, to be recreated on the next apply | Plans the destroy-and-create for one resource in the same run |
| Reviewable?  | Only on the later plan                                         | Yes, it appears in the plan you approve                       |
| Exam cue     | "legacy way to force recreation"                               | "recreate one resource without changing its configuration"    |

**Remember:** the same pattern repeats in this domain. `taint` gave way to `-replace` and `refresh` gave way to `-refresh-only`.

### `terraform state rm` vs `terraform destroy`

|                                     | `state rm ADDR`                             | `destroy` (or removing the block and applying) |
| ----------------------------------- | ------------------------------------------- | ---------------------------------------------- |
| Real object                         | Keeps running, now unmanaged                | Deleted                                        |
| State                               | The address is removed                      | The address is removed                         |
| Configuration-based alternative     | `removed` block (1.7+)                      | Delete the resource block and apply            |
| If the block stays in configuration | The next plan proposes creating a duplicate | Not applicable                                 |
| Exam cue                            | "stop managing but keep the resource"       | "delete the resource"                          |

**Remember:** `state mv` and `state rm` change only Terraform's records, never real infrastructure.

## Domain 7: Maintain infrastructure with Terraform

### `terraform import` (CLI) vs `import` block

|                                | `terraform import ADDRESS ID`                 | `import { to = ..., id = ... }`                                |
| ------------------------------ | --------------------------------------------- | -------------------------------------------------------------- |
| Where it lives                 | A one-off command                             | Configuration, reviewed like any other change                  |
| Shows in `plan`?               | No                                            | Yes                                                            |
| Resource block required first? | Yes, or the command fails                     | No, when combined with `-generate-config-out`                  |
| Writes configuration?          | Never, state only                             | Only with `plan -generate-config-out=FILE`                     |
| Bulk import                    | One resource per run                          | `for_each` and expressions in `id`                             |
| Exam cue                       | "quick one-off import, block already written" | "reviewable import", "import many objects", "generate the HCL" |

**Remember:** neither method changes the real object. Only the import block can have Terraform write configuration for you.

### `state list` vs `state show` vs `show` vs `output`

|                  | `terraform state list`        | `terraform state show ADDR`      | `terraform show`                 | `terraform output`         |
| ---------------- | ----------------------------- | -------------------------------- | -------------------------------- | -------------------------- |
| Returns          | Addresses only                | All attributes of one resource   | The whole state, or a saved plan | Root module output values  |
| JSON option      | No                            | No                               | `-json`                          | `-json` (also `-raw`)      |
| Typical question | "what is Terraform managing?" | "what IP did this instance get?" | "review the saved plan file"     | "feed a value to a script" |

**Remember:** all four are read-only. Choose by scope: every address, one resource, everything, or the declared outputs.

### `TF_LOG` vs `TF_LOG_PATH` vs `TF_LOG_CORE` / `TF_LOG_PROVIDER`

|              | `TF_LOG`                                                               | `TF_LOG_PATH`                    | `TF_LOG_CORE` / `TF_LOG_PROVIDER`                             |
| ------------ | ---------------------------------------------------------------------- | -------------------------------- | ------------------------------------------------------------- |
| Does         | Turns on logging at a level for everything                             | Appends logs to a file           | Sets the level for core or for provider plugins only          |
| Works alone? | Yes, to stderr                                                         | No, logging must also be enabled | Yes, for its own side                                         |
| Values       | `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR` (unrecognized means `TRACE`) | A file path                      | Same level names                                              |
| Exam cue     | "enable verbose logging"                                               | "save the log for a bug report"  | "suspect a provider API issue" or "suspect graph/state logic" |

**Remember:** an empty log file almost always means `TF_LOG_PATH` was set without a level variable.

## Domain 8: HCP Terraform

### CLI workspaces vs HCP Terraform workspaces

|                   | CLI workspace                                  | HCP Terraform workspace                                               |
| ----------------- | ---------------------------------------------- | --------------------------------------------------------------------- |
| What it is        | One more state file for the same configuration | A full management unit: state, variables, runs, settings, permissions |
| Created with      | `terraform workspace new dev`                  | Web UI, API, or `init` with a `cloud` block                           |
| Stores variables? | No                                             | Yes, per workspace, plus variable sets                                |
| Run history       | None                                           | Every plan and apply is logged                                        |
| Access control    | None                                           | Teams granted rights on the workspace or its project                  |
| Locking           | Depends on the backend                         | Automatic on every run                                                |
| Exam cue          | "switch state files in one directory"          | "separate environments with their own credentials and approvals"      |

**Remember:** same word, different things. On HCP Terraform, use one workspace per component per environment.

### Workspaces vs Projects

|               | Workspace                                     | Project                                                                 |
| ------------- | --------------------------------------------- | ----------------------------------------------------------------------- |
| Groups        | One configuration's state, runs and variables | Related workspaces                                                      |
| Hierarchy     | Belongs to exactly one project                | Belongs to the organization                                             |
| Permissions   | Can be granted per workspace                  | Granted once, covering all current and future workspaces in the project |
| Variable sets | Can be applied directly                       | Can be scoped to the project                                            |
| Exam cue      | "one per environment"                         | "give the payments team access to all its workspaces"                   |

**Remember:** workspaces separate state and runs, while projects group workspaces by owner and access.

### Sentinel Advisory vs Soft Mandatory vs Hard Mandatory

|                    | Advisory         | Soft mandatory                               | Hard mandatory           |
| ------------------ | ---------------- | -------------------------------------------- | ------------------------ |
| On failure         | Logs a warning   | Blocks the run                               | Blocks the run           |
| Override possible? | Not needed       | Yes, by an authorized user                   | No                       |
| Exam cue           | "warn but allow" | "block unless someone approves an exception" | "must never be bypassed" |

**Remember:** Sentinel runs once the plan exists and before anything is applied. Of the three levels, only soft mandatory allows an override.

### `cloud` block vs `backend "remote"`

|                                         | `cloud` block                                        | `backend "remote"`                          |
| --------------------------------------- | ---------------------------------------------------- | ------------------------------------------- |
| Status                                  | The recommended way to connect (since Terraform 1.1) | Older approach it replaces                  |
| Is it a backend?                        | No, though it also decides where state lives         | Yes                                         |
| Can sit beside another `backend` block? | No                                                   | No, a configuration allows only one backend |
| Exam cue                                | "connect this configuration to HCP Terraform"        | "legacy integration"                        |

**Remember:** use `terraform login` plus a `cloud` block, then run `terraform init`, which offers to migrate any existing local state.

[← Back to the study guide](README.md)
