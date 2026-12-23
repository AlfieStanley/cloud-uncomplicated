<div align="center">

# 🌐 What is a Network?

### Connecting the world, one computer at a time.

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-22c55e?style=flat-square)
![Topic](https://img.shields.io/badge/Topic-Networking-0078D4?style=flat-square)
![Reading Time](https://img.shields.io/badge/Reading%20Time-8%20mins-8B5CF6?style=flat-square)

*What do roads, houses and delivery vans have in common with computer networks?*

*Let's find out.*

</div>

---

## 🏘️ Welcome back to Cloud Town!

Congratulations!

You've just become the mayor of your very own town.

Your town has everything:

- 🏠 Houses.
- 🏫 A school.
- 🏥 A hospital.
- 🍕 A pizza shop.
- 🏨 A hotel.

There's just one problem...

**You forgot to build the roads!**

Nobody can travel between buildings.

The pizza shop can't deliver pizzas.

Students can't travel to school.

People can't visit their friends.

```mermaid
flowchart TD
    A["🏠 House"]
    B["🏫 School"]
    C["🏥 Hospital"]
    D["🍕 Pizza Shop"]

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#FEF3C7,color:#92400E
    style C fill:#DCFCE7,color:#166534
    style D fill:#FCE7F3,color:#9D174D
```

Every building exists, but nothing is connected.

Computers can have exactly the same problem.

Let's fix it!

---

## 🛣️ Chapter 1: Connecting the town

You decide to build roads.

Suddenly, everyone can travel between buildings.

Pizza deliveries can arrive.

Friends can visit each other.

Businesses can share supplies.

Your town is finally connected!

```mermaid
flowchart TD
    A["🏠 House"] --- E["🛣️ Connected Roads"]
    B["🏫 School"] --- E
    C["🏥 Hospital"] --- E
    D["🍕 Pizza Shop"] --- E

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#FEF3C7,color:#92400E
    style C fill:#DCFCE7,color:#166534
    style D fill:#FCE7F3,color:#9D174D
    style E fill:#E0E7FF,color:#3730A3
```

Computers need connections too.

Instead of travelling along roads, they send information through cables or wireless connections.

When devices are connected so they can communicate with each other, we call this a **network**.

| 🏘️ Cloud Town | 💻 Computer world |
|---|---|
| Buildings | Computers and other devices |
| Roads | Network connections |
| Vehicles | Information travelling between devices |
| House addresses | IP addresses |
| Road junctions | Network equipment |

> [!TIP]
> A network is simply a group of connected
> devices that can communicate with each other.

---

## 🏠 Chapter 2: You already have a network!

Take a look around your home.

You might have:

- 📱 A mobile phone.
- 💻 A laptop.
- 📺 A smart television.
- 🎮 A games console.
- 🖨️ A wireless printer.
- 🔊 A smart speaker.

Many of these devices might be connected to the same home network.

```mermaid
flowchart TD
    A["📡 Home Router"]

    A --- B["📱 Mobile Phone"]
    A --- C["💻 Laptop"]
    A --- D["📺 Smart TV"]
    A --- E["🎮 Games Console"]
    A --- F["🖨️ Printer"]

    style A fill:#0078D4,color:#fff
    style B fill:#DBEAFE,color:#1E40AF
    style C fill:#DCFCE7,color:#166534
    style D fill:#FEF3C7,color:#92400E
    style E fill:#F3E8FF,color:#6B21A8
    style F fill:#FCE7F3,color:#9D174D
```

Your laptop might send a document to your printer.

Your phone might send music to a smart speaker.

Your television might receive a video from the internet.

All these activities involve information travelling across networks.

You've probably been using computer networks your entire life without even realising it!

---

## 🔌 Chapter 3: How do computers connect?

Imagine building different types of roads in Cloud Town.

Some roads are made from concrete.

Others are railway tracks.

They provide different ways of travelling between places.

Computers also have different ways of connecting.

### 🔌 Wired connections

A wired connection uses a physical cable to connect devices.

A common networking technology is called **Ethernet**.

```mermaid
flowchart LR
    A["💻 Computer"]
    A ---|Ethernet Cable| B["📡 Network Equipment"]
    B ---|Ethernet Cable| C["🖥️ Another Computer"]

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#FEF3C7,color:#92400E
    style C fill:#DCFCE7,color:#166534
```

Wired connections are often reliable and provide consistent performance.

### 📶 Wireless connections

A wireless connection allows devices to communicate without connecting them directly using a cable.

Wi-Fi is a common example.

```mermaid
flowchart TD
    A["📡 Wi-Fi Access Point"]

    A -.-> B["📱 Phone"]
    A -.-> C["💻 Laptop"]
    A -.-> D["📺 Television"]

    style A fill:#0078D4,color:#fff
    style B fill:#DBEAFE,color:#1E40AF
    style C fill:#DCFCE7,color:#166534
    style D fill:#FEF3C7,color:#92400E
```

Wi-Fi uses radio waves to send information between devices.

| Wired | Wireless |
|---|---|
| Uses physical cables. | Uses wireless signals. |
| Often provides consistent performance. | Allows devices to move around. |
| Requires a cable connection. | Requires suitable wireless coverage. |

Both are ways of connecting devices to a network.

---

## 🏷️ Chapter 4: Every building needs an address

Imagine Cloud Pizza receives an order.

The customer says:

"Please deliver my pizza to my house."

There's a problem.

Which house?

The delivery driver needs an address!

Computers face a similar challenge.

When information is sent across a network, it needs to reach the correct destination.

Computers use something called an **IP address** to help identify where information should go.

For example:

```text
192.168.1.10
```

Don't worry about understanding all those numbers just yet.

Think of it as a house address for a device on a network.

```mermaid
flowchart LR
    A["💻 Laptop"]
    A -->|Send Information| B["🌐 Network"]
    B --> C["🖨️ Printer: 192.168.1.10"]

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#E0E7FF,color:#3730A3
    style C fill:#DCFCE7,color:#166534
```

Computers can use addresses to communicate with the correct devices.

> [!NOTE]
> An IP address is not necessarily permanent.
>
> A device's address can change, and some devices can have more than one address.

We'll explore IP addresses in more detail in a future adventure.

---

## 📦 Chapter 5: How does information travel?

Imagine you need to deliver an entire LEGO town to your friend.

The town is far too big to fit inside one delivery van.

Instead, you divide it into several smaller boxes.

Each box is sent to your friend's house.

When all the boxes arrive, your friend can put the LEGO town back together.

Computers do something similar.

Information travelling across a network is often carried in small pieces called **packets**.

Imagine sending a photograph to your friend.

```mermaid
flowchart TD
    A["📸 Photograph"]
    A --> B["📦 Packet 1"]
    A --> C["📦 Packet 2"]
    A --> D["📦 Packet 3"]

    B --> E["🌐 Network"]
    C --> E
    D --> E

    E --> F["📱 Friend's Device"]
    F --> G["📸 Photograph Reconstructed"]

    style A fill:#DBEAFE,color:#1E40AF
    style E fill:#FEF3C7,color:#92400E
    style G fill:#DCFCE7,color:#166534
```

The information is carried across the network in smaller pieces.

The receiving device can process the information and reconstruct the photograph.

> [!TIP]
> Think of a packet as a small delivery
> carrying part of a larger message.

Depending on how the computers communicate, missing information may need to be sent again.

---

## 🚦 Chapter 6: Who directs the traffic?

Cloud Town is growing.

You now have hundreds of roads and thousands of buildings.

Vehicles need to know which direction to travel.

You decide to introduce:

- Junctions.
- Road signs.
- Traffic controllers.

Computer networks need equipment that helps move information too.

Let's meet some of the most important pieces.

### 🔀 The network switch

Imagine a junction connecting several houses on one street.

A **switch** helps connected devices communicate within a local network.

```mermaid
flowchart TD
    A["🔀 Network Switch"]

    A --- B["💻 Computer 1"]
    A --- C["💻 Computer 2"]
    A --- D["🖨️ Printer"]

    style A fill:#0078D4,color:#fff
    style B fill:#DBEAFE,color:#1E40AF
    style C fill:#DCFCE7,color:#166534
    style D fill:#FEF3C7,color:#92400E
```

The switch helps forward information towards the correct connected device.

### 🛣️ The router

Imagine you want to travel from Cloud Town to another town.

You need roads connecting the two towns together.

A **router** connects different networks and helps information travel between them.

```mermaid
flowchart LR
    A["🏘️ Network A"]
    A --- B["📡 Router"]
    B --- C["🏘️ Network B"]

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#FEF3C7,color:#92400E
    style C fill:#DCFCE7,color:#166534
```

Your home router helps connect your home network to other networks, including the internet.

### 📶 The wireless access point

An **access point** allows wireless devices to connect to a network.

Think of it as an entrance that doesn't require a physical road all the way to your device.

| Equipment | What it does |
|---|---|
| Switch | Helps connect devices within a local network. |
| Router | Helps connect different networks. |
| Access Point | Allows wireless devices to join a network. |

Your home router may combine all three jobs inside one device.

That's why you might only have one networking box at home.

---

## 🏘️ Chapter 7: Different sizes of networks

Not every network is the same size.

Some connect devices inside a single house.

Others connect buildings, cities and even countries.

### 🏠 LAN — Local Area Network

Imagine the roads connecting houses inside Cloud Town.

A LAN connects devices within a limited area.

Examples include:

- Your home.
- Your school.
- An office.
- A building.

```mermaid
flowchart TD
    subgraph LAN["🏠 Local Area Network"]
        A["📡 Network Equipment"]
        A --- B["💻 Laptop"]
        A --- C["📱 Phone"]
        A --- D["🖨️ Printer"]
    end

    style A fill:#0078D4,color:#fff
```

### 🌍 WAN — Wide Area Network

Imagine motorways connecting different towns and cities.

A WAN connects devices or networks across much larger distances.

```mermaid
flowchart TD
    A["🏘️ Newcastle Network"]
    B["🏘️ London Network"]
    C["🏘️ Manchester Network"]

    A --- D["🌍 Wide Area Network"]
    B --- D
    C --- D

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#DCFCE7,color:#166534
    style C fill:#FEF3C7,color:#92400E
    style D fill:#0078D4,color:#fff
```

An organisation with offices in different cities might use a WAN to connect them.

| Network | Stands for | Think of it as... |
|---|---|---|
| LAN | Local Area Network | Roads within a town. |
| WAN | Wide Area Network | Motorways connecting towns. |

---

## 🌍 Chapter 8: What is the internet?

Cloud Town is no longer alone.

Thousands of other towns exist around the world.

Each town has its own roads.

Now imagine connecting those towns using enormous networks of roads, bridges and tunnels.

That's similar to how the internet works.

The internet is a global system of interconnected networks.

```mermaid
flowchart TD
    A["🏠 Home Network"]
    B["🏫 School Network"]
    C["🏢 Business Network"]
    D["☁️ Cloud Network"]

    A --- E["🌍 Internet"]
    B --- E
    C --- E
    D --- E

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#FEF3C7,color:#92400E
    style C fill:#DCFCE7,color:#166534
    style D fill:#F3E8FF,color:#6B21A8
    style E fill:#0078D4,color:#fff
```

These networks allow devices around the world to exchange information.

That's how you can:

- Watch videos.
- Play online games with friends.
- Send messages.
- Visit websites.
- Download applications.

Even if the information you need is stored on a computer thousands of miles away.

> [!TIP]
> The internet isn't one enormous computer.
>
> It's a worldwide network of networks.

---

## 🤔 Chapter 9: Is Wi-Fi the same as the internet?

Imagine Cloud Town has roads, but the motorway connecting it to other towns is closed.

You can still travel around Cloud Town.

You just can't travel anywhere else.

Your home network can work in a similar way.

```mermaid
flowchart TD
    A["📱 Phone"]
    B["💻 Laptop"]
    C["🖨️ Printer"]

    A --- D["📡 Home Network"]
    B --- D
    C --- D

    D --- E["❌ Internet Connection Unavailable"]

    style D fill:#DCFCE7,color:#166534
    style E fill:#FEE2E2,color:#991B1B
```

Your devices might still be able to communicate with each other, even when your internet connection has stopped working.

| Wi-Fi | Internet |
|---|---|
| Connects devices wirelessly to a network. | Connects networks around the world. |
| Can operate without internet access. | Can be accessed without Wi-Fi. |
| Provides a local wireless connection. | Provides global connectivity. |

### 🧠 Think about it

Have you ever seen the Wi-Fi symbol on your phone, but websites wouldn't load?

Your phone might have been connected to your home network, even though that network couldn't reach the internet.

> [!IMPORTANT]
> Being connected to Wi-Fi does not
> automatically mean you have internet access.

---

## 📬 Chapter 10: Computers need rules too

Imagine every delivery driver in Cloud Town follows different rules.

Some drive on the left.

Others drive on the right.

Some ignore traffic lights.

It would be chaos!

Roads need agreed rules so everyone can travel safely and predictably.

Computers need agreed rules for communication too.

These rules are called **protocols**.

Some examples include:

| Protocol | Simple explanation |
|---|---|
| IP | Helps address and move information between networks. |
| TCP | Helps deliver information reliably and in order. |
| UDP | Sends information without guaranteeing delivery. |
| HTTP | Provides rules for exchanging web information. |
| HTTPS | Protects web communication using encryption. |

You don't need to memorisethese protocols just yet.

For now, remember that computers need shared rules to communicate.
 
> [!NOTE]
> A protocol is like a rulebook that
> computers agree to follow.

---

## 🐌 Chapter 11: Why are some networks faster?

Imagine driving along a motorway.

When there are only a few cars, traffic moves freely.

When thousands of cars arrive, traffic can start slowing down.

Computer networks can experience similar problems.

Let's learn three important words.

### 📏 Bandwidth

Imagine a road with four lanes.

It can potentially carry more vehicles at once than a road with just one lane.

**Bandwidth** describes how much information a connection can carry within a particular amount of time.

### ⏱️ Latency

Imagine driving to the next town.

The journey takes time, even if the roads are empty.

**Latency** is the delay involved in sending information between places.

### 🚨 Packet loss

Imagine sending ten delivery vans to a friend's house.

Only nine arrive.

One delivery has been lost!

**Packet loss** happens when some packets fail to reach their destination.

| Word | Road comparison |
|---|---|
| Bandwidth | How much traffic a road can carry. |
| Latency | How long the journey takes. |
| Packet Loss | A delivery that never arrives. |

These can all affect how well applications work.

Have you ever experienced lag whilst playing an online game?

High latency or packet loss could be contributing to it.

---

## 🌐 Chapter 12: What happens when you visit a website?

Let's bring everything together.

Imagine you want to order something from Cloud Sweets.

You open your web browser and type in the website's name.

Several things need to happen.

1. Your device connects to a network.
2. It uses DNS to find the website's address.
3. Information travels across networks.
4. A server receives your request.
5. The server sends information back.
6. Your browser displays the website.

```mermaid
flowchart TD
    A["💻 Your Computer"]
    A --> B["📡 Home Network"]

    B --> C["🌍 Internet"]
    C --> D["🖥️ Website Server"]

    D -->|Website Information| C
    C --> B
    B --> E["🎉 Website Displayed"]

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#FEF3C7,color:#92400E
    style C fill:#0078D4,color:#fff
    style D fill:#F3E8FF,color:#6B21A8
    style E fill:#DCFCE7,color:#166534
```

All of this can happen in just moments.

And it starts with computers being connected to networks.

Want to understand how your computer finds the website's address?

Explore our [🌐 DNS guide](dns.md).

---

## 🚨 Chapter 13: What happens when a network breaks?

Imagine a bridge connecting Cloud Town to another town collapses.

The buildings are still there.

The shops are still open.

But people might struggle to reach them.

Computers can experience similar problems.

| Problem | Everyday comparison |
|---|---|
| Disconnected cable | A broken road. |
| Weak Wi-Fi signal | Struggling to hear someone far away. |
| Network congestion | A traffic jam. |
| Incorrect IP address | Driving to the wrong house. |
| DNS problem | Having the wrong address in your address book. |
| Router failure | A broken motorway junction. |

Understanding these problems helps engineers investigate why computers cannot communicate.

> [!TIP]
> When an application stops working,
> the application itself might not be broken.
>
> There could be a problem with the
> connection between computers.

---

## 🧑‍🔬 Try it yourself

### Become a network detective!

You don't need to install anything.

You don't need a cloud account.

We're going to explore the network you're already connected to.

---

### Step 1: Discover your network settings

If you're using Windows, open PowerShell or Command Prompt.

Run:

```powershell
ipconfig
```

Look for information such as:

```text
IPv4 Address:    192.168.1.25
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.1.1
```

These are example values.

Your computer's values will probably be different.

If you're using macOS or Linux, you can usually view your network settings using the system's network settings screen.

Let's explain what these values mean.

| Setting | Simple explanation |
|---|---|
| IPv4 Address | Your device's network address. |
| Subnet Mask | Helps identify which addresses belong to the local network. |
| Default Gateway | Where information is normally sent when it needs to leave the local network. |

Think of the default gateway as your main road out of Cloud Town.

---

### Step 2: Say hello to your router

Computers have a useful tool called **ping**.

It sends a small test message and checks whether a reply arrives.

Imagine shouting:

"Hello! Can you hear me?"

And waiting for someone to reply.

Find your default gateway from the previous step.

If it is `192.168.1.1`, run:

```bash
ping 192.168.1.1
```

Replace the address with your own default gateway if it is different.

If the device responds, you might see something similar to:

```text
Reply from 192.168.1.1: time=2ms
```

Your computer sent a test message and received a reply.

The time shown is how long the round trip took.

Milliseconds are thousandths of a second.

On macOS or Linux, you may need to press `Ctrl+C` to stop ping.

---

### Step 3: Can you reach somewhere outside your home?

Try:

```bash
ping 1.1.1.1
```

This sends test messages to a public Cloudflare address.

Your computer will try to communicate with it across networks.

```mermaid
flowchart LR
    A["💻 Your Computer"]
    A --> B["📡 Home Router"]
    B --> C["🌍 Internet"]
    C --> D["🖥️ Remote Device"]

    D -.->|Reply| A

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#FEF3C7,color:#92400E
    style D fill:#DCFCE7,color:#166534
```

> [!IMPORTANT]
> Some devices and networks block ping.
>
> Not receiving a reply doesn't always mean a device is offline or unreachable.

---

### Step 4: Follow the journey

Wouldn't it be interesting to see some of the places your information travels through?

Windows provides a tool called
`tracert`.

Run:

```powershell
tracert 1.1.1.1
```

On macOS or Linux, the equivalent tool is commonly called `traceroute`, if installed.

```bash
traceroute 1.1.1.1
```

You may see a list of addresses representing network devices along the journey.

Imagine following a delivery van through several towns before it reaches its destination.

Each step along the journey is commonly called a **hop**.

Some devices might not respond to these tests, so you may also see asterisks in the results.

That's normal in many networks.

---

### 🎯 Your next challenge

Explore your home and make a list of devices connected to your network.

Can you draw a simple diagram showing how they connect?

For example:

```mermaid
flowchart TD
    A["🌍 Internet"]
    A --- B["📡 My Home Router"]

    B --- C["💻 My Laptop"]
    B --- D["📱 My Phone"]
    B --- E["🎮 My Games Console"]
    B --- F["📺 My Television"]

    style A fill:#0078D4,color:#fff
    style B fill:#FEF3C7,color:#92400E
```

Your diagram might look different.

That's what makes this challenge interesting!

You've just created your first network architecture diagram.

---

### 🏆 Challenge completed!

Look what you've achieved!

- [x] Investigated your network settings.
- [x] Found your computer's IP address.
- [x] Discovered your default gateway.
- [x] Tried communicating with another device.
- [x] Investigated a network journey.
- [x] Created a home network diagram.

You've just explored some of the same basic tools used by professional network engineers!

---

## 🎬 Watch & Learn

Sometimes seeing something in action makes it easier to understand.

| Resource | Creator |
|---|---|
| [▶️ LAN, WAN and Subnet Explained](https://www.youtube.com/watch?v=NyZWSvSj8ek) | PowerCert Animated Videos |
| [📖 What is Computer Networking?](https://www.cisco.com/site/us/en/learn/topics/networking/what-is-computer-networking.html) | Cisco |

These resources provide additional explanations of computer networks and how they connect.

> [!TIP]
> These resources are completely optional.
>
> You've already learned the fundamentals!

---

## 🎮 Knowledge check

Think you've mastered networking basics?

Let's find out!

### Question 1

What is a computer network?

<details>
<summary>🔍 Reveal answer</summary>

A group of connected devices that can communicate with each other.

Think of buildings connected by roads.

</details>

### Question 2

What does a router do?

<details>
<summary>🔍 Reveal answer</summary>

A router helps connect different networks and move information between them.

Think of roads connecting different towns.
</details>

### Question 3

What is the difference between a LAN and a WAN?

<details>
<summary>🔍 Reveal answer</summary>

A LAN connects devices within a limited area.

A WAN connects devices or networks across larger distances.

Think of local roads compared with motorways connecting towns.

</details>

### Question 4

Is Wi-Fi the same as the internet?

<details>
<summary>🔍 Reveal answer</summary>

**No!**

Wi-Fi provides a wireless connection to a network.

The internet connects networks around the world.

</details>

### Question 5

What is a packet?

<details>
<summary>🔍 Reveal answer</summary>

A small piece of information carried across a network.

Think of a delivery box carrying part of a larger delivery.

</details>

### Question 6

What is the difference between bandwidth and latency?

<details>
<summary>🔍 Reveal answer</summary>

Bandwidth describes how much information a connection can carry within a particular amount of time.

Latency describes the delay in sending information.

Think of the number of motorway lanes compared with the length of the journey.

</details>

### Question 7

Your laptop is connected to Wi-Fi, but the internet is unavailable.

Could it still communicate with your wireless printer?

<details>
<summary>🔍 Reveal answer</summary>

**Yes, potentially!**

If both devices are connected to the same functioning local network, they may still communicate without an internet connection.

</details>

### Question 8

What is a network protocol?

<details>
<summary>🔍 Reveal answer</summary>

An agreed set of rules that devices follow when communicating.

Think of the rules everyone follows when driving.

</details>

---

## 📖 Your new vocabulary

Look how much you've learned just by building roads in Cloud Town!

| Word | Simple explanation |
|---|---|
| Network | A group of connected devices. |
| Device | A piece of technology, such as a computer or phone. |
| Ethernet | A technology commonly used for wired network connections. |
| Wi-Fi | A way of connecting devices wirelessly. |
| IP Address | An address used by devices on a network. |
| Packet | A small piece of information travelling across a network. |
| Traffic | Information travelling across a network. |
| Switch | Equipment that connects devices within a local network. |
| Router | Equipment that connects different networks. |
| Access Point | Equipment that provides wireless network access. |
| Gateway | A way for information to reach another network. |
| LAN | A network covering a limited area. |
| WAN | A network covering a larger geographical area. |
| Internet | A worldwide system of connected networks. |
| Protocol | Agreed rules for communication. |
| Bandwidth | How much information a connection can carry over time. |
| Latency | The delay involved in network communication. |
| Packet Loss | When information packets fail to arrive. |
| Ping | A tool for testing whether a device responds. |
| Hop | A step along a network journey. |
| DNS | A system that helps computers find information associated with names. |

---

## 🧠 The simplest way to remember it

```mermaid
flowchart TD
    A["🏠 Buildings - Devices"]
    A --> B["🛣️ Roads - Connections"]
    B --> C["🚦 Junctions - Network Equipment"]
    C --> D["📦 Deliveries - Packets"]
    D --> E["🏘️ Town - Local Network"]
    E --> F["🌍 Connected Towns - Internet"]

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#E0E7FF,color:#3730A3
    style C fill:#FEF3C7,color:#92400E
    style D fill:#F3E8FF,color:#6B21A8
    style E fill:#DCFCE7,color:#166534
    style F fill:#0078D4,color:#fff
```

> Computers are the buildings.
>
> Network connections are the roads.
>
> Packets are the deliveries.
>
> Switches connect devices within the town.
>
> Routers connect different towns.
>
> Protocols are the rules of the road.
>
> The internet connects towns around the world.

Without connections, computers would have no way to share information.

Networks bring everything together.

---

<div align="center">

## 🎉 Congratulations, Network Explorer!

You've just learned how computer networks connect the world around us.

You understand routers, switches, packets, Wi-Fi and much more.

You've even explored your own home network!

No complicated textbooks.

No previous networking experience.

Just a town, some roads and a little curiosity.

🏘️ ➡️ 🛣️ ➡️ 🌐

**Big technology. Small words.**

[☁️ Back to the learning library](../README.md)
&nbsp; | &nbsp;
[📖 Explore DNS](dns.md)

</div>
