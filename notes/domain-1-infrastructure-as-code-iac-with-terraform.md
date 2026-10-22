# Domain 1: Infrastructure as Code (IaC) with Terraform (8%)

This domain asks what IaC is, what it buys you over manual provisioning, and how one Terraform workflow reaches many platforms. HashiCorp does not publish domain weights, so the percentage is an estimate of this objective's share of the exam.

## Infrastructure as Code concepts and multi-cloud workflows

- **IaC in one line:** infrastructure is described in machine-readable files that live in version control, and a tool reconciles real systems with those files. The files, not the console, are the source of truth.
- **Terraform's language** is HCL (JSON is also accepted). The basic unit is a `resource` block, which declares a single object and says nothing about the API calls needed to build it.

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0c02fb55956c7d316"
  instance_type = "t3.micro"
}
```

- **Five advantages to name** (often a pick-multiple question), matched to the symptom a stem describes:

| Advantage                   | Symptom it fixes                                                  |
| --------------------------- | ----------------------------------------------------------------- |
| Versioning                  | No record of who changed the firewall, or when                    |
| Repeatability (idempotency) | Dev and prod have drifted apart                                   |
| Automation                  | Provisioning is limited by how fast someone can click             |
| Reduced human error         | Console typos and skipped steps, caught by reviewing a plan first |
| Self-service                | Every request queues behind one ops team                          |

- **Idempotency:** applying an unchanged configuration a second time does nothing. An imperative create script run twice gives you two servers or an error.
- **Declarative vs imperative:**
  - Declarative = you state the end result and the tool works out the steps. Examples: Terraform, CloudFormation, Kubernetes manifests.
  - Imperative = you script each step in order. Examples: shell scripts and raw CLI or SDK calls.
  - Stem cues: "desired end state", "what, not how" → declarative. "Sequence of commands", "specifies how" → imperative.
  - Running a CLI command such as `apply` does not make Terraform imperative. The configuration is what declares the end state.
- **Ordering is inferred.** When one block references another block's attribute, Terraform adds an edge to its dependency graph, orders the work from it, and runs independent resources in parallel.
- **How multi-cloud works:** Terraform core parses configuration, builds the graph, plans and applies, and never calls a cloud API itself. Providers (`aws`, `azurerm`, `google`, ...) turn resource blocks into API calls, so resources from several clouds can share one configuration, one plan and one apply.
- **The limit, which is tested:** the _workflow_ is portable and the _configuration_ is not. An `aws_instance` can never become an Azure VM. Moving clouds means rewriting resources with the other provider's types, while skills and tooling carry over.
- **Three phrases, one mechanism:**
  - Multi-cloud = several public clouds.
  - Hybrid cloud = cloud plus on-premises, for example `vsphere` next to `aws` in the same graph and state.
  - Service-agnostic = anything with an API, such as DNS, monitoring, GitHub or Vault. Utility providers like `random` and `tls` call no external API.
- **Cross-provider references are ordinary references.** Here the `random` provider's resource is built first because the bucket name depends on it:

```hcl
resource "random_id" "tag" { byte_length = 4 }

resource "aws_s3_bucket" "reports" {
  bucket = "reports-${random_id.tag.hex}"
}
```

- **Terraform vs configuration management:** Terraform provisions and destroys the infrastructure itself. Ansible, Chef, Puppet and SaltStack install and configure software on machines that already exist. The tools work together (Terraform builds the VM, Ansible configures it), and neither replaces the other.
  - Terraform leans immutable. A change that cannot be made in place, such as a new AMI, destroys the resource and creates a replacement.
  - Configuration management leans mutable, patching long-lived servers in place, which lets drift build up between machines that should match.
- **Near-miss traps:**
  - "IaC _eliminates_ human error". Too absolute, because IaC only reduces it.
  - "Terraform replaces Ansible". False, because they manage different layers.
  - "Multi-cloud needs a separate tool or separate state for each cloud". False, because one configuration can hold several providers.

📖 Full lesson: [Infrastructure as Code with Terraform: Concepts and Multi-Cloud Workflows](https://www.savemycert.com/revision/terraform-associate/terraform-infrastructure-as-code-concepts/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

[← Back to the study guide](../README.md)
