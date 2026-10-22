# Terraform 004 Sample Questions with Answers

20 worked practice questions for the **HashiCorp Certified: Terraform Associate (004) (Terraform 004)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [Terraform 004 practice questions](https://www.savemycert.com/practice/terraform-associate/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide) on SaveMyCert.

## Question 1

*Infrastructure as Code (IaC) with Terraform*

**A new team member asks what "Infrastructure as Code" means in practice. Which description is most accurate?** Choose one.

- **a.** Following a version-controlled runbook so each engineer performs the same console steps in the same order
- **b.** Describing infrastructure in machine-readable files that a tool applies and that are kept in version control
- **c.** Keeping version-controlled diagrams that document each network, server and DNS record in the infrastructure
- **d.** Writing the application code that runs on servers and deploying it through an automated CI/CD pipeline

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Versioning the instructions does not make the work code. A human still clicks through the console, so nothing is executed from the definition.
- **b** ✅ IaC means the infrastructure is defined in executable definition files: a tool such as Terraform applies them, and because they are text they can be versioned and reviewed.
- **c** ❌ Diagrams are documentation. No tool can execute them to create or change the infrastructure they describe.
- **d** ❌ That is application delivery. IaC describes the infrastructure itself (networks, VMs, DNS), not the application code deployed onto it.

**The concept.** Infrastructure as Code (IaC) is the practice of managing infrastructure through machine-readable definition files that a tool executes, instead of manual processes or interactive consoles.

**Why this is correct.** The defining property of IaC is that the infrastructure lives in files a tool can execute: Terraform reads HCL configuration and creates, updates or destroys real resources to match it. Because the files are plain text they also gain everything source code has: history, review and repeatable runs. The tempting distractors also mention version control, but a versioned runbook is still a manual process and versioned diagrams are not executable, so neither is code that provisions anything.

**How to reason it out**

1. Ask whether a tool executes the definition to build the infrastructure; that is the core of IaC.
2. Notice that version control alone is not enough: runbooks and diagrams can be versioned too.
3. Separate infrastructure from application code: deploying apps is CI/CD, not IaC.

> **Exam tip:** IaC = infrastructure defined in files a tool executes, not instructions or pictures for humans.

</details>

📖 Learn this topic: [Infrastructure as Code with Terraform: Concepts and Multi-Cloud Workflows](https://www.savemycert.com/revision/terraform-associate/terraform-infrastructure-as-code-concepts/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 2

*Infrastructure as Code (IaC) with Terraform*

**Your team manages its network with Terraform. An auditor asks what changed in the network layout three months ago and who reviewed and approved that change. Which source answers both questions most directly?** Choose one.

- **a.** The Git history and merged pull requests for the network configuration files in the repository
- **b.** A terraform plan run against the network today, which lists the changes made since it was first built
- **c.** The Terraform state file, which holds the network configuration as it stood after each earlier apply
- **d.** The cloud provider's API audit log, which records each call that Terraform made against the network

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Because the network is defined as code in version control, each change is a commit with a diff, and the pull request records who reviewed and approved it.
- **b** ❌ plan compares the configuration with the current infrastructure. It shows pending differences, not the history of past changes or who approved them.
- **c** ❌ State records the current mapping of resources to real objects. It carries no reviewer or approval information, and a local state file keeps only the latest snapshot.
- **d** ❌ An API audit log shows which identity (often a pipeline role) made each call, but nothing about who reviewed or approved the change before it was applied.

**The concept.** Versioning is a core IaC advantage: infrastructure definitions live in version control, so every change carries a diff, an author and a review trail.

**Why this is correct.** The auditor wants two things: what changed and who approved it. Git commits give the exact diff and date, and the merged pull request shows the reviewer and approval. The provider's audit log is the tempting alternative because it does show what changed, but it records the caller (usually the CI identity), not the human approval. State and plan describe the present, not the history of approvals.

**How to reason it out**

1. List both requirements: the content of the change, and who approved it.
2. Check each source for the approval: only the pull request records a reviewer's sign-off.
3. Remember that state and plan describe current versus desired infrastructure, not history.

> **Exam tip:** Who changed what and who approved it lives in version control and pull requests, not in state or provider logs.

</details>

📖 Learn this topic: [Infrastructure as Code with Terraform: Concepts and Multi-Cloud Workflows](https://www.savemycert.com/revision/terraform-associate/terraform-infrastructure-as-code-concepts/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 3

*Terraform fundamentals*

**A configuration must depend on the AWS provider from the public Terraform Registry, held to the 5.x release line. Which block declares this?** Choose one.

- **a.** module "aws" { source = "hashicorp/aws", version = "~> 5.0", providers = { aws = aws } }
- **b.** provider "aws" { source = "hashicorp/aws", version = "~> 5.0" }
- **c.** terraform { required_providers { aws = { source = "hashicorp/aws", version = "~> 5.0" } } }
- **d.** terraform { required_version = "~> 5.0" provider "aws" { source = "hashicorp/aws" } }

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A module block calls a Terraform module. hashicorp/aws is a provider source address, so this neither declares nor installs the provider plugin.
- **b** ❌ A provider block configures a provider (region, credentials). Source belongs in required_providers, and the version argument in a provider block is deprecated in favour of required_providers.
- **c** ✅ Provider dependencies are declared in required_providers inside the terraform block: a local name (aws), a source address and a version constraint.
- **d** ❌ required_version constrains the Terraform CLI, not a provider, and a provider block cannot be nested inside the terraform block.

**The concept.** Provider requirements (local name, source address, version constraint) are declared in the required_providers block inside the terraform settings block.

**Why this is correct.** required_providers is where a configuration states which provider plugins it needs and where they come from: source = "hashicorp/aws" is the aws provider in the hashicorp namespace of the public registry, and version = "~> 5.0" allows any 5.x release. The tempting near-twin puts the same arguments in a provider block, but that block only supplies settings such as region; its version argument is deprecated. required_version looks similar but constrains the Terraform CLI itself, and a module block sources modules, not plugins.

**How to reason it out**

1. Find the terraform settings block and its required_providers map.
2. Give the provider a local name (aws) with source = "hashicorp/aws" and a version constraint.
3. Configure connection settings separately in provider "aws" {}, then run terraform init to install the plugin.

> **Exam tip:** required_providers declares which plugin and version; the provider block only says how to connect.

</details>

📖 Learn this topic: [Terraform Providers, Version Constraints, and State Basics](https://www.savemycert.com/revision/terraform-associate/terraform-providers-configuration-state/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 4

*Terraform fundamentals*

**After cloning a repository whose configuration uses the aws and random providers, a developer needs the provider plugins downloaded into the working directory. Which command does this?** Choose one.

- **a.** terraform get
- **b.** terraform providers
- **c.** terraform refresh
- **d.** terraform init

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ terraform get downloads and updates modules referenced by module blocks. It does not install provider plugins.
- **b** ❌ terraform providers prints the provider requirement tree for the configuration. On its own it installs nothing.
- **c** ❌ refresh updates state from real infrastructure and needs providers already installed; it never downloads plugins.
- **d** ✅ init reads the provider requirements, downloads the selected plugins into .terraform/providers and records them in the dependency lock file.

**The concept.** terraform init is the command that installs provider plugins for a working directory; no other workflow command downloads them.

**Why this is correct.** init resolves each required provider against the registry (or the versions already recorded in .terraform.lock.hcl), downloads the plugins into .terraform/providers and verifies their checksums. terraform get is the tempting near-twin, but it only fetches modules. terraform providers just reports requirements, and refresh, plan and apply all expect an initialized directory and stop with a message telling you to run init.

**How to reason it out**

1. Recognise the situation: a fresh clone has no .terraform directory.
2. Recall which command installs providers: init (get handles modules only).
3. Run terraform init before any plan, apply or refresh.

> **Exam tip:** Providers are installed by terraform init, into .terraform/providers; terraform get fetches modules only.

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

**A new engineer clones a Terraform repository, changes into the configuration directory, and runs terraform plan. The command fails, reporting that the required provider plugins are not installed and the state backend is not set up. Which command should the engineer run first?** Choose one.

- **a.** terraform init
- **b.** terraform get
- **c.** terraform refresh
- **d.** terraform validate

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ init prepares the working directory: it configures the backend, downloads the provider plugins the configuration requires, and installs any modules. It must be run before plan in a freshly cloned directory.
- **b** ❌ get downloads the modules declared in the configuration, but it never installs provider plugins or configures the backend, so plan would still fail.
- **c** ❌ refresh updates state to match real infrastructure. It cannot run without an initialized backend and providers, and it is not part of first-time setup.
- **d** ❌ validate checks configuration syntax and consistency, but it needs provider schemas from an initialized working directory, so it would fail with a similar error here.

**The concept.** terraform init is the mandatory first step in any new or freshly cloned Terraform working directory. It initializes the backend, installs the required provider plugins into the .terraform directory, downloads modules, and creates or verifies the dependency lock file.

**Why this is correct.** Both symptoms in the error - an uninitialized backend and missing provider plugins - are exactly what terraform init fixes. validate and refresh depend on an initialized working directory, and terraform get fetches modules only, so none of them can substitute for init. Once init completes, terraform plan can load providers, read state through the backend and produce an execution plan.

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

**You run terraform apply with no arguments in an initialized working directory, from an interactive terminal. What does Terraform do before it changes any infrastructure?** Choose one.

- **a.** It refreshes state and starts applying, printing each change as it goes
- **b.** It executes the plan produced by the most recent terraform plan run
- **c.** It asks for approval solely when the plan destroys or replaces a resource
- **d.** It computes a new plan, displays it, and waits for the word yes

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Apply does refresh as part of planning, but it does not start executing straight away: it shows the whole plan first and waits for approval.
- **b** ❌ Terraform does not remember earlier plan runs. Only a saved plan file passed as an argument is executed as-is; a bare apply always computes a fresh plan.
- **c** ❌ The approval prompt is not conditional on destructive actions. A bare apply asks for approval for any plan that contains changes, including pure additions.
- **d** ✅ Correct. A bare apply runs the same planning step as terraform plan, prints the proposed actions, and pauses until you type the literal word yes.

**The concept.** terraform apply is the execution step of the core workflow. Run without a saved plan file or -auto-approve, it generates a fresh execution plan, prints it, and requires interactive approval before performing any action.

**Why this is correct.** The approval prompt is the built-in safety gate: the person who approves sees the exact actions in the same session that will execute them, and nothing changes until yes is entered. The tempting misconceptions are that apply reuses an earlier terraform plan run (it does not - only a saved plan file passed as an argument is executed directly), that it asks only for destructive plans (it asks for any change), or that it begins executing while it prints (it plans fully first).

**How to reason it out**

1. Recognise the invocation: no saved plan file and no -auto-approve.
2. Apply therefore plans from scratch, exactly as terraform plan would.
3. It prints the plan and stops at the approval prompt.
4. Only the literal word yes lets it proceed; anything else cancels with no changes.

> **Exam tip:** A bare terraform apply always plans first, shows the plan, and waits for an explicit yes - for any change, not only deletions.

</details>

📖 Learn this topic: [terraform apply, destroy, and fmt: executing and maintaining changes](https://www.savemycert.com/revision/terraform-associate/terraform-apply-destroy-fmt/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 9

*Core Terraform workflow*

**A developer wants a pre-commit check that catches a misspelled resource argument and a reference to an undeclared variable. The check must run in seconds and must not need cloud credentials or access to state. Which command fits?** Choose one.

- **a.** terraform fmt -check
- **b.** terraform console
- **c.** terraform plan -refresh=false
- **d.** terraform validate

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ fmt -check only reports files that are not in canonical style. A misspelled argument or an undeclared variable reference is perfectly formattable, so it passes.
- **b** ❌ console evaluates expressions interactively against the configuration and state; it is not a check of the whole configuration and it loads state, breaking the no-state requirement.
- **c** ❌ Skipping refresh avoids reading real resources, but plan still configures the providers and reads state through the backend, so it needs credentials and state access - and it is slower.
- **d** ✅ validate checks syntax and internal consistency against the provider schemas - unknown argument names and undeclared references are exactly what it reports - and it makes no remote calls, so no credentials or state are needed.

**The concept.** terraform validate is a static check of the configuration in the working directory. It verifies syntax and internal consistency - valid block structure, known argument names, resolvable references and matching types - using the provider schemas installed by init, and it never contacts a remote service.

**Why this is correct.** Both errors in the scenario are configuration-consistency problems, which is precisely validate's scope, and the constraints (fast, no credentials, no state) rule out plan, which configures providers and reads state even with -refresh=false. fmt -check is the tempting near-twin because it is also a fast CI gate, but it checks style only; console evaluates single expressions against state rather than checking the configuration.

**How to reason it out**

1. Identify the kind of error: a misspelled argument and an undeclared reference are consistency errors, not style or infrastructure errors.
2. Apply the constraints: no credentials and no state access rule out plan and console.
3. Separate style from correctness: fmt checks layout, validate checks correctness.
4. Choose terraform validate (after init has installed the provider schemas).

> **Exam tip:** validate = offline correctness check (names, references, types); fmt = style; plan = needs providers and state.

</details>

📖 Learn this topic: [Terraform init, validate, and plan: the core workflow explained](https://www.savemycert.com/revision/terraform-associate/terraform-core-workflow-init-plan-apply/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 10

*Terraform configuration*

**What is the core difference between a resource block and a data block in a Terraform configuration?** Choose one.

- **a.** A resource block records its attributes in state; a data block keeps its query results out of state.
- **b.** A resource block creates and manages an object; a data block only reads an existing object.
- **c.** A resource block works with cloud providers only; a data block works with any kind of provider.
- **d.** A resource block is evaluated only during apply; a data block is evaluated only during plan.

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Data source results are also recorded in state so other expressions can reference them; the difference is that Terraform does not manage the underlying object.
- **b** ✅ Correct. Terraform owns the lifecycle of a resource (create, update, destroy), while a data source is a read-only lookup of something managed elsewhere or published by the provider.
- **c** ❌ Providers of every kind (random, tls, local, cloud platforms) can offer both resource types and data sources; the block type is not tied to the provider category.
- **d** ❌ Both block types take part in plan and apply. Data sources are usually read during plan, but Terraform defers the read to apply when the data source depends on values not yet known.

**The concept.** Resources declare infrastructure objects Terraform owns through their whole lifecycle. Data sources fetch information about objects that already exist so the configuration can use it without managing those objects.

**Why this is correct.** A resource block makes Terraform create the object on the first apply and update or destroy it on later runs. A data block performs a read-only query and never changes real infrastructure. The other statements describe tempting but wrong mechanics: data sources are read during plan or apply as needed, their results are stored in state, and both block types are available from providers of any kind.

**How to reason it out**

1. Ask whether Terraform should own the object's lifecycle: if yes, it is a resource.
2. If the object already exists and only its attributes are needed, it is a data source.
3. Remember that both appear in state, and both are offered by providers of every kind.

> **Exam tip:** resource = create and manage; data = read-only lookup of something Terraform does not manage.

</details>

📖 Learn this topic: [Terraform Resources, Data Sources, Variables, and Outputs](https://www.savemycert.com/revision/terraform-associate/terraform-resources-variables-outputs/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 11

*Terraform configuration*

**A configuration declares data "aws_ami" "ubuntu" { ... } to look up an image. Which expression passes that image's id to the ami argument of an aws_instance resource?** Choose one.

- **a.** aws_ami.ubuntu.id
- **b.** data.ubuntu.id
- **c.** data.aws_ami.ubuntu.id
- **d.** data.aws_ami["ubuntu"].id

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Without the data. prefix this addresses a managed resource of type aws_ami named ubuntu, which the configuration does not declare.
- **b** ❌ The data source type is part of the address. Omitting aws_ami leaves Terraform unable to resolve the reference.
- **c** ✅ Correct. Data sources are addressed as data.TYPE.NAME, followed by the attribute, here id.
- **d** ❌ The name label is a plain address segment, not a map key. Bracket indexing applies to instances created with count or for_each, not to the block's name.

**The concept.** Every data source is addressed as data.TYPE.NAME.ATTRIBUTE, while a managed resource is addressed as TYPE.NAME.ATTRIBUTE with no prefix.

**Why this is correct.** The block is a data source, so its address starts with data., followed by the type label aws_ami and the name label ubuntu, then the attribute id. Dropping the prefix points at a non-existent managed resource, dropping the type breaks the address, and treating the name as a bracketed key confuses the name label with instance keys from for_each.

**How to reason it out**

1. Identify the block type: data, so the address needs the data. prefix.
2. Append both labels in order: type aws_ami, then name ubuntu.
3. Append the attribute: .id.

> **Exam tip:** Managed resources: TYPE.NAME.attr. Data sources: data.TYPE.NAME.attr.

</details>

📖 Learn this topic: [Terraform Resources, Data Sources, Variables, and Outputs](https://www.savemycert.com/revision/terraform-associate/terraform-resources-variables-outputs/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 12

*Terraform configuration*

**Which expression sets instance_type to "m5.large" when var.environment is "prod" and to "t3.micro" for every other environment?** Choose one.

- **a.** instance_type = var.environment == "prod" : "m5.large" ? "t3.micro"
- **b.** instance_type = var.environment = "prod" ? "m5.large" : "t3.micro"
- **c.** instance_type = var.environment != "prod" ? "m5.large" : "t3.micro"
- **d.** instance_type = var.environment == "prod" ? "m5.large" : "t3.micro"

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ The : and ? are swapped. The condition is followed by ? and the true value, then : and the false value.
- **b** ❌ A single = is not a comparison operator in HCL; equality is tested with ==, so this expression is a syntax error.
- **c** ❌ Valid syntax, but the comparison is inverted: prod gets t3.micro and every other environment gets m5.large.
- **d** ✅ Correct. The condition uses ==, then ? with the value for true, then : with the value for false.

**The concept.** Terraform's conditional expression is condition ? true_val : false_val. The condition must be a boolean expression (comparisons use == and !=), and both result values must convert to a common type.

**Why this is correct.** Only the expression with == followed by ? "m5.large" : "t3.micro" both parses and returns the right value for each case. A single = is not a comparison in HCL, swapping ? and : breaks the grammar, and != is valid syntax that returns the two values the wrong way round.

**How to reason it out**

1. Write the boolean test with a comparison operator: var.environment == "prod".
2. Put ? and the value wanted when the test is true.
3. Put : and the value wanted when the test is false, keeping both values the same type.

> **Exam tip:** condition ? value_if_true : value_if_false, with == for equality.

</details>

📖 Learn this topic: [Terraform Expressions, Functions, Dependencies, and Sensitive Data](https://www.savemycert.com/revision/terraform-associate/terraform-expressions-functions-dependencies-vault/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 13

*Terraform configuration*

**An aws_subnet resource sets vpc_id = aws_vpc.main.id, and the configuration contains no depends_on arguments. Which statement describes how Terraform orders the creation of the two resources?** Choose one.

- **a.** VPC first, then subnet: the reference gives the subnet an implicit dependency.
- **b.** Both in parallel: the provider retries the subnet until the VPC ID exists.
- **c.** Both in parallel: Terraform orders resources by depends_on, which is absent.
- **d.** VPC first, then subnet: Terraform creates resources in the order of the file.

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. Any expression that refers to another resource adds an edge to the dependency graph, so the VPC is created before the subnet (and destroyed after it).
- **b** ❌ Terraform does not rely on provider retries for ordering. It waits for the VPC because the subnet's argument needs the VPC's id value.
- **c** ❌ depends_on is only for dependencies Terraform cannot see in an expression. A direct attribute reference is already visible in the graph.
- **d** ❌ The order is right but the reason is wrong. Terraform ignores the order of blocks in files; ordering comes only from the dependency graph.

**The concept.** Referencing one resource's attribute from another resource creates an implicit dependency in Terraform's graph, which controls the order of create and destroy operations.

**Why this is correct.** The subnet's vpc_id argument needs aws_vpc.main.id, so Terraform must create the VPC first. This implicit dependency is the preferred way to express ordering. The tempting near-twin gets the order right for the wrong reason: block order in .tf files has no effect, and Terraform runs independent resources in parallel regardless of where they are written.

**How to reason it out**

1. Look for an expression in one resource that references another resource.
2. A reference means an edge in the dependency graph: the referenced object is created first and destroyed last.
3. Reserve depends_on for dependencies no expression reveals.

> **Exam tip:** A reference is a dependency: Terraform orders by the graph, never by file order.

</details>

📖 Learn this topic: [Terraform Resources, Data Sources, Variables, and Outputs](https://www.savemycert.com/revision/terraform-associate/terraform-resources-variables-outputs/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 14

*Terraform modules*

**A root configuration keeps module code in a modules/network directory beside its own .tf files and calls it with source = "modules/network". terraform init fails, reporting an invalid module source address. What change fixes the configuration?** Choose one.

- **a.** Change the source value to "./modules/network".
- **b.** Change the source value to "/modules/network".
- **c.** Move the directory to .terraform/modules/network.
- **d.** Run terraform get before running terraform init.

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. A local path source must begin with ./ or ../. With the prefix, Terraform loads the directory in place relative to the calling module.
- **b** ❌ A leading slash makes this an absolute filesystem path, which points at /modules/network at the root of the disk, not the directory beside the configuration.
- **c** ❌ .terraform/modules is the cache Terraform manages for installed remote modules. Moving code there does not change how the source string is parsed, and init can overwrite that cache.
- **d** ❌ terraform get runs the same module-installation step as init, so it fails on the same source string. The problem is the address, not the command.

**The concept.** Terraform decides how to obtain a module from the shape of the source string. Only strings that begin with ./ or ../ are treated as relative local paths; anything else is parsed as a remote address such as a registry module.

**Why this is correct.** Without the ./ prefix, modules/network does not match the local-path form, so Terraform tries to parse it as a remote address and fails. Adding ./ is the whole fix. A leading slash turns it into an absolute path to a different location, the .terraform/modules directory is a cache rather than a source location, and terraform get performs the same installation step and hits the same error.

**How to reason it out**

1. Read the source string and check whether it starts with ./ or ../.
2. Recognise that an unprefixed path is parsed as a remote address, not a folder.
3. Add the ./ prefix so the path resolves relative to the calling module.
4. Re-run terraform init, which now loads the directory in place.

> **Exam tip:** Local module sources must start with ./ or ../; without the prefix Terraform treats the string as a remote address.

</details>

📖 Learn this topic: [Terraform Modules: Sourcing, Using, and Versioning Explained](https://www.savemycert.com/revision/terraform-associate/terraform-modules-sourcing-versioning/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 15

*Terraform modules*

**A module block sets source = "terraform-aws-modules/vpc/aws". What do the three slash-separated parts of this address identify?** Choose one.

- **a.** The organization, cloud region and account that publish the module
- **b.** The parent folder, subfolder and directory name of a local module copy
- **c.** The registry namespace, module name and target provider of the module
- **d.** The GitHub owner, repository name and branch that hold the module

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Registry addresses carry no region or account. A module can be called from any region; the region comes from the provider configuration.
- **b** ❌ A local path must begin with ./ or ../. A string without that prefix is never read as a folder on disk.
- **c** ✅ Correct. Public registry addresses take the form NAMESPACE/NAME/PROVIDER: here namespace terraform-aws-modules, module vpc, provider aws.
- **d** ❌ This is not a Git address. GitHub sources use github.com/OWNER/REPO, and a branch would be selected with ?ref=, not a path segment.

**The concept.** A Terraform Registry module source has the form NAMESPACE/NAME/PROVIDER. A private registry or HCP Terraform adds a hostname in front: HOSTNAME/NAMESPACE/NAME/PROVIDER.

**Why this is correct.** terraform-aws-modules is the publishing namespace, vpc is the module name and aws is the main provider the module targets. Registry addresses describe neither cloud regions or accounts nor Git owners and branches, and a local folder would need a ./ or ../ prefix to be read from disk.

**How to reason it out**

1. Notice the address has three parts and no prefix such as ./, git:: or a URL scheme.
2. Match it to the public registry form NAMESPACE/NAME/PROVIDER.
3. Read off namespace terraform-aws-modules, name vpc, provider aws.

> **Exam tip:** Public registry module addresses are NAMESPACE/NAME/PROVIDER; a private registry prefixes a hostname.

</details>

📖 Learn this topic: [Terraform Modules: Sourcing, Using, and Versioning Explained](https://www.savemycert.com/revision/terraform-associate/terraform-modules-sourcing-versioning/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 16

*Terraform modules*

**You add a module block that calls a public registry module to a working directory that was initialized last week. Which command must you run before terraform plan can succeed?** Choose one.

- **a.** terraform validate
- **b.** terraform providers lock
- **c.** terraform init
- **d.** terraform refresh

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ validate checks the configuration but does not download anything; it also needs the module installed before it can check the call.
- **b** ❌ This command records provider checksums in .terraform.lock.hcl. It does not handle modules at all.
- **c** ✅ Correct. init installs the new module into .terraform/modules. Until it is installed, plan stops and reports that the module is not installed.
- **d** ❌ refresh updates state from real infrastructure. It does not install modules, and it needs an installed configuration to run.

**The concept.** Terraform installs module code during terraform init. Any new module block, or a change to an existing source or version, needs init to run again before plan or apply.

**Why this is correct.** Initialization from last week installed only the modules that existed then. The new call has no code in .terraform/modules, so plan refuses to run until init installs it. validate and refresh both depend on installed modules rather than installing them, and providers lock deals only with provider checksums.

**How to reason it out**

1. Note that the change is a newly added module block.
2. Remember that modules are installed only during initialization.
3. Run terraform init to download the module into .terraform/modules.
4. Run terraform plan, which can now load the module.

> **Exam tip:** Add or change a module block, then run terraform init before plan.

</details>

📖 Learn this topic: [Terraform Modules: Sourcing, Using, and Versioning Explained](https://www.savemycert.com/revision/terraform-associate/terraform-modules-sourcing-versioning/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 17

*Terraform state management*

**A developer built a configuration with no backend block, and the repository's .gitignore excludes *.tfstate files. A second engineer clones the repository, runs terraform init and terraform plan, and the plan proposes creating every resource that already exists. Why?** Choose one.

- **a.** The state is held in HCP Terraform, and the second engineer has not run terraform login
- **b.** The state is in .terraform.lock.hcl, which terraform init regenerated on the new clone
- **c.** The state is in .terraform/terraform.tfstate, which terraform init recreated empty
- **d.** The state is in a file on the original author's laptop, which the clone never received

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ HCP Terraform is used only when a cloud block (or remote backend) is configured. With no backend block nothing is sent to HCP Terraform, so logging in would change nothing.
- **b** ❌ The dependency lock file records provider versions and checksums only. It never contains resource state.
- **c** ❌ .terraform/terraform.tfstate caches backend settings (used when a remote backend is configured); it is not where the local backend keeps state. The local backend's state sits beside the .tf files as terraform.tfstate.
- **d** ✅ Correct. With no backend block Terraform uses the local backend, which writes terraform.tfstate into the working directory. That file was never committed, so the clone starts with empty state and plans to create everything.

**The concept.** With no backend or cloud block, Terraform uses the local backend. State is a terraform.tfstate file in the working directory on one machine, which is why local state cannot be shared across a team.

**Why this is correct.** The local backend keeps state only on the disk where Terraform ran. Because *.tfstate is ignored by Git, the second engineer's clone has no state, so Terraform believes nothing exists and plans to create every resource (which would collide with or duplicate the real objects). HCP Terraform is never used implicitly, and neither .terraform nor the lock file holds resource state.

**How to reason it out**

1. Notice that no backend or cloud block is configured, so the local backend is in effect.
2. Recall that the local backend writes terraform.tfstate into the working directory.
3. Note that the file is excluded from Git, so the clone has no state at all.
4. With empty state, every resource in the configuration looks new to Terraform.

> **Exam tip:** Local backend state lives in one working directory on one machine; a teammate's clone does not see it.

</details>

📖 Learn this topic: [Terraform State: Backends, Locking, Remote State, and Drift](https://www.savemycert.com/revision/terraform-associate/terraform-state-backends-locking-drift/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 18

*Terraform state management*

**Terraform takes a lock on the state before running terraform apply against a backend that supports it. Which problem does this lock prevent?** Choose one.

- **a.** Provider API calls going over the cloud platform's request limits
- **b.** Two runs writing the same state at once and leaving it corrupted
- **c.** Teammates reading the configuration's outputs while an apply runs
- **d.** Sensitive values being written to the state file without encryption

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ API throttling is handled by providers and by -parallelism, not by state locking.
- **b** ✅ Correct. The lock makes a second run that wants to write the same state wait or fail, so concurrent writes cannot interleave, lose updates or corrupt the file.
- **c** ❌ Reading state (for example terraform output or a terraform_remote_state lookup) is not what the lock is for; it guards against concurrent writers.
- **d** ❌ Locking has nothing to do with encryption. Encryption at rest is a property of the storage behind the backend (for example an encrypted bucket).

**The concept.** State locking: before any operation that could write state, Terraform acquires a lock from the backend and holds it until the operation finishes. Locking is automatic on backends that support it.

**Why this is correct.** If two applies wrote the same state at the same time, one could overwrite the other's records, leaving resources Terraform no longer tracks or a corrupted file. The lock serialises writers: a second run fails with a lock error (or waits, with -lock-timeout). It does not encrypt state, block readers or throttle API calls.

**How to reason it out**

1. Identify what an apply does to state: it writes it.
2. Ask what goes wrong if two writers act at once: interleaved writes and lost updates.
3. Match that risk to the lock, which admits one writer at a time.

> **Exam tip:** State locking stops concurrent writes to the same state; it is automatic on supporting backends.

</details>

📖 Learn this topic: [Terraform State: Backends, Locking, Remote State, and Drift](https://www.savemycert.com/revision/terraform-associate/terraform-state-backends-locking-drift/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 19

*Maintain infrastructure with Terraform*

**An engineer wants to see the address of every resource Terraform currently tracks in a workspace, without any attribute values. Which command prints exactly this?** Choose one.

- **a.** terraform output
- **b.** terraform state list
- **c.** terraform state show
- **d.** terraform show

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ terraform output prints the root module's output values, not the resources tracked in state.
- **b** ✅ terraform state list prints one resource address per line for everything recorded in state, and no attributes.
- **c** ❌ terraform state show needs a single resource address and prints that one resource's attributes; it does not enumerate resources.
- **d** ❌ terraform show renders the whole state with every attribute of every resource, far more than the addresses alone.

**The concept.** Terraform has several read-only state inspection commands that differ in scope: addresses only, one resource in detail, the whole state, or just outputs.

**Why this is correct.** terraform state list is the address-only view: it reads state through the configured backend and prints entries such as aws_instance.web or module.vpc.aws_subnet.private[0]. terraform show is the tempting near-twin, but it dumps every attribute of every resource. terraform state show zooms into one address, and terraform output only covers declared outputs.

**How to reason it out**

1. Identify what the engineer needs: addresses, not attribute values.
2. Match the scope: all resources, addresses only, points to terraform state list.
3. Rule out terraform show (whole state with attributes) and terraform state show (one resource).
4. Rule out terraform output, which reads output values rather than resources.

> **Exam tip:** Addresses only: terraform state list. One resource in detail: terraform state show ADDRESS. Everything: terraform show.

</details>

📖 Learn this topic: [Terraform Import, State Inspection, and Debug Logging](https://www.savemycert.com/revision/terraform-associate/terraform-import-state-inspection-debugging/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

## Question 20

*HCP Terraform*

**A developer wants an existing Terraform configuration to keep its state in an HCP Terraform workspace and run plans remotely, using HashiCorp's currently recommended integration. Which change achieves this?** Choose one.

- **a.** Add a backend "remote" block naming the organization and workspace, then run terraform apply directly
- **b.** Add a cloud block naming the organization and workspace, then run terraform apply directly
- **c.** Add a cloud block naming the organization and workspace, then run terraform init
- **d.** Add a backend "remote" block naming the organization and workspace, then run terraform init

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Wrong on both counts: the remote backend is the legacy integration that the cloud block replaced, and any backend or cloud block change needs terraform init before apply will run.
- **b** ❌ The block is right but the step is wrong: after adding or changing a cloud block the working directory must be re-initialized, so apply stops and asks for terraform init first.
- **c** ✅ Correct. The cloud block inside the terraform block is the recommended integration, and terraform init connects the directory to the workspace, offering to migrate existing local state.
- **d** ❌ The remote backend still works, but it is the legacy integration. The cloud block replaced it as the recommended method, so this breaks the stated constraint.

**The concept.** The Terraform CLI connects to HCP Terraform through a cloud block nested in the terraform block. It names the organization and the workspace (by name or tags). It replaced the older backend "remote" block as the recommended integration.

**Why this is correct.** Two choices are in play: which block (legacy backend "remote" or the cloud block) and which command comes next. The stem asks for the recommended integration, which is the cloud block. The block alone is not enough: adding or changing backend or cloud configuration requires terraform init, which connects the directory to the workspace and offers to migrate local state; running apply first stops with an initialization-required error.

**How to reason it out**

1. Pick the integration: the cloud block in the terraform block is recommended; backend "remote" is legacy.
2. Pick the next command: any change to backend or cloud settings needs terraform init.
3. terraform init connects the directory and offers to migrate existing local state.

> **Exam tip:** cloud block + terraform init is the recommended way to attach a configuration to HCP Terraform.

</details>

📖 Learn this topic: [HCP Terraform: Workspaces, Collaboration, and Governance](https://www.savemycert.com/revision/terraform-associate/hcp-terraform-workspaces-collaboration-governance/?utm_source=github&utm_medium=readme&utm_campaign=terraform-associate-study-guide)

---

[← Back to the Terraform 004 study guide](README.md)
