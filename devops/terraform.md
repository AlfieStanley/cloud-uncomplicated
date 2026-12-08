<div align="center">

# 🏗️ Terraform & Infrastructure as Code

### Build an entire world, one instruction at a time.

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-22c55e?style=flat-square)
![Topic](https://img.shields.io/badge/Topic-Infrastructure%20as%20Code-844FBA?style=flat-square)
![Reading Time](https://img.shields.io/badge/Reading%20Time-10%20mins-0078D4?style=flat-square)

*What does building a LEGO town have to do with cloud
engineering? More than you might think.*

</div>

---

## 🏘️ Welcome to Cloud Town!

Congratulations!

You've just become the mayor of your very own LEGO town.

It's your responsibility to build everything the town
needs to operate.

You start with:

- 🏠 Three houses.
- 🏫 A school.
- 🏥 A hospital.
- 🛣️ Roads connecting everything.
- 🚒 A fire station.

After hours of building, your town is finally complete.

```mermaid
flowchart TD
    A["🏘️ Cloud Town"]

    A --> B["🏠 Houses"]
    A --> C["🏫 School"]
    A --> D["🏥 Hospital"]
    A --> E["🛣️ Roads"]
    A --> F["🚒 Fire Station"]

    style A fill:#844FBA,color:#fff
    style B fill:#DBEAFE,color:#1E40AF
    style C fill:#FEF3C7,color:#92400E
    style D fill:#DCFCE7,color:#166534
    style E fill:#E0E7FF,color:#3730A3
    style F fill:#FEE2E2,color:#991B1B
```

Everything looks amazing.

But there's a problem...

Your friend wants an identical town.

Then another friend wants one.

Then another.

Are you really going to build every town by hand?

There must be a better way.

---

## 💡 What is infrastructure?

Before we solve our LEGO problem, let's learn
a new word.

**Infrastructure** means the things something
needs in order to work.

Your town needs roads, electricity and buildings.

A website also needs things to work:

| 🏘️ LEGO town | 💻 Computer world |
|---|---|
| Buildings | Servers that run applications |
| Storage cupboards | Databases that store information |
| Roads | Networks that connect computers |
| Security gates | Firewalls that control connections |
| Electricity | Computing resources that power applications |

All these things together are called infrastructure.

> [!NOTE]
> Infrastructure is the collection of things that
> allows technology to work.

---

## 📖 Chapter 1: Infrastructure as Code

### What if we wrote everything down?

Instead of building every LEGO town by hand,
you decide to create an instruction booklet.

Your booklet says:

1. Build three houses.
2. Build one school.
3. Build one hospital.
4. Connect the buildings with roads.
5. Add a fire station.

Now anyone following your booklet can build
a similar town.

```mermaid
flowchart TD
    A["📖 Building Instructions"]

    A --> B["🏘️ Town 1"]
    A --> C["🏘️ Town 2"]
    A --> D["🏘️ Town 3"]

    style A fill:#FEF3C7,color:#92400E
    style B fill:#DCFCE7,color:#166534
    style C fill:#DCFCE7,color:#166534
    style D fill:#DCFCE7,color:#166534
```

Computers can do something similar.

Instead of manually creating servers, databases
and networks, engineers write instructions
describing what they want.

These instructions can be saved, shared and reused.

This is called **Infrastructure as Code**, or **IaC**.

> [!TIP]
> Infrastructure as Code is like writing an
> instruction booklet for your computer infrastructure.

### 🧠 Think about it

If you needed to build 100 identical LEGO towns,
would you rather remember every step yourself
or follow a reusable instruction booklet?

That's why Infrastructure as Code matters.

---

## 🤖 Chapter 2: Meet Terraform

### Your very own building robot

Writing instructions is great.

But you still need someone to do the building.

Imagine you invent a robot that can:

- Read your instruction booklet.
- Build houses.
- Create roads.
- Make changes to existing buildings.
- Remove things you no longer need.

You call your robot **Terraform**.

```mermaid
flowchart TD
    A["📖 Your Instructions"]
    A --> B["🤖 Terraform"]

    B --> C["🏠 Servers"]
    B --> D["🗄️ Databases"]
    B --> E["🌐 Networks"]
    B --> F["🔥 Firewalls"]

    style A fill:#FEF3C7,color:#92400E
    style B fill:#844FBA,color:#fff
    style C fill:#DBEAFE,color:#1E40AF
    style D fill:#DCFCE7,color:#166534
    style E fill:#E0E7FF,color:#3730A3
    style F fill:#FEE2E2,color:#991B1B
```

Terraform is a tool that reads instructions
and manages real computer infrastructure.

It can work with companies such as:

- Microsoft Azure.
- Amazon Web Services (AWS).
- Google Cloud.

These companies provide computing equipment
and services that people can use over the internet.

Terraform communicates with them to create
the things described in your instructions.

> [!NOTE]
> Infrastructure as Code is the idea.
>
> Terraform is a tool that helps us put
> that idea into practice.

---

## 🎯 Chapter 3: Tell Terraform what you want

### The robot works out the steps

Imagine telling your robot:

"I want three houses and a school."

You don't need to explain how to place
every individual LEGO brick.

You describe what you want the finished
town to look like.

The robot works out how to build it.

This is known as a **declarative approach**.

| Step-by-step instructions | Declarative instructions |
|---|---|
| Pick up a brick. | I want a house. |
| Place the brick. | The house should be blue. |
| Add another brick. | The house should have two floors. |
| Continue building. | Terraform works out the necessary actions. |

Terraform generally works by comparing
what you have with what you have asked for.

```mermaid
flowchart LR
    A["🏘️ What Exists"]
    B["📖 What You Want"]

    A --> C["🤖 Terraform"]
    B --> C

    C --> D["📝 Work Out the Changes"]

    style C fill:#844FBA,color:#fff
    style D fill:#DCFCE7,color:#166534
```

The description of what you want is often
called your **desired state**.

---

## ⚙️ Chapter 4: The four magic commands

Terraform has several important commands.

A command is simply an instruction you
give to a computer.

Let's explore four of the most useful ones.

### 🧰 1. Terraform Init

```bash
terraform init
```

Before your robot starts building,
it needs to collect its tools.

It might need:

- Building equipment.
- Instruction booklets.
- Tools for working with different materials.

Terraform Init prepares Terraform and
downloads the necessary tools.

**Think: Get everything ready.**

### 🔍 2. Terraform Plan

```bash
terraform plan
```

Before changing your town, the robot
shows you what it intends to do.

Imagine it presents you with this plan:

| Action | Building |
|---|---|
| ➕ Create | Swimming pool |
| 🔄 Change | Make the school bigger |
| ➖ Remove | Old shed |

You can review everything before
allowing the robot to continue.

Terraform Plan shows you what Terraform
intends to create, change or remove.

It does not apply those infrastructure changes.

**Think: Show me what's going to happen.**

### 🚀 3. Terraform Apply

```bash
terraform apply
```

You're happy with the plan.

You give the robot permission to begin.

It builds the swimming pool, expands
the school and removes the old shed.

Terraform Apply carries out the
infrastructure changes.

**Think: Make it happen.**

### 💥 4. Terraform Destroy

```bash
terraform destroy
```

Imagine you no longer need your town.

You ask the robot to dismantle the
buildings it has been managing.

Terraform Destroy can remove the
infrastructure managed by a configuration.

**Think: Take it apart.**

> [!CAUTION]
> Terraform can delete real infrastructure.
>
> This could include databases containing
> important information.
>
> Always understand what will be removed
> before approving destructive changes.

---

## 🗺️ The Terraform journey

```mermaid
flowchart TD
    A["📖 Write Instructions"]
    A --> B["🧰 Terraform Init"]
    B --> C["🔍 Terraform Plan"]
    C --> D{"Happy with the changes?"}

    D -->|Yes| E["🚀 Terraform Apply"]
    D -->|No| F["✏️ Update Instructions"]

    F --> C
    E --> G["🎉 Infrastructure Updated"]

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#E0E7FF,color:#3730A3
    style C fill:#F3E8FF,color:#6B21A8
    style D fill:#FEF3C7,color:#92400E
    style E fill:#844FBA,color:#fff
    style G fill:#DCFCE7,color:#166534
```

Write it. Check it. Build it.

That's the basic Terraform workflow.

---

## 📒 Chapter 5: The robot's secret notebook

### Understanding Terraform State

Your town is becoming bigger every day.

Your robot has already built:

- Three houses.
- A school.
- A hospital.
- A swimming pool.

But how does it remember which buildings
it is responsible for?

Does it start from scratch every time?

Of course not!

Your robot keeps a notebook.

Inside the notebook, it records information
about the things it manages.

Terraform has a similar notebook called
**Terraform State**.

```mermaid
flowchart TD
    A["📖 Building Instructions"] --> B["🤖 Terraform"]
    C["📒 Terraform State"] <--> B
    B <--> D["🏘️ Real Infrastructure"]

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#844FBA,color:#fff
    style C fill:#FEF3C7,color:#92400E
    style D fill:#DCFCE7,color:#166534
```

These are three different things.

| Item | Purpose |
|---|---|
| 📖 Instructions | Describe what you want. |
| 📒 State | Records information about what Terraform manages. |
| 🏘️ Infrastructure | The things that actually exist. |

Terraform can check the real infrastructure
and use its state to work out what needs
to change.

### What if the notebook gets lost?

Imagine your robot forgets which buildings
it has already built.

It might become difficult to manage
the town correctly.

Terraform State is therefore extremely important.

> [!IMPORTANT]
> Terraform State should be stored securely.
>
> It can contain sensitive information and
> should not be uploaded to a public GitHub repository.

---

## ☁️ Chapter 6: Sharing the notebook

### Understanding remote state

Imagine hiring a second robot to help
look after your town.

If both robots keep separate notebooks,
they might accidentally make conflicting changes.

Instead, you give them one shared notebook.

```mermaid
flowchart TD
    A["🤖 Robot 1"] --> C["📒 Shared Notebook"]
    B["🤖 Robot 2"] --> C

    C --> D["🏘️ Cloud Town"]

    style C fill:#FEF3C7,color:#92400E
    style D fill:#DCFCE7,color:#166534
```

Engineering teams often store Terraform State
in a shared location.

This is called **remote state**.

For example, teams using Azure might store
their Terraform State in Azure Storage.

This allows authorised team members
to access the same state.

### 🔒 What is state locking?

Imagine two robots trying to update
the same notebook at the same time.

Things could become very confusing.

A lock allows one robot to make changes
whilst the other waits.

Terraform supports state locking when
using a suitable storage system.

This helps prevent multiple Terraform
operations from changing the same state
at the same time.

---

## 🚨 Chapter 7: Someone changed your town!

### Understanding infrastructure drift

You wake up one morning and discover
something unexpected.

Someone has painted your school red.

Your instruction booklet clearly says
the school should be blue.

```mermaid
flowchart TD
    A["📖 Instructions: Blue School"]
    B["🏫 Reality: Red School"]

    A --> C["🤖 Terraform Plan"]
    B --> C

    C --> D["⚠️ Difference Detected"]

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#FEE2E2,color:#991B1B
    style C fill:#844FBA,color:#fff
    style D fill:#FEF3C7,color:#92400E
```

This is called **infrastructure drift**.

Drift happens when real infrastructure
no longer matches what is described
in its configuration.

In the computer world, someone might:

- Manually change the size of a server.
- Change a firewall rule.
- Remove a database setting.

Terraform can often detect these differences
when you run another plan.

You can then decide whether to:

- Update the instructions to match the change.
- Restore the infrastructure to its intended state.

> [!TIP]
> When infrastructure is managed by Terraform,
> it is usually better to make changes through
> Terraform rather than manually.

This helps keep the instructions and
the real infrastructure consistent.

---

## 🌍 Chapter 8: Teaching your robot new languages

### Understanding providers

Your LEGO robot is brilliant at building
with LEGO bricks.

But what if you want it to build with
wood, metal or another type of building block?

It needs to learn how those materials work.

Terraform faces a similar challenge.

Microsoft Azure, AWS and Google Cloud
all work differently.

Terraform uses something called a
**provider** to communicate with them.

Think of providers as translators.

```mermaid
flowchart TD
    A["🤖 Terraform"]

    A --> B["🗣️ Azure Provider"]
    A --> C["🗣️ AWS Provider"]
    A --> D["🗣️ Google Provider"]

    B --> E["☁️ Microsoft Azure"]
    C --> F["☁️ Amazon Web Services"]
    D --> G["☁️ Google Cloud"]

    style A fill:#844FBA,color:#fff
    style E fill:#DBEAFE,color:#1E40AF
    style F fill:#FEF3C7,color:#92400E
    style G fill:#DCFCE7,color:#166534
```

| Provider | What it helps manage |
|---|---|
| AzureRM | Microsoft Azure infrastructure |
| AWS | Amazon Web Services infrastructure |
| Google | Google Cloud infrastructure |
| Kubernetes | Resources inside Kubernetes |
| GitHub | GitHub repositories and settings |

Terraform uses providers to understand
how to create and manage different things.

---

## 🧩 Chapter 9: Build once, reuse everywhere

### Understanding Terraform modules

You've created a fantastic LEGO house.

Everyone wants one.

But instead of writing the instructions
again and again, you create a separate
house-building booklet.

You can reuse it whenever you need
another house.

Terraform has something similar called
a **module**.

A module is a reusable collection of
Terraform instructions.

```mermaid
flowchart TD
    A["📖 House Building Module"]

    A --> B["🏠 Small House"]
    A --> C["🏡 Medium House"]
    A --> D["🏰 Large House"]

    style A fill:#844FBA,color:#fff
    style B fill:#DBEAFE,color:#1E40AF
    style C fill:#DCFCE7,color:#166534
    style D fill:#FEF3C7,color:#92400E
```

Instead of writing instructions for
every house, you reuse the same booklet
and provide different options.

### What are variables?

Imagine the house booklet lets you choose:

- The colour.
- The number of rooms.
- The number of floors.

These options are called **variables**.

Variables allow Terraform instructions
to be reused with different settings.

> [!NOTE]
> A module is the reusable instruction booklet.
>
> Variables are the options you can change.

---

## 🏘️ Chapter 10: Three towns, one instruction booklet

### Understanding environments

Your town is now incredibly popular.

Thousands of people live there.

You want to try building a new bridge,
but what happens if it collapses?

You don't want to experiment in the
town where everyone lives.

Instead, you create three separate towns.

| Town | Purpose |
|---|---|
| 🧪 Development | Try new ideas. |
| 🔍 Testing | Check that everything works. |
| 🌍 Production | The real town people use. |

In technology, these separate places
are called **environments**.

```mermaid
flowchart TD
    A["📖 Reusable Terraform Instructions"]

    A --> B["🧪 Development"]
    A --> C["🔍 Testing"]
    A --> D["🌍 Production"]

    B --> E["Small Website and Database"]
    C --> F["Test Website and Database"]
    D --> G["Live Website and Database"]

    style A fill:#844FBA,color:#fff
    style B fill:#DBEAFE,color:#1E40AF
    style C fill:#FEF3C7,color:#92400E
    style D fill:#DCFCE7,color:#166534
```

The instructions can be reused whilst
certain settings are changed.

Your development environment might
only need one small computer.

Production might need several powerful
computers because thousands of people
are using it.

Same instructions. Different settings.

---

## 💻 What does real Terraform look like?

We've spent a lot of time building
LEGO towns.

Let's see what happens with real computers.

Imagine you own an online sweet shop.

You need somewhere to store pictures
of all your sweets.

Microsoft Azure provides something
called a **storage account**.

Think of it as a digital storage cupboard.

Here's an example of Terraform instructions
that describe one:

```hcl
resource "azurerm_storage_account" "sweet_shop" {
  name                     = "sweetshopstorage123"
  resource_group_name      = "sweet-shop"
  location                 = "UK South"
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
```

Don't worry about memorising the code.

Let's translate it into normal language.

| Instruction | What we're telling Terraform |
|---|---|
| `resource` | I want Terraform to manage something. |
| `azurerm_storage_account` | I want an Azure storage account. |
| `name` | This is what it should be called. |
| `resource_group_name` | Put it in this group of resources. |
| `location` | Build it in this part of the world. |
| `account_tier` | Choose this type of storage. |
| `account_replication_type` | Store copies of the information in this way. |

Terraform reads these instructions and
communicates with Azure.

```mermaid
flowchart LR
    A["📖 Terraform Code"]
    A --> B["🤖 Terraform"]
    B --> C["☁️ Microsoft Azure"]
    C --> D["🗄️ Storage Account"]

    style B fill:#844FBA,color:#fff
    style C fill:#DBEAFE,color:#1E40AF
    style D fill:#DCFCE7,color:#166534
```

This is a small example of real
Infrastructure as Code.

It assumes Terraform has already been
connected to Azure, the resource group
exists and the storage account name
is available.

---

## 🧑‍🔬 Try it yourself

### Your first Terraform project

You don't need an Azure account or
expensive cloud infrastructure to
try Terraform.

Let's start by creating a simple
text file on your computer.

First, install Terraform:

[Download Terraform](https://developer.hashicorp.com/terraform/install)

Create a folder called:

`my-first-terraform-project`

Inside that folder, create a file called:

`main.tf`

Add the following instructions:

```hcl
resource "local_file" "hello" {
  filename = "hello.txt"
  content  = "Hello, Cloud Uncomplicated!"
}
```

Open a terminal.

A terminal is a place where you can
type instructions directly to your computer.

Navigate to your project folder and run:

```bash
terraform init
```

Then:

```bash
terraform plan
```

Look at what Terraform intends to create.

Finally:

```bash
terraform apply
```

When asked for approval, type:

```text
yes
```

Look inside your folder.

You should see a new file called:

`hello.txt`

Open it and you'll find:

```text
Hello, Cloud Uncomplicated!
```

🎉 You've just created your first resource
using Terraform!

### 🎯 Your next challenge

Change the content inside `main.tf` to:

```hcl
resource "local_file" "hello" {
  filename = "hello.txt"
  content  = "I am learning Infrastructure as Code!"
}
```

Run Terraform Plan again.

What does Terraform intend to change?

Apply the changes and look inside
your text file again.

When you've finished, you can remove
the managed file by running:

```bash
terraform destroy
```

> [!NOTE]
> This example creates a local text file rather
> than cloud infrastructure.
>
> The idea is exactly the same: describe what
> you want, review the plan and apply the changes.

---

## 🔗 How does Terraform work with CI/CD?

Remember the automated pizza shop from
our [CI/CD guide](ci-cd.md)?

What if we combined the pizza conveyor belt
with our LEGO-building robot?

We could automatically check our building
instructions whenever someone changes them.

```mermaid
flowchart TD
    A["🧑‍💻 Engineer Changes Instructions"]
    A --> B["📚 Save Changes to GitHub"]
    B --> C["🤖 Pipeline Starts"]
    C --> D["🔍 Terraform Plan"]
    D --> E{"Changes Approved?"}

    E -->|Yes| F["🚀 Terraform Apply"]
    E -->|No| G["✏️ Review Instructions"]

    G --> A
    F --> H["🎉 Infrastructure Updated"]

    style C fill:#DBEAFE,color:#1E40AF
    style D fill:#F3E8FF,color:#6B21A8
    style E fill:#FEF3C7,color:#92400E
    style F fill:#844FBA,color:#fff
    style H fill:#DCFCE7,color:#166534
```

CI/CD automates the process.

Terraform manages the infrastructure.

Together, they help engineers make
changes in a repeatable and controlled way.

---

## 🌍 Life before and after Infrastructure as Code

| Without IaC 😫 | With IaC 😎 |
|---|---|
| Build everything by hand. | Follow reusable instructions. |
| Remember how things were created. | Read the saved instructions. |
| Repeat the same work. | Reuse existing code. |
| Easier to forget settings. | Apply consistent configurations. |
| Changes can be difficult to track. | Keep a history of code changes. |
| Difficult to rebuild environments. | Easier to recreate infrastructure. |

Infrastructure as Code doesn't remove
every problem.

But it makes managing infrastructure
more consistent and repeatable.

---

## 🧰 Is Terraform the only building robot?

No!

Terraform is one of several tools
used for Infrastructure as Code.

| Tool | What does it do? |
|---|---|
| Terraform | Manages many different technology services. |
| OpenTofu | An open-source alternative to Terraform. |
| Bicep | Manages Microsoft Azure infrastructure. |
| CloudFormation | Manages AWS infrastructure. |
| Pulumi | Manages infrastructure using programming languages. |

Think of these as different building robots.

They work in different ways, but their
basic purpose is similar.

---

## 🤔 Can Terraform get things wrong?

Absolutely!

Imagine accidentally telling your robot
to remove the hospital instead of
an old garden shed.

The robot might follow your instructions
perfectly.

But the instructions were wrong.

Terraform works in a similar way.

Incorrect instructions can cause
serious problems.

> [!WARNING]
> Terraform is powerful, but it cannot
> automatically know whether every change
> is a good idea.
>
> Always review your plan and protect
> important infrastructure.

Automation doesn't replace the need
to think.

---

## 🎮 Knowledge check

Think you've mastered Infrastructure
as Code?

Let's find out!

### Question 1

You need to build ten identical towns.

Instead of building them manually,
you write reusable instructions.

What is this idea called?

<details>
<summary>🔍 Reveal answer</summary>

**Infrastructure as Code (IaC).**

It means managing infrastructure using
written instructions.

</details>

### Question 2

Which Terraform command shows you
what will change before you make
those changes?

<details>
<summary>🔍 Reveal answer</summary>

**Terraform Plan.**

It shows the infrastructure changes
Terraform intends to make.

</details>

### Question 3

What is the name of Terraform's
notebook that records information
about the infrastructure it manages?

<details>
<summary>🔍 Reveal answer</summary>

**Terraform State.**

It helps Terraform keep track of
the resources it manages.

</details>

### Question 4

Someone manually paints your blue
school red without updating the
instruction booklet.

What is this called?

<details>
<summary>🔍 Reveal answer</summary>

**Infrastructure drift.**

The real infrastructure no longer
matches the configuration.

</details>

### Question 5

You've created reusable instructions
for building a house.

What would Terraform call this?

<details>
<summary>🔍 Reveal answer</summary>

**A module.**

Modules allow engineers to reuse
collections of Terraform instructions.

</details>

### Question 6

What happens when you run:

`terraform apply`

<details>
<summary>🔍 Reveal answer</summary>

Terraform carries out the infrastructure
changes after any required approval.

Think of giving the robot permission
to start building.

</details>

### Question 7

Is Terraform the same thing as
Infrastructure as Code?

<details>
<summary>🔍 Reveal answer</summary>

**No!**

Infrastructure as Code is the idea
of managing infrastructure using code.

Terraform is a tool that helps us
do it.

</details>

---

## 📖 Your new vocabulary

Look how much you've learned just
by becoming the mayor of a LEGO town!

| Word | Simple explanation |
|---|---|
| Infrastructure | The things technology needs to work. |
| Infrastructure as Code | Managing infrastructure using written instructions. |
| Terraform | A tool that manages infrastructure. |
| Resource | Something Terraform can manage. |
| Desired State | What you want your infrastructure to look like. |
| Declarative | Describing what you want rather than every individual step. |
| Provider | A translator between Terraform and another system. |
| Module | A reusable instruction booklet. |
| Variable | A setting you can change. |
| Init | Prepare Terraform to work. |
| Plan | See what Terraform intends to change. |
| Apply | Carry out the changes. |
| Destroy | Remove managed infrastructure. |
| State | Terraform's notebook of managed resources. |
| Remote State | State stored in a shared or remote location. |
| State Locking | Prevent conflicting changes to state. |
| Drift | When reality no longer matches the instructions. |
| Environment | A separate place where technology runs. |

---

## 🧠 The simplest way to remember it

```mermaid
flowchart TD
    A["📖 IaC - The Instruction Booklet"]
    A --> B["🤖 Terraform - The Building Robot"]
    B --> C["🔍 Plan - Check the Changes"]
    C --> D["🚀 Apply - Build the Town"]
    D --> E["🏘️ Infrastructure - The Finished Town"]
    D --> F["📒 State - Keep Track of Everything"]

    style A fill:#FEF3C7,color:#92400E
    style B fill:#844FBA,color:#fff
    style C fill:#DBEAFE,color:#1E40AF
    style D fill:#E0E7FF,color:#3730A3
    style E fill:#DCFCE7,color:#166534
    style F fill:#FEF3C7,color:#92400E
```

> Infrastructure is the LEGO town.
>
> Infrastructure as Code is the instruction booklet.
>
> Terraform is the building robot.
>
> Terraform State is the robot's notebook.
>
> Modules are reusable instruction booklets.
>
> Providers help the robot speak different languages.

Write it once. Reuse it. Build with confidence.

---

<div align="center">

## 🎉 Congratulations, Mayor!

You've just learned the fundamentals
of Infrastructure as Code and Terraform.

No complicated textbooks.

No previous cloud experience.

Just a LEGO town, a building robot
and a little curiosity.

🧱 ➡️ 🤖 ➡️ ☁️

**Big technology. Small words.**

[☁️ Back to the learning library](../README.md)
&nbsp; | &nbsp;
[🍕 Explore CI/CD](ci-cd.md)

</div>
