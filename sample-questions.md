# Terraform 004 Sample Questions with Answers

20 worked practice questions for the **HashiCorp Certified: Terraform Associate (004) (Terraform 004)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [Terraform 004 practice questions](https://www.savemycert.com/practice/terraform-associate/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide) on SaveMyCert.

## Question 1

*Infrastructure as Code (IaC) with Terraform*

**A new team member asks what "Infrastructure as Code" actually means. Which description is most accurate?** Choose one.

- **a.** Storing screenshots and diagrams of the current infrastructure in a Git repository
- **b.** Defining and managing infrastructure in machine-readable definition files that can be versioned, reviewed, and executed repeatedly
- **c.** Using a cloud provider's web console with a documented runbook so every engineer clicks the same buttons
- **d.** Writing application source code that runs directly on cloud servers

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Diagrams are documentation, not code a tool can execute. IaC files are the actual executable source of truth for provisioning.
- **b** ✅ IaC means infrastructure is described in code (definition files), so it can be stored in version control, peer reviewed, and applied consistently by a tool.
- **c** ❌ A documented manual process is still manual. IaC replaces console clicks with executable definition files, removing the human from the repetitive steps.
- **d** ❌ That describes application development. IaC is about describing the infrastructure itself (networks, VMs, DNS), not the apps that run on it.

**The concept.** Infrastructure as Code (IaC) is the practice of managing infrastructure through machine-readable definition files rather than manual processes or interactive consoles.

**Why this is correct.** The defining property of IaC is that infrastructure lives in files a tool can execute: Terraform reads HCL configuration and creates, updates, or destroys real resources to match it. Because the definitions are plain text, they gain everything source code has — version control history, code review, reuse, and repeatable automated execution. Manual console work with a runbook, diagrams, or the application code itself all lack that executable, versionable definition of the infrastructure.

**How to reason it out**

1. Ask whether the infrastructure is described in files a tool can execute — that is the core of IaC.
2. Check that those files can be versioned and reviewed like any other code.
3. Eliminate options that describe manual processes (console runbooks) or non-executable artifacts (diagrams, screenshots).

> **Exam tip:** IaC = infrastructure defined in executable, version-controllable definition files, not manual console work.

</details>

📖 Learn this topic: [Infrastructure as Code with Terraform: Concepts and Multi-Cloud Workflows](https://www.savemycert.com/revision/terraform-associate/terraform-infrastructure-as-code-concepts/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 2

*Infrastructure as Code (IaC) with Terraform*

**Your team keeps Terraform configuration in Git. An auditor asks how you know exactly what changed in the network layout three months ago and who approved it. Which advantage of IaC answers this directly?** Choose one.

- **a.** Infrastructure definitions are versioned in source control, so every change has a commit history and review trail
- **b.** Terraform state stores every historical version of the infrastructure forever
- **c.** Terraform providers automatically generate compliance reports for auditors
- **d.** Terraform is declarative, so the order of resource blocks in a file does not matter

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Because IaC files live in Git, each change is a commit with an author, timestamp, diff, and (via pull requests) an approval record — exactly what the auditor needs.
- **b** ❌ State reflects the current known infrastructure mapping; it is not a long-term change-history or approval log. Version control provides history.
- **c** ❌ Providers translate configuration into API calls; they do not produce audit or compliance reports.
- **d** ❌ Declarative ordering is real, but it explains how Terraform evaluates configuration, not how you audit historical changes and approvals.

**The concept.** A core advantage of IaC is versioning: infrastructure definitions in source control gain full change history, diffs, and review workflows.

**Why this is correct.** When infrastructure is code in Git, the answer to "what changed, when, and who approved it" is the repository itself: commits show the exact diff to the network configuration, blame shows the author, and the pull-request record shows the review and approval. Neither Terraform's declarative model nor its state file provides an approval trail, and providers have no reporting role.

**How to reason it out**

1. Identify what the auditor needs: historical diffs plus an approval record.
2. Map that need to source control features — commit history, diffs, pull-request reviews.
3. Recognize that state is a current-infrastructure mapping and providers are API translators, so neither satisfies an audit-history requirement.

> **Exam tip:** Version-controlled configuration gives infrastructure the same auditable change history as application code.

</details>

📖 Learn this topic: [Infrastructure as Code with Terraform: Concepts and Multi-Cloud Workflows](https://www.savemycert.com/revision/terraform-associate/terraform-infrastructure-as-code-concepts/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 3

*Terraform fundamentals*

**A configuration needs the AWS provider from the public Terraform Registry. Which block correctly declares this requirement?** Choose one.

- **a.** provider "aws" { source = "hashicorp/aws", version = "~> 5.0" }
- **b.** module "aws" { source = "hashicorp/aws", version = "~> 5.0" }
- **c.** terraform { required_providers { aws = { source = "hashicorp/aws", version = "~> 5.0" } } }
- **d.** resource "terraform_provider" "aws" { source = "hashicorp/aws" }

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A provider block configures the provider (region, credentials); source and version belong in required_providers, and modern versions of Terraform reject version arguments in provider blocks.
- **b** ❌ A module block sources a Terraform module, not a provider plugin; hashicorp/aws is a provider address, not a module address.
- **c** ✅ Provider requirements are declared in the required_providers block inside terraform {}, giving each provider a local name, a source address, and an optional version constraint.
- **d** ❌ There is no terraform_provider resource type; providers are requirements declared in settings, not resources you create.

**The concept.** Provider requirements — local name, source address, and version constraint — are declared in the required_providers block within the terraform settings block.

**Why this is correct.** The required_providers block is where a configuration says which providers it depends on and where they come from: source "hashicorp/aws" means the aws provider in the hashicorp namespace of the public registry, and version "~> 5.0" constrains acceptable releases. The provider "aws" block is a different thing — it supplies configuration such as region — and is not where source or version live. Neither resource nor module blocks declare provider plugins.

**How to reason it out**

1. Open a terraform {} settings block and add required_providers.
2. Give the provider a local name (aws) with source = "hashicorp/aws" and a version constraint.
3. Configure the provider separately in a provider "aws" {} block (region, credentials), then run terraform init to install it.

> **Exam tip:** required_providers declares source and version; the provider block only configures — never confuse the two.

</details>

📖 Learn this topic: [Terraform Providers, Version Constraints, and State Basics](https://www.savemycert.com/revision/terraform-associate/terraform-providers-configuration-state/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 4

*Terraform fundamentals*

**After cloning a repository containing Terraform configuration that uses the aws and random providers, what must a developer run so the provider plugins are installed locally?** Choose one.

- **a.** terraform plan -install-providers
- **b.** npm install terraform-provider-aws terraform-provider-random
- **c.** terraform providers install
- **d.** terraform init

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ plan has no provider-installation flag; it requires an already-initialized working directory and fails if providers are missing.
- **b** ❌ Terraform providers are Go plugin binaries distributed via the Terraform Registry, not npm packages.
- **c** ❌ terraform providers shows the provider requirement tree (and has subcommands like lock and mirror), but installation happens through init.
- **d** ✅ init inspects the configuration's provider requirements, downloads the needed provider plugins into .terraform/, and verifies them against the dependency lock file.

**The concept.** terraform init initializes a working directory: it installs required provider plugins, initializes the backend, and installs modules.

**Why this is correct.** Providers are separate plugin binaries, not part of the terraform executable, so a freshly cloned configuration cannot plan or apply until init downloads the aws and random providers (into the .terraform directory) and checks them against .terraform.lock.hcl. The other commands either do not exist as written or, like plan, presuppose that init has already run.

**How to reason it out**

1. Clone the repository and change into the configuration directory.
2. Run terraform init to install providers, modules, and initialize the backend.
3. Proceed to terraform plan / apply once init completes successfully.

> **Exam tip:** A working directory is unusable until terraform init has installed its providers — init always comes first.

</details>

📖 Learn this topic: [Terraform Providers, Version Constraints, and State Basics](https://www.savemycert.com/revision/terraform-associate/terraform-providers-configuration-state/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 5

*Terraform fundamentals*

**A required_providers entry pins the AWS provider with version = "~> 5.31". Which provider version would this constraint allow Terraform to select?** Choose one.

- **a.** 6.0.0
- **b.** 5.98.0
- **c.** 4.67.0
- **d.** 5.30.2

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ The pessimistic constraint locks the components left of the last one given — the major version must stay 5, so 6.0.0 is excluded.
- **b** ✅ "~> 5.31" permits increases to the rightmost specified component: any 5.x release at or above 5.31, so 5.98.0 qualifies.
- **c** ❌ A 4.x release fails on both counts: below the minimum and outside the locked major version 5.
- **d** ❌ "~> 5.31" sets 5.31 as the minimum; 5.30.x is below it and therefore rejected.

**The concept.** The pessimistic constraint operator ~> allows only the rightmost specified version component to increase, holding everything to its left fixed.

**Why this is correct.** With "~> 5.31", the specified components are major 5 and minor 31; the minor is rightmost, so it may grow (5.31, 5.32, ... 5.98) while the major must remain 5. That makes 5.98.0 acceptable and 6.0.0 forbidden. Versions below the stated minimum (5.30.2, 4.67.0) fail because ~> also implies a floor of the given version. Terraform then selects the newest available version satisfying the constraint (or the locked version, if a lock file exists).

**How to reason it out**

1. Identify the rightmost specified component in the constraint — in "~> 5.31" it is the minor version.
2. Allow that component (and anything to its right) to increase; freeze components to its left (major = 5).
3. Apply the floor: nothing below 5.31 is acceptable, so evaluate candidates against 5.31 <= v < 6.0.0.

> **Exam tip:** ~> X.Y means >= X.Y and < (X+1).0 — the last written component may float upward, everything left of it is locked.

</details>

📖 Learn this topic: [Terraform Providers, Version Constraints, and State Basics](https://www.savemycert.com/revision/terraform-associate/terraform-providers-configuration-state/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 6

*Core Terraform workflow*

**A new engineer clones a Terraform repository, changes into the directory, and runs terraform plan. The command fails with an error saying the backend has not been initialized and provider plugins are missing. Which command should the engineer run first?** Choose one.

- **a.** terraform init
- **b.** terraform validate
- **c.** terraform apply -refresh-only
- **d.** terraform refresh

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ init prepares the working directory: it configures the backend, downloads the provider plugins the configuration requires, and installs any modules. It must be run before plan in a freshly cloned directory.
- **b** ❌ validate checks configuration syntax and consistency, but it also requires an initialized working directory to load provider schemas - it would fail with a similar error here.
- **c** ❌ A refresh-only apply reconciles state with real infrastructure, but like any state operation it requires the directory to be initialized first.
- **d** ❌ refresh updates state to match real infrastructure. It cannot run without an initialized backend and providers, and it is not part of first-time setup.

**The concept.** terraform init is the mandatory first step in any new or freshly cloned Terraform working directory. It initializes the backend, installs the required provider plugins into the .terraform directory, downloads modules, and creates or verifies the dependency lock file.

**Why this is correct.** Both symptoms in the error - an uninitialized backend and missing provider plugins - are exactly what terraform init fixes. Plan, apply, validate, and refresh all depend on an initialized working directory, so none of them can substitute for init. Once init completes successfully, terraform plan will be able to load providers, read state through the backend, and produce an execution plan.

**How to reason it out**

1. Clone the repository and change into the configuration directory.
2. Run terraform init to configure the backend, install providers, and download modules.
3. Re-run terraform plan, which can now load provider schemas and read state.

> **Exam tip:** Any freshly cloned Terraform directory needs terraform init before plan, apply, or validate will work.

</details>

📖 Learn this topic: [Terraform init, validate, and plan: the core workflow explained](https://www.savemycert.com/revision/terraform-associate/terraform-core-workflow-init-plan-apply/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 7

*Core Terraform workflow*

**With respect to providers, what does terraform init do?** Choose one.

- **a.** It downloads the provider plugins the configuration requires, honoring version constraints, into the .terraform directory
- **b.** It verifies provider credentials by making a test API call to each provider
- **c.** It creates the cloud resources declared for each provider
- **d.** It publishes the configuration's providers to the Terraform Registry

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ init resolves each required provider against its version constraints, downloads the matching plugin from the registry, and installs it locally under .terraform.
- **b** ❌ init does not authenticate to providers or call their APIs. Credentials are first exercised when plan or apply talks to the provider.
- **c** ❌ init never creates infrastructure. Resources are only created by terraform apply.
- **d** ❌ init consumes providers from a registry; publishing providers is a separate developer workflow that has nothing to do with init.

**The concept.** Provider installation is one of terraform init's core jobs. Terraform reads the required_providers block, selects versions that satisfy the constraints, downloads the plugins, and records the selections in the dependency lock file.

**Why this is correct.** Providers are executable plugins that Terraform Core does not ship with, so they must be fetched before any other command can use them. init performs that download into the local .terraform directory and writes .terraform.lock.hcl so future runs select identical versions. It does not publish anything, does not create infrastructure, and does not test credentials - those misconceptions confuse init with apply or with provider development workflows.

**How to reason it out**

1. Declare providers and version constraints in the required_providers block.
2. Run terraform init to download matching provider plugins into .terraform.
3. Check the generated .terraform.lock.hcl into version control so teammates get the same versions.

> **Exam tip:** terraform init downloads and locks provider plugins; it never touches real infrastructure.

</details>

📖 Learn this topic: [Terraform init, validate, and plan: the core workflow explained](https://www.savemycert.com/revision/terraform-associate/terraform-core-workflow-init-plan-apply/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 8

*Core Terraform workflow*

**You run terraform apply in an interactive terminal with no extra flags. What happens before any infrastructure is changed?** Choose one.

- **a.** Terraform creates a backup of all cloud resources before changing them
- **b.** Terraform emails the plan to the configured approvers and waits
- **c.** Terraform applies immediately because plan was already run earlier
- **d.** Terraform shows the execution plan and waits for you to type yes to confirm

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Terraform backs up its state file locally in some cases, but it never snapshots or backs up the actual cloud resources.
- **b** ❌ Terraform CLI has no email or approval-routing feature; approval workflows like that live in HCP Terraform or external CI systems.
- **c** ❌ apply does not know or care about earlier plan runs; without a saved plan file it computes a fresh plan and still asks for confirmation.
- **d** ✅ By default apply computes and displays a plan, then pauses at an interactive prompt; only an explicit yes lets it proceed.

**The concept.** terraform apply is the execution step of the core workflow. Run without arguments, it generates an execution plan, prints it, and requires interactive confirmation - the literal word yes - before performing any actions.

**Why this is correct.** The confirmation prompt is Terraform's built-in safety gate: it forces a human to see the proposed actions in the same session that will execute them. Nothing is changed until yes is entered; any other input aborts the run. Terraform does not remember earlier plan invocations (only a saved plan file passed as an argument changes this behavior), and it has no notion of emailing approvers or snapshotting cloud resources.

**How to reason it out**

1. Run terraform apply in the initialized working directory.
2. Read the generated plan output shown in the terminal.
3. Type yes at the prompt to execute, or anything else to abort.

> **Exam tip:** A bare terraform apply always plans first and waits for an explicit yes before changing anything.

</details>

📖 Learn this topic: [terraform apply, destroy, and fmt: executing and maintaining changes](https://www.savemycert.com/revision/terraform-associate/terraform-apply-destroy-fmt/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 9

*Core Terraform workflow*

**What is the primary purpose of terraform validate?** Choose one.

- **a.** To rewrite the configuration into the canonical formatting style
- **b.** To apply pending changes after checking them for errors
- **c.** To compare the state file with real infrastructure and report drift
- **d.** To check that the configuration is syntactically valid and internally consistent, without contacting remote services

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Canonical formatting is terraform fmt's job. validate checks correctness, not style.
- **b** ❌ validate never changes infrastructure. Applying changes is what terraform apply does.
- **c** ❌ Drift detection is the job of the refresh behavior in plan (for example terraform plan -refresh-only), not validate.
- **d** ✅ validate confirms HCL syntax and internal consistency, such as attribute names and reference types, and it does not reach out to provider APIs or remote state.

**The concept.** terraform validate is a static check of the configuration in the current working directory. It verifies syntax and internal consistency - valid block structure, known argument names, and correct reference types - using provider schemas installed by init.

**Why this is correct.** validate is deliberately offline: it needs no cloud credentials and makes no remote API calls, which makes it fast and safe to run in CI on every commit. It cannot detect drift because it never looks at state or real infrastructure, it cannot apply anything, and it does not reformat files. Its scope is purely whether the configuration itself is well-formed and coherent.

**How to reason it out**

1. Run terraform init once so provider schemas are available locally.
2. Run terraform validate to check syntax and internal consistency.
3. Fix any reported errors, then proceed to terraform plan.

> **Exam tip:** validate is an offline correctness check of the configuration - no credentials, no state, no infrastructure.

</details>

📖 Learn this topic: [Terraform init, validate, and plan: the core workflow explained](https://www.savemycert.com/revision/terraform-associate/terraform-core-workflow-init-plan-apply/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 10

*Terraform configuration*

**What is the fundamental difference between a resource block and a data block in a Terraform configuration?** Choose one.

- **a.** A resource block can only be used with cloud providers, while a data block works with any provider.
- **b.** A resource block creates and manages an infrastructure object, while a data block only reads information about an existing object that Terraform does not manage.
- **c.** A resource block is evaluated only during terraform apply, while a data block is evaluated only during terraform plan.
- **d.** A data block stores its results outside of state, while a resource block stores its attributes in state.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Both resources and data sources are defined by providers of any kind, including local, random, and TLS providers, not just cloud platforms.
- **b** ✅ Correct. Resources are objects Terraform creates, updates, and destroys; data sources are read-only lookups of objects managed elsewhere or provided by the platform.
- **c** ❌ Both resources and data sources participate in both plan and apply. Data sources are typically read during plan (or apply when they depend on unknown values), not exclusively during plan.
- **d** ❌ Data source results are also recorded in the state file so other expressions can reference them; both kinds of block appear in state.

**The concept.** Resources declare infrastructure objects Terraform owns and manages through their full lifecycle. Data sources fetch information about objects that already exist so the configuration can reference them without managing them.

**Why this is correct.** A resource block causes Terraform to create the object on the first apply and to update or destroy it on later runs, while a data block performs a read-only query and never modifies real infrastructure. The distractors describe plausible-sounding but wrong mechanics: data sources are read during plan or apply as needed, their results are stored in state, and both block types exist for every kind of provider.

**How to reason it out**

1. Ask whether Terraform should own the object's lifecycle: if yes, use a resource block.
2. If the object already exists and you only need its attributes, declare a data block instead.
3. Reference the fetched attributes elsewhere in the configuration, remembering that data sources never change real infrastructure.

> **Exam tip:** resource = create and manage; data = read-only lookup of something Terraform does not manage.

</details>

📖 Learn this topic: [Terraform Resources, Data Sources, Variables, and Outputs](https://www.savemycert.com/revision/terraform-associate/terraform-resources-variables-outputs/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 11

*Terraform configuration*

**A configuration contains the block: data "aws_ami" "ubuntu" { ... }. Which expression correctly references the AMI's id attribute from a resource?** Choose one.

- **a.** var.aws_ami.ubuntu.id
- **b.** aws_ami.ubuntu.id
- **c.** data.aws_ami.ubuntu.id
- **d.** local.aws_ami.ubuntu.id

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ The var. prefix references input variables declared with variable blocks, not data sources.
- **b** ❌ This is the address form for a managed resource. Data source references must be prefixed with data., so this address would refer to a resource "aws_ami" "ubuntu" block, which does not exist here.
- **c** ✅ Correct. Data source attributes are referenced as data.TYPE.NAME.ATTRIBUTE, so data.aws_ami.ubuntu.id is the valid reference.
- **d** ❌ The local. prefix references named values declared inside a locals block, not data sources.

**The concept.** Each kind of named value in Terraform has its own address prefix: managed resources have no prefix (TYPE.NAME), data sources use data., input variables use var., and local values use local.

**Why this is correct.** Because the block is a data source, its attributes are addressed as data.aws_ami.ubuntu.id. Dropping the data. prefix (option b) would point at a managed resource with the same type and name, which is a different object entirely. The var. and local. prefixes belong to input variables and locals and never address data sources.

**How to reason it out**

1. Identify the block kind: data "aws_ami" "ubuntu" is a data source.
2. Apply the data source address form: data.TYPE.NAME.
3. Append the attribute you need: data.aws_ami.ubuntu.id.

> **Exam tip:** Resources have no prefix, data sources use data., variables use var., and locals use local.

</details>

📖 Learn this topic: [Terraform Resources, Data Sources, Variables, and Outputs](https://www.savemycert.com/revision/terraform-associate/terraform-resources-variables-outputs/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 12

*Terraform configuration*

**Which expression sets instance_type to "m5.large" when var.environment equals "prod" and "t3.micro" otherwise?** Choose one.

- **a.** instance_type = when var.environment == "prod" then "m5.large" else "t3.micro"
- **b.** instance_type = if(var.environment == "prod", "m5.large", "t3.micro")
- **c.** instance_type = ternary(var.environment, "prod", "m5.large", "t3.micro")
- **d.** instance_type = var.environment == "prod" ? "m5.large" : "t3.micro"

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ HCL has no when/then/else expression keywords; this syntax comes from other languages and is invalid in Terraform.
- **b** ❌ There is no built-in if() function in Terraform. Conditional logic in expressions uses the ternary condition ? a : b form.
- **c** ❌ ternary() is not a real Terraform function. The conditional operator is built into the expression syntax, not provided as a function.
- **d** ✅ Correct. Terraform's conditional expression uses the form condition ? true_value : false_value.

**The concept.** Terraform supports conditional values through the ternary conditional expression: condition ? value_if_true : value_if_false. Both result values should be of compatible types.

**Why this is correct.** Option d uses the only conditional syntax HCL provides, comparing the variable and selecting between the two instance types. The distractors invent an if() function, borrow when/then/else keywords from other languages, and fabricate a ternary() function, none of which exist in Terraform.

**How to reason it out**

1. Write the boolean condition first: var.environment == "prod".
2. Follow it with ? and the value used when the condition is true.
3. Follow with : and the value used when the condition is false, keeping both branches type-compatible.

> **Exam tip:** Conditionals in Terraform are always condition ? a : b; there is no if() or ternary() function.

</details>

📖 Learn this topic: [Terraform Expressions, Functions, Dependencies, and Sensitive Data](https://www.savemycert.com/revision/terraform-associate/terraform-expressions-functions-dependencies-vault/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 13

*Terraform configuration*

**An aws_subnet resource sets vpc_id = aws_vpc.main.id. What effect does this expression have on Terraform's execution order?** Choose one.

- **a.** Terraform infers an implicit dependency, so the VPC is created before the subnet without any extra configuration.
- **b.** The expression only copies the value at plan time and has no effect on ordering.
- **c.** None; you must also add depends_on = [aws_vpc.main] to guarantee the VPC is created first.
- **d.** Terraform creates both resources in parallel and retries the subnet until the VPC exists.

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. Referencing aws_vpc.main.id creates an implicit dependency in the resource graph, so Terraform orders the VPC before the subnet automatically.
- **b** ❌ References to resource attributes are exactly how Terraform learns ordering. They are not mere value copies; they are edges in the dependency graph.
- **c** ❌ depends_on is unnecessary here. The attribute reference already establishes the dependency, and adding depends_on for a dependency that is visible through references is redundant.
- **d** ❌ Terraform does not use a retry loop to resolve ordering. It builds a dependency graph from references and creates dependencies first; only independent resources run in parallel.

**The concept.** Terraform builds a dependency graph from expression references. When one resource's argument references another resource's attribute, Terraform infers an implicit dependency and orders operations accordingly.

**Why this is correct.** The reference aws_vpc.main.id is itself the dependency declaration, so Terraform guarantees the VPC exists before creating the subnet with no depends_on needed. Option c reflects the common misconception that depends_on is always required, option d invents a retry mechanism Terraform does not use, and option b ignores that references are how the graph is built.

**How to reason it out**

1. Write the natural attribute reference (aws_vpc.main.id) wherever a value from another resource is needed.
2. Let Terraform derive the dependency graph from those references during plan.
3. Reserve depends_on for hidden dependencies that no reference expresses.

> **Exam tip:** Attribute references create implicit dependencies; depends_on is only for dependencies references cannot express.

</details>

📖 Learn this topic: [Terraform Resources, Data Sources, Variables, and Outputs](https://www.savemycert.com/revision/terraform-associate/terraform-resources-variables-outputs/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 14

*Terraform modules*

**A configuration contains a module block with source = "modules/network", and the module code exists in a modules/network folder next to the root configuration. terraform init fails with an error about not finding the module in the Terraform Registry. Why?** Choose one.

- **a.** Local module paths must begin with ./ or ../, so Terraform interpreted modules/network as a registry address instead of a local directory.
- **b.** Terraform only supports local modules when the directory is named exactly modules/local.
- **c.** The module directory must first be published to the registry before it can be referenced.
- **d.** Local modules must be declared with the path argument instead of source.

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. A source that does not start with ./ or ../ is parsed as a remote address. modules/network looks like an incomplete registry path, so init tries the registry and fails. Changing it to ./modules/network fixes it.
- **b** ❌ Terraform imposes no naming convention on local module directories. Any relative path starting with ./ or ../ works.
- **c** ❌ Publishing is never required for local modules. Local paths are referenced in place directly from disk.
- **d** ❌ There is no path argument on module blocks. The source argument is used for every module source type, including local directories.

**The concept.** Terraform decides how to fetch a module purely from the shape of the source string. Anything that does not begin with ./ or ../ is treated as a remote source, and a bare two-part path resembles a registry address.

**Why this is correct.** The prefix ./ or ../ is what marks a source as a local filesystem path. Without it, modules/network is sent to the registry resolver, which fails because it is not a valid namespace/name/provider address. There is no path argument (b), no required directory name (c), and no publishing requirement for local code (d).

**How to reason it out**

1. Terraform reads the source string and checks whether it starts with ./ or ../.
2. Since modules/network has no such prefix, Terraform parses it as a remote registry address.
3. The registry lookup fails because the string is not a valid registry module path.
4. Rewriting the source as ./modules/network makes Terraform load the directory from local disk.

> **Exam tip:** Local module sources must start with ./ or ../ or Terraform will treat them as remote addresses.

</details>

📖 Learn this topic: [Terraform Modules: Sourcing, Using, and Versioning Explained](https://www.savemycert.com/revision/terraform-associate/terraform-modules-sourcing-versioning/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 15

*Terraform modules*

**A module block uses source = "terraform-aws-modules/vpc/aws". What do the three parts of this address represent?** Choose one.

- **a.** A local folder hierarchy relative to the root module
- **b.** A GitHub owner, repository, and branch name
- **c.** The namespace, module name, and target provider on the public Terraform Registry
- **d.** Organization, region, and cloud account for the module

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Local paths must begin with ./ or ../. A bare three-part path is always parsed as a registry address, not a directory.
- **b** ❌ GitHub sources use github.com/owner/repo shorthand or git:: URLs, and branches are selected with ?ref=, not a third path segment.
- **c** ✅ Correct. The public registry shorthand is namespace/name/provider: terraform-aws-modules is the publishing namespace, vpc is the module name, and aws is the provider the module targets.
- **d** ❌ Registry addresses carry no region or account information. Those are configured through provider configuration and input variables, not the module source.

**The concept.** The public Terraform Registry uses a fixed three-part address format for modules: namespace/name/provider. A private registry adds a hostname in front, giving hostname/namespace/name/provider.

**Why this is correct.** terraform-aws-modules/vpc/aws resolves on registry.terraform.io to the vpc module published under the terraform-aws-modules namespace for the aws provider. It is not a Git reference (c), carries no cloud account or region data (a), and is not a filesystem path (d).

**How to reason it out**

1. Terraform sees a source with no ./ or ../ prefix and no protocol, so it tries registry resolution.
2. The three segments are matched as namespace, module name, and provider.
3. The registry returns the list of published versions, and Terraform selects one according to the version argument.
4. terraform init downloads the selected version into .terraform/modules.

> **Exam tip:** Public registry module addresses are namespace/name/provider; a private registry prefixes a hostname.

</details>

📖 Learn this topic: [Terraform Modules: Sourcing, Using, and Versioning Explained](https://www.savemycert.com/revision/terraform-associate/terraform-modules-sourcing-versioning/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 16

*Terraform modules*

**You add a brand new module block referencing a registry module to an already-initialized working directory. Which command must you run before terraform plan will succeed?** Choose one.

- **a.** terraform apply, which installs missing modules automatically before applying
- **b.** terraform validate, which fetches modules while checking syntax
- **c.** terraform init, so the new module is downloaded and installed
- **d.** terraform get -update=false is the only command that can install modules

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Neither plan nor apply installs modules. They both fail with an error asking you to run terraform init if a referenced module is missing.
- **b** ❌ validate checks configuration validity but does not download modules. It also fails if required modules have not been installed by init.
- **c** ✅ Correct. Adding or changing a module block requires re-running terraform init, which installs the module into .terraform/modules. Until then, plan fails telling you the module is not installed.
- **d** ❌ terraform get exists and can install modules, but it is not the only or the recommended way. terraform init installs modules as part of initialization, so claiming get is the only option is wrong.

**The concept.** terraform init is responsible for installing everything a configuration depends on: backend setup, provider plugins, and child modules. Module installation happens only during init (or the older terraform get).

**Why this is correct.** A newly referenced module does not exist in .terraform/modules yet, and plan refuses to run until it is installed. terraform init performs that installation. apply and validate never fetch modules (c, d), and while terraform get can install modules, it is not the sole mechanism (a).

**How to reason it out**

1. Add the module block with its source and any version constraint.
2. Run terraform init so Terraform resolves and downloads the module into .terraform/modules.
3. Run terraform plan, which can now load the installed module code.
4. Repeat init whenever a module source or version constraint changes.

> **Exam tip:** Every time you add or change a module block, run terraform init before plan.

</details>

📖 Learn this topic: [Terraform Modules: Sourcing, Using, and Versioning Explained](https://www.savemycert.com/revision/terraform-associate/terraform-modules-sourcing-versioning/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 17

*Terraform state management*

**A developer runs terraform init in a new configuration directory that contains no backend block at all. Where will Terraform store the state for this working directory?** Choose one.

- **a.** In the .terraform.lock.hcl file alongside the provider checksums
- **b.** In HCP Terraform, which Terraform uses automatically whenever no backend is declared
- **c.** In memory only, so the state is discarded when the command finishes
- **d.** In a terraform.tfstate file on the local disk, using the default local backend

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ .terraform.lock.hcl is the dependency lock file that records provider versions and checksums. It never contains resource state.
- **b** ❌ HCP Terraform (the cloud or remote backend) is only used when it is explicitly configured with a cloud block or backend block. It is never selected automatically.
- **c** ❌ Terraform always persists state between runs. Without persisted state it could not map configuration to real resources on the next plan or apply.
- **d** ✅ When no backend is configured, Terraform uses the local backend, which writes state to a terraform.tfstate file in the working directory.

**The concept.** Terraform must persist state somewhere, and the component responsible for storing and retrieving state is the backend. If a configuration declares no backend, Terraform falls back to the built-in local backend.

**Why this is correct.** The local backend is the default. It stores state as a JSON file named terraform.tfstate in the working directory (and keeps a terraform.tfstate.backup of the previous version). HCP Terraform and remote backends are only used when explicitly configured, state is never memory-only, and the dependency lock file is unrelated to state.

**How to reason it out**

1. Run terraform init in a directory with no backend or cloud block.
2. Terraform initializes the default local backend.
3. After the first apply, inspect the directory and find terraform.tfstate holding the resource records.

> **Exam tip:** No backend block means the local backend: state lives in terraform.tfstate on local disk.

</details>

📖 Learn this topic: [Terraform State: Backends, Locking, Remote State, and Drift](https://www.savemycert.com/revision/terraform-associate/terraform-state-backends-locking-drift/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 18

*Terraform state management*

**Why does Terraform automatically lock the state during operations that can write to it, such as terraform apply?** Choose one.

- **a.** To stop other team members from reading outputs while an apply is running
- **b.** To prevent two operations from writing state at the same time, which could corrupt the state or lose updates
- **c.** To throttle requests to the provider API so cloud rate limits are not exceeded
- **d.** To encrypt the state file while sensitive values are being written to it

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Locking guards against concurrent writes, not reads. Reading outputs from state is not what the lock is designed to prevent.
- **b** ✅ Locking makes state writes mutually exclusive. If two applies ran concurrently against the same state, their writes could interleave and corrupt the file or silently overwrite each other's changes.
- **c** ❌ Provider API concurrency is controlled by options like -parallelism, not by state locking. The lock protects the state file, not the cloud APIs.
- **d** ❌ Locking has nothing to do with encryption. Encryption at rest is a property of the storage service behind the backend, not of the lock.

**The concept.** State locking is Terraform's protection against concurrent modification of the same state. Whenever an operation could write state, Terraform acquires a lock first and releases it when the operation completes.

**Why this is correct.** Two simultaneous writers are the classic way to corrupt a shared file: partial writes and lost updates. The lock serializes write operations so only one plan or apply can modify state at a time. The distractors describe encryption, read access, and API throttling, none of which is the purpose of the lock.

**How to reason it out**

1. Engineer A starts terraform apply, and Terraform acquires the state lock.
2. Engineer B starts an apply against the same state and is blocked with a lock error instead of writing concurrently.
3. Engineer A's apply finishes, the lock is released, and Engineer B can retry safely.

> **Exam tip:** State locking exists to serialize writes so concurrent operations cannot corrupt the shared state.

</details>

📖 Learn this topic: [Terraform State: Backends, Locking, Remote State, and Drift](https://www.savemycert.com/revision/terraform-associate/terraform-state-backends-locking-drift/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 19

*Maintain infrastructure with Terraform*

**An engineer wants to see a list of every resource address currently tracked in the Terraform state for a workspace. Which command should they run?** Choose one.

- **a.** terraform resources
- **b.** terraform state list
- **c.** terraform output
- **d.** terraform state show

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ terraform resources is not a real Terraform subcommand; there is no such command in the CLI.
- **b** ✅ terraform state list prints the address of every resource tracked in the current state, one per line, which is exactly what is needed here.
- **c** ❌ terraform output prints the root module's output values, not the resources tracked in state.
- **d** ❌ terraform state show requires a single resource address as an argument and prints that one resource's attributes; it does not list all resources.

**The concept.** Terraform provides a family of terraform state subcommands for inspecting and manipulating state. The simplest inspection command is terraform state list, which enumerates every resource address recorded in state.

**Why this is correct.** terraform state list is the purpose-built command for enumerating tracked resources. It reads the current state (local or remote) and prints one resource address per line, such as aws_instance.web or module.vpc.aws_subnet.private[0]. terraform state show goes one level deeper for a single address, while terraform output only covers output values, and terraform resources does not exist.

**How to reason it out**

1. Run terraform state list to print every resource address tracked in the workspace state.
2. Optionally pass a filter address, for example terraform state list module.vpc, to narrow the listing to one module.
3. Use terraform state show ADDRESS afterwards to inspect the full attributes of any single resource from the list.

> **Exam tip:** terraform state list enumerates all tracked resource addresses; terraform state show inspects one of them in detail.

</details>

📖 Learn this topic: [Terraform Import, State Inspection, and Debug Logging](https://www.savemycert.com/revision/terraform-associate/terraform-import-state-inspection-debugging/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 20

*HCP Terraform*

**A developer wants to connect an existing Terraform configuration to HCP Terraform so that state is stored remotely and runs execute on HashiCorp's managed platform. Which configuration change accomplishes this?** Choose one.

- **a.** Set the environment variable TF_REMOTE=true before running terraform apply
- **b.** Add a backend "s3" block pointing at an HCP Terraform bucket
- **c.** Add a cloud {} block inside the terraform block specifying the organization and workspace, then run terraform init
- **d.** Add a provider "hcp" block with the workspace name

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ There is no TF_REMOTE environment variable in Terraform. Connecting to HCP Terraform requires explicit configuration in the terraform block, not an environment toggle.
- **b** ❌ The s3 backend stores state in Amazon S3, not in HCP Terraform. HCP Terraform is not addressed as an S3 bucket, and an s3 backend gives you no remote execution.
- **c** ✅ The cloud {} block is the current way to integrate the Terraform CLI with HCP Terraform. It names the organization and workspace, and terraform init connects the working directory to that workspace for remote state and remote runs.
- **d** ❌ Provider blocks configure infrastructure providers, not where Terraform stores state or executes runs. The HCP provider manages HashiCorp Cloud Platform resources; it does not connect the CLI to HCP Terraform workspaces.

**The concept.** The Terraform CLI integrates with HCP Terraform through the cloud {} block nested inside the terraform block. This block identifies the target organization and workspace (or workspace tags), and after terraform init the working directory uses HCP Terraform for remote state storage and remote run execution. The older backend "remote" block does the same job and is still supported, but cloud {} is the current recommended syntax.

**Why this is correct.** Adding a cloud {} block with the organization and workspace, then re-running terraform init, is exactly how a configuration is attached to HCP Terraform. Init detects the block, prompts to migrate any existing local state, and from then on plans and applies are remote operations. The s3 backend targets AWS storage, TF_REMOTE does not exist, and provider blocks have nothing to do with state or execution location.

**How to reason it out**

1. Add a cloud {} block inside the terraform block with the organization name and a workspaces setting.
2. Authenticate the CLI with terraform login (or a stored API token).
3. Run terraform init; Terraform offers to migrate existing local state into the HCP Terraform workspace.
4. Subsequent terraform plan and terraform apply commands execute remotely with output streamed to your terminal.

> **Exam tip:** Use a cloud {} block plus terraform init to connect a configuration to HCP Terraform for remote state and remote runs.

</details>

📖 Learn this topic: [HCP Terraform: Workspaces, Collaboration, and Governance](https://www.savemycert.com/revision/terraform-associate/hcp-terraform-workspaces-collaboration-governance/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

[← Back to the Terraform 004 study guide](README.md)
