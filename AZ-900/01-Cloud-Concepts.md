# ☁️ AZ-900: Describing Cloud Concepts — Complete Study Notes
 
> 🎓 **Course:** AZ-900 Microsoft Azure Fundamentals (Pluralsight, Matthew Ulasien)
> 🎯 **Exam domain:** Describe Cloud Concepts, worth **25–30%** of the exam
> 🔑 **Key verb:** every objective starts with **"Describe"**: you must *explain* each concept and *recognize* it in a scenario.
 
---
 
## 📑 Table of Contents
 
| Module | ⏱️ | Topics |
|---|:---:|---|
| 🟦 [**Module 1: Describing Cloud Computing**](#-module-1-describing-cloud-computing) | 34m | Welcome · Definition · Shared responsibility · Cloud models · Cloud economics |
| 🟪 [**Module 2: Cloud Service Types**](#-module-2-cloud-service-types) | 31m | Overview · IaaS · PaaS · Serverless · SaaS |
| 🟩 [**Module 3: Benefits of Cloud Computing**](#-module-3-benefits-of-cloud-computing) | 21m | High availability · Scalability · Reliability · Predictability · Security · Governance · Manageability |
| 🧠 [**Memory Tricks**](#-quick-memory-tricks) | | Mnemonics & exam keyword cheat sheet |
| 📝 [**Practice Questions**](#-az-900-practice-questions) | | 70 questions with hidden answers |
 
---
 
# 🟦 Module 1: Describing Cloud Computing
 
## 0️⃣ Welcome to Cloud Concepts
 
| ✅ This course **IS** | ❌ This course **IS NOT** |
|---|---|
| 🧱 Foundational cloud concepts | 🚫 Specific Azure services |
| 🌐 **Vendor-neutral** (Azure, AWS, Google Cloud…) | 🚫 Creating VMs or clicking in the Azure portal |
| 📏 Exactly the depth the exam expects | ➡️ Hands-on work comes in later courses |
 
> [!IMPORTANT]
> ⚠️ **Don't skim the theory!** It's 25–30% of the exam and some of the **easiest points** you can earn.
 
---
 
## 1️⃣ Defining Cloud Computing
 
### 🤔 Common Misconceptions
 
| 💭 Misconception | ✅ Reality |
|---|---|
| 💻 "There is no cloud, it's just someone else's computer" | **Partly true**: you *are* renting someone else's computer, but there are many real benefits beyond that |
| ☁️ "**The** cloud" is one single thing | ❌ No single cloud. It's **decentralized** across many providers. Better question: *"Which cloud?"* |
| 🐧 "Clouds are made of Linux servers, mostly" | 😄 Actually partly accurate! |
 
### 📖 Microsoft's Definition
 
> [!NOTE]
> ☁️ **Cloud computing is the delivery of computing services over the internet.** Services include common IT infrastructure such as **virtual machines, storage, databases and networking**, and also **IoT, machine learning and AI**.
 
### 🧩 The 3 Core Components
 
| # | Component | 💬 Meaning |
|:---:|---|---|
| 🚚 | **Delivery** | Computing services delivered **over the internet, on demand**. Need a server for a day, week or year? Get it instantly, stop paying when done. |
| 🚀 | **Advantages** | Do things **better and faster**: a server in minutes, scale up and down, flexibility in cost, location and access |
| 💵 | **Cost efficiency** | Pay **only for what you need now**. No hardware, electricity, cooling or physical security costs. Focus on your core business. |
 
### 🏷️ Two Microsoft Buzzwords
 
- ⚡ **Agility**: provision resources in **minutes**, not a long procurement cycle
- 🌍 **Global reach**: put services **physically near your users**, anywhere in the world
 
> [!TIP]
> 🎯 **One-sentence definition:** Cloud computing is the **on-demand delivery of computing services over the internet**, letting you do things **better and faster** while **paying only for what you use**.
 
---
 
## 2️⃣ Shared Responsibility Model
 
### ❓ Why It Matters
 
- 👥 **Clarifies roles** between the provider (e.g., Microsoft) and you
- 🏢 Provider handles **physical security, power, network connectivity**; you handle **your data and user access**
- 🔒 **Privacy:** only **you** have access to your data
- 🎚️ **Flexibility:** choose how much you manage vs the vendor
- 🕳️ **Prevents security gaps** where each side *assumes the other* handled it
 
### 🗄️ Example: You Need a SQL Database
 
| Option | 🛠️ Who patches? | 📂 Data owner |
|---|---|---|
| ☁️ **Managed cloud SQL database** (PaaS) | 🏢 **Provider** patches the database software | 🙋 **You** |
| 🖥️ **VM + SQL installed yourself** (IaaS) | 🙋 **You** patch the database **and** the OS | 🙋 **You** |
 
➡️ Same engine, **very different responsibilities**. Only the **service type** changed.
 
### 🎨 Responsibility Matrix
 
> 🟦 = **Customer** · 🟧 = **Shared** · ⬛ = **Microsoft / Provider**
 
| Responsibility | 🏢 On-Prem | 🔵 IaaS | 🟣 PaaS | 🟢 SaaS |
|---|:---:|:---:|:---:|:---:|
| 📂 Information & data | 🟦 | 🟦 | 🟦 | 🟦 |
| 📱 Devices (mobile & PCs) | 🟦 | 🟦 | 🟦 | 🟦 |
| 👤 Accounts & identities | 🟦 | 🟦 | 🟦 | 🟦 |
| 🔑 Identity & directory infrastructure | 🟦 | 🟦 | 🟧 | 🟧 |
| 🧩 Applications | 🟦 | 🟦 | 🟧 | ⬛ |
| 🌐 Network controls | 🟦 | 🟦 | 🟧 | ⬛ |
| 💿 Operating system | 🟦 | 🟦 | ⬛ | ⬛ |
| 🖥️ Physical hosts | 🟦 | ⬛ | ⬛ | ⬛ |
| 🔌 Physical network | 🟦 | ⬛ | ⬛ | ⬛ |
| 🏭 Physical datacenter | 🟦 | ⬛ | ⬛ | ⬛ |
 
⬅️ **More customer responsibility** ············ **More provider responsibility** ➡️
*(and every step right = a little **less control**)*
 
### 🧷 Grouped by Behavior
 
| Group | 📋 Layers | 👤 Owner |
|---|---|---|
| 🟦 **Always yours** | Data, devices, accounts | **You**, in every service type |
| ⬛ **Always the provider's** (once you leave on-prem) | Physical datacenter, network, hosts | **Provider** |
| 🔀 **Depends on service type** | Identity infra, applications, network controls, OS | Varies |
 
- 🔑 **Identity & access** is **shared** in PaaS & SaaS: the provider runs the identity system, **you decide who gets accounts and access**
- 🧩 **Apps & network controls:** yours (IaaS) ➜ shared (PaaS) ➜ provider (SaaS)
- 💿 **OS** flips to the provider as soon as you go **past IaaS**
 
> [!IMPORTANT]
> 🧠 **Remember ONE thing:** you **always** manage your **data and identities**; the provider **always** owns the **physical infrastructure**. Everything in between depends on the service type.
 
---
 
## 3️⃣ Cloud Models (Deployment Models)
 
> ⚖️ Every model is a **trade-off**; none fits every organization. Exam scenarios ask for the **best fit**.
 
### 🔒 Private Cloud: "A cloud for one"
 
- 🏢 Evolution of the corporate datacenter, with **self-service** VM provisioning
- 👤 **Single organization** ➜ better **security & privacy**
- 📍 Can be **on your own hardware** *or* **hosted by a third party** dedicated to you; private = **hardware not shared**
- ⚠️ **Trade-offs:** 💸 high upfront cost (buy and maintain hardware) · 🐢 less flexible (fewer managed services)
- 🔁 Resembles the **on-premises** column of shared responsibility
 
### 🌐 Public Cloud: "A cloud for everyone"
 
- 🏷️ **Microsoft Azure, AWS, Google Cloud**
- 🏗️ Vendor buys and sets up hardware; you just provision and use
- ⚡ **No upfront investment**, **more flexibility** (many managed services)
- ⚠️ **Trade-offs:** 🏘️ **shared tenancy** (other customers on the same physical servers) · 🎛️ no control over which physical servers you use
- 🛡️ Still **secure**, but strict compliance orgs must account for these caveats
 
### 🔗 Hybrid Cloud: "Best of both worlds"
 
- ➕ **Private cloud / on-prem** + **public cloud**
- 🔌 Connected via **VPN** or a dedicated line like **Azure ExpressRoute**
- 🎯 Choose **which workloads run where**
- ⚠️ **Trade-off:** 🧩 more **complexity**, extra **skills and tools** for two environments
 
> [!TIP]
> 🎯 **Exam signals for Hybrid:**
> 1. 📈 **Bursting for temporary demand**: steady load on-prem, spill to public cloud during spikes (holiday sale, end of quarter)
> 2. 🔐 **Keeping sensitive workloads private**: sensitive data on-prem, everything else in the cheaper public cloud
 
### 🧬 Hybrid Variations
 
- ☁️☁️ **Multi-cloud**: connect multiple **public** clouds (Azure + AWS + Google Cloud), typically via VPN
- 🛰️ **Azure Arc**: manage resources **outside Azure** (on-prem or other clouds) in the **Azure management interface**
 
### 📊 Side-by-Side
 
| | 🌐 **Public** | 🔒 **Private** | 🔗 **Hybrid** |
|---|---|---|---|
| 💰 Upfront cost | ✅ **None** | ❌ **High** | ➖ Mixed |
| 🎛️ Control | ➖ Less | ✅ **Full** | ✅ Private side |
| 🏘️ Tenancy | Shared | Single org | Both |
| 🧰 Flexibility | ✅ High | ➖ Lower | ✅ **Most** |
| ⚠️ Downside | Shared tenancy | Buy and maintain hardware | Manage **two** environments |
 
---
 
## 4️⃣ The Economy of Cloud Computing
 
### 💸 CapEx vs OpEx
 
| | 🏗️ **CapEx** (Capital Expenditure) | 🔄 **OpEx** (Operational Expenditure) |
|---|---|---|
| 📖 Definition | Spending on **fixed assets**: land, buildings, equipment, servers | **Ongoing** day-to-day costs (monthly / annual) |
| 💵 Payment | **Big upfront** investment | **Little or none upfront**: **pay-as-you-go** |
| 🔮 Forecasting | Predict needs **3, 5, even 10 years** ahead | ❌ None needed |
| ⚠️ Risk | **Underbuy** ➜ shortfall · **Overbuy** ➜ idle capacity | Pay for what you use |
| 🧾 Tax angle | ✅ **Depreciation** can lower taxable income | Expensed as you go |
| 🏷️ Fits | 🏢 On-premises | ☁️ **Cloud** |
 
> [!NOTE]
> 🧾 **Exam scenario:** some organizations still prefer CapEx because **depreciation** helps on taxes.
 
### 📉 Consumption-Based Model (= OpEx)
 
Microsoft's **4 benefits**, worth knowing word for word:
 
1. 🚫🏗️ **No upfront costs** for hardware or datacenter infrastructure
2. 🚫📦 **No need to buy and manage capacity** that may sit unused
3. ➕⚡ **Instantly add resources** when demand increases
4. ➖🔻 **Release resources** when demand decreases
 
**Advantages:** 📋 plan and manage operating costs · ⚙️ run infrastructure more efficiently · ↕️ scale up and down almost instantly
 
### 📈 Demand vs Capacity Chart
 
| Line | Behavior | Result |
|---|---|---|
| ⚫ **Actual demand** | Goes up and down, trending upward | — |
| 🟧 **On-prem (CapEx)** | Flat steps: capacity jumps only when you buy servers | 💤 **Idle & paid for** · 😣 **Shortfall** users feel |
| 🔹 **Cloud (OpEx)** | **Tracks demand** | ✅ No idle waste · ✅ No shortfall |
 
---
 
# 🟪 Module 2: Cloud Service Types
 
## 1️⃣ Overview
 
### 🏷️ The "Something-as-a-Service" Problem
 
> 🔹 Disaster Recovery aaS · 🔹 Identity aaS · 🔹 Desktop aaS · 🔹 Database aaS · 🔹 Functions aaS · 🔹 Containers aaS …
 
> [!NOTE]
> 📢 Most of these are **marketing speak**. Only **3 core types** have clearly defined lines, and those are on the exam: 🔵 **IaaS** · 🟣 **PaaS** · 🟢 **SaaS**
 
> [!TIP]
> 🎛️ **Golden rule:** **More control = more responsibility for YOU.**
 
### 🪆 What the Vendor Manages (Nested Boxes)
 
```
┌──────────────────────────── 🟢 SaaS ─────────────────────────────┐
│  + The application itself (ready to use)                         │
│ ┌────────────────────────── 🟣 PaaS ───────────────────────────┐ │
│ │  + Operating system                                          │ │
│ │  + Dev tools, database management, business analytics        │ │
│ │ ┌──────────────────────── 🔵 IaaS ─────────────────────────┐ │ │
│ │ │  Physical datacenter · network & cabling · servers       │ │ │
│ │ └──────────────────────────────────────────────────────────┘ │ │
│ └──────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
```
 
### 📊 Comparison
 
| | 🔵 **IaaS** | 🟣 **PaaS** | 🟢 **SaaS** |
|---|---|---|---|
| 📦 What | Basic infrastructure (**VMs**) | Prepackaged services for a specific job | Ready-to-use **applications** |
| 🎯 Focus | Customization & control | **Building / deploying apps** | **End-user experience** |
| 💰 Pricing | Pay for what you **allocate** | Pay for what you **use** | Pay for what you **subscribe** to |
| 🎛️ Control | 🟩🟩🟩 Most | 🟨🟨 Medium | 🟥 Least |
| 🛠️ Overhead | 🔺 **Most** | ➖ Less | 🔻 **Least** |
 
### 🍳 The Kitchen Analogy (from the course)
 
| | 🍳 Kitchen | ☁️ Cloud meaning |
|---|---|---|
| 🔵 **IaaS** | **Rent a commercial kitchen**: space and appliances included, but *you* set up, clean and fix everything | You manage OS, software, patching |
| 🟣 **PaaS** | **Rent a ready-to-cook kitchen**: set up, serviced and inspected for you. Just bring **recipe + ingredients** | Recipe = **your application** · Ingredients = **your data** |
| 🟢 **SaaS** | **Walk into a restaurant**: someone else cooks for you | Just use the app |
 
---
 
## 2️⃣ 🔵 Infrastructure as a Service (IaaS)
 
> 📖 **Definition:** **Pay-as-you-go managed IT infrastructure**, provisioned and managed over the internet.
> 🧱 IaaS is the **fundamental building block** for all other service types: PaaS and SaaS run on infrastructure under the hood.
 
### 🖥️ What Is the Infrastructure?
 
- Mainly **virtual machines (VMs)**, plus their networking and operating systems
- 🔁 **IaaS ≈ VMs**: the two terms are largely synonymous
- 💰 Pricing: **pay for what you allocate** (CPUs, memory, storage), **whether you use it or not**
 
### 🧩 Anatomy of a VM (a virtual version of a physical computer)
 
| Component | 💬 |
|---|---|
| 🧠 CPU & memory | Powers it |
| 💾 Disk | Holds OS and data |
| 🌐 Networking | Talks internally and to the internet |
| 💿 Operating system | Usually **Windows or Linux** |
| 🔥 Network controls | e.g., a **firewall** allowing or denying traffic |
 
### 🏗️ Behind the Scenes
 
```
  ┌────────┐ ┌────────┐ ┌────────┐   ◄── 🖥️ Virtual machines (isolated "slices")
  │  VM 1  │ │  VM 2  │ │  VM 3  │
  └────────┘ └────────┘ └────────┘
  ┌──────────────────────────────┐   ◄── ⚙️ Hypervisor (Hyper-V, VMware)
  │          HYPERVISOR          │       creates and manages VMs
  └──────────────────────────────┘
  ██████████████████████████████████  ◄── 🏭 Physical HOST (vendor-managed)
```
 
- 🏭 **Host:** one physical server running many VMs; the vendor manages it, you never touch it
- ⚙️ **Hypervisor:** software that **slices** the host's CPU, memory, disk and networking. Examples: **Hyper-V** (Microsoft), **VMware**. Also used on-premises.
- 🎲 You **don't choose** which host your VM lands on
- 🔐 VMs are **completely isolated**: each "thinks it's the only one," even next to another company's VM
 
### ✅ What VMs Can Do
 
- Anything a physical computer can, **except physical access**
- ⚡ New Windows or Linux server in **a couple of minutes**
- 🏆 **Maximum control and flexibility** of all service types
 
### 🙋 Customer Responsibilities (everything from the OS up)
 
| ⚠️ Must manage | 💥 If you forget… |
|---|---|
| 🩹 **OS patching** (not done by default; optional services exist) | An unpatched VM is one of the **easiest ways in** for attackers |
| 🔥 **Firewall rules** | An open management port lets **anyone** try to get in |
| 💾 **Backups** | Azure keeps hardware running, but deleted or broken data has **no restore point** |
 
### 🎯 When IaaS Makes Sense
 
1. 🚚 **Lift-and-shift migration**: move existing workloads **as-is**, no rewrite; fastest way out of your datacenter
2. 🧪 **Test & development**: spin up environments fast, tear down, stop paying
3. 🏢 **Line-of-business apps**: older apps or ones with specific OS or software needs PaaS can't support
 
---
 
## 3️⃣ 🟣 Platform as a Service (PaaS)
 
> 📖 **Definition:** **Managed development and deployment services**. Develop applications **without managing the underlying infrastructure**.
> 🧑‍🍳 *You bring your **code and data**; Azure handles everything underneath.*
 
- 🌍 **Most Azure services** (other than VMs) are PaaS
- 🧱 Runs on VMs you **never see**; the vendor manages the **OS** and software like database engines
- 🛠️ These are services to **build with**, not finished apps (that's SaaS)
- 📦 Examples: development tools, **managed databases & storage**, analytics
- 💰 Pay for what you **use**
 
### 🎨 Shared Responsibility in PaaS
 
- ⬛ **OS + physical** ➜ Microsoft
- 🟧 **Identity & access, applications, network controls** ➜ shared (split varies by service)
- 🟦 **Data, devices, accounts** ➜ you
 
### 🏷️ Azure PaaS Examples (recognition only)
 
| Service | 💬 |
|---|---|
| 🌐 **App Service** | Hand Azure your web app code, it keeps the site running |
| 🗄️ **Azure SQL Database** | Database with no software to install or update |
| ⚡ **Azure Functions** | Runs small pieces of code only when used (**serverless**) |
| 🤖 **Microsoft Foundry** | Build AI apps without running AI hardware |
 
### 🔍 3 Exam Clues That It's PaaS
 
1. 📦 You bring **your app or data** (not a finished app = SaaS; not a whole VM = IaaS)
2. 🚫🖥️ You **never touch the server or OS**: nothing to patch, no machine to sign into. *Installing updates on a server ⇒ NOT PaaS.*
3. 🏷️ Described as **"managed"** or **"fully managed"**
 
### ⚡ Serverless = "Extreme PaaS"
 
- 😄 Yes, there are still servers!
- 🚫 No resource management at all: no size or plan to pick
- 🎬 Code runs when **triggered** (a file upload, a form submission)
- 💰 Charged **only while code runs**
- 🏷️ Azure example: **Azure Functions**
 
### ⚖️ PaaS Trade-offs (less management = less control)
 
| ⚠️ Limitation | 💬 |
|---|---|
| 🎛️ Less control underneath | Prepackaged configurations; if they don't fit ➜ use VMs |
| 🧰 Limited choice of tools | Each service has tools for its job only |
| 🧩 App compatibility | App may need to be built a certain way; IaaS runs almost anything |
 
### 🎯 When PaaS Fits
 
1. 🏗️ **Building your own app**: the platform handles scaling, high availability, serving many customers
2. 📊 **Making sense of data**: find patterns and forecast using purpose-built services
 
### 🙋 Still YOUR Job in PaaS
 
| Item | 💥 Risk |
|---|---|
| 🐛 **Your code** | The kitchen doesn't check your recipe; bugs are yours |
| 🔑 **App settings & secrets** (passwords, keys) | A key in your code or a public file = **leaked key** |
| 🚪 **Who can reach your data** | One storage container set to **public** exposes everything |
 
---
 
## 4️⃣ 🟢 Software as a Service (SaaS)
 
> 📖 **Definition:** A **cloud-based application**: fully functioning, hosted and accessed **over the internet**.
> 🙋 Sign in and start using it. Updates, features and scaling happen on the vendor's side.
 
- 💳 **Subscription** pricing: per month or year, typically **per user**
- 🏷️ Examples: **Microsoft 365**, **Zoom**, **Salesforce** (CRM), **Slack**
- 📦 Categories: email, office tools, CRM, finance & expense tracking
- 🔻 **Least management overhead**
 
### 🎨 Shared Responsibility in SaaS
 
- ⬛ Almost everything ➜ vendor (physical, OS, network controls, application)
- 🟦 **Data, devices, accounts** ➜ always you
- 🟧 **Identity & access** ➜ shared: vendor runs sign-on, you decide who gets accounts
 
### 🙋 Still YOUR Job in SaaS
 
| Item | 💥 Risk |
|---|---|
| 🔐 **MFA & identities**: vendor offers MFA, *you* turn it on | Without MFA, **one stolen password = one stolen account** |
| 💻 **Device compliance**: approved, updated, anti-malware devices | An unmanaged laptop walks off with your data |
| 📤 **Sharing settings** | One misclick shares a sensitive file with the **whole internet** |
 
### 🧅 SaaS Runs on IaaS / PaaS
 
| SaaS app | ☁️ Runs on |
|---|---|
| Microsoft 365 | **Azure** |
| Google Drive | **Google Cloud** |
| Slack | **AWS** |
 
> [!NOTE]
> 🔁 The SaaS vendor is **itself a cloud customer**. Slack patches and secures what it runs on AWS, managing its own share of the shared responsibility model **one layer down**.
 
### ✅ Benefits vs ⚠️ Caveat
 
- ✅ Complete solution out of the box · no scaling worries · often preconfigured
- ✅ Accessed over the internet, from anywhere, nothing to host
- ✅ Simple subscription licensing
- ⚠️ **You don't own the software**: you subscribe "forever," a problem for orgs that prefer to pay once
 
### 🎯 When SaaS Fits
 
1. 📧 **Email & messaging**: no mail servers to host
2. 📝 **Productivity apps**: docs, spreadsheets, calendars in a browser
3. 💵 **Finance & expense tracking**: no finance system to host
 
> [!TIP]
> 🏁 SaaS = **least flexible** (you get it the way the vendor built it) but **fastest to adopt** and needs the **least expertise**.
 
---
 
# 🟩 Module 3: Benefits of Cloud Computing
 
> 💻 "There is no cloud, just someone else's computer": **true**, but the benefits beyond that are real.
> 💡 None are *impossible* on-premises; they're **much easier** in the cloud because you rent rather than buy.
> 🔁 Most benefits share one root: **the ability to create new servers instantly.**
 
### 🌈 Microsoft's 7 Benefits
 
> 🟢 High availability · 🔵 Scalability · 🟣 Reliability · 🟡 Predictability · 🔴 Security · 🟠 Governance · ⚫ Manageability
 
> [!IMPORTANT]
> 📝 You must **describe** each one and **recognize** it in a scenario. They overlap, and that's intentional.
 
---
 
## 1️⃣ 🟢 High Availability
 
> 📖 **Definition:** The ability of a system to **keep functioning even if some components fail**.
 
- 💥 **Problem:** one server hosting a revenue website goes down ➜ business stops
- 🧺 **Solution:** **redundancy**, don't put all your eggs in one basket
- 🏢 **On-prem limit:** finite servers; buying more takes time and money
- ☁️ **Cloud:** add servers instantly or automatically; failed hardware under a VM is **automatically replaced**
 
### 🛠️ How It's Built
 
- 🧑‍🤝‍🧑 **Cluster:** a group of identical VMs that cover for each other
- ⚖️ **Load balancer:** spreads traffic across VMs
- 🟣 **PaaS:** happens automatically behind the scenes
- 🔵 **IaaS:** e.g., **Azure Virtual Machine Scale Sets**
 
### 📜 SLA (Service-Level Agreement)
 
- The vendor's **uptime guarantee** for its own services
- Miss it for a month ➜ you typically get a **credit** on your next bill
 
---
 
## 2️⃣ 🔵 Scalability
 
> 📖 **Definition:** The ability to **increase resources to meet demand**, then bring them back down when demand drops.
 
- 📈 **Scenario:** a website goes viral; users in **Asia and Europe** get high latency from a US server; one server **crumbles**
- ☁️ **Cloud fix:** load balancer + **auto-add VMs**, placed **near users worldwide**
- 🔄 **Elasticity:** scaling **in reverse**, removing servers when demand drops so you only pay for what you need
 
### ↔️ Horizontal vs ↕️ Vertical
 
| | ↔️ **Horizontal = Scale OUT** | ↕️ **Vertical = Scale UP** |
|---|---|---|
| 🛠️ How | **Add more copies** of the VM | Make the existing VM **bigger** (CPU, memory, disk) |
| ⚖️ Load balancer | ✅ Distributes traffic | — |
| 🤖 Automation | ✅ Typically **automatic** | 🖐️ Usually **manual** |
| ⏸️ Downtime | ✅ **None** | ⚠️ Usually: power off, resize, power on |
| 🏷️ | **Typical cloud model** | Possible for individual VMs |
 
> [!TIP]
> 🎯 **Exam:** "**more VMs**" ➜ **scale out (horizontal)** · "**more CPU / memory** on an existing VM" ➜ **scale up (vertical)**
 
### 🆚 High Availability vs Scalability
 
| | 🟢 **High Availability** | 🔵 **Scalability** |
|---|---|---|
| 🧩 Problem | Something **breaks** | **Demand changes** |
| ❓ Question | "Will it **stay up**?" | "Can it **keep up**?" |
| ☁️ Solution | Redundant copies, auto-replace failed VMs | Add or remove resources as needed |
| 🔑 Exam keywords | **failure, outage, uptime, SLA** | **more users, traffic spikes, pay for what you use** |
 
> 🧱 Same building blocks (extra VMs + load balancer) achieve **both**, for different reasons.
 
---
 
## 3️⃣ 🟣 Reliability
 
> 📖 **Definition:** The ability of a system to **recover from failures and disasters** and continue to function.
 
| 🟢 High Availability | 🟣 Reliability |
|---|---|
| Keep the service **up as much as possible** (what an **SLA** measures) | What happens **when something goes wrong**, especially big things like **losing a region**, and **recovering** |
 
### 🛠️ Two Cloud Strategies
 
1. 🚫🎯 **No single point of failure**: the cloud is decentralized; other copies pick up the load (if you deployed more than one)
2. 🌍 **Deploy to multiple regions**: survive a **regional disaster**; bonus: app stays close to global users
 
---
 
## 4️⃣ 🟡 Predictability
 
### ⚙️ Predictable Performance
 
- Consistent performance **regardless of load or user location**
- Built with **autoscaling (horizontal)**, **high availability**, **load balancing** across VMs and regions
- ⚠️ The cloud gives the tools; **you must design** your app to use them: multiple regions, no single point of failure, autoscaling from day one
- 📚 Microsoft collects best practices in the **Well-Architected Framework** (beyond exam scope)
 
### 💰 Predictable Costs
 
- 🔎 **Real-time cost tracking**
- 🧮 **Pricing calculators** to estimate before building
- 📈 **Forecasting tools** to project month-end or year-end spend
- 💡 **Analytics** that recommend ways to lower cost while keeping performance
- 🏷️ Azure: **Microsoft Cost Management** + the **Pricing Calculator**
 
---
 
## 5️⃣ 🔴 Security
 
> 📖 The vendor offers many security solutions, and **you choose how much security control to manage yourself**.
 
| Want… | Choose |
|---|---|
| 🎛️ **Maximum control** (OS, software, patching) | 🔵 **IaaS** |
| 🤝 Vendor handles patching | 🟣 **PaaS** or 🟢 **SaaS** |
 
- 🗄️ **Example:** SQL on your own VM ➜ *you* patch OS + DB. Managed DB (PaaS) ➜ *provider* patches both.
- 🌐 **Network:** vendors handle internet threats like **DDoS attacks** and provide **firewalls** to control traffic
 
---
 
## 6️⃣ 🟠 Governance
 
> 📖 **Standards and compliance enforcement**: tools that **set standards and enforce them automatically** across hundreds or thousands of resources.
 
- 🏷️ Azure tool: **Azure Policy**
- 🔐 **Minimum standards**: e.g., all data at rest **must be encrypted**
- 📍 **Location restrictions**: deploy only to specific regions, for **data sovereignty**
- 📜 Helps meet **GDPR, HIPAA, FISMA** and more
- 🧰 Vendor provides: **templates** (pre-made and custom), **auditing tools**, **automated patching**
 
---
 
## 7️⃣ ⚫ Manageability
 
| ☁️ **Management OF the cloud** | 🖱️ **Management IN the cloud** |
|---|---|
| **What** you do to resources (often automatic) | **How** you interact with resources |
| 📈 Autoscaling based on demand | 🌐 **Web portal** (Azure portal) |
| 🩺 Monitoring resource health | ⌨️ **Command line** (Azure CLI, Azure PowerShell) |
| 📄 Template-based deployments | 🔌 **APIs** (Azure REST APIs) |
| 🔁 Auto-replace failing resources | |
| 🔔 Alerts on configured metrics | |
 
> [!TIP]
> 🧠 **OF** = **what** you're doing to resources · **IN** = **how** you're doing it
 
---
 
# 🧠 Quick Memory Tricks
 
> 🔤 **7 Benefits:** "**H**appy **S**quirrels **R**arely **P**anic, **S**tay **G**rounded & **M**ellow"
> = **H**igh availability · **S**calability · **R**eliability · **P**redictability · **S**ecurity · **G**overnance · **M**anageability
 
> 💰 **Pricing trio:** IaaS → **A**llocate · PaaS → **U**se · SaaS → **S**ubscribe
 
> 🍳 **Kitchen:** IaaS = rent a kitchen you set up · PaaS = ready kitchen, bring recipe (code) + ingredients (data) · SaaS = restaurant
 
> 🧩 **Cloud definition = D-A-C:** **D**elivery · **A**dvantages · **C**ost efficiency
 
> 🛡️ **Always yours:** data, devices, accounts · **Always the provider's:** the building and physical stuff
 
> ☁️ **Models:** Private 🔒 *cloud for one* · Public 🌐 *cloud for everyone* · Hybrid 🔗 *best of both* (**bursting** & **sensitive data**)
 
> 💸 **CapEx** = big **C**heque upfront 🏗️ · **OpEx** = **O**ngoing, pay-as-you-go 🔄 = **cloud**
 
> ↔️ **OUT** = more machines · ↕️ **UP** = bigger machine
 
### 🔑 Exam Keyword Cheat Sheet
 
| If the question says… | 👉 Think |
|---|---|
| failure, outage, uptime, **SLA** | 🟢 High availability |
| more users, traffic spike, pay for what you use | 🔵 Scalability |
| region lost, disaster, **recover** | 🟣 Reliability |
| forecast costs, pricing calculator, consistent performance | 🟡 Predictability |
| DDoS, firewall, patching control | 🔴 Security |
| policy, compliance, encryption required, allowed regions | 🟠 Governance |
| portal, CLI, PowerShell, API, monitoring, alerts | ⚫ Manageability |
| "fully managed", no OS to patch | 🟣 PaaS |
| install updates on a server, lift-and-shift | 🔵 IaaS |
| ready-to-use app, per-user subscription | 🟢 SaaS |
| runs only when triggered, charged per execution | ⚡ Serverless |
| holiday bursting, sensitive data kept on-prem | 🔗 Hybrid |
| depreciation, big upfront purchase | 🏗️ CapEx |
 
---
 
# 📝 AZ-900 Practice Questions
 
> 💡 Click **"Show answer"** to reveal each answer.
 
## 🟦 Part 1: Describing Cloud Computing
 
**Q1.** Roughly what percentage of the AZ-900 exam is "Describe cloud concepts"?
- A) 10–15% · B) 15–20% · C) 25–30% · D) 40–45%
 
<details><summary>✅ Show answer</summary>
 
**C) 25–30%.**
</details>
 
**Q2.** Which best matches Microsoft's definition of cloud computing?
- A) Storing files on a USB drive
- B) The delivery of computing services over the internet
- C) Running servers in your own building
- D) A single global computer owned by Microsoft
 
<details><summary>✅ Show answer</summary>
 
**B)**
</details>
 
**Q3.** Provisioning a new server in **minutes** instead of waiting for procurement is called:
- A) Global reach · B) Agility · C) Governance · D) CapEx
 
<details><summary>✅ Show answer</summary>
 
**B) Agility.**
</details>
 
**Q4.** Placing services in datacenters **close to users worldwide** is:
- A) Agility · B) Global reach · C) Shared tenancy · D) Depreciation
 
<details><summary>✅ Show answer</summary>
 
**B) Global reach.**
</details>
 
**Q5.** 🟩 True or False: "'The cloud' is a single system run by one vendor."
 
<details><summary>✅ Show answer</summary>
 
**False.** It is **decentralized** across many providers.
</details>
 
**Q6.** 🟩 True or False: "IaaS, PaaS and SaaS apply only to Microsoft Azure."
 
<details><summary>✅ Show answer</summary>
 
**False.** These concepts are **vendor-neutral**.
</details>
 
## 🛡️ Part 2: Shared Responsibility
 
**Q7.** Regardless of service type, which is **always** the customer's responsibility?
- A) Physical hosts · B) Operating system · C) Information and data · D) Physical network
 
<details><summary>✅ Show answer</summary>
 
**C)**, along with devices and accounts.
</details>
 
**Q8.** Once you move to **any** cloud service type, which always becomes the provider's job?
- A) Accounts · B) Physical datacenter · C) Data · D) Devices
 
<details><summary>✅ Show answer</summary>
 
**B) Physical datacenter**, plus the physical network and hosts.
</details>
 
**Q9.** You install SQL Server on an Azure VM. Who patches the **OS**?
- A) Microsoft · B) The customer · C) Shared · D) Automatic
 
<details><summary>✅ Show answer</summary>
 
**B) The customer.** It's IaaS.
</details>
 
**Q10.** You use a **managed** cloud SQL database. Who patches the database software?
- A) Customer · B) Cloud provider · C) Auditor
 
<details><summary>✅ Show answer</summary>
 
**B) Cloud provider.** You still own the data.
</details>
 
**Q11.** In PaaS and SaaS, identity and directory infrastructure is:
- A) Customer only · B) Provider only · C) Shared
 
<details><summary>✅ Show answer</summary>
 
**C) Shared.** The provider runs the system; you decide who gets access.
</details>
 
**Q12.** In which service type does the **OS** first become the provider's responsibility?
- A) On-premises · B) IaaS · C) PaaS · D) Never
 
<details><summary>✅ Show answer</summary>
 
**C) PaaS.**
</details>
 
**Q13.** Why does the shared responsibility model matter for security?
- A) It removes all customer responsibility
- B) It prevents gaps where each side assumes the other handles something
- C) It makes the cloud free
- D) It guarantees 100% uptime
 
<details><summary>✅ Show answer</summary>
 
**B)**
</details>
 
## ☁️ Part 3: Cloud Models
 
**Q14.** An organization needs **full control** and can't share physical servers. Best model?
- A) Public · B) Private · C) Hybrid · D) Multi-cloud
 
<details><summary>✅ Show answer</summary>
 
**B) Private.**
</details>
 
**Q15.** A startup wants **no upfront investment** and to start immediately. Best model?
- A) Private · B) Public · C) On-premises
 
<details><summary>✅ Show answer</summary>
 
**B) Public.**
</details>
 
**Q16.** A retailer runs on-prem but uses cloud capacity **only during holiday sales**. Model?
- A) Private · B) Public · C) Hybrid
 
<details><summary>✅ Show answer</summary>
 
**C) Hybrid**: bursting for temporary demand.
</details>
 
**Q17.** 🟩 True or False: "A private cloud must be in your own company's building."
 
<details><summary>✅ Show answer</summary>
 
**False.** A third party can host it; it's private because the hardware is **dedicated**.
</details>
 
**Q18.** What is the main trade-off of hybrid cloud?
- A) No flexibility · B) Must share all hardware · C) Complexity of managing two environments · D) Can't connect privately
 
<details><summary>✅ Show answer</summary>
 
**C)**
</details>
 
**Q19.** Which Azure service manages **on-prem and other-cloud** resources from the Azure interface?
- A) ExpressRoute · B) Azure Arc · C) VPN Gateway · D) Azure Monitor
 
<details><summary>✅ Show answer</summary>
 
**B) Azure Arc.**
</details>
 
**Q20.** Which provides a **dedicated private connection** from on-prem to Azure?
- A) Azure Arc · B) Azure ExpressRoute · C) Azure portal · D) Public internet
 
<details><summary>✅ Show answer</summary>
 
**B) ExpressRoute.** A VPN is the other common option.
</details>
 
**Q21.** Running workloads on **Azure and AWS**, privately connected, is:
- A) Private cloud · B) Multi-cloud · C) SaaS · D) CapEx
 
<details><summary>✅ Show answer</summary>
 
**B) Multi-cloud.**
</details>
 
**Q22.** The main public-cloud concern for highly regulated organizations is:
- A) No managed services · B) High upfront cost · C) Shared tenancy · D) Slow provisioning
 
<details><summary>✅ Show answer</summary>
 
**C) Shared tenancy.**
</details>
 
## 💸 Part 4: Cloud Economics
 
**Q23.** Buying servers and building a datacenter is:
- A) OpEx · B) CapEx · C) Consumption-based · D) SaaS
 
<details><summary>✅ Show answer</summary>
 
**B) CapEx.**
</details>
 
**Q24.** Cloud computing is typically classified as:
- A) CapEx · B) OpEx · C) Depreciation · D) Fixed asset
 
<details><summary>✅ Show answer</summary>
 
**B) OpEx**, a consumption-based model.
</details>
 
**Q25.** Which is **NOT** a benefit of the consumption-based model?
- A) No upfront infrastructure costs
- B) Release resources when not needed
- C) Lower taxable income through depreciation
- D) Add resources when demand rises
 
<details><summary>✅ Show answer</summary>
 
**C)** Depreciation is a **CapEx** advantage.
</details>
 
**Q26.** A company **overbuys** servers for growth that never comes. The problem is:
- A) Shortfall · B) Paying for idle capacity · C) Shared tenancy · D) Agility
 
<details><summary>✅ Show answer</summary>
 
**B)**
</details>
 
**Q27.** 🟩 True or False: "With OpEx you must forecast compute needs 5–10 years ahead."
 
<details><summary>✅ Show answer</summary>
 
**False.** That's CapEx.
</details>
 
## 🔵 Part 5: Service Types Overview & IaaS
 
**Q28.** Which service type gives the **most control**?
- A) SaaS · B) PaaS · C) IaaS · D) Serverless
 
<details><summary>✅ Show answer</summary>
 
**C) IaaS.**
</details>
 
**Q29.** "You pay for what you **allocate**, whether you use it or not" describes:
- A) IaaS · B) PaaS · C) SaaS
 
<details><summary>✅ Show answer</summary>
 
**A) IaaS.**
</details>
 
**Q30.** IaaS is most closely synonymous with:
- A) Web apps · B) Virtual machines · C) Email · D) Serverless functions
 
<details><summary>✅ Show answer</summary>
 
**B) Virtual machines.**
</details>
 
**Q31.** The software on a physical host that creates and manages VMs is the:
- A) Load balancer · B) Hypervisor · C) Firewall · D) SLA
 
<details><summary>✅ Show answer</summary>
 
**B) Hypervisor**, e.g., Hyper-V or VMware.
</details>
 
**Q32.** Which are examples of hypervisors? *(choose two)*
- A) Hyper-V · B) Azure Arc · C) VMware · D) Slack
 
<details><summary>✅ Show answer</summary>
 
**A) Hyper-V** and **C) VMware.**
</details>
 
**Q33.** 🟩 True or False: "VMs on the same physical host can see each other if they belong to different companies."
 
<details><summary>✅ Show answer</summary>
 
**False.** VMs are **completely isolated**.
</details>
 
**Q34.** 🟩 True or False: "When you create an Azure VM, you choose which physical host it runs on."
 
<details><summary>✅ Show answer</summary>
 
**False.** The vendor manages host placement.
</details>
 
**Q35.** By default, who patches the OS **inside** an Azure VM?
- A) Microsoft · B) The customer · C) Hypervisor · D) Nobody can
 
<details><summary>✅ Show answer</summary>
 
**B) The customer.** Optional services can help.
</details>
 
**Q36.** Moving existing workloads to the cloud **as-is, without rewriting** them is:
- A) Bursting · B) Lift-and-shift · C) Serverless · D) Elasticity
 
<details><summary>✅ Show answer</summary>
 
**B) Lift-and-shift**, a classic IaaS scenario.
</details>
 
**Q37.** An old line-of-business app needs a specific OS and extra software installed alongside it. Best fit?
- A) SaaS · B) PaaS · C) IaaS
 
<details><summary>✅ Show answer</summary>
 
**C) IaaS.**
</details>
 
**Q38.** Which is the **fundamental building block** for all other cloud service types?
- A) SaaS · B) PaaS · C) IaaS · D) Serverless
 
<details><summary>✅ Show answer</summary>
 
**C) IaaS.**
</details>
 
## 🟣 Part 6: PaaS & Serverless
 
**Q39.** A company wants to deploy a web app **without managing the OS**. Best fit?
- A) IaaS · B) PaaS · C) SaaS · D) On-premises
 
<details><summary>✅ Show answer</summary>
 
**B) PaaS.**
</details>
 
**Q40.** In the kitchen analogy for PaaS, the **recipe** and **ingredients** are:
- A) OS and servers · B) Your application and your data · C) Network and firewall · D) Hypervisor and host
 
<details><summary>✅ Show answer</summary>
 
**B)**
</details>
 
**Q41.** A service is described as "**fully managed**." It is most likely:
- A) IaaS · B) PaaS · C) On-premises · D) Private cloud
 
<details><summary>✅ Show answer</summary>
 
**B) PaaS.**
</details>
 
**Q42.** An exam scenario has you **installing updates on a server**. Which is it NOT?
- A) IaaS · B) PaaS · C) On-premises
 
<details><summary>✅ Show answer</summary>
 
**B) PaaS.** In PaaS you never touch the OS.
</details>
 
**Q43.** Which Azure service is the most common **serverless** example?
- A) Azure Virtual Machines · B) Azure Functions · C) Microsoft 365 · D) ExpressRoute
 
<details><summary>✅ Show answer</summary>
 
**B) Azure Functions.**
</details>
 
**Q44.** Code runs only when a **file is uploaded**, and you're charged **only while it runs**. This is:
- A) IaaS · B) Serverless · C) SaaS · D) Private cloud
 
<details><summary>✅ Show answer</summary>
 
**B) Serverless** ("extreme PaaS").
</details>
 
**Q45.** Which is a **trade-off** of PaaS compared to IaaS?
- A) More management overhead
- B) Less control and limited tools
- C) Must patch the OS
- D) Higher upfront cost
 
<details><summary>✅ Show answer</summary>
 
**B)**
</details>
 
**Q46.** In PaaS, which is **still the customer's** responsibility?
- A) Patching the OS
- B) Physical servers
- C) Application secrets like keys and passwords
- D) Hypervisor updates
 
<details><summary>✅ Show answer</summary>
 
**C)** Plus your code and data access settings.
</details>
 
**Q47.** A storage container is accidentally set to **public**, exposing data. Whose responsibility was it?
- A) Microsoft · B) The customer · C) The hypervisor
 
<details><summary>✅ Show answer</summary>
 
**B) The customer.** Access settings are always yours.
</details>
 
**Q48.** Which are Azure PaaS examples? *(choose two)*
- A) App Service · B) Azure Virtual Machines · C) Azure SQL Database · D) Microsoft 365
 
<details><summary>✅ Show answer</summary>
 
**A) App Service** and **C) Azure SQL Database.**
</details>
 
## 🟢 Part 7: SaaS
 
**Q49.** Microsoft 365, Zoom, Salesforce and Slack are examples of:
- A) IaaS · B) PaaS · C) SaaS
 
<details><summary>✅ Show answer</summary>
 
**C) SaaS.**
</details>
 
**Q50.** SaaS pricing is typically:
- A) Pay per allocated CPU · B) Subscription, per user · C) One-time purchase · D) Per execution
 
<details><summary>✅ Show answer</summary>
 
**B)**
</details>
 
**Q51.** In SaaS, who is responsible for **turning on MFA**?
- A) The vendor · B) The customer · C) Nobody
 
<details><summary>✅ Show answer</summary>
 
**B) The customer.** The vendor offers it; you enable and enforce it.
</details>
 
**Q52.** Which is a **disadvantage** of SaaS?
- A) Must host servers
- B) You don't own the software and pay ongoing subscriptions
- C) Highest management overhead
- D) Must patch the OS
 
<details><summary>✅ Show answer</summary>
 
**B)**
</details>
 
**Q53.** 🟩 True or False: "SaaS applications run on IaaS and PaaS behind the scenes."
 
<details><summary>✅ Show answer</summary>
 
**True.** Microsoft 365 runs on Azure, Google Drive on Google Cloud, Slack on AWS.
</details>
 
**Q54.** Which service type is **least flexible** but **fastest to adopt**?
- A) IaaS · B) PaaS · C) SaaS
 
<details><summary>✅ Show answer</summary>
 
**C) SaaS.**
</details>
 
## 🟩 Part 8: Benefits of Cloud Computing
 
**Q55.** A system keeps running **even when a server fails**. Which benefit?
- A) Scalability · B) High availability · C) Governance · D) Manageability
 
<details><summary>✅ Show answer</summary>
 
**B) High availability.**
</details>
 
**Q56.** The vendor's **uptime guarantee**, with a bill credit if missed, is called a(n):
- A) SLA · B) API · C) CapEx · D) VPN
 
<details><summary>✅ Show answer</summary>
 
**A) SLA (service-level agreement).**
</details>
 
**Q57.** What spreads traffic across multiple VMs so no single VM carries all the load?
- A) Hypervisor · B) Load balancer · C) Firewall · D) Azure Policy
 
<details><summary>✅ Show answer</summary>
 
**B) Load balancer.**
</details>
 
**Q58.** Your app **adds more VMs** automatically during a traffic spike. This is:
- A) Vertical scaling · B) Horizontal scaling (scale out) · C) Governance · D) Reliability
 
<details><summary>✅ Show answer</summary>
 
**B) Horizontal scaling.**
</details>
 
**Q59.** Upgrading a VM from 4 to 16 vCPUs is:
- A) Scale out · B) Scale up (vertical) · C) Elasticity · D) High availability
 
<details><summary>✅ Show answer</summary>
 
**B) Scale up (vertical).**
</details>
 
**Q60.** Which scaling type **usually requires downtime** and is often **manual**?
- A) Horizontal · B) Vertical
 
<details><summary>✅ Show answer</summary>
 
**B) Vertical**: power off, resize, power on.
</details>
 
**Q61.** **Removing** servers automatically when demand drops is called:
- A) Elasticity · B) Governance · C) Depreciation · D) Bursting
 
<details><summary>✅ Show answer</summary>
 
**A) Elasticity.**
</details>
 
**Q62.** A question mentions **"supporting more users"** and **"traffic spikes."** Which benefit?
- A) High availability · B) Scalability · C) Security · D) Governance
 
<details><summary>✅ Show answer</summary>
 
**B) Scalability.**
</details>
 
**Q63.** An app survives the **loss of an entire region** by running in multiple regions. Which benefit?
- A) Reliability · B) Governance · C) Manageability · D) Predictability
 
<details><summary>✅ Show answer</summary>
 
**A) Reliability.**
</details>
 
**Q64.** Which two strategies does the cloud use for reliability?
- A) Bigger VMs and more RAM
- B) No single point of failure and deploying to multiple regions
- C) CapEx and depreciation
- D) MFA and firewalls
 
<details><summary>✅ Show answer</summary>
 
**B)**
</details>
 
**Q65.** Predictability is split into which two categories?
- A) Performance and cost · B) Security and governance · C) Uptime and SLA · D) CPU and memory
 
<details><summary>✅ Show answer</summary>
 
**A) Performance and cost.**
</details>
 
**Q66.** Using a **pricing calculator** and **Microsoft Cost Management** relates to:
- A) Predictable costs · B) Reliability · C) High availability · D) Security
 
<details><summary>✅ Show answer</summary>
 
**A) Predictability (cost).**
</details>
 
**Q67.** Microsoft's collection of cloud design best practices is the:
- A) Azure Arc · B) Well-Architected Framework · C) Azure Policy · D) SLA
 
<details><summary>✅ Show answer</summary>
 
**B) Well-Architected Framework.**
</details>
 
**Q68.** Cloud vendors protecting against **DDoS attacks** and providing firewalls is an example of:
- A) Security · B) Governance · C) Scalability · D) Predictability
 
<details><summary>✅ Show answer</summary>
 
**A) Security.**
</details>
 
**Q69.** A company **requires all data at rest to be encrypted** and **allows deployments only in EU regions**, enforced automatically. Which benefit and Azure tool?
- A) Security, Azure Firewall
- B) Governance, Azure Policy
- C) Manageability, Azure CLI
- D) Reliability, Azure Arc
 
<details><summary>✅ Show answer</summary>
 
**B) Governance with Azure Policy.**
</details>
 
**Q70.** Using the **Azure portal, Azure CLI, PowerShell or REST APIs** to work with resources is:
- A) Management **of** the cloud
- B) Management **in** the cloud
- C) Governance
- D) Reliability
 
<details><summary>✅ Show answer</summary>
 
**B) Management *in* the cloud** (*how* you interact). Autoscaling, monitoring and alerts are management ***of*** the cloud.
</details>
 
---
 
# 🏁 Final Checklist
 
- [ ] ☁️ Microsoft's cloud definition and its 3 components
- [ ] ⚡ Agility vs 🌍 global reach
- [ ] 🛡️ What's always mine, always the provider's, and what depends
- [ ] 🔒🌐🔗 Pick Private / Public / Hybrid for a scenario
- [ ] 🛰️ Multi-cloud, Azure Arc, ExpressRoute at a high level
- [ ] 💸 CapEx vs OpEx and the 4 consumption-based benefits
- [ ] 🔵 IaaS: VMs, hypervisor, host, isolation, lift-and-shift
- [ ] 🟣 PaaS: "managed", 3 exam clues, trade-offs, what's still mine
- [ ] ⚡ Serverless = extreme PaaS (Azure Functions)
- [ ] 🟢 SaaS: subscription, MFA, device compliance, sharing settings
- [ ] 🌈 All **7** benefits, and recognizing each in a scenario
- [ ] ↔️↕️ Scale out vs scale up; elasticity
- [ ] 🆚 High availability vs scalability vs reliability
- [ ] 🟠 Azure Policy · 🟡 Cost Management · ⚫ Management OF vs IN
 
> 🍀 **Good luck on your AZ-900!**
 
