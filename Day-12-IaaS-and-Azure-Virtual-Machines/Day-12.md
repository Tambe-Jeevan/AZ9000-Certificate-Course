## 🚀 AZ-900 — Day 12

**Infrastructure as a Service (IaaS) & Real-World VM Thinking**

Welcome to **Day 12** of your AZ-900 journey! Yesterday, we looked at how companies pick Public, Private, and Hybrid cloud deployment models. Today, we jump into **Cloud Service Types** from the official AZ-900 study guide, starting with **Infrastructure as a Service (IaaS)**—and connecting it directly to the virtual machines you already know how to create.

---

### 📂 GitHub Repository Folder Name & Social Media Ready Tag

* **Folder Name:** `Day-12-Infrastructure-as-a-Service-IaaS`
* **LinkedIn Post Headline Suggestion:** `Day 12 of my AZ-900 Cloud Journey: Mastering Infrastructure as a Service (IaaS) with Real-World Scenarios 💻☁️`

---

### 🕑 Today's 2-Hour Plan

| Time | Activity |
| --- | --- |
| 0–40 min | What is IaaS? Control, flexibility, and how it fits into AZ-900 |
| 40–60 min | Real-world scenario: When a company chooses IaaS (and when it shouldn't) |
| 60–105 min | Practical lab: Mapping Hyper-V VMs to Azure IaaS + CLI/PowerShell inspection |
| 105–120 min | AZ-900 exam points, interview questions, mini quiz & common mistakes |

---

### 1. What is Infrastructure as a Service (IaaS)? (From Absolute Zero)

**Infrastructure as a Service (IaaS)** is a cloud service model where you rent foundational IT infrastructure—such as virtual machines (compute), virtual networks, IP addresses, and storage disks—over the internet instead of buying physical hardware.

* **How much control do you get?** IaaS gives you the **highest level of control and flexibility** among cloud service models. You choose the operating system (Windows Server or Linux), install your own software or custom configurations, and control OS-level settings.
* **What comes with that control?** Responsibility. Because you control the OS and applications inside the VM, **you** (the customer/IT team) are responsible for OS updates/patching, endpoint security, firewall/NSG rules, and app health—while the cloud provider handles the physical data centers, hosts, power, cooling, and underlying hypervisor.

---

### 2. Real-World Scenario: Should Your Company Use IaaS?

Imagine a mid-sized company moving an older **on-premises Windows application** to the cloud:

* The app depends on a specific Windows version, custom registry/service settings, or legacy software that isn't built for modern serverless or web-app platforms.
* Rewriting the whole app from scratch would take 6 months and a huge budget.
* **Best IaaS move:** Lift-and-shift the workload onto an **Azure Virtual Machine (IaaS)** so your team keeps familiar Windows/Linux administration while dropping physical server hardware maintenance.
* **When IaaS is NOT ideal:** If a developer simply wants to publish a clean web app or API and let the platform handle OS patching and runtime scaling automatically, **PaaS** (like Azure App Service) is usually lighter to manage.

---

### 3. Hands-On Practical Lab (Zero Paid Cloud Needed)

Since you already have `LAB-DC01` and `UBUNTU-SRV01` in Hyper-V on `RAMAYANA` (and want ₹0 spend), use this practical lab to build real operational habits:

1. **Compare Local VM vs. Cloud VM:** Open Hyper-V Manager and look at one VM (`UBUNTU-SRV01` or `LAB-DC01`). List what **you** configure (CPU count, RAM, virtual disk, OS, network adapter, firewall rules) versus what physical hardware sits underneath.
2. **Practice OS & Service Checks:** Start **one** VM at a time (to keep your 2-core / 4-thread i5 CPU smooth):
* On **Windows Server (`LAB-DC01`)**, open PowerShell and check OS/service status:
```powershell
Get-ComputerInfo | Select-Object CsName, WindowsProductName, OsVersion
Get-Service -Name DNS | Select-Object Name, Status, StartType

```


* Or on **Ubuntu (`UBUNTU-SRV01`)**, check system & network details:
```bash
uname -a
ip -br addr

```




3. **Document the Mapping:** In `Day-12-Infrastructure-as-a-Service-IaaS/README.md`, write down 3 things you manage inside a VM and 3 physical infrastructure layers managed by the cloud provider.

---

### 4. Exam, Interview & Revision Wrap-Up

#### 🎯 AZ-900 Exam Points

* IaaS provides virtualized compute, networking, and storage with high administrative control.
* Under the **Shared Responsibility Model**, IaaS shifts physical hardware/datacenter maintenance to the provider, while OS patching, app security, and data remain customer responsibilities.
* Lift-and-shift migrations of legacy/custom-configured apps are classic IaaS use cases.

#### 💼 Interview Questions

1. *Why would a company pick an IaaS Virtual Machine instead of PaaS?*
2. *In an IaaS VM, who is responsible for installing OS security patches—Microsoft or the customer?*

#### 📝 Mini Quiz

1. True or False: With IaaS, you never have to worry about operating system updates.
2. Name two core infrastructure components typically rented in an IaaS model.
3. When migrating an older app that needs custom OS configuration quickly, is IaaS a strong fit? Why?
4. What happens to your monthly spend if you leave a pay-as-you-go IaaS VM running 24/7 vs. stopping/deallocating when unused?

#### ⚠️ Common Mistakes to Avoid

* Thinking a local Hyper-V VM *is* an Azure VM (Hyper-V is your local lab; Azure adds cloud control plane, billing, networking, identity, and global infrastructure).
* Running multiple heavy VMs at once on a dual-core laptop and blaming the OS when CPU contention slows things down.

#### ✅ Day-12 Checklist

* [ ] Explain IaaS in simple words without jargon.
* [ ] Identify who manages what in an IaaS workload.
* [ ] Run the local VM check command and save notes in `Day-12-Infrastructure-as-a-Service-IaaS`.

---

### 📝 LinkedIn & Social Media Post Template (Day 12)

> **🚀 Day 12 of my AZ-900 Cloud Journey!**
> Today, I explored **Infrastructure as a Service (IaaS)**—how cloud virtual machines give IT teams control and flexibility for lift-and-shift and custom workloads, and how responsibilities are split.
> **What I learned & practiced today:**
> 🖥️ **IaaS Fundamentals:** Renting compute, storage, and networking while keeping control over the OS and applications.
> ⚖️ **Shared Responsibility in IaaS:** Cloud provider manages physical infrastructure/hosts; customer handles OS patching, app configuration, and access security.
> 🧠 **Practical Lab:** Audited VM/OS properties via PowerShell/Linux commands and mapped local VM administration to cloud IaaS scenarios.
> Documenting my daily notes and labs in my GitHub repo:
> 👉 **GitHub Repo:** `AZ900-Certificate-Course` (`Day-12-Infrastructure-as-a-Service-IaaS`)
> #MicrosoftAzure #AZ900 #CloudComputing #IaaS #SysAdmin #LearningEveryday #DevOpsJourney

---

Ready for **Day 13: Platform as a Service (PaaS)** whenever you are!