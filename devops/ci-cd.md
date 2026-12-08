<div align="center">

# 🍕 CI/CD: The Automated Pizza Shop

### From an idea to a customer, without doing everything by hand.

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-22c55e?style=flat-square)
![Topic](https://img.shields.io/badge/Topic-DevOps-8B5CF6?style=flat-square)
![Reading Time](https://img.shields.io/badge/Reading%20Time-8%20mins-0078D4?style=flat-square)

*What does making a pizza have to do with delivering software?
More than you might think.*

</div>

---

## 🍕 Welcome to Cloud Pizza!

Congratulations! You've just opened your very own pizza shop.

Business is going brilliantly. Everyone loves your pizzas,
orders are coming in and you've hired three chefs.

There's just one problem...

Every pizza needs to be:

1. Prepared.
2. Cooked.
3. Checked.
4. Packaged.
5. Delivered.

And you're responsible for making sure every single step happens.

```mermaid
flowchart LR
    A["📝 Order"] --> B["🍕 Prepare"]
    B --> C["🔥 Cook"]
    C --> D["🔍 Check"]
    D --> E["📦 Package"]
    E --> F["🚚 Deliver"]

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#FEF3C7,color:#92400E
    style C fill:#FEE2E2,color:#991B1B
    style D fill:#E0E7FF,color:#3730A3
    style E fill:#F3E8FF,color:#6B21A8
    style F fill:#DCFCE7,color:#166534
```

At first, this is manageable.

But what happens when you start receiving hundreds
of orders every day?

You forget things. Pizzas get burnt. Orders arrive late.
Customers become unhappy.

There must be a better way...

> [!TIP]
> Whenever humans repeat the same jobs over and over again,
> there's often an opportunity for automation.

---

## 🤖 Enter automation

You decide to build an automated pizza production line.

Instead of telling everyone what to do at every step,
you create a system that follows instructions automatically.

The system knows how to prepare, cook, check, package
and deliver pizzas.

You can now spend more time improving your pizzas
and less time worrying about how they are delivered.

This is the basic idea behind **CI/CD**.

In the world of computers, instead of delivering pizzas,
we're delivering software.

| 🍕 Pizza shop | 💻 Software development |
|---|---|
| Pizza recipe | Computer code |
| Chef | Developer |
| Cooking the pizza | Building the software |
| Checking the pizza | Testing the software |
| Pizza box | Software package |
| Delivery driver | Deployment process |
| Hungry customer | Application user |

Different worlds. Same basic idea.

---

## 🧩 Breaking down CI/CD

CI/CD is actually made up of two ideas.

```mermaid
flowchart TD
    A["🚀 CI/CD"]
    A --> B["CI - Continuous Integration"]
    A --> C["CD - Continuous Delivery"]
    A --> D["CD - Continuous Deployment"]

    B --> E["Check everything works together"]
    C --> F["Keep everything ready to release"]
    D --> G["Automatically release changes"]

    style A fill:#0078D4,color:#fff
    style B fill:#DBEAFE,color:#1E40AF
    style C fill:#F3E8FF,color:#6B21A8
    style D fill:#DCFCE7,color:#166534
```

Those names might sound complicated.

Let's break them down using our pizza shop.

---

## 🧑‍🍳 Chapter 1: Continuous Integration

### Getting everyone to work together

You've hired three brilliant chefs.

| Chef | Responsibility |
|---|---|
| 🧑‍🍳 Chef 1 | Making the dough |
| 🧑‍🍳 Chef 2 | Making the sauce |
| 🧑‍🍳 Chef 3 | Choosing the toppings |

Each chef is constantly trying to improve their part
of the pizza.

One day, Chef 1 creates a new dough.

Chef 2 invents a spicy tomato sauce.

Chef 3 introduces a new cheese.

Individually, everything tastes amazing.

But when you put everything together...

**Disaster!**

The new dough doesn't cook properly with the new toppings.

The chefs had tested their own ingredients, but nobody
had checked whether everything worked together.

### How do we fix this?

Every time a chef changes something, we combine the
ingredients and check the finished pizza.

```mermaid
flowchart TD
    A["🍞 New Dough"] --> D["🍕 Combine Ingredients"]
    B["🍅 New Sauce"] --> D
    C["🧀 New Cheese"] --> D

    D --> E{"Does everything work together?"}
    E -->|Yes| F["✅ Pizza Approved"]
    E -->|No| G["❌ Fix the Problem"]
    G --> D

    style D fill:#DBEAFE,color:#1E40AF
    style E fill:#FEF3C7,color:#92400E
    style F fill:#DCFCE7,color:#166534
    style G fill:#FEE2E2,color:#991B1B
```

This is **Continuous Integration**, or CI.

In software development, developers regularly bring
their changes together and automatically check that
everything still works.

Instead of discovering problems weeks later,
we try to discover them as soon as possible.

> [!NOTE]
> Integration simply means bringing separate things together.
> Continuous Integration means doing this regularly,
> with automated checks to catch problems early.

### 🧠 Think about it

Would you rather discover that your pizza tastes terrible
before or after delivering it to 100 customers?

That's why Continuous Integration matters.

---

## 📦 Chapter 2: Continuous Delivery

### Ready whenever you are

Our pizza has now been:

- Prepared.
- Cooked.
- Checked.
- Approved.
- Packaged.

It's sitting in its box, ready to go.

However, the delivery driver needs permission
before leaving the shop.

```mermaid
flowchart TD
    A["🍕 Prepare Pizza"] --> B["🔍 Check Pizza"]
    B --> C["📦 Pizza Ready"]
    C --> D{"Permission to deliver?"}
    D -->|Yes| E["🚚 Deliver to Customer"]
    D -->|Not Yet| F["⏳ Wait for Permission"]
    F --> D

    style C fill:#DBEAFE,color:#1E40AF
    style D fill:#FEF3C7,color:#92400E
    style E fill:#DCFCE7,color:#166534
```

This is **Continuous Delivery**.

The software is automatically checked and prepared
so that it is always ready to be released.

A person can then decide when the final release
should happen.

> [!TIP]
> Think of Continuous Delivery as having a pizza
> ready in its box whenever you're ready to send it.

---

## 🚚 Chapter 3: Continuous Deployment

### Taking automation one step further

Your pizza shop is becoming incredibly successful.

You decide that nobody needs to give the delivery
driver permission anymore.

If a pizza passes every required check,
it is automatically delivered.

```mermaid
flowchart TD
    A["🍕 Prepare Pizza"] --> B{"Passed All Checks?"}
    B -->|Yes| C["📦 Package Pizza"]
    C --> D["🚚 Automatically Deliver"]
    D --> E["😋 Happy Customer"]
    B -->|No| F["❌ Stop and Fix"]

    style B fill:#FEF3C7,color:#92400E
    style D fill:#DBEAFE,color:#1E40AF
    style E fill:#DCFCE7,color:#166534
    style F fill:#FEE2E2,color:#991B1B
```

This is **Continuous Deployment**.

When a software change passes all the required checks,
it is automatically deployed to the live system.

No manual release approval is needed.

### ⚔️ Delivery vs Deployment

| | Continuous Delivery | Continuous Deployment |
|---|---|---|
| Pizza prepared | ✅ | ✅ |
| Pizza checked | ✅ | ✅ |
| Pizza packaged | ✅ | ✅ |
| Ready for delivery | ✅ | ✅ |
| Manual release decision | 👤 | ❌ |
| Automatically delivered | ❌ | ✅ |

The difference is small but important.

**Continuous Delivery:** Ready to go.

**Continuous Deployment:** Goes automatically.

---

## 🏭 What is a pipeline?

Imagine installing a conveyor belt inside your pizza shop.

The pizza travels along the belt, stopping at different
stations.

Each station has a particular job.

```mermaid
flowchart LR
    A["🍞 Station 1<br/>Prepare"]
    A --> B["🔥 Station 2<br/>Cook"]
    B --> C["🔍 Station 3<br/>Check"]
    C --> D["📦 Station 4<br/>Package"]
    D --> E["🚚 Station 5<br/>Deliver"]

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#FEF3C7,color:#92400E
    style C fill:#E0E7FF,color:#3730A3
    style D fill:#F3E8FF,color:#6B21A8
    style E fill:#DCFCE7,color:#166534
```

In computing, we call this a **pipeline**.

A pipeline is a collection of instructions that
a computer follows automatically.

Each part of the pipeline performs a particular job.

These jobs might include:

| Station | What happens? |
|---|---|
| 📝 Build | Prepare the software so it can run. |
| 🧪 Test | Check that everything works correctly. |
| 🔐 Security Check | Look for potential security problems. |
| 📦 Package | Prepare the software for delivery. |
| 🚀 Deploy | Put the software somewhere it can run. |

Not every pipeline looks the same.

Engineers decide which jobs their pipeline needs
and the order in which they should happen.

---

## 🚨 Oh no! Something went wrong...

A pizza has reached the checking station.

But something isn't quite right.

The pizza is burnt!

Should the conveyor belt continue and deliver
the pizza anyway?

Of course not.

```mermaid
flowchart TD
    A["🍕 Cook Pizza"] --> B{"Is the Pizza Good?"}
    B -->|Yes| C["📦 Package"]
    C --> D["🚚 Deliver"]
    B -->|No| E["🛑 Stop the Pipeline"]
    E --> F["🧑‍🍳 Chef Fixes Problem"]
    F --> A

    style B fill:#FEF3C7,color:#92400E
    style D fill:#DCFCE7,color:#166534
    style E fill:#FEE2E2,color:#991B1B
```

Software pipelines work in a similar way.

If an important check fails, the pipeline can stop
before the broken software reaches its users.

The developer can investigate the problem,
fix it and try again.

> [!IMPORTANT]
> A failed pipeline isn't necessarily a bad thing.
>
> It might have just prevented a broken application
> from reaching thousands of people.

---

## 💻 Leaving the pizza shop

We've learned how CI/CD works using pizzas.

But what does it actually look like with computers?

Imagine you've created an online football shirt shop.

You want to add a new button that allows customers
to choose their favourite football team.

```mermaid
flowchart TD
    A["🧑‍💻 Developer adds a new button"]
    A --> B["📚 Saves changes to GitHub"]

    subgraph CI["Continuous Integration"]
        B --> C["🏗️ Build the website"]
        C --> D["🧪 Test the website"]
        D --> E{"Did the tests pass?"}
    end

    E -->|No| F["❌ Fix the problem"]
    F --> A

    subgraph CD["Continuous Deployment"]
        E -->|Yes| G["📦 Package the website"]
        G --> H["🚀 Deploy the website"]
    end

    H --> I["🎉 Customers see the new button"]

    style A fill:#DBEAFE,color:#1E40AF
    style E fill:#FEF3C7,color:#92400E
    style F fill:#FEE2E2,color:#991B1B
    style I fill:#DCFCE7,color:#166534
```

The developer doesn't need to manually perform
every step.

The pipeline follows the instructions it has
been given.

Customers can now use the new button!

---

## 📚 Where are the instructions kept?

Imagine all the chefs have access to a shared
recipe book.

Whenever someone improves a recipe, they write
down their changes.

Everyone can see:

- What changed.
- Who changed it.
- When it changed.
- What the previous recipe looked like.

Developers use something called **Git** to keep
track of changes to their code.

GitHub is a service where developers can store
and share that code.

A place where code and its history are stored
is called a **repository**.

You're actually reading a GitHub repository right now!

> [!NOTE]
> Git keeps track of the changes.
>
> GitHub provides a place to store and share them.
>
> GitHub Actions can automatically perform jobs
> when those changes happen.

---

## ⚙️ What does a real pipeline look like?

Let's take a tiny look behind the scenes.

Here is a simple GitHub Actions pipeline.

```yaml
name: My First Pipeline

on:
  push:

jobs:
  say-hello:
    runs-on: ubuntu-latest

    steps:
      - name: Say hello
        run: echo "Hello, Cloud Uncomplicated!"

      - name: Finish
        run: echo "Pipeline completed!"
```

Don't worry if this looks unfamiliar.

We're simply telling GitHub:

| Instruction | What it means |
|---|---|
| `name` | Give our pipeline a name. |
| `on: push` | Run when changes are pushed to GitHub. |
| `jobs` | The jobs we want the computer to perform. |
| `runs-on` | The type of computer that performs the job. |
| `steps` | The individual instructions. |
| `run` | The command the computer should perform. |

Our pipeline simply prints two messages.

It doesn't deploy anything yet, but it demonstrates
the same basic idea used by much bigger pipelines.

A computer automatically follows our instructions.

### 🧑‍🔬 Try it yourself

If you have your own GitHub repository, create this file:

`.github/workflows/hello.yaml`

Paste the example above into it and save the change
to GitHub.

Then open the **Actions** tab in your repository.

You've just created your first pipeline!

---

## 🧰 Meet the automation tools

Different companies provide different tools to help
engineers create and run pipelines.

Think of them as different manufacturers of
our pizza conveyor belt.

| Tool | What does it do? |
|---|---|
| GitHub Actions | Automates jobs through GitHub. |
| Azure Pipelines | Microsoft's tool for automating jobs. |
| Jenkins | Helps automate software development tasks. |
| GitLab CI/CD | Automates jobs through GitLab. |

They look different and have different features,
but their basic purpose is similar.

---

## 🌍 Life before and after CI/CD

| Without CI/CD 😫 | With CI/CD 😎 |
|---|---|
| Perform checks by hand. | Run checks automatically. |
| Repeat the same jobs. | Reuse written instructions. |
| Easier to forget a step. | Follow a consistent process. |
| Problems may be discovered late. | Catch many problems earlier. |
| Updates can require more manual work. | Updates can require less manual work. |
| More time delivering changes. | More time improving software. |

CI/CD doesn't magically make software perfect.

But it helps make delivering software more
consistent, reliable and predictable.

---

## 🤔 Can automation get things wrong?

Absolutely!

Imagine programming your pizza conveyor belt
to cook every pizza for two hours.

Every pizza would probably be burnt.

The machine hasn't necessarily broken.

It's just following bad instructions.

Computers work the same way.

If we give a pipeline incorrect instructions
or forget important checks, things can still go wrong.

> [!WARNING]
> Automation doesn't replace the need to think.
> It follows the instructions we give it.
>
> Good instructions and good checks matter.

---

## 🎮 Knowledge check

Think you've understood CI/CD?

Try answering these questions before revealing
the answers.

### Question 1

Three developers make different changes to a website.

What helps check that their changes work together?

<details>
<summary>🔍 Reveal answer</summary>

**Continuous Integration (CI).**

It brings changes together regularly and uses automated
checks to discover problems.

</details>

### Question 2

A pizza is cooked, checked and packaged,
but needs permission before being delivered.

Which type of CD does this represent?

<details>
<summary>🔍 Reveal answer</summary>

**Continuous Delivery.**

Everything is ready, but someone can decide when
the release happens.

</details>

### Question 3

A new website update automatically reaches customers
after passing every required check.

What is this called?

<details>
<summary>🔍 Reveal answer</summary>

**Continuous Deployment.**

The update is automatically deployed without needing
a manual release approval.

</details>

### Question 4

An important test fails inside a pipeline.

Should we continue deploying the application?

<details>
<summary>🔍 Reveal answer</summary>

**Normally, no!**

The pipeline should stop so the problem can be
investigated and fixed.

</details>

### Question 5

Does a successful pipeline guarantee that the
application has no problems?

<details>
<summary>🔍 Reveal answer</summary>

**No!**

A pipeline can only perform the checks it has
been instructed to perform.

Some problems may still be missed.

</details>

---

## 📖 Your new vocabulary

Look how many technical words you've learned
just by running a pizza shop!

| Word | Simple explanation |
|---|---|
| Code | Instructions that tell a computer what to do. |
| Software | Programs that run on computers. |
| Developer | Someone who creates or changes software. |
| Automation | Getting a computer to perform jobs for you. |
| Repository | A place where code and its history are stored. |
| Integration | Bringing separate things together. |
| Pipeline | A collection of automated jobs. |
| Build | Preparing software so it can run. |
| Test | Checking that something works correctly. |
| Deployment | Putting software somewhere it can run. |
| Release | Making software or features available to users. |
| CI | Regularly combining and checking changes. |
| Continuous Delivery | Keeping software ready to release. |
| Continuous Deployment | Automatically deploying changes that pass the required checks. |

---

## 🧠 The simplest way to remember it

```mermaid
flowchart TD
    A["🍕 Make the Pizza"]
    A --> B["🔍 CI - Check Everything Works"]
    B --> C["📦 Continuous Delivery - Ready to Go"]
    C --> D["🚚 Continuous Deployment - Goes Automatically"]
    D --> E["😋 Happy Customer"]

    style A fill:#FEF3C7,color:#92400E
    style B fill:#DBEAFE,color:#1E40AF
    style C fill:#F3E8FF,color:#6B21A8
    style D fill:#E0E7FF,color:#3730A3
    style E fill:#DCFCE7,color:#166534
```

> Continuous Integration checks the pizza.
>
> Continuous Delivery keeps the pizza ready to deliver.
>
> Continuous Deployment automatically delivers the pizza.
>
> The pipeline is the production line that makes
> everything happen.

---

<div align="center">

## 🎉 Congratulations!

You've just learned how CI/CD works.

No complicated textbooks.

No previous experience.

Just a pizza shop and a little curiosity.

🍕 ➡️ 💻 ➡️ 🚀

**Big technology. Small words.**

[☁️ Back to the learning library](../README.md)

</div>
