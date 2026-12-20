## 🚀 AZ-900 — Day 15

**The Shared Responsibility Model (Deep Dive) & Real-World Ownership Matrix**

Welcome to **Day 15** of your AZ-900 journey! Over the last three days, you mastered **IaaS**, **PaaS**, and **SaaS**. Today, we tie all three together with one of the most heavily tested concepts in the entire **"Describe cloud concepts" (25–30%)** section of the official AZ-900 study guide: the **Shared Responsibility Model**.

Knowing *who fixes what*—between Microsoft and your IT team—saves you from both exam traps and real-world security incidents.

---

### 📂 GitHub Repository Folder Name & Social Media Ready Tag

* **Folder Name:** `Day-15-Shared-Responsibility-Model`
* **LinkedIn Post Headline Suggestion:** `Day 15 of my AZ-900 Cloud Journey: Mastering the Shared Responsibility Model Across On-Prem, IaaS, PaaS & SaaS ⚖️☁️`

---

### 🕑 Today's 2-Hour Plan

| Time | Activity |
| --- | --- |
| 0–30 min | Core Principle: Responsibility Always Shared, Never 100% Outsourced |
| 30–60 min | Full Responsibility Matrix (On-Prem vs. IaaS vs. PaaS vs. SaaS) |
| 60–80 min | Real-World Scenarios: Who gets blamed when a breach or outage happens? |
| 80–105 min | Practical Lab: Building a Responsibility Checklist using your `RAMAYANA` Hyper-V lab |
| 105–120 min | AZ-900 Exam Points, Interview Questions, Mini Quiz & Checklist |

---

### 1. The Golden Rule of Shared Responsibility

When an organization moves to the cloud, it **transfers some responsibilities** to the cloud provider (Microsoft), **but not all of them**.

* **Always the Customer's Responsibility (in every model):**
* **Information and Data** (your files, databases, customer records)
* **Devices** (mobile phones, laptops, workstations accessing the cloud)
* **Accounts and Identities** (user accounts, passwords, MFA, access permissions)


* **Always Microsoft's Responsibility (in cloud models—IaaS, PaaS, SaaS):**
* **Physical Datacenter** (buildings, security guards, cooling, power)
* **Physical Network** (cables, switches, backbone routing inside/between datacenters)
* **Physical Hosts** (the actual bare-metal server hardware running the hypervisor)



Everything in between—**Operating System**, **Network Controls**, **Applications**, and **Identity Infrastructure**—shifts depending on whether you choose IaaS, PaaS, or SaaS.

---

### 2. The Complete Shared Responsibility Matrix

| Responsibility Layer | On-Premises | IaaS (e.g., Azure VM) | PaaS (e.g., App Service) | SaaS (e.g., Microsoft 365) |
| --- | --- | --- | --- | --- |
| **Information and Data** | Customer | Customer | Customer | Customer |
| **Devices (Mobile and PCs)** | Customer | Customer | Customer | Customer |
| **Accounts and Identities** | Customer | Customer | Customer | Customer |
| **Identity & Directory Infrastructure** | Customer | Customer | Shared | Microsoft |
| **Applications** | Customer | Customer | Shared | Microsoft |
| **Network Controls** | Customer | Customer | Shared | Microsoft |
| **Operating System** | Customer | Customer | Microsoft | Microsoft |
| **Physical Hosts** | Customer | Microsoft | Microsoft | Microsoft |
| **Physical Network** | Customer | Microsoft | Microsoft | Microsoft |
| **Physical Datacenter** | Customer | Microsoft | Microsoft | Microsoft |

*(Exam tip: Notice how the table moves diagonally from left to right—as you go from On-Prem → IaaS → PaaS → SaaS, Microsoft manages more layers and you manage fewer.)*

---

### 3. Real-World Scenarios: Who Is Responsible?

Let's test this against realistic IT support and security incidents:

1. **Incident A — Ransomware hits a Windows Server VM in Azure because Windows Updates weren't installed for 8 months.**
* **Who is responsible?** **The Customer.** An Azure VM is **IaaS**, so OS patching and endpoint protection remain your team's job.


2. **Incident B — An employee leaves the company, nobody disables their account, and they download sensitive files from a cloud collaboration tool.**
* **Who is responsible?** **The Customer.** Even in **SaaS**, **Accounts & Identities** and **Data** belong to the customer.


3. **Incident C — A power surge fries a physical server rack in an Azure datacenter.**
* **Who is responsible?** **Microsoft.** Physical datacenter and physical hosts are handled by the cloud provider in IaaS, PaaS, and SaaS.



---

### 4. Hands-On Practical Lab (Zero Paid Cloud Needed)

Map this model directly to your existing **Hyper-V lab** on `RAMAYANA` (keeping your lab light with one VM running at a time):

1. **Inspect Your "On-Premises" Stack:**
* Open **Hyper-V Manager** on `RAMAYANA`. Notice how *you* currently own every layer: the laptop battery/power (**Physical Datacenter**), Wi-Fi/switch (**Physical Network**), HP EliteBook hardware (**Physical Host**), Windows Server / Ubuntu OS patching (**Operating System**), and `LAB-DC01` / `UBUNTU-SRV01` accounts (**Accounts & Identities**).


2. **Simulate a Customer Responsibility Check (OS Patching & Account Hygiene):**
* On `LAB-DC01` (or on Windows PowerShell directly), check the last installed OS hotfixes/updates:
```powershell
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 5 HotFixID, Description, InstalledOn

```


* This exact check is what you still have to perform on an **Azure IaaS VM**—whereas in **PaaS** and **SaaS**, Microsoft handles the underlying OS patching for you.


3. **Save Your Lab Matrix:**
* Create `Day-15-Shared-Responsibility-Model/README.md` in your GitHub repo and copy the matrix above, adding one real example beside each row from your daily IT work or home lab.



---

### 5. Exam, Interview & Revision Wrap-Up

#### 🎯 AZ-900 Exam Points

* **Information & Data**, **Devices**, and **Accounts & Identities** remain the **customer's responsibility** in *all* deployment models.
* **Physical Datacenter**, **Physical Network**, and **Physical Hosts** are managed by **Microsoft** in IaaS, PaaS, and SaaS.
* Operating System patching is **Customer** in IaaS, and **Microsoft** in PaaS and SaaS.

#### 💼 Interview Questions

1. *If a company uses SaaS like Microsoft 365, can they stop worrying about security completely? Why or why not?*
2. *Who is responsible for configuring Network Security Group (NSG) rules on an Azure Virtual Machine?*

#### 📝 Mini Quiz

1. Which three responsibility layers stay with the customer across On-Premises, IaaS, PaaS, and SaaS?
2. Who patches the underlying Operating System when you deploy a web app using Azure App Service (PaaS)?
3. In an IaaS deployment, is Microsoft responsible for the data stored inside your VM?
4. In which model does Microsoft manage the **highest** number of responsibility layers?

#### ✅ Day-15 Checklist

* [ ] Memorize the 3 layers that are *always* the customer's responsibility.
* [ ] Memorize the 3 layers that are *always* Microsoft's responsibility in the cloud.
* [ ] Run `Get-HotFix` locally and save your notes in `Day-15-Shared-Responsibility-Model`.

---

### 📝 LinkedIn & Social Media Post Template (Day 15)

> **🚀 Day 15 of my AZ-900 Cloud Journey!**
> Today, I wrapped up the core **Cloud Concepts** pillar by diving deep into the **Shared Responsibility Model**—understanding exactly how security and maintenance duties shift across On-Premises, IaaS, PaaS, and SaaS.
> **Key takeaways from today:**
> ⚖️ **Always the Customer:** Information & Data, Devices, and Accounts & Identities stay with you in every model.
> 🏢 **Always the Cloud Provider:** Physical Datacenter, Physical Network, and Physical Hosts are managed by Microsoft in the cloud.
> 🛠️ **Practical Lab:** Ran `Get-HotFix` via PowerShell to inspect OS patch levels and mapped every layer against my local Hyper-V lab.
> Documenting my daily notes and labs in my GitHub repo:
> 👉 **GitHub Repo:** `AZ900-Certificate-Course` (`Day-15-Shared-Responsibility-Model`)
> #MicrosoftAzure #AZ900 #CloudComputing #SharedResponsibility #SysAdmin #LearningEveryday #DevOpsJourney

---

Congratulations on finishing the core **Describe Cloud Concepts (25–30%)** domain! Let me know when you are ready for **Day 16: Phase 3 Kickoff — Azure Core Architecture (Regions, Region Pairs & Availability Zones)**!