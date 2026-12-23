<div align="center">

# 🌐 DNS: The Internet's Phone Book

### Finding your way around the digital world.

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-22c55e?style=flat-square)
![Topic](https://img.shields.io/badge/Topic-Networking-0078D4?style=flat-square)
![Reading Time](https://img.shields.io/badge/Reading%20Time-8%20mins-8B5CF6?style=flat-square)

*Imagine having to remember the address of every house, shop and restaurant you have ever visited.*

*That's what the internet would be like without DNS.*

</div>

---

## 🚚 Welcome to Cloud Town!

Congratulations!

You've just started your new job as a delivery driver in Cloud Town.

Your first deliveries are going to:

- 🍕 Cloud Pizza.
- 🍬 Cloud Sweets.
- 🏨 Cloud Hotel.
- 🍔 Cloud Restaurant.

There's just one problem...

You know the names of these places, but you don't know where they are!

You could drive around the town hoping to find them.

But that would take forever.

Instead, you need something that can tell you where each place is located.

You need an address book!

Computers have something very similar.

It's called **DNS**.

---

## 💡 Chapter 1: What is DNS?

DNS stands for **Domain Name System**.

Think of it as the internet's phone book.

When you want to visit a website, you normally type something like:

- google.com
- youtube.com
- github.com

These names are easy for people to remember.

However, computers use numerical addresses to send information across networks.

These are called **IP addresses**.

DNS helps computers find the addresses associated with names.

```mermaid
flowchart LR
    A["💻 Your Computer"]
    A -->|Where is the website?| B["📖 DNS"]
    B -->|Here is its address| A
    A --> C["🌐 Website"]

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#FEF3C7,color:#92400E
    style C fill:#DCFCE7,color:#166534
```

Without DNS, visiting websites would be much less convenient.

Instead of remembering names, you might need to remember lots of numbers.

> [!TIP]
> DNS helps turn names that humans understand
> into addresses that computers can use.

---

## 🏠 Chapter 2: Every computer needs an address

Imagine looking inside your delivery address book.

| Business | Address |
|---|---|
| Cloud Pizza | 10 Pizza Street |
| Cloud Sweets | 25 Chocolate Road |
| Cloud Hotel | 50 Cloud Avenue |
| Cloud Restaurant | 12 Burger Lane |

Every business has a nameand a corresponding address.

The internet works in a similar way.

| Domain name | Example IP address |
|---|---|
| pizza.example | 192.0.2.10 |
| sweets.example | 192.0.2.20 |
| hotel.example | 192.0.2.30 |
| restaurant.example | 192.0.2.40 |

These are imaginary examples.

The website name is called a **domain name**.

The numerical network address is called an **IP address**.

```mermaid
flowchart LR
    A["🍕 Cloud Pizza"]
    A --> B["10 Pizza Street"]

    C["🌐 pizza.example"]
    C --> D["192.0.2.10"]

    style A fill:#FEF3C7,color:#92400E
    style C fill:#DBEAFE,color:#1E40AF
    style D fill:#DCFCE7,color:#166534
```

DNS helps connect the two.

### 🧠 Think about it

Which would you rather remember?

`pizza.example`

Or:

`192.0.2.10`

That's one of the reasons DNS is so useful!

---

## 🔍 Chapter 3: Meet the DNS resolver

You're driving around Cloud Town.

You need to deliver a pizza to Cloud Hotel.

Unfortunately, you can't find its address.

Instead of searching the entire town, you call someone who knows how to find addresses.

"Hello! Do you know where Cloud Hotel is?"

They look up the address and tell you where to go.

In computing, this helper is called a **DNS resolver**.

```mermaid
sequenceDiagram
    participant A as Your Computer
    participant B as DNS Resolver

    A->>B: Where is hotel.example?
    B->>B: Find the address
    B-->>A: 192.0.2.30
```

Your computer asks the resolver to find the address it needs.

The resolver does the searching on your computer's behalf.

This process is called **DNS resolution**, or a **DNS lookup**.

> [!NOTE]
> A DNS resolver finds the address.
>
> Your computer can then use that address
> to connect to the website.

---

## 🌍 Chapter 4: How does DNS know where everything is?

Imagine every address in the world being written inside one enormous book.

That book would be impossible to manage!

Instead, imagine having several different information desks.

- A desk that knows which countries to search.
- A desk that knows where to find businesses.
- A desk containing the actual business addresses.

DNS uses a similar idea.

It distributes information across many different servers.

Let's meet the important ones.

### 📞 DNS resolver

Your personal address-finding helper.

It searches for the information you have requested.

### 🌳 Root DNS server

The first signpost.

It helps the resolver find the next place to search.

### 🗂️ TLD DNS server

TLD stands for **Top-Level Domain**.

It's the ending of a domain name.

For example:

- `.com`
- `.org`
- `.net`
- `.uk`

A TLD server helps the resolver find the correct authoritative nameservers.

### 📖 Authoritative DNS server

This is where the official DNS records for a particular domain are held.

It can provide the information the resolver is searching for.

| DNS component | Think of it as... |
|---|---|
| Resolver | Your helpful delivery assistant. |
| Root server | A signpost pointing you in the right direction. |
| TLD server | A directory pointing to the correct address book. |
| Authoritative server | The official address book for a domain. |

Let's put everything together.

```mermaid
sequenceDiagram
    participant A as Your Computer
    participant B as DNS Resolver
    participant C as Root Server
    participant D as TLD Server
    participant E as Authoritative Server

    A->>B: Where is example.com?
    B->>C: Where can I find .com?
    C-->>B: Ask the .com TLD server
    B->>D: Where can I find example.com?
    D-->>B: Ask its authoritative server
    B->>E: What is the IP address?
    E-->>B: Here is the IP address
    B-->>A: Website address found!
```

That looks like a lot of work!

But DNS lookups can often happen in a fraction of a second.

And there's a clever way to make them even faster.

---

## 🧠 Chapter 5: Remembering addresses

Imagine delivering pizzas to Cloud Hotel every single day.

Would you phone someone to ask for directions every time?

Probably not.

You would remember the address or write it down in your notebook.

Computers do something similar.

It's called **caching**.

Caching means temporarily keeping information so it can be reused later.

### The first visit

```mermaid
flowchart LR
    A["💻 Your Computer"]
    A --> B["📞 DNS Resolver"]
    B --> C["🌍 Find DNS Record"]
    C --> D["✅ Address Found"]

    style C fill:#FEF3C7,color:#92400E
    style D fill:#DCFCE7,color:#166534
```

### The next visit

```mermaid
flowchart LR
    A["💻 Your Computer"]
    A --> B["📒 Cached Address"]
    B --> C["✅ Address Found"]

    style B fill:#DBEAFE,color:#1E40AF
    style C fill:#DCFCE7,color:#166534
```

By remembering previous answers, computers and DNS resolvers can avoid repeating unnecessary work.

This helps make browsing the internet faster.

---

## ⏳ Chapter 6: What if a business moves?

One morning, you discover that Cloud Pizza has moved.

Its old address was:

10 Pizza Street.

Its new address is:

50 Chocolate Road.

Unfortunately, your notebook
still contains the old address.

You arrive at the wrong building!

DNS can experience the same problem.

A website might move to another server,
giving it a different IP address.

Some computers might temporarily
remember its previous address.

This is where **TTL** comes in.

TTL stands for **Time to Live**.

It tells DNS systems how long
a record can normally be cached
before a fresh lookup is needed.

| TTL | How long it represents |
|---|---|
| 60 | 1 minute |
| 300 | 5 minutes |
| 3600 | 1 hour |
| 86400 | 24 hours |

TTL values are measured in seconds.

Imagine writing an expiry date next
to an address in your notebook.

Once that time has passed,
you need to check the address again.

```mermaid
flowchart TD
    A["📒 Remembered Address"]
    A --> B{"Has the TTL expired?"}

    B -->|No| C["Use Cached Address"]
    B -->|Yes| D["🔍 Request Fresh Address"]

    D --> E["📒 Update Cache"]

    style B fill:#FEF3C7,color:#92400E
    style C fill:#DCFCE7,color:#166534
    style E fill:#DBEAFE,color:#1E40AF
```

> [!TIP]
> A shorter TTL can help DNS changes
> become visible sooner.
>
> A longer TTL allows answers to be
> remembered for longer.

This is one reason DNS changes
may not be visible to everyone
at exactly the same time.

---

## 📋 Chapter 7: Different types of DNS records

Your Cloud Town address book is growing.

It now contains more than
just building addresses.

It also contains:

- Alternative business names.
- Postal delivery instructions.
- Important notes.
- Details of other address books.

DNS can store different types
of information too.

These are called **DNS records**.

### 🏠 A record

Connects a name to an IPv4 address.

```text
pizza.example → 192.0.2.10
```

Think of it as a normal house address.

### 🏢 AAAA record

Connects a name to an IPv6 address.

```text
pizza.example → 2001:db8::10
```

IPv6 is another type of IP address.

It was designed to provide far
more possible addresses.

### 🔗 CNAME record

Connects one name to another name.

```text
www.pizza.example → pizza.example
```

Imagine someone asking you to
deliver a pizza to "The Pizza Shop".

You know that this is another
name for Cloud Pizza.

### 📬 MX record

Helps identify where email
for a domain should be delivered.

Think of it as postal delivery
instructions for a business.

### 📝 TXT record

Stores text information.

It can be used to help prove domain
ownership and support email security.

Think of it as an important note
inside your address book.

### 📖 NS record

Identifies the authoritative
nameservers responsible for DNS
information about a domain.

Think of it as a sign telling you
which official address book to use.

---

## 🎯 DNS records cheat sheet

| Record | Purpose | Everyday comparison |
|---|---|---|
| A | Points to an IPv4 address. | A house address. |
| AAAA | Points to an IPv6 address. | A different address format. |
| CNAME | Points one name to another. | A nickname. |
| MX | Identifies email servers. | Postal instructions. |
| TXT | Stores text information. | An important note. |
| NS | Identifies authoritative nameservers. | The official address book. |

Don't worry about memorising everything.

You can always come back to this table.

---

## ☁️ Chapter 8: What is Azure DNS?

Remember our [What is the Cloud? guide](../fundamentals/what-is-the-cloud.md)?

Microsoft Azure provides computing
services that engineers can use.

One of those services is **Azure DNS**.

Imagine asking Microsoft to look after
your official business address book.

You provide the names and addresses.

Microsoft provides the DNS hosting
service that makes them available.

```mermaid
flowchart TD
    A["🧑‍💻 Engineer"]
    A -->|Manages DNS Records| B["☁️ Azure DNS"]

    B --> C["pizza.example"]
    B --> D["api.pizza.example"]

    C --> E["🌐 Website Address"]
    D --> F["⚙️ API Address"]

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#0078D4,color:#fff
    style E fill:#DCFCE7,color:#166534
    style F fill:#FEF3C7,color:#92400E
```

Engineers can use Azure DNS to manage
DNS records for their domains.

### Public vs private DNS

Not every address in Cloud Town
needs to be available to everyone.

Your restaurant might have:

- A public entrance for customers.
- A private entrance for employees.

DNS can support a similar distinction.

| DNS type | Think of it as... |
|---|---|
| Public DNS | An address book available to everyone. |
| Private DNS | An address book available within approved networks. |

Azure provides both public and
private DNS hosting services.

Private DNS can help applications
find services using private addresses.

> [!IMPORTANT]
> Private DNS does not provide security
> by itself.
>
> Network restrictions and access
> permissions are still important.

---

## 🚨 Chapter 9: What happens when DNS breaks?

Imagine turning up for work
and discovering that your
delivery address book is missing.

Your van still works.

The businesses are still open.

But you don't know where to go!

DNS problems can have a similar effect.

A website might be running perfectly,
but visitors cannot reach it using
its usual name.

```mermaid
flowchart TD
    A["💻 Customer"]
    A --> B["📖 DNS Lookup"]

    B -->|Address found| C["✅ Reach Website"]
    B -->|Lookup fails| D["❌ Cannot Find Website"]

    style B fill:#FEF3C7,color:#92400E
    style C fill:#DCFCE7,color:#166534
    style D fill:#FEE2E2,color:#991B1B
```

Some common DNS problems include:

- A missing DNS record.
- An incorrect IP address.
- An outdated cached address.
- An unavailable DNS server.
- A domain name that has expired.

Engineers sometimes investigate DNS
when applications cannot communicate
with each other.

> [!NOTE]
> A website being unavailable doesn't
> always mean the website is broken.
>
> Sometimes the computer simply
> cannot find its address.

---

## 🧑‍🔬 Try it yourself

### Become a DNS detective!

You don't need an Azure subscription.

You don't need to install special software.

You just need a computer with
an internet connection.

We're going to discover how
real DNS lookups work.

---

### Step 1: Open your terminal

If you're using Windows, open PowerShell
or Command Prompt.

If you're using a Mac or Linux,
open Terminal.

A terminal lets you type instructions
directly into your computer.

---

### Step 2: Find a website's address

Run the following command:

```bash
nslookup google.com
```

You should see information about
the DNS server answering your request
and one or more addresses for Google.

You've just asked a DNS resolver
to find information for you!

Your results may be different
depending on your location,
network and DNS provider.

---

### Step 3: Investigate another website

Try:

```bash
nslookup github.com
```

Then:

```bash
nslookup microsoft.com
```

Compare the results.

Do they have the same IP addresses?

Why might a website have more
than one address?

<details>
<summary>🔍 Reveal explanation</summary>

A website can use multiple addresses
to help distribute connections,
improve availability or serve
different locations.

DNS can return more than one address
for a particular name.

</details>

---

### Step 4: Investigate email records

Remember MX records?

These help identify where email
should be delivered.

Run:

```bash
nslookup -type=MX gmail.com
```

You should see information about
mail servers associated with Gmail.

You've just looked up a different
type of DNS record!

---

### Step 5: Find the official nameservers

Run:

```bash
nslookup -type=NS google.com
```

This requests the nameservers
associated with the domain.

Remember our official address books?

You've just discovered some real ones.

---

### Step 6: Try a different DNS resolver

Run:

```bash
nslookup google.com 1.1.1.1
```

This sends the lookup to
Cloudflare's public DNS resolver.

Now try:

```bash
nslookup google.com 8.8.8.8
```

This uses Google's public DNS resolver.

| Address | DNS provider |
|---|---|
| 1.1.1.1 | Cloudflare |
| 8.8.8.8 | Google |

You've asked two different helpers
to find information about
the same website.

Your network may restrict access
to external DNS resolvers,
so these commands might not
work everywhere.

These commands do not permanently
change your computer's DNS settings.

---

### Step 7: Can you find a missing website?

Run:

```bash
nslookup missing-website.invalid
```

You should normally receive an error
indicating that the name does not exist.

You might see:

```text
Non-existent domain
```

This type of DNS error is commonly
known as **NXDOMAIN**.

Your computer asked for information,
but DNS couldn't find the requested name.

The `.invalid` domain ending is reserved
for examples like this.

---

### 🏆 Challenge completed!

Look what you've just achieved!

- [x] Performed a real DNS lookup.
- [x] Discovered website IP addresses.
- [x] Investigated email records.
- [x] Discovered authoritative nameservers.
- [x] Queried different DNS resolvers.
- [x] Investigated a missing domain name.

You've just performed some of the
same basic troubleshooting tasks
used by cloud and networking engineers!

---

## 🛠️ Your DNS cheat sheet

| Command | What it does |
|---|---|
| `nslookup google.com` | Look up a domain's address. |
| `nslookup -type=A google.com` | Look up IPv4 address records. |
| `nslookup -type=AAAA google.com` | Look up IPv6 address records. |
| `nslookup -type=MX gmail.com` | Look up email records. |
| `nslookup -type=NS google.com` | Look up nameserver records. |
| `nslookup -type=TXT example.com` | Look up text records. |
| `nslookup google.com 1.1.1.1` | Query a particular DNS resolver. |

Windows PowerShell also provides
a useful DNS command:

```powershell
Resolve-DnsName google.com
```

These tools help engineers investigate
where names point and whether DNS
is returning the expected information.

---

## 🌍 Life with and without DNS

| Without DNS 😫 | With DNS 😎 |
|---|---|
| Remember numerical addresses. | Remember friendly names. |
| Update addresses whenever servers move. | Keep using the same domain name. |
| Manually track service addresses. | Look up services using DNS records. |
| Remember where email should go. | Use DNS email records. |

DNS quietly helps keep
the internet working.

Most of the time, you don't
even notice it's there.

---

## 🎬 Watch & Learn

Sometimes seeing something in action
makes it easier to understand.

| Resource | Creator |
|---|---|
| [▶️ How a DNS Server Works](https://www.youtube.com/watch?v=mpQZVYPuDGU) | PowerCert Animated Videos |
| [📖 What is DNS?](https://www.cloudflare.com/learning/dns/what-is-dns/) | Cloudflare |

The video uses animations to explain
how DNS resolvers and different
DNS servers work together.

> [!TIP]
> These resources are completely optional.
>
> You've already learned the fundamentals!

---

## 🎮 Knowledge check

Think you've mastered DNS?

Let's find out!

### Question 1

What does DNS stand for?

<details>
<summary>🔍 Reveal answer</summary>

**Domain Name System.**

Think of it as the internet's phone book.

</details>

### Question 2

What is the main purpose of DNS?

<details>
<summary>🔍 Reveal answer</summary>

To help computers find information
associated with domain names,
including IP addresses.

</details>

### Question 3

What does a DNS resolver do?

<details>
<summary>🔍 Reveal answer</summary>

It helps find DNS information
on behalf of your computer.

Think of a helpful delivery assistant.

</details>

### Question 4

Which DNS record connects a name
to an IPv4 address?

<details>
<summary>🔍 Reveal answer</summary>

**An A record.**

</details>

### Question 5

Which record helps identify where
email should be delivered?

<details>
<summary>🔍 Reveal answer</summary>

**An MX record.**

Think of postal delivery instructions.

</details>

### Question 6

Why does DNS remember previous answers?

<details>
<summary>🔍 Reveal answer</summary>

To avoid repeating unnecessary lookups
and help return answers more quickly.

This is called caching.

</details>

### Question 7

What does TTL control?

<details>
<summary>🔍 Reveal answer</summary>

How long a DNS record can normally
be cached before a fresh lookup
is needed.

TTL stands for Time to Live.

</details>

### Question 8

If DNS stops working, does that
necessarily mean the website has crashed?

<details>
<summary>🔍 Reveal answer</summary>

**No!**

The website could still be running.

Your computer might simply be unable
to find its address.

</details>

---

## 📖 Your new vocabulary

Look how much you've learned just
by becoming a delivery driver!

| Word | Simple explanation |
|---|---|
| DNS | The internet's system for looking up names. |
| Domain Name | A human-friendly name used on a network. |
| IP Address | A numerical address used by computers. |
| DNS Resolver | A helper that finds DNS information. |
| DNS Lookup | Searching for DNS information. |
| DNS Record | An entry containing DNS information. |
| DNS Zone | A managed collection of DNS information for part of the domain name system. |
| Nameserver | A server providing DNS information. |
| Root Server | A signpost towards top-level domain servers. |
| TLD | A domain name ending, such as .com. |
| Authoritative Server | A server providing official DNS information for a zone. |
| Caching | Temporarily remembering information. |
| TTL | How long DNS information can normally be cached. |
| Public DNS | DNS information available publicly. |
| Private DNS | DNS information available within approved networks. |
| NXDOMAIN | A DNS response indicating that a name does not exist. |

---

## 🧠 The simplest way to remember it

```mermaid
flowchart TD
    A["💻 Enter Website Name"]
    A --> B["📞 Ask DNS Resolver"]
    B --> C["📖 Find Website Address"]
    C --> D["✅ Return IP Address"]
    D --> E["🌐 Connect to Website"]

    style A fill:#DBEAFE,color:#1E40AF
    style B fill:#E0E7FF,color:#3730A3
    style C fill:#FEF3C7,color:#92400E
    style D fill:#DCFCE7,color:#166534
    style E fill:#DCFCE7,color:#166534
```

> The internet is Cloud Town.
>
> The website is a business.
>
> The domain name is the business name.
>
> The IP address is the business address.
>
> DNS is the address book.
>
> The DNS resolver is the helpful assistant
> who finds the address for you.

You provide the name.

DNS helps find the address.

Your computer knows where to go.

---

<div align="center">

## 🎉 Congratulations, DNS Detective!

You've just discovered how computers find their way around the internet.

You've explored domain names, IP addresses, DNS records, caching and much more.

You've even performed your own
real DNS lookups!

No complicated textbooks.

No previous networking experience.

Just a delivery driver, an address book
and a little curiosity.

🚚 ➡️ 📖 ➡️ 🌐

**Big technology. Small words.**

[☁️ Back to the learning library](../README.md)

</div>
