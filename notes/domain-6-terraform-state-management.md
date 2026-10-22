# Domain 6: Terraform state management (11%)

This domain covers where state lives (backends), how concurrent runs are kept apart (locking), how one configuration reads another's outputs, and how to find and resolve drift. The weight is an estimate, because HashiCorp publishes none.

## Backends, state locking, remote state, and drift

- **The local backend is the default.** It applies whenever the configuration has no `backend` or `cloud` block.
  - State goes to `terraform.tfstate` in the working directory, and the previous copy to `terraform.tfstate.backup`.
  - An explicit `backend "local" { path = "..." }` is only needed to use a non-default path.
  - It locks the file on one machine, but it can't be shared: teammates can't see it, there's no lock across machines, and any secrets sit in plain text on a laptop. Teams therefore use a remote backend.
- **Locking:**
  - Automatic on backends that support it. Nothing needs to be configured.
  - Taken for operations that could write state (`plan`, `apply`, `destroy`, the state-changing subcommands) and held until the operation finishes.
  - It stops two concurrent runs from corrupting state.
  - A command that finds the lock taken stops with an error showing the lock ID.

| Backend                                                | Locks via                                                                             |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| `local`                                                | Lock on the file on disk                                                              |
| `s3`                                                   | Native lock file with `use_lockfile = true` (the DynamoDB table method is deprecated) |
| `gcs`                                                  | Built in, no extra setting                                                            |
| `azurerm`                                              | Blob lease                                                                            |
| `kubernetes`, `consul`, `pg`, `remote` / HCP Terraform | Supported                                                                             |

```sh
terraform apply -lock-timeout=5m   # keep retrying the lock for 5 minutes
terraform apply -lock=false        # skip locking (almost never the right answer)
terraform force-unlock LOCK_ID     # clear a lock left by a crashed run
```

- `force-unlock` is a last resort. Use it only when you are sure no run is still going, and it releases locks for the current configuration only.
- **Remote backend block:**

```hcl
terraform {
  backend "s3" {
    bucket       = "example-tfstate"
    key          = "platform/dns.tfstate"
    region       = "eu-west-2"
    use_lockfile = true
  }
}
```

- **Backend rules that get tested:**
  - A configuration has at most one backend. It can have a `backend` block or a `cloud` block, never both.
  - The block **cannot use variables, locals or other named values**. Every argument is a literal or is supplied at init.
  - Every backend change needs `terraform init` again.
  - Remote state still contains secrets, so encrypt the bucket or container and restrict access to it.
- **Partial configuration:** leave values out of the block and supply them at init time. This keeps credentials and per-environment names out of Git.

```sh
terraform init -backend-config=prod.s3.tfbackend
terraform init -backend-config="bucket=example-tfstate" -backend-config="region=eu-west-2"
```

- Terraform merges these values with the block and prompts for anything still missing.
- **Changing backends** (for example local → s3):
  - `terraform init -migrate-state` copies the existing state across after a confirmation prompt. This is the normal path.
  - `terraform init -reconfigure` switches to the new configuration without migrating anything.
- **`terraform_remote_state`** reads another configuration's **root module outputs**:

```hcl
data "terraform_remote_state" "dns" {
  backend = "s3"
  config = {
    bucket = "example-tfstate"
    key    = "platform/dns.tfstate"
    region = "eu-west-2"
  }
}
# data.terraform_remote_state.dns.outputs.zone_id
```

- It cannot see resources, or nested module outputs that were never re-exported.
- The consumer needs read access to the _entire_ state, secrets included. A provider data source that looks up the same object (for example by tag) is often the more tightly scoped choice.
- **Drift** = real infrastructure no longer matches what state recorded, for example after a console resize or a manual rule deletion.
  - Terraform finds drift by refreshing, which reads the real objects through the provider.
  - A normal `plan` refreshes in memory and shows drift as planned changes, without saving the refreshed data to state.

| Goal                                             | Command                                                                |
| ------------------------------------------------ | ---------------------------------------------------------------------- |
| See drift only, change nothing                   | `terraform plan -refresh-only`                                         |
| Accept drift into state, touch no infrastructure | `terraform apply -refresh-only`                                        |
| Push infrastructure back to the configuration    | `terraform apply`                                                      |
| (Deprecated) rewrite state without review        | `terraform refresh` (behaves like `apply -refresh-only -auto-approve`) |

- **Drift decision:** revert with a normal apply, or keep the manual change by updating the config and running a refresh-only apply.

| State command                   | Effect                                                           |
| ------------------------------- | ---------------------------------------------------------------- |
| `terraform state list`          | All tracked addresses                                            |
| `terraform state show ADDR`     | Every attribute of one resource                                  |
| `terraform state mv SRC DST`    | Rename an address, with no destroy                               |
| `terraform state rm ADDR`       | Stop tracking. The real object keeps running                     |
| `terraform state pull` / `push` | Download raw state / upload it (push is risky and rarely needed) |
| `terraform apply -replace=ADDR` | Plan and perform destroy-then-create of one resource             |
| `terraform taint ADDR`          | Deprecated. Use `-replace`                                       |

- **Deprecation pairs:** `taint` → `-replace`, `refresh` → `-refresh-only`.
- **Configuration-based alternatives to state commands:** a `moved` block captures an address change in code (replacing `state mv`). A `removed` block (1.7+) drops a resource from state through a reviewed plan (instead of `state rm`).
- **Trap:** `state rm` destroys nothing. If the block is still in the configuration, the next plan proposes creating a duplicate.

📖 Full lesson: [Terraform State: Backends, Locking, Remote State, and Drift](https://www.savemycert.com/revision/terraform-associate/terraform-state-backends-locking-drift/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

[← Back to the study guide](../README.md)
