# Terraform 004 Glossary

160 Terraform 004 terms and services, each in one plain-English sentence.

[#](#) · [A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [H](#h) · [I](#i) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w)

## #

- **-auto-approve**: A flag that skips the interactive `yes` prompt on `apply` or `destroy`.
- **-backend-config**: An `init` option that supplies backend arguments missing from the block.
- **-detailed-exitcode**: A `plan` flag that exits 0 for no changes, 1 for an error and 2 when changes are pending.
- **-generate-config-out**: A `plan` option that writes draft resource blocks for import targets that have no configuration.
- **-lock-timeout**: A flag that keeps retrying to acquire a busy lock for a given duration.
- **-parallelism**: A runtime flag that sets the maximum number of concurrent operations (default 10).
- **-replace**: An `apply` or `plan` option that forces one resource to be destroyed and recreated. It replaces `taint`.
- **-target**: A flag that limits an operation to named resource or module addresses plus what they require, meant for exceptional use.
- **-var-file**: A command-line option that loads a named variable file, the only way other `.tfvars` files are used.
- **?ref=**: The query parameter that selects a branch, tag or commit for a Git module source.
- **.terraform/modules**: The local directory where `init` stores downloaded module code.
- **(known after apply)**: Plan output for a value, such as an ID or IP, that only exists once the resource is created.

## A

- **alias**: An argument that names an additional configuration of the same provider, selected per resource with `provider = <name>.<alias>`.
- **API-driven workflow**: Runs created by external tools through the HCP Terraform API.
- **Attribute reference**: An expression such as `aws_vpc.main.id` that reads a value from another block and creates an implicit dependency.

## B

- **Backend**: The setting that decides where Terraform stores state and how that state is locked.
- **backend block**: The block inside `terraform {}` that selects and configures a backend. It cannot use variables.
- **Built-in function**: One of Terraform's predefined functions, such as `lookup` or `cidrsubnet`. User-defined functions are not supported.

## C

- **check block**: A standalone assertion whose failures produce warnings rather than stopping the run.
- **Child module**: A module that another module calls with a `module` block.
- **CLI workspace**: An additional state file for a single configuration, created with `terraform workspace new`.
- **cloud block**: The block inside `terraform {}` that connects a configuration to an HCP Terraform organization and workspaces.
- **Collection type**: A `list`, `set` or `map` whose elements all share one type.
- **Conditional expression**: The `condition ? true_value : false_value` form for choosing between two values.
- **Configuration drift**: Gradual divergence between systems that should be identical, usually from manual or in-place changes.
- **Configuration management**: Tools such as Ansible, Chef and Puppet that install and configure software on servers that already exist.
- **configuration_aliases**: A `required_providers` setting that tells callers a child module expects an aliased provider configuration.
- **Core workflow**: The Write → Plan → Apply loop repeated for every infrastructure change.
- **Cost estimation**: An HCP Terraform feature that shows the projected monthly cost of a plan, and its change from current cost, before apply.
- **count**: A meta-argument that creates a given number of instances, addressed by index.
- **Custom condition**: A `validation`, `precondition` or `postcondition` that stops the run with a custom error message when false.

## D

- **Data source**: A `data` block that reads information about an existing object without managing it.
- **Declarative**: A style in which you describe the desired end result and the tool derives the steps to reach it.
- **Dependency graph**: Terraform's internal map of which resources depend on which, used to order and parallelize operations.
- **Dependency lock file**: `.terraform.lock.hcl`, which records the exact provider versions and checksums chosen, and belongs in version control.
- **depends_on**: A meta-argument that declares a dependency Terraform cannot infer from any expression.
- **Double-slash subdirectory**: The `//path` suffix that points a module source at a subdirectory of the downloaded package.
- **Drift**: A mismatch between real infrastructure and what Terraform recorded, usually caused by changes made outside Terraform.
- **dynamic block**: A construct that generates repeated nested blocks inside a resource from a collection.

## E

- **Enforcement level**: The Sentinel setting (advisory, soft mandatory or hard mandatory) that decides what a policy failure does.
- **Ephemeral value**: A value (Terraform 1.10+) that is used during a run but never written to plan or state.
- **Execution mode**: A workspace setting (remote, local or agent) that decides where runs execute.
- **Execution plan**: The set of create, update, replace and destroy actions Terraform proposes to make reality match configuration.

## F

- **fmt -check**: Lists unformatted files and exits non-zero without rewriting anything, for use as a CI gate.
- **for expression**: An expression that builds a list or map by transforming, and optionally filtering, another collection.
- **for_each**: A meta-argument that creates one instance per map key or set element, addressed by key.
- **Forces replacement**: The plan annotation marking an argument whose change requires destroying and recreating the resource (`-/+`).

## H

- **HashiCorp Vault**: HashiCorp's secrets manager, read from Terraform through the `vault` provider's data sources.
- **HCL**: HashiCorp Configuration Language, the human-readable declarative language used for Terraform configuration (JSON is also accepted).
- **HCP Terraform**: HashiCorp's managed platform for team Terraform runs, state, variables and governance, formerly named Terraform Cloud.
- **HCP Terraform agent**: A self-hosted worker that runs jobs inside a private network over outbound connections only.
- **HCP Terraform workspace**: A unit that holds one configuration's state, variables, run history, VCS link and permissions.
- **Hybrid cloud**: Managing public cloud and on-premises infrastructure together in one Terraform workflow.

## I

- **Idempotency**: The property that reapplying an unchanged configuration makes no further changes.
- **Immutable infrastructure**: Replacing a resource with a newly built one when it must change, instead of modifying it in place.
- **Imperative**: A style in which you script each step and its order yourself, as a shell script of CLI calls does.
- **Implicit dependency**: An ordering relationship Terraform infers because one block references another.
- **Import**: Adding an existing, unmanaged object to state so that later plans and applies treat it as managed.
- **Import block**: A configuration block with `to` and `id` that makes importing part of the normal plan and apply.
- **Import ID**: The provider-specific identifier of the real object, such as an instance ID or bucket name.
- **Infrastructure as Code (IaC)**: Defining infrastructure in version-controlled, machine-readable files that a tool applies, rather than building it by hand.
- **init -backend=false**: Initializes providers and modules but skips the backend, typically so CI can run `validate`.
- **init -migrate-state**: Copies existing state into a newly configured backend.
- **init -reconfigure**: Adopts a new backend configuration without migrating existing state.
- **Input variable**: A `variable` block that parameterizes a module, referenced as `var.<name>`.

## L

- **Local backend**: The default backend, which keeps state in `terraform.tfstate` in the working directory.
- **Local name**: The key used for a provider within one configuration, such as `aws`, and in `provider` blocks and references.
- **Local path source**: A module source starting with `./` or `../` that uses code already on disk.

## M

- **Module**: One directory of Terraform files whose resources are used together, and Terraform's main unit of reuse.
- **Module block**: The block that calls a child module, sets its inputs, and optionally pins its version.
- **Module input**: A value passed on the `module` block to one of the child's declared variables.
- **Module output**: A value a child exposes through an `output` block, read by the caller as `module.NAME.OUTPUT`.
- **moved block**: A configuration block that records an address rename so no state command is needed.
- **Multi-cloud**: Managing resources in several public clouds with one configuration language and workflow.

## N

- **No-code module**: A private-registry module that users can deploy from the UI without writing Terraform.

## O

- **Official provider**: A provider that HashiCorp maintains, such as `aws` or `kubernetes`.
- **optional()**: A modifier that lets callers omit an object attribute, with an optional default.
- **Organization**: The top-level HCP Terraform container that holds projects, workspaces, teams and the private registry.
- **Output value**: An `output` block that exposes a value to the CLI or, from a child module, to its parent.
- **Owners team**: The built-in team whose members manage the organization.

## P

- **Partial backend configuration**: Leaving backend arguments out of the block and supplying them with `init -backend-config`.
- **Partner provider**: A provider maintained by the vendor of the platform it manages.
- **Pessimistic constraint (`~>`)**: An operator that allows only the rightmost stated version component to increase.
- **plan -destroy**: Previews a full teardown without running it.
- **Private registry**: An organization's own registry of modules, such as the one in HCP Terraform.
- **Project**: A group of related HCP Terraform workspaces that share permissions and variable sets.
- **Provider**: A plugin that turns Terraform resource blocks into API calls for one platform or service.
- **Provider block**: A block that supplies connection settings, such as region or project, for a provider.
- **provider meta-argument**: The resource argument that selects a non-default provider configuration.
- **Provider plugin**: A separate binary that Terraform launches to make API calls for a platform, supplying its resource types and data sources.
- **providers meta-argument**: A map on a module block that passes the caller's provider configurations, including aliased ones, to the child.

## R

- **Refresh**: Reading the current attributes of managed objects from their provider to update Terraform's view before comparing.
- **Refresh-only mode**: A plan or apply mode that reconciles state with real infrastructure and proposes no infrastructure changes.
- **Registry module address**: A source in `NAMESPACE/NAME/PROVIDER` form, with a hostname in front for a private registry.
- **Remote backend**: A backend, such as `s3`, `gcs` or `azurerm`, that stores state in shared, durable storage.
- **Remote run**: A plan or apply that executes on HCP Terraform infrastructure instead of the local machine.
- **removed block**: A configuration block (1.7+) that drops a resource from state through a reviewed plan.
- **Repeatability**: An IaC advantage: applying the same configuration produces matching environments such as dev, staging and prod.
- **required_providers**: A block inside `terraform {}` that maps each provider's local name to its source address and version constraint.
- **required_version**: A setting in `terraform {}` that constrains which Terraform CLI versions may run the configuration.
- **Resource address**: The configuration path of a resource, such as `aws_instance.web` or `module.network.aws_subnet.a`.
- **Resource block**: The HCL block that declares one infrastructure object Terraform manages, identified by a type and a local name.
- **Root module**: The configuration in the directory where Terraform commands are run.
- **Run task**: An integration that calls an external service during a run and reports a pass or fail result.

## S

- **Saved plan file**: The binary output of `plan -out=FILE`, which `apply FILE` executes exactly and without a prompt.
- **Self-service**: An IaC advantage: teams provision from approved configurations and modules without waiting on an ops team.
- **sensitive**: A flag on variables and outputs that hides values in CLI output but does not encrypt them in state.
- **Sensitive workspace variable**: A write-only variable whose value never appears again in the UI, the API or logs.
- **Sentinel**: HashiCorp's policy-as-code framework, evaluated between plan and apply in HCP Terraform.
- **Service-agnostic**: Terraform's ability to manage any system that has a provider, including DNS, monitoring and source control.
- **Source address**: A provider's registry location in the form `[hostname/]namespace/type`, for example `hashicorp/aws`.
- **source argument**: The required, literal-string argument that tells Terraform where a module's code lives.
- **Speculative plan**: A plan-only run that can never be applied, typically posted to a pull request.
- **Splat expression**: The `[*]` shorthand for pulling one attribute from every element of a list or set.
- **Stale plan**: A saved plan Terraform refuses to apply because state changed after the plan was created.
- **State**: Terraform's JSON record that maps configuration addresses to real resource IDs and caches their attributes.
- **State locking**: Holding an exclusive lock on state during write-capable operations so concurrent runs cannot corrupt it.
- **State metadata**: Dependency information stored in state so resources removed from configuration are still destroyed in the right order.
- **Structural type**: An `object` or `tuple`, in which each attribute or position can have its own type.

## T

- **Team**: A group of organization users that is granted read, plan, write or admin permissions on workspaces and projects.
- **Terraform Community Edition**: The open-source Terraform CLI used on its own.
- **terraform console**: An interactive prompt for evaluating expressions and trying functions.
- **Terraform core**: The platform-neutral part of Terraform that parses configuration, builds the graph and runs plans and applies, with no knowledge of any specific cloud.
- **terraform destroy**: Tears down everything recorded in state, dependents first, and behaves exactly like `terraform apply -destroy`.
- **Terraform Enterprise**: The self-hosted edition of the HCP Terraform application.
- **terraform fmt**: Rewrites `.tf` and `.tfvars` files into HashiCorp's canonical style without changing their meaning.
- **terraform force-unlock**: A last-resort command that releases a stuck lock by its lock ID.
- **terraform get**: A command that downloads modules without touching the backend or providers.
- **terraform import**: The CLI command `terraform import ADDRESS ID`, which updates state only and needs the resource block written first.
- **terraform init**: The command that installs providers and modules, configures the backend and writes the lock file.
- **terraform init -upgrade**: Re-resolves constraints to the newest allowed versions and rewrites the lock file.
- **terraform login**: A command that obtains an API token through the browser and saves it in `credentials.tfrc.json`.
- **terraform output**: Prints root module output values, with `-raw` and `-json` variants for scripting.
- **terraform refresh**: A deprecated command that rewrites state to match reality without a review step.
- **Terraform Registry**: The public catalog at registry.terraform.io from which providers and modules are downloaded.
- **terraform show**: Renders the full state or a saved plan, optionally as JSON.
- **terraform state list**: Prints the address of every resource tracked in state.
- **terraform state mv**: Renames or moves a resource address in state without recreating the resource.
- **terraform state pull / push**: Downloads raw state to stdout, or uploads a local state file to the backend.
- **terraform state rm**: Removes a resource from state while leaving the real object in place.
- **terraform state show**: Prints all recorded attributes of one resource.
- **terraform validate**: A command that checks syntax and internal consistency without reading state or calling any API.
- **terraform_remote_state**: A data source that reads another configuration's root module outputs from its state.
- **terraform.tfstate**: The default file name for state when the local backend is used.
- **terraform.tfstate.backup**: The previous copy of state that the local backend keeps alongside the current file.
- **terraform.tfvars**: A variable-values file loaded automatically, as is any `*.auto.tfvars` file.
- **TF_LOG**: The environment variable that enables verbose logging at a chosen level.
- **TF_LOG_CORE**: Sets the log level for Terraform core alone.
- **TF_LOG_PATH**: The environment variable naming a file that enabled logs are appended to.
- **TF_LOG_PROVIDER**: Sets the log level for provider plugins alone.
- **TF_VAR\_ environment variable**: A shell variable such as `TF_VAR_region` that sets an input value and has the lowest precedence of the value sources.
- **TRACE**: The most verbose log level, and the one used when `TF_LOG` holds an unrecognized value.

## U

- **use_lockfile**: The `s3` backend setting that enables native S3 state locking.

## V

- **Variable scope**: The rule that variables, locals and resources are visible only inside the module that declares them.
- **Variable set**: A reusable group of variables applied to selected workspaces, to projects or to the whole organization.
- **VCS-driven workflow**: Runs triggered by a linked repository: speculative plans on pull requests and full runs on merge.
- **version argument**: The module-block argument that constrains which registry release is installed.
- **Version constraint**: A string such as `">= 3.5.0, < 4.0.0"` that limits which releases Terraform may select.
- **Versioning**: An IaC advantage: every infrastructure change is a commit that can be diffed, reviewed and reverted.

## W

- **Working directory**: The directory holding the configuration where Terraform commands are run and `.terraform/` is created.

[← Back to the study guide](README.md)
