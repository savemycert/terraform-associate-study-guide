# Domain 3: Core Terraform workflow (19%)

This domain is about the command loop: write, plan, apply, with `init` and `validate` as setup and `destroy` and `fmt` alongside. Most questions give a scenario and ask which command or flag comes next, or what a command does and does not touch. The weight is an estimate, because HashiCorp publishes none.

## The core workflow: init, validate, and plan

- **The loop:** Write HCL → Plan (preview the diff) → Apply (make it real). Repeat it for every change. `init` runs once per working directory and again when dependencies change. `validate` can run any time after `init`.

| Command              | Job                                                               | Touches real infrastructure? |
| -------------------- | ----------------------------------------------------------------- | ---------------------------- |
| `terraform init`     | Configure backend, install providers and modules, write lock file | No                           |
| `terraform validate` | Syntax and internal consistency                                   | No, and it contacts no API   |
| `terraform plan`     | Compare config with state and propose actions                     | Read-only refresh            |
| `terraform apply`    | Execute and record results in state                               | Yes                          |

- **Scenario → command:** fresh clone, new provider, new or changed `module` block, or changed backend → `init`. "Preview" → `plan`. "Make it happen" → `apply`.
- **`init` puts things in two places:**
  - `.terraform/providers` holds the plugins and `.terraform/modules` holds the modules. Both are machine-local, so never commit them.
  - `.terraform.lock.hcl` holds the chosen provider versions and checksums. Commit it. It records providers only, not modules.
- `init` is safe to rerun. If dependencies are out of date, `plan` fails and asks for `init`.

| `init` flag           | Use when                                                                                                      |
| --------------------- | ------------------------------------------------------------------------------------------------------------- |
| `-upgrade`            | Move providers and modules to the newest versions the constraints allow, and rewrite the lock file            |
| `-backend-config=...` | Supply backend settings at init time (key=value pairs or a file), because backend blocks cannot use variables |
| `-migrate-state`      | The backend changed and existing state must be copied to the new one                                          |
| `-reconfigure`        | The backend changed and you want the new config without migrating anything                                    |
| `-backend=false`      | CI job that only needs `validate` and has no backend credentials                                              |

- **`validate`:**
  - Checks that HCL parses, argument names exist, references resolve and types match.
  - Reads no state and calls no provider API.
  - Still needs `init` first, because it loads provider schemas.
  - Catches `istance_type` typos and undeclared variables. Misses AMI IDs that don't exist, name collisions and missing IAM permissions, which only surface at plan or apply.
  - Add `-json` for machine-readable output.
- **`plan` never writes.** It refreshes Terraform's picture of real objects in memory, diffs that against the configuration and proposes the smallest set of create, update and destroy actions. Neither infrastructure nor the state file changes.
- Unknown-until-created values appear as `(known after apply)`.

| Plan symbol | Meaning                                                                                    |
| ----------- | ------------------------------------------------------------------------------------------ |
| `+`         | Create                                                                                     |
| `~`         | Update in place                                                                            |
| `-`         | Destroy                                                                                    |
| `-/+`       | Replace (destroy, then create). The argument responsible is annotated "forces replacement" |
| `<=`        | Data source read during apply                                                              |

- In the summary line, each replacement counts once as an add and once as a destroy. Look for unexpected `-` and `-/+` lines before approving.
- **`plan` flags:**
  - `-var` / `-var-file` set input values.
  - `-refresh=false` skips the refresh.
  - `-refresh-only` reconciles state with reality and proposes no config-driven changes.
  - `-destroy` previews a teardown.
  - `-detailed-exitcode` returns 0 for no changes, 1 for an error and 2 for changes present. CI uses it to spot drift or pending work.
- **Saved plans:**

```sh
terraform plan -out=tfplan
terraform show tfplan          # review (binary file, so don't open it in an editor)
terraform show -json tfplan    # for policy tools
terraform apply tfplan         # runs exactly these actions, with no prompt
```

- A saved plan stores the variable values it was built with, so don't pass `-var` again at apply. It can contain secrets, so store it like one.
- If state has changed since the plan was written, Terraform rejects the stale plan and you must plan again.

📖 Full lesson: [Terraform init, validate, and plan: the core workflow explained](https://www.savemycert.com/revision/terraform-associate/terraform-core-workflow-init-plan-apply/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

## Applying, destroying, and formatting configuration

- **`apply` is the only workflow command that changes infrastructure.** Without arguments it builds a fresh plan, shows it and accepts only the literal `yes`. Any other answer aborts. As each operation finishes, the new IDs and attributes are written to state.
- **Only two things bypass the prompt:** passing `-auto-approve`, or handing `apply` a saved plan file. For shared or production environments, prefer the saved plan, because auto-approving a fresh plan executes changes that nobody reviewed.
- **No rollback.** When an apply fails partway, the resources already created stay in state. Fix the cause and apply again.
- **Locking:** apply holds the state lock on backends that support it.
- **Parallelism:** apply walks the dependency graph, not file order. The default is at most **10** concurrent operations.
  - `-parallelism=n` changes the limit for one run of `plan` or `apply`. It is a CLI flag, not a configuration setting.
  - Dependencies always win, so a subnet waits for its VPC whatever the limit.
  - Lower the limit for APIs that throttle. Raise it for large graphs of independent resources.
- **Destroying:**

| Task                                | Command                                                              |
| ----------------------------------- | -------------------------------------------------------------------- |
| Tear down everything in state       | `terraform destroy` (same as `terraform apply -destroy`)             |
| Preview a teardown                  | `terraform plan -destroy`                                            |
| Save a teardown for later           | `terraform plan -destroy -out=tfplan`, then `terraform apply tfplan` |
| Remove one resource in an emergency | `terraform destroy -target=aws_instance.web`                         |
| Remove a resource for good          | Delete it from configuration and run a normal `apply`                |

- Destroy runs in reverse dependency order: instance, then subnet, then VPC. It ignores anything Terraform doesn't manage.
- **`-target`** accepts resource addresses and module paths (`module.network`) and can be repeated.
  - It pulls in required dependencies for an apply and required dependents for a destroy.
  - HashiCorp reserves it for exceptional cases such as error recovery or bugs, and every targeted run ends with a warning. Routine use leaves infrastructure out of step with what a full plan would produce.
- **`terraform fmt`** rewrites `.tf` and `.tfvars` files into canonical style (indentation, aligned `=`) and lists the files it changed. It changes appearance only, never behavior.

```sh
terraform fmt -recursive            # include subdirectories (default: current dir only)
terraform fmt -check -recursive     # CI gate: rewrite nothing, exit non-zero if unformatted
terraform fmt -check -diff          # also show what would change
```

- **Trap:** `fmt` does not validate and `validate` does not format.
- **Flag pairings to memorize:** `-check` goes with `fmt`, `-auto-approve` with `apply`/`destroy`, `-backend=false` with `init`, `-out` and `-detailed-exitcode` with `plan`.
- **Typical CI order:** format check (`fmt -check`) → `init` → `validate` → `plan -out=tfplan` → `apply tfplan`.

📖 Full lesson: [terraform apply, destroy, and fmt: executing and maintaining changes](https://www.savemycert.com/revision/terraform-associate/terraform-apply-destroy-fmt/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

[← Back to the study guide](../README.md)
