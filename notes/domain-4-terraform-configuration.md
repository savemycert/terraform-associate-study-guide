# Domain 4: Terraform configuration (22%)

The largest domain covers HCL itself. Many questions show a snippet and ask what it evaluates to or whether it is valid. The weight is an estimate, because HashiCorp publishes none.

## Resources, data sources, variables, and outputs

|           | `resource`                        | `data`                   |
| --------- | --------------------------------- | ------------------------ |
| Effect    | Creates, updates, destroys        | Read-only lookup         |
| In state  | Managed object                    | Cached read result       |
| Reference | `aws_instance.web.id` (no prefix) | `data.aws_ami.ubuntu.id` |

- **Resource block:** labeled with a type and a local name, and no two blocks in a module may share both. Computed attributes such as `public_ip` can be read after creation.
- **Trap:** leaving `data.` off a data-source reference, or adding it to a managed resource.
- **Attribute references create implicit dependencies:**

```hcl
resource "aws_subnet" "app" {
  vpc_id     = aws_vpc.main.id      # VPC is created first, destroyed last
  cidr_block = "10.0.1.0/24"
}
```

- Reference form: `<type>.<name>.<attribute>`, followed by more dots or `[index]` for nested values.
- **Input variables** are referenced as `var.<name>`.

```hcl
variable "tier" {
  type        = string
  description = "Service tier"
  validation {
    condition     = contains(["basic", "premium"], var.tier)
    error_message = "tier must be basic or premium."
  }
}
```

- **Variable arguments:**
  - `type` constrains the input.
  - `default` makes the variable optional. With no default it is required, so Terraform prompts interactively or fails in automation.
  - `sensitive = true` hides the value in plan and apply output.
  - `validation` rejects bad input at plan time with your own message. From Terraform 1.9 the condition may also reference other variables.
- **Variable precedence, lowest → highest** (later sources override earlier ones):
  1. `TF_VAR_<name>` environment variables
  2. `terraform.tfvars`
  3. `terraform.tfvars.json`
  4. `*.auto.tfvars` / `*.auto.tfvars.json`, in lexical filename order
  5. `-var` and `-var-file` on the command line, in the order given

  A `default` applies only when none of these supplies a value.

- **Trap:** environment variables are the _weakest_ source, not the strongest.
- **Auto-loading:** `terraform.tfvars` and `*.auto.tfvars` load on their own. Any other file, such as `prod.tfvars`, needs `-var-file`.
- **Outputs:**
  - Root module outputs print after `apply` and can be read with `terraform output`.
  - A child module's outputs are the only values its parent can read, as `module.<name>.<output>`.
  - Mark an output `sensitive = true` and the CLI shows `<sensitive>`. An output built from a sensitive value must be marked sensitive or the plan errors.
- **Redaction is not encryption.** The value is still in state, and `terraform output -raw NAME` or `-json` prints it.
- **Types:**

| Family     | Type                       | Shape                                                  |
| ---------- | -------------------------- | ------------------------------------------------------ |
| Primitive  | `string`, `number`, `bool` | Single value                                           |
| Collection | `list(T)`                  | Ordered, zero-indexed, duplicates allowed              |
| Collection | `set(T)`                   | Unordered, unique, no index access (`tolist` to index) |
| Collection | `map(T)`                   | Keys to values of one type, `var.tags["team"]`         |
| Structural | `object({...})`            | Named attributes, each with its own type               |
| Structural | `tuple([...])`             | Fixed length, each position with its own type          |

- `optional(type, default)` lets callers omit an object attribute. `any` infers the type and gives up plan-time checking.
- **Map vs object:** one value type vs named attributes of mixed types. **List vs tuple:** one element type vs a type per position.

📖 Full lesson: [Terraform Resources, Data Sources, Variables, and Outputs](https://www.savemycert.com/revision/terraform-associate/terraform-resources-variables-outputs/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

## Expressions, functions, dependencies, and sensitive data

- **Conditional:** `cond ? a : b`, and both results must convert to a common type. Example: `var.environment == "prod" ? "m5.large" : "t3.micro"`.
- **Templates:** `"web-${var.environment}"` interpolates, and `%{ if ... }...%{ endif }` adds directives.
- **`for` expressions:** `[...]` builds a list and `{ k => v }` builds a map. An optional `if` clause filters.

```hcl
upper_zones = [for z in var.zones : upper(z)]
lower_tags  = {for k, v in var.tags : k => lower(v)}
```

- **Splat:** `aws_instance.web[*].id` is shorthand for a `for` expression over a list or set.
  - `count` produces a list, so splat works.
  - `for_each` produces a map, so use `values(aws_instance.web)[*].id` or a `for` expression instead.
- **Functions:**
  - You **cannot write your own functions**. Only built-ins exist, plus functions a provider publishes under a `provider::` prefix.
  - Try functions out in `terraform console`.

| Function                              | Returns                                                                     |
| ------------------------------------- | --------------------------------------------------------------------------- |
| `lookup(map, key, default)`           | The value, or the default when the key is missing                           |
| `element(list, i)`                    | The item at `i`, wrapping past the end: `element(["a","b","c"], 4)` → `"b"` |
| `length(x)`                           | Count of elements, or characters in a string                                |
| `join(sep, list)`                     | A single string                                                             |
| `cidrsubnet(prefix, newbits, netnum)` | `cidrsubnet("10.0.0.0/16", 8, 2)` → `"10.0.2.0/24"`                         |
| `file(path)`                          | The file's raw contents                                                     |
| `templatefile(path, vars)`            | The file rendered as a template (cloud-init user data)                      |

- **`count` vs `for_each`:**
  - A single block takes `count` or `for_each`, not both.
  - `count` takes a whole number. Instances are `worker[0]` and friends, referenced with `count.index`.
  - `for_each` takes a map or a set of strings. Instances are `service["api"]` and friends, referenced with `each.key` / `each.value`.
  - Removing a middle item under `count` renumbers the later instances, so Terraform destroys and recreates them. Under `for_each` only the removed key is affected.
  - `for_each` keys must be known at plan time.
  - Use `count = 0 or 1` as an on/off toggle.
- **`dynamic` blocks** repeat a nested block (for example `ingress`) inside one resource. The label names the nested block, `for_each` supplies the data, `content {}` holds the body, and the iterator takes the label's name (`ingress.value`) unless you set `iterator`.
- **Dependencies:**
  - Implicit dependencies come from references. Prefer them, because they maintain themselves.
  - `depends_on = [aws_iam_role_policy.app]` is for hidden relationships that no argument reveals, such as software on an instance needing a policy attached before boot.
- **Custom conditions:** each one pairs a `condition` with an `error_message`, and a failure stops the run.

| Where                                            | Block           | Checks                                                                  |
| ------------------------------------------------ | --------------- | ----------------------------------------------------------------------- |
| `variable`                                       | `validation`    | Input values, as early as possible                                      |
| `lifecycle` of a resource, data source or output | `precondition`  | An assumption before Terraform acts (for example, the AMI architecture) |
| `lifecycle`                                      | `postcondition` | A guarantee after the resource is planned or applied. It can use `self` |
| Standalone                                       | `check`         | An ongoing assertion. A failure is only a warning                       |

- **Sensitive data:**
  - State and plan files store every value, including sensitive ones, in plain text. `sensitive` only hides values in CLI output.
  - Never hardcode credentials, and never commit `.tfvars` files that hold secrets.
  - Pass secrets through `TF_VAR_` variables or a secrets manager, and keep state in an encrypted, access-controlled backend.
- **Vault:**
  - HashiCorp's recommended secrets manager. Terraform reads secrets through data sources from the `vault` provider (for example `data.vault_kv_secret_v2.db.data["password"]`), which keeps secrets in one place with auditing, rotation and short-lived dynamic credentials.
  - **Trap:** a secret read from Vault still ends up in state in plain text.
  - Ephemeral values (1.10+) and provider write-only arguments (1.11+) keep certain secrets out of plan and state files entirely.

📖 Full lesson: [Terraform Expressions, Functions, Dependencies, and Sensitive Data](https://www.savemycert.com/revision/terraform-associate/terraform-expressions-functions-dependencies-vault/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

[← Back to the study guide](../README.md)
