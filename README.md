# Terraform 004 Study Guide: HashiCorp Certified: Terraform Associate (004)

A free, open study guide for the **HashiCorp Certified: Terraform Associate (004) (Terraform 004)** exam: revision notes for every domain, side-by-side comparisons of commonly confused services, a glossary, 20 worked sample questions, and the official syllabus as a checklist with a full free lesson for every topic.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide), where you can read every lesson free, [practice with explained questions](https://www.savemycert.com/practice/terraform-associate/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide) and [take timed mock exams](https://www.savemycert.com/mocks/terraform-associate/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide).

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [What is in this repo](#what-is-in-this-repo)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Infrastructure as Code (IaC) with Terraform](#domain-1-infrastructure-as-code-iac-with-terraform)
  - [Domain 2: Terraform fundamentals](#domain-2-terraform-fundamentals)
  - [Domain 3: Core Terraform workflow](#domain-3-core-terraform-workflow)
  - [Domain 4: Terraform configuration](#domain-4-terraform-configuration)
  - [Domain 5: Terraform modules](#domain-5-terraform-modules)
  - [Domain 6: Terraform state management](#domain-6-terraform-state-management)
  - [Domain 7: Maintain infrastructure with Terraform](#domain-7-maintain-infrastructure-with-terraform)
  - [Domain 8: HCP Terraform](#domain-8-hcp-terraform)
- [How to study for Terraform 004](#how-to-study-for-terraform-004)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | Terraform 004 |
| Level | Associate |
| Questions | ~57 |
| Time limit | 60 min |
| Passing score | Pass / fail |
| Format | Multiple choice & multiple answer |
| Exam fee | $70.50 |
| Valid for | 2 years |

Exam details change. Always confirm them in the official [HashiCorp Terraform Associate certification page](https://developer.hashicorp.com/certifications/infrastructure-automation) from HashiCorp.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Infrastructure as Code (IaC) with Terraform](#domain-1-infrastructure-as-code-iac-with-terraform) | 8% | 1 |
| 2 | [Terraform fundamentals](#domain-2-terraform-fundamentals) | 11% | 1 |
| 3 | [Core Terraform workflow](#domain-3-core-terraform-workflow) | 19% | 2 |
| 4 | [Terraform configuration](#domain-4-terraform-configuration) | 22% | 2 |
| 5 | [Terraform modules](#domain-5-terraform-modules) | 11% | 1 |
| 6 | [Terraform state management](#domain-6-terraform-state-management) | 11% | 1 |
| 7 | [Maintain infrastructure with Terraform](#domain-7-maintain-infrastructure-with-terraform) | 8% | 1 |
| 8 | [HCP Terraform](#domain-8-hcp-terraform) | 10% | 1 |

That is 8 domains and 10 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

HashiCorp does not publish domain weights. The figures here estimate each objective by its share of the official sub-objectives.

## What is in this repo

| File | What it gives you |
|---|---|
| [Domain 1 notes](notes/domain-1-infrastructure-as-code-iac-with-terraform.md) | Infrastructure as Code (IaC) with Terraform: condensed revision notes per topic |
| [Domain 2 notes](notes/domain-2-terraform-fundamentals.md) | Terraform fundamentals: condensed revision notes per topic |
| [Domain 3 notes](notes/domain-3-core-terraform-workflow.md) | Core Terraform workflow: condensed revision notes per topic |
| [Domain 4 notes](notes/domain-4-terraform-configuration.md) | Terraform configuration: condensed revision notes per topic |
| [Domain 5 notes](notes/domain-5-terraform-modules.md) | Terraform modules: condensed revision notes per topic |
| [Domain 6 notes](notes/domain-6-terraform-state-management.md) | Terraform state management: condensed revision notes per topic |
| [Domain 7 notes](notes/domain-7-maintain-infrastructure-with-terraform.md) | Maintain infrastructure with Terraform: condensed revision notes per topic |
| [Domain 8 notes](notes/domain-8-hcp-terraform.md) | HCP Terraform: condensed revision notes per topic |
| [Commonly confused services](comparisons.md) | Side-by-side tables of the services questions set against each other |
| [Glossary](glossary.md) | Every in-scope term and service in one sentence |
| [Sample questions](sample-questions.md) | 20 worked questions with answers and reasoning |
| [Exam-day guide](exam-day-guide.md) | Booking, testing options, scoring, results and retakes |

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the complete, free lesson.

### Domain 1: Infrastructure as Code (IaC) with Terraform

**Weight: 8%.** What IaC is and why Terraform. HashiCorp publishes no official weights; weight approximates the sub-objective share.

📝 Revision notes: [Domain 1: Infrastructure as Code (IaC) with Terraform](notes/domain-1-infrastructure-as-code-iac-with-terraform.md)

- [ ] **Infrastructure as Code concepts and multi-cloud workflows**
  <br>Explaining what Infrastructure as Code (IaC) is; describing the advantages of IaC patterns; explaining how Terraform manages multi-cloud, hybrid-cloud, and service-agnostic workflows.
  - 📖 Lesson: [Infrastructure as Code with Terraform: Concepts and Multi-Cloud Workflows](https://www.savemycert.com/revision/terraform-associate/terraform-infrastructure-as-code-concepts/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)
  - Must know: IaC defines infrastructure in machine-readable, version-controlled files — the definition files are the source of truth, not the console
  - Must know: The advantages of IaC patterns: versioning, repeatability, automation, reduced human error, and self-service

### Domain 2: Terraform fundamentals

**Weight: 11%.** Providers, multi-provider configuration, and how Terraform uses state. Weight approximates the sub-objective share.

📝 Revision notes: [Domain 2: Terraform fundamentals](notes/domain-2-terraform-fundamentals.md)

- [ ] **Providers, multi-provider configuration, and state basics**
  <br>Installing and versioning Terraform providers; describing how Terraform uses providers; writing configuration using multiple providers; explaining how Terraform uses and manages state.
  - 📖 Lesson: [Terraform Providers, Version Constraints, and State Basics](https://www.savemycert.com/revision/terraform-associate/terraform-providers-configuration-state/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)
  - Must know: Providers are plugins that map resource types to platform API calls; Terraform core makes no cloud API calls itself
  - Must know: required_providers (inside the terraform block) pins each provider's source and version; hashicorp/aws is shorthand for registry.terraform.io/hashicorp/aws

### Domain 3: Core Terraform workflow

**Weight: 19%.** The write → init → plan → apply → destroy workflow, plus formatting. Weight approximates the sub-objective share.

📝 Revision notes: [Domain 3: Core Terraform workflow](notes/domain-3-core-terraform-workflow.md)

- [ ] **The core workflow: init, validate, and plan**
  <br>Describing the Terraform workflow; initializing a working directory; validating a configuration; generating and reviewing an execution plan.
  - 📖 Lesson: [Terraform init, validate, and plan: the core workflow explained](https://www.savemycert.com/revision/terraform-associate/terraform-core-workflow-init-plan-apply/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)
  - Must know: The core workflow is Write, Plan, Apply — plan previews changes as a diff, apply executes them, and the loop repeats for every change.
  - Must know: terraform init must run first in any new or cloned directory, and again whenever providers, modules, or the backend configuration change; it is always safe to rerun.
- [ ] **Applying, destroying, and formatting configuration**
  <br>Applying changes to infrastructure; destroying Terraform-managed infrastructure; applying formatting and style adjustments to a configuration.
  - 📖 Lesson: [terraform apply, destroy, and fmt: executing and maintaining changes](https://www.savemycert.com/revision/terraform-associate/terraform-apply-destroy-fmt/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)
  - Must know: terraform apply is the only core-workflow command that changes infrastructure: it plans, waits for you to type yes, executes in dependency order, and records results in state while holding the state lock.
  - Must know: Apply skips the approval prompt in exactly two cases: -auto-approve, or applying a saved plan file that was already reviewed at plan time.

### Domain 4: Terraform configuration

**Weight: 22%.** Resources, data sources, variables, outputs, expressions, functions, dependencies, and secrets. Weight approximates the sub-objective share.

📝 Revision notes: [Domain 4: Terraform configuration](notes/domain-4-terraform-configuration.md)

- [ ] **Resources, data sources, variables, and outputs**
  <br>Using and differentiating resource and data blocks; referring to resource attributes and creating cross-resource references; using variables and outputs; understanding and using complex types.
  - 📖 Lesson: [Terraform Resources, Data Sources, Variables, and Outputs](https://www.savemycert.com/revision/terraform-associate/terraform-resources-variables-outputs/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)
  - Must know: resource blocks create and manage infrastructure; data blocks only read existing infrastructure and never change it.
  - Must know: Resources are referenced as type.name (aws_instance.web); data sources take the data. prefix (data.aws_ami.ubuntu).
- [ ] **Expressions, functions, dependencies, and sensitive data**
  <br>Writing dynamic configuration using expressions and functions; defining resource dependencies; validating configuration using custom conditions; best practices for managing sensitive data, including secrets management with Vault.
  - 📖 Lesson: [Terraform Expressions, Functions, Dependencies, and Sensitive Data](https://www.savemycert.com/revision/terraform-associate/terraform-expressions-functions-dependencies-vault/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)
  - Must know: The conditional expression is condition ? true_val : false_val; for expressions build lists with brackets and maps with braces, with an optional if filter.
  - Must know: Splat (resource[*].attribute) works on count-created lists; for_each-created resources form a map, so use values() or a for expression.

### Domain 5: Terraform modules

**Weight: 11%.** Sourcing, using, and versioning modules, and variable scope. Weight approximates the sub-objective share.

📝 Revision notes: [Domain 5: Terraform modules](notes/domain-5-terraform-modules.md)

- [ ] **Sourcing, using, and versioning modules**
  <br>Explaining how Terraform sources modules; describing variable scope within modules; using modules in configuration; managing module versions.
  - 📖 Lesson: [Terraform Modules: Sourcing, Using, and Versioning Explained](https://www.savemycert.com/revision/terraform-associate/terraform-modules-sourcing-versioning/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)
  - Must know: A module is a container for multiple resources used together; the directory where you run Terraform is the root module, and anything called via a module block is a child module.
  - Must know: The source argument is required, must be a literal string, and its format selects the install method: local paths start with ./ or ../, registry sources use NAMESPACE/NAME/PROVIDER, and Git, HTTP, S3, and GCS each have their own address forms.

### Domain 6: Terraform state management

**Weight: 11%.** Backends, state locking, remote state, and drift. Weight approximates the sub-objective share.

📝 Revision notes: [Domain 6: Terraform state management](notes/domain-6-terraform-state-management.md)

- [ ] **Backends, state locking, remote state, and drift**
  <br>Describing the local backend; describing state locking; configuring remote state using the backend block; managing resource drift and Terraform state.
  - 📖 Lesson: [Terraform State: Backends, Locking, Remote State, and Drift](https://www.savemycert.com/revision/terraform-associate/terraform-state-backends-locking-drift/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)
  - Must know: The local backend is the default: state lives in terraform.tfstate in the working directory, with terraform.tfstate.backup as the previous version - workable solo, unshareable for teams.
  - Must know: State locking is automatic on supporting backends (local, s3, gcs, azurerm, kubernetes, consul, pg, remote); -lock-timeout waits for a lock, -lock=false skips it, and force-unlock LOCK_ID is strictly a last resort.

### Domain 7: Maintain infrastructure with Terraform

**Weight: 8%.** Importing existing infrastructure, inspecting state, and debugging. Weight approximates the sub-objective share.

📝 Revision notes: [Domain 7: Maintain infrastructure with Terraform](notes/domain-7-maintain-infrastructure-with-terraform.md)

- [ ] **Importing, inspecting state, and debugging**
  <br>Importing existing infrastructure into a Terraform workspace; using the CLI to inspect state; describing when and how to use verbose logging.
  - 📖 Lesson: [Terraform Import, State Inspection, and Debug Logging](https://www.savemycert.com/revision/terraform-associate/terraform-import-state-inspection-debugging/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)
  - Must know: terraform import ADDRESS ID updates state only and requires the resource block to exist in configuration first - it never generates or edits .tf files.
  - Must know: Import IDs are provider-specific (instance ID, bucket name, resource path); check the provider docs for each resource type's expected format.

### Domain 8: HCP Terraform

**Weight: 10%.** HCP Terraform for creating infrastructure, collaboration, governance, workspaces, and integrations. Weight approximates the sub-objective share.

📝 Revision notes: [Domain 8: HCP Terraform](notes/domain-8-hcp-terraform.md)

- [ ] **HCP Terraform: workspaces, collaboration, and governance**
  <br>Using HCP Terraform to create infrastructure; describing collaboration and governance features; organizing and using HCP Terraform workspaces and projects; configuring and using HCP Terraform integration.
  - 📖 Lesson: [HCP Terraform: Workspaces, Collaboration, and Governance](https://www.savemycert.com/revision/terraform-associate/hcp-terraform-workspaces-collaboration-governance/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)
  - Must know: HCP Terraform (formerly Terraform Cloud) is HashiCorp's managed platform: remote runs, remote state with automatic locking, stored variables, and team governance; Terraform Enterprise is the self-hosted version.
  - Must know: Integration is two steps: terraform login stores an API token in credentials.tfrc.json, and a cloud block (organization + workspaces name or tags) connects the configuration — then terraform init, which can migrate existing local state.

## How to study for Terraform 004

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. Every lesson is free on the [Terraform 004 revision notes](https://www.savemycert.com/revision/terraform-associate/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide).
2. **Practice straight after reading.** Answer [Terraform 004 practice questions](https://www.savemycert.com/practice/terraform-associate/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [Terraform 004 mock exam](https://www.savemycert.com/mocks/terraform-associate/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)** under the real time limit. Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [Terraform 004 cheat sheet](https://www.savemycert.com/cheat-sheet/terraform-associate/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked Terraform 004 questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [HashiCorp Terraform Associate certification page](https://developer.hashicorp.com/certifications/infrastructure-automation): the official source (HashiCorp)
- [Terraform 004 certification overview](https://www.savemycert.com/certifications/terraform-associate/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)
- [Terraform 004 revision notes](https://www.savemycert.com/revision/terraform-associate/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide): every lesson, free to read
- [Terraform 004 practice questions](https://www.savemycert.com/practice/terraform-associate/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide): with an explanation on every option
- [Terraform 004 mock exams](https://www.savemycert.com/mocks/terraform-associate/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide): full-length and timed
- [Terraform 004 cheat sheet](https://www.savemycert.com/cheat-sheet/terraform-associate/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by HashiCorp. HashiCorp Certified: Terraform Associate (004) and Terraform 004 are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
