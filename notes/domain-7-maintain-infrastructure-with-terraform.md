# Domain 7: Maintain infrastructure with Terraform (8%)

This domain covers three maintenance skills: bringing existing objects under management, reading state from the CLI, and turning on verbose logs to debug a failure. The weight is an estimate, because HashiCorp publishes none.

## Importing, inspecting state, and debugging

- **Importing** adds an object that was created outside Terraform (by hand, by script, or by some other tool) to state so Terraform manages it from now on. Importing never changes the real object.
- **CLI import:** `terraform import ADDRESS ID`.
  - ADDRESS is the configuration address, for example `aws_s3_bucket.logs`.
  - ID is the provider's identifier for the object: an instance ID, a bucket name, or a resource path for many Google resources. The provider documentation gives the format for each type.
- **Write the resource block first.** The command refuses to import to an address that doesn't exist in configuration, and it writes **state only**, never `.tf` files.

```sh
# 1. write resource "aws_s3_bucket" "media" { bucket = "example-media-store" }
terraform import aws_s3_bucket.media example-media-store   # 2. import
terraform plan                                         # 3. edit the block until the plan is clean
```

- The CLI command imports one resource per run, needs provider credentials and takes the state lock. If the plan still shows changes, fix the **configuration**, not the state.
- **Import block** (available since 1.5, the recommended approach):

```hcl
import {
  to = aws_instance.web
  id = "i-0a1b2c3d4e5f67890"
}
```

- **Why the import block is better:**
  - It is plannable, because `plan` shows the pending import and whether the configuration matches, so the import gets code review.
  - It can bulk-import with `for_each` and expressions in `id`.
  - It suits CI, because nobody runs ad hoc commands against production.
  - Once applied, the block can be deleted. Leaving it does no harm, because a completed import is a no-op.
- **Generating configuration:** if an import block points at an address that has no resource block, run:

```sh
terraform plan -generate-config-out=generated.tf
```

- Terraform reads the real object and writes a best-effort resource block for each target that has no configuration. The file must not already exist.
- Treat the generated code as a draft. Remove computed or redundant attributes, swap literals for variables and references, then plan until clean and apply.
- **Trap:** import blocks with `-generate-config-out` are the _only_ way Terraform writes configuration for you. The `terraform import` command never does.
- **Inspecting state:** each of these is read-only and works the same against local or remote state.

| Question                                      | Command                                                              |
| --------------------------------------------- | -------------------------------------------------------------------- |
| What is Terraform managing here?              | `terraform state list` (addresses only; filter by address or `-id=`) |
| What ID, IP or ARN did this one resource get? | `terraform state show ADDRESS`                                       |
| Show the whole state, or a saved plan         | `terraform show` / `terraform show tfplan`                           |
| Machine-readable state or plan                | `terraform show -json [tfplan]`                                      |
| Values the root module declared as outputs    | `terraform output`                                                   |

```sh
terraform state list module.network
terraform output                   # all outputs; sensitive ones redacted
terraform output -raw instance_ip  # unquoted, for shell substitution
terraform output -json
```

- **Sensitive outputs:** the plain listing hides them. Naming the output on the command line, or adding `-json`, reveals it. State holds it in plain text either way.
- **Verbose logging:** set the `TF_LOG` environment variable. There is no CLI flag for it. Logs go to stderr.

| Level   | Verbosity                                                        |
| ------- | ---------------------------------------------------------------- |
| `TRACE` | Most: internal calls, provider RPCs, API request/response detail |
| `DEBUG` | Detailed diagnostics with less noise                             |
| `INFO`  | High-level progress                                              |
| `WARN`  | Possible problems                                                |
| `ERROR` | Errors only                                                      |

- **Two details that get tested:**
  - Any value that is not a recognized level is treated as `TRACE`.
  - `TRACE` is the most reliable level, and the usual evidence to attach to a bug report.

```sh
export TF_LOG=TRACE
export TF_LOG_PATH=./terraform.log   # appends to this file
terraform apply

TF_LOG_PROVIDER=TRACE TF_LOG_CORE=ERROR terraform apply   # API errors: trace the provider only
TF_LOG_PROVIDER=ERROR TF_LOG_CORE=TRACE terraform apply   # ordering/state puzzles: trace core only
```

- **Log variables:**
  - `TF_LOG_PATH` does nothing by itself. Logging must also be turned on with `TF_LOG`, `TF_LOG_CORE` or `TF_LOG_PROVIDER`.
  - `TF_LOG_CORE` sets the level for Terraform core (graph, plan and state logic). `TF_LOG_PROVIDER` sets it for provider plugins (the real API traffic). Each one overrides `TF_LOG` for its own side.
  - An opaque API error points to `TF_LOG_PROVIDER`. Confusion about ordering or state points to `TF_LOG_CORE`.
- **Log hygiene:** trace logs can include secrets from API payloads. Turn logging on to reproduce a problem, then turn it off and store the captured file carefully.

📖 Full lesson: [Terraform Import, State Inspection, and Debug Logging](https://www.savemycert.com/revision/terraform-associate/terraform-import-state-inspection-debugging/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

[← Back to the study guide](../README.md)
