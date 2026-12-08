<div align="center">

# ☁️ What Actually Is the Cloud?

### Spoiler: It's not floating in the sky.

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-22c55e?style=flat-square)
![Topic](https://img.shields.io/badge/Topic-Fundamentals-0078D4?style=flat-square)
![Reading Time](https://img.shields.io/badge/Reading%20Time-8%20mins-8B5CF6?style=flat-square)

*Where do websites live? Where do your photos go?
And what exactly is this thing everyone calls the cloud?*

</div>

---

## 🎮 Welcome to your next big adventure!

Imagine you've created an amazing online game.

Your friends love playing it.

Word starts spreading around your school,
and suddenly everyone wants to play.

There's just one problem...

Your game runs on the computer in your bedroom.

Whenever you:

- Turn your computer off.
- Lose your internet connection.
- Restart your computer.
- Run out of space.

Nobody can play your game!

```mermaid
flowchart TD
    A["🎮 Players"] --> B["🌐 Internet"]
    B --> C["💻 Bedroom Computer"]
    C --> D["🎮 Your Game"]

    style A fill:#DBEAFE,color:#1E40AF
    style C fill:#FEF3C7,color:#92400E
    style D fill:#DCFCE7,color:#166534
```

Your computer needs to stay switched on
24 hours a day.

Your electricity bill is growing.

Your internet connection is struggling.

And your parents aren't particularly impressed.

There must be a better way...

---

## 💻 Chapter 1: What is a server?

Before we solve our gaming problem,
let's learn an important word.

A **server** is a computer that provides
something to other computers.

It might provide:

- A website.
- An online game.
- Videos.
- Pictures.
- Information.

Think of a server as a shopkeeper.

You ask for something, and the shopkeeper
provides it.

```mermaid
flowchart LR
    A["🧑 Customer"] -->|Can I have some sweets?| B["🍬 Shopkeeper"]
    B -->|Here you go!| A

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#DCFCE7,color:#166534
```

Computers do something similar.

```mermaid
flowchart LR
    A["💻 Your Computer"] -->|Show me the website| B["🖥️ Server"]
    B -->|Here is the website| A

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#DCFCE7,color:#166534
```

Your computer asks for a website,
and a server sends back the information
needed to display it.

> [!NOTE]
> A server isn't necessarily a special type
> of computer.
>
> It's a computer performing a particular job:
> providing something to other computers.

Your bedroom computer is acting as a server
when it allows your friends to play your game.

---

## 🏢 Chapter 2: A building full of computers

Imagine you decide to buy more computers
to help run your game.

You buy one.

Then five.

Then twenty.

Eventually, your bedroom looks more like
a computer shop than a bedroom.

All those computers need:

- Electricity.
- Internet connections.
- Protection from overheating.
- Somewhere safe to live.
- People to repair them when they break.

Now imagine an enormous building designed
specifically to look after computers.

Inside are rows and rows of computers,
all connected together.

This building is called a **data centre**.

```mermaid
flowchart TD
    A["🏢 Data Centre"]

    A --> B["🖥️ Servers"]
    A --> C["⚡ Power Supplies"]
    A --> D["❄️ Cooling Systems"]
    A --> E["🌐 Internet Connections"]
    A --> F["🔐 Security"]

    style A fill:#0078D4,color:#fff
    style B fill:#DBEAFE,color:#1E40AF
    style C fill:#FEF3C7,color:#92400E
    style D fill:#E0E7FF,color:#3730A3
    style E fill:#DCFCE7,color:#166534
    style F fill:#FEE2E2,color:#991B1B
```

Data centres are real buildings in real places.

They contain physical computers, cables,
cooling equipment and other technology.

> [!TIP]
> The next time someone tells you their photos
> are stored in the cloud, remember that those
> photos are actually stored on physical equipment
> somewhere in the world.

---

## ☁️ Chapter 3: Enter the cloud

Imagine a company approaches you.

They tell you:

"We already have buildings full of powerful
computers. Why don't you use ours instead?"

You wouldn't need to:

- Buy your own computers.
- Fill your bedroom with equipment.
- Maintain the physical machines.
- Provide electricity and cooling yourself.

Instead, you could pay to use their computing
services whenever you need them.

This is the basic idea behind **cloud computing**.

```mermaid
flowchart TD
    A["🎮 Players"] --> B["🌐 Internet"]

    subgraph CLOUD["☁️ Cloud Provider"]
        C["🖥️ Server"]
        D["🎮 Your Game"]
        E["🗄️ Player Information"]

        C --> D
        D --> E
    end

    B --> C

    style C fill:#DBEAFE,color:#1E40AF
    style D fill:#DCFCE7,color:#166534
    style E fill:#F3E8FF,color:#6B21A8
```

Your game now runs on computers owned
and looked after by another company.

You can turn your bedroom computer off,
and your friends can still play.

Problem solved!

> [!IMPORTANT]
> The cloud isn't a magical place in the sky.
>
> It's a way of using computing services
> provided by computers elsewhere, usually
> accessed through a network or the internet.

---

## 🏠 Owning vs renting

Imagine you want somewhere to live.

You could buy a house, or you could rent one.

Both give you somewhere to live, but they
come with different responsibilities.

Computing works in a similar way.

| 🏠 Owning your computers | ☁️ Using the cloud |
|---|---|
| Buy your own equipment. | Use computing services provided by someone else. |
| Find somewhere to keep it. | The provider supplies the physical space. |
| Maintain the equipment. | The provider maintains the physical equipment. |
| Buy more when you need more. | Request additional resources when needed. |
| Pay for equipment upfront. | Often pay based on usage or reserved capacity. |

Neither approach is always better.

But the cloud can make it much easier
to get started without buying lots of equipment.

---

## 🌍 Chapter 4: Meet the cloud providers

There are companies that specialise in
providing cloud computing services.

We call them **cloud providers**.

Some well-known examples are:

| Cloud provider | Provided by |
|---|---|
| 🔵 Microsoft Azure | Microsoft |
| 🟠 Amazon Web Services (AWS) | Amazon |
| 🔴 Google Cloud | Google |
| 🟣 Oracle Cloud | Oracle |

Think of them as different companies
renting out computing equipment and services.

They all offer ways to:

- Run websites and applications.
- Store information.
- Connect computers.
- Protect information.
- Analyse data.
- Run artificial intelligence tools.

They provide similar types of services,
although their names, features and prices
can be different.

---

## 🧰 Chapter 5: What's actually inside the cloud?

Imagine walking into an enormous technology
supermarket.

Instead of buying food, you can choose
different computing services.

Need somewhere to run your game?

There's a service for that.

Need somewhere to store player information?

There's a service for that too.

```mermaid
flowchart TD
    A["☁️ Cloud Computing"]

    A --> B["🖥️ Compute"]
    A --> C["📦 Storage"]
    A --> D["🗄️ Databases"]
    A --> E["🌐 Networking"]
    A --> F["🔐 Security"]

    style A fill:#0078D4,color:#fff
    style B fill:#DBEAFE,color:#1E40AF
    style C fill:#FEF3C7,color:#92400E
    style D fill:#DCFCE7,color:#166534
    style E fill:#F3E8FF,color:#6B21A8
    style F fill:#FEE2E2,color:#991B1B
```

Let's explore some of the things
you can find inside.

| Service | What does it do? | Think of it as... |
|---|---|---|
| 🖥️ Compute | Runs programs and applications. | A worker performing jobs. |
| 📦 Storage | Keeps files, pictures and videos. | A storage cupboard. |
| 🗄️ Database | Stores information so it can be organised and found. | A filing cabinet. |
| 🌐 Networking | Connects computers together. | Roads connecting buildings. |
| 🔐 Security | Helps protect computers and information. | Locks and security guards. |

You choose the things your application needs.

You don't necessarily need everything.

---

## 🗺️ Chapter 6: Where does the cloud live?

Your game has become incredibly popular.

People are playing it from:

- 🇬🇧 The United Kingdom.
- 🇺🇸 America.
- 🇦🇺 Australia.

However, your game runs on a server
in the United Kingdom.

Players in Australia might experience
a longer delay because their information
has further to travel.

Imagine ordering a pizza from a restaurant
on the other side of the world.

It would take much longer to arrive than
a pizza from your local restaurant!

Cloud providers have data centres in
different parts of the world.

They organise their infrastructure into
geographical areas called **regions**.

```mermaid
flowchart TD
    A["☁️ Cloud Provider"]

    A --> B["🇬🇧 UK Region"]
    A --> C["🇺🇸 US Region"]
    A --> D["🇦🇺 Australian Region"]

    B --> E["🖥️ Game Server"]
    C --> F["🖥️ Game Server"]
    D --> G["🖥️ Game Server"]

    E --> H["🎮 UK Players"]
    F --> I["🎮 US Players"]
    G --> J["🎮 Australian Players"]

    style A fill:#0078D4,color:#fff
    style B fill:#DBEAFE,color:#1E40AF
    style C fill:#FEE2E2,color:#991B1B
    style D fill:#FEF3C7,color:#92400E
```

You could choose to run your game
in multiple regions.

Players could then connect to a server
closer to where they live.

This can reduce the time it takes
for information to travel.

That delay is called **latency**.

> [!NOTE]
> Deploying something in one cloud region
> doesn't automatically mean it exists
> in every other region.
>
> Engineers must decide where their applications
> and information should live.

---

## 🛡️ Chapter 7: What if a data centre breaks?

Imagine your town only has one supermarket.

One day, the supermarket loses electricity
and has to close.

Now nobody in the town can buy food.

But what if the town had three supermarkets
in different buildings?

If one supermarket closes, people could
still visit another.

Many cloud regions use a similar idea.

They contain separate groups of data centres
called **availability zones**.

These are designed to reduce the chance
that one problem affects everything.

```mermaid
flowchart TD
    subgraph REGION["☁️ Cloud Region"]
        A["🏢 Zone 1"]
        B["🏢 Zone 2"]
        C["🏢 Zone 3"]

        A --> D["🎮 Game Server"]
        B --> E["🎮 Game Server"]
        C --> F["🎮 Game Server"]
    end

    G["🎮 Players"] --> H["Traffic Controller"]

    H --> D
    H --> E
    H --> F

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#DCFCE7,color:#166534
    style C fill:#FEF3C7,color:#92400E
```

If your game is correctly designed to run
across multiple availability zones,
it may continue working even if one zone
experiences a problem.

This helps achieve something called
**high availability**.

High availability means designing things
so they remain usable as much as possible.

### 🧠 Think about it

Would you rather keep all your important
schoolwork in one place or have safe copies
in different places?

Keeping everything in one place can make
a single problem much more serious.

> [!IMPORTANT]
> Using the cloud doesn't automatically make
> your application highly available.
>
> You still need to design it to handle failures.

---

## 📈 Chapter 8: Your game is going viral!

On Monday, you have ten players.

On Tuesday, you have one hundred.

By Friday, ten thousand people want to play.

Your game needs more computing power!

Imagine a supermarket with one checkout.

When only a few people are shopping,
one checkout is enough.

When hundreds of people arrive,
the supermarket opens more checkouts.

When everyone goes home, it closes
the ones it no longer needs.

Cloud computing can work in a similar way.

This is called **scaling**.

### Scaling up

Imagine replacing a small checkout
with a much faster checkout.

In computing, this means giving a computer
more power, such as more memory or
processing capacity.

```mermaid
flowchart LR
    A["🖥️ Small Computer"]
    A --> B["🖥️ More Powerful Computer"]

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#DCFCE7,color:#166534
```

This is also called **vertical scaling**.

### Scaling out

Instead of replacing your checkout,
you open additional checkouts.

In computing, this means adding
more computers or running more copies
of your application.

```mermaid
flowchart LR
    A["🖥️ One Server"]

    A --> B["🖥️ Server 1"]
    A --> C["🖥️ Server 2"]
    A --> D["🖥️ Server 3"]

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#DCFCE7,color:#166534
    style C fill:#DCFCE7,color:#166534
    style D fill:#DCFCE7,color:#166534
```

This is also called **horizontal scaling**.

### What is autoscaling?

Imagine the supermarket automatically
opens more checkouts whenever the queues
become too long.

Nobody needs to manually count the customers.

The system responds automatically.

Cloud services can sometimes do this too.

We call it **autoscaling**.

> [!TIP]
> Scaling up means making something bigger.
>
> Scaling out means adding more of something.
>
> Autoscaling means adjusting capacity
> automatically based on configured rules.

---

## 💰 Chapter 9: Is the cloud free?

Unfortunately, no!

Imagine visiting an arcade.

Instead of buying every arcade machine,
you pay to use the machines you need.

Many cloud services work in a similar way.

You might pay for:

| What you use | Think of it as... |
|---|---|
| Computing power | Renting an arcade machine. |
| Storage space | Renting a storage locker. |
| Network traffic | Paying to transport something. |
| Additional services | Paying for extra help or equipment. |

Some services charge based on how much
you use them.

Others charge for keeping resources
available, even when nobody is using them.

The exact pricing depends on the service.

### 🚨 The forgotten computer

Imagine you rent an arcade machine
but forget to return it.

You might continue paying for it,
even though you're no longer playing.

Cloud computing can have the same problem.

A server you created for testing could
continue costing money long after
you've finished using it.

> [!WARNING]
> The cloud can make it very easy to create
> new resources.
>
> It can also make it very easy to spend money.
>
> Always understand what something costs
> before creating it.

---

## 🧑‍🍳 Chapter 10: How much responsibility do you want?

Imagine you want a pizza.

There are several ways you could get one.

You could:

- Make everything yourself.
- Buy a pizza base and add your own toppings.
- Order a fully cooked pizza.

Each option requires a different amount
of work from you.

Cloud computing offers similar choices.

### 🏗️ Infrastructure as a Service (IaaS)

Imagine renting a kitchen.

The kitchen already has electricity,
water and cooking equipment.

But you still need to prepare and cook
the pizza yourself.

With IaaS, a cloud provider supplies
computing infrastructure, such as servers.

You are responsible for managing things
like the software installed on them.

An example is an Azure Virtual Machine.

### 🍳 Platform as a Service (PaaS)

Imagine a kitchen where most of the
equipment and preparation are already
taken care of.

You bring your pizza recipe and
concentrate on making the pizza.

With PaaS, the cloud provider manages
more of the technology underneath
your application.

You can concentrate on building
and running your application.

An example is Azure App Service.

### 🍕 Software as a Service (SaaS)

Imagine ordering a pizza that's
already prepared and cooked.

You don't need to manage the kitchen
or cook anything.

You simply enjoy the finished product.

With SaaS, you use a ready-made
application over the internet.

Examples include Gmail and Microsoft 365.

```mermaid
flowchart TD
    A["☁️ Cloud Services"]

    A --> B["IaaS - Rent the Kitchen"]
    A --> C["PaaS - Use a Prepared Kitchen"]
    A --> D["SaaS - Order the Pizza"]

    B --> E["You manage more"]
    C --> F["You manage less"]
    D --> G["You use the finished software"]

    style A fill:#0078D4,color:#fff
    style B fill:#DBEAFE,color:#1E40AF
    style C fill:#FEF3C7,color:#92400E
    style D fill:#DCFCE7,color:#166534
```

### Who looks after what?

| Responsibility | IaaS | PaaS | SaaS |
|---|---|---|---|
| Physical computers | Provider | Provider | Provider |
| Operating system | You | Provider | Provider |
| Application software | You | You | Provider |
| Your information and access settings | Shared | Shared | Shared |

This is a simplified comparison.

The exact responsibilities depend
on the service you are using.

---

## 🔐 Chapter 11: Who keeps everything safe?

Imagine renting a hotel room.

The hotel is responsible for:

- Keeping the building secure.
- Maintaining the locks.
- Providing a safe environment.

But you're still responsible for:

- Not giving your room key to strangers.
- Locking your door.
- Looking after your belongings.

Cloud security works in a similar way.

The cloud provider looks after certain
parts of the technology.

You are responsible for using and
configuring your services safely.

This is called the **shared responsibility model**.

```mermaid
flowchart TD
    A["🔐 Cloud Security"]

    A --> B["☁️ Cloud Provider"]
    A --> C["🧑 Cloud Customer"]

    B --> D["Physical Infrastructure"]
    B --> E["Data Centre Security"]

    C --> F["User Permissions"]
    C --> G["Application and Data Protection"]

    style B fill:#DBEAFE,color:#1E40AF
    style C fill:#DCFCE7,color:#166534
```

> [!IMPORTANT]
> Just because something runs in the cloud
> doesn't mean it is automatically secure.
>
> Both the provider and the customer
> have responsibilities.

---

## 📱 You're probably already using the cloud

You might not realise it, but cloud computing
is part of everyday life.

| Everyday activity | How cloud computing can help |
|---|---|
| 📺 Watching Netflix | Delivering videos to your device. |
| 📸 Backing up photos | Keeping copies of your pictures. |
| 📧 Sending emails | Storing and delivering messages. |
| 🎮 Playing online games | Connecting players and running games. |
| 🎵 Listening to Spotify | Delivering music over the internet. |
| 📚 Using online documents | Storing and sharing your work. |

You don't need to be a cloud engineer
to use the cloud.

Millions of people use cloud-powered
services every day without thinking about
the computers behind them.

---

## 🧑‍🔬 Try it yourself

### Your first cloud investigation

You don't need to create a cloud account
or spend any money for this challenge.

Think about a photo stored on your phone.

Now imagine uploading that photo to
an online storage service such as
Google Drive or OneDrive.

What happens?

```mermaid
flowchart LR
    A["📱 Your Phone"]
    A -->|Upload photo| B["🌐 Internet"]
    B --> C["☁️ Online Storage"]
    C --> D["💻 Your Laptop"]

    style A fill:#DBEAFE,color:#1E40AF
    style C fill:#DCFCE7,color:#166534
    style D fill:#F3E8FF,color:#6B21A8
```

The photo travels from your phone
to computers providing the storage service.

You could then open that photo
from another device.

### 🎯 Your challenge

If you already use an online storage service:

1. Create a simple text file containing
   the words "Hello, Cloud Uncomplicated!"
2. Upload it to your online storage.
3. Open the service on another device.
4. Find and open your file.

You've just accessed information stored
using a cloud-powered service.

No servers to maintain.

No equipment to buy.

Just a service that you can access
through the internet.

---

## 🌍 Life before and after cloud computing

| Managing your own equipment 😫 | Using cloud services 😎 |
|---|---|
| Buy physical computers. | Request computing resources when needed. |
| Find space for equipment. | Use the provider's facilities. |
| Maintain physical equipment. | The provider handles physical maintenance. |
| Install additional equipment to grow. | Increase capacity where supported. |
| Build your own supporting systems. | Choose from existing cloud services. |
| Manage hardware failures yourself. | The provider manages the underlying hardware. |

The cloud doesn't remove every responsibility.

It changes which responsibilities
you need to manage yourself.

---

## 🤔 Is the cloud always the best choice?

Not necessarily.

Imagine you own a bicycle.

You could rent a bicycle every time
you want to go somewhere.

But if you use it every single day,
buying your own bicycle might make
more sense.

Cloud computing is similar.

Sometimes organisations prefer
to own and operate their own computers.

This is often called **on-premises**,
or **on-prem** for short.

Some organisations use a mixture
of their own computers and cloud services.

This is called a **hybrid cloud** approach.

```mermaid
flowchart TD
    A["Where should my technology run?"]

    A --> B["🏢 On-Premises"]
    A --> C["☁️ Cloud"]
    A --> D["🔗 Hybrid Cloud"]

    B --> E["Your Own Infrastructure"]
    C --> F["Provider Infrastructure"]
    D --> G["A Combination of Both"]

    style B fill:#DBEAFE,color:#1E40AF
    style C fill:#DCFCE7,color:#166534
    style D fill:#F3E8FF,color:#6B21A8
```

The right choice depends on things like:

- Cost.
- Security.
- Performance.
- How much control is needed.
- What the application needs to do.

The cloud is a useful option,
not the answer to every problem.

---

## 🎮 Knowledge check

Think you've understood the cloud?

Let's find out!

### Question 1

Where does information stored in
the cloud actually live?

<details>
<summary>🔍 Reveal answer</summary>

On physical computing equipment,
often located inside data centres.

It isn't floating somewhere in the sky!

</details>

### Question 2

What is a building filled with computers,
power supplies and cooling equipment called?

<details>
<summary>🔍 Reveal answer</summary>

**A data centre.**

It's a building designed to house
and look after computing equipment.

</details>

### Question 3

Your game is becoming popular.

Instead of making your existing server
more powerful, you add three more servers.

What is this called?

<details>
<summary>🔍 Reveal answer</summary>

**Horizontal scaling**, also known
as scaling out.

You're adding more capacity by
adding more resources.

</details>

### Question 4

What is the difference between a
region and an availability zone?

<details>
<summary>🔍 Reveal answer</summary>

A region is a geographical area where
a cloud provider operates infrastructure.

An availability zone is a separate
location or group of data centres
within a region, designed to reduce
the impact of failures.

Think of a region as a town and
availability zones as separate supermarkets.

</details>

### Question 5

Does using the cloud mean everything
is automatically secure?

<details>
<summary>🔍 Reveal answer</summary>

**No!**

Both the cloud provider and the
customer have security responsibilities.

This is called the shared
responsibility model.

</details>

### Question 6

You use a ready-made email application
without managing any of its servers.

Which type of cloud service is this?

<details>
<summary>🔍 Reveal answer</summary>

**Software as a Service (SaaS).**

You're using the finished software
rather than managing the technology
that runs it.

</details>

### Question 7

You create a cloud server but forget
about it for three months.

Could it still be costing you money?

<details>
<summary>🔍 Reveal answer</summary>

**Yes!**

Some cloud resources continue costing
money whilst they are allocated,
even when nobody is using them.

Always check how a service is billed.

</details>

---

## 📖 Your new vocabulary

Look how much you've learned
just by creating an online game!

| Word | Simple explanation |
|---|---|
| Cloud Computing | Using computing services provided over a network. |
| Server | A computer that provides something to other computers. |
| Data Centre | A building designed to house computing equipment. |
| Cloud Provider | A company that provides cloud services. |
| Compute | Computing power used to run programs. |
| Storage | Somewhere to keep digital files. |
| Database | Somewhere to store and organise information. |
| Network | A group of connected computers. |
| Region | A geographical area containing cloud infrastructure. |
| Availability Zone | A separate location within a region, designed to reduce the impact of failures. |
| Latency | The delay in information travelling or being returned. |
| Scaling | Increasing or decreasing computing capacity. |
| Vertical Scaling | Making an existing computer more or less powerful. |
| Horizontal Scaling | Adding or removing computing resources. |
| Autoscaling | Automatically adjusting computing capacity. |
| High Availability | Designing technology to remain available despite problems. |
| IaaS | Renting computing infrastructure. |
| PaaS | Using a managed platform to run your application. |
| SaaS | Using ready-made software. |
| On-Premises | Running technology on your own infrastructure. |
| Hybrid Cloud | Combining your own infrastructure with cloud services. |
| Shared Responsibility | Sharing responsibilities between the provider and customer. |

---

## 🧠 The simplest way to remember it

```mermaid
flowchart TD
    A["📱 Your Device"]
    A --> B["🌐 Internet"]
    B --> C["☁️ Cloud Provider"]

    C --> D["🖥️ Computers"]
    C --> E["📦 Storage"]
    C --> F["🗄️ Databases"]
    C --> G["🌐 Networks"]

    style A fill:#DBEAFE,color:#1E40AF
    style C fill:#0078D4,color:#fff
    style D fill:#DCFCE7,color:#166534
    style E fill:#FEF3C7,color:#92400E
    style F fill:#F3E8FF,color:#6B21A8
    style G fill:#E0E7FF,color:#3730A3
```

> The cloud is a way of using computing
> services without needing to own and
> maintain all the physical equipment yourself.
>
> Somewhere in the world, real computers
> are doing real work for you.
>
> No magic. Just technology.

---

<div align="center">

## 🎉 Congratulations, Cloud Explorer!

You've just discovered what the cloud
actually is.

You understand servers, data centres,
regions, scaling and much more.

No complicated textbooks.

No previous experience.

Just an online game and a little curiosity.

🎮 ➡️ 🖥️ ➡️ ☁️

**Big technology. Small words.**

[☁️ Back to the learning library](../README.md)

</div>
