## 🚀 AZ-900 — Day 14

**Software as a Service (SaaS) & Ready-to-Use Cloud Applications**

Welcome to **Day 14** of your AZ-900 journey! Over the past two days, you covered **IaaS** (where you manage the OS, patches, and runtime) and **PaaS** (where the platform manages the OS and runtime so you focus on your app code). Today, we complete the core cloud service models from the AZ-900 study guide with **Software as a Service (SaaS)**—the model where finished software is delivered over the internet with the least day-to-day infrastructure management.

---

### 📂 GitHub Repository Folder Name & Social Media Ready Tag

* **Folder Name:** `Day-14-Software-as-a-Service-SaaS`
* **LinkedIn Post Headline Suggestion:** `Day 14 of my AZ-900 Cloud Journey: Mastering Software as a Service (SaaS) & Real-World Access Control ☁️💼`

---

### 🕑 Today's 2-Hour Plan

| Time | Activity |
| --- | --- |
| 0–40 min | What is SaaS? How finished software works without server or OS maintenance |
| 40–60 min | Real-world scenario: Adopting SaaS tools across an IT/support team |
| 60–105 min | Practical lab: Auditing browser/SaaS sessions, permissions & local access controls |
| 105–120 min | AZ-900 exam points, interview questions, mini quiz & common mistakes |

---

### 1. What is Software as a Service (SaaS)? (From Absolute Zero)

**Software as a Service (SaaS)** is a cloud service model where a provider hosts, runs, updates, and maintains a **complete, ready-to-use software application** over the internet—usually on a subscription or user-based license model.

* **What do you manage in SaaS?** Almost none of the underlying infrastructure, servers, operating systems, databases, or app code updates—those are handled by the SaaS provider. Instead, **you manage your organization's data, user accounts, access permissions, and allowed devices/configurations**.
* **Everyday & Enterprise Examples:** Webmail, cloud office/collaboration suites, ticketing/service desks, and CRM tools accessed through a browser or client app. Even if a company also runs on-premises Active Directory or local servers, SaaS apps live outside your local server room and require strong identity and access hygiene.

---

### 2. Real-World Scenario: Rolling Out a SaaS Tool in a Company

Imagine an IT team supporting 150 employees wants a modern chat, document collaboration, or ticket-tracking tool without building or patching servers:

* **Why SaaS fits:** Employees can log in from approved laptops or browsers right away, features and security patches roll out automatically from the vendor, and IT doesn't maintain a local mail or app server.
* **What still needs IT attention:** When an employee leaves or gets a new laptop, IT must ensure accounts are provisioned/disabled properly, sign-ins are protected, and sensitive company files aren't overshared. *Ready-made software does not magically fix careless user permissions.*
* **When SaaS is NOT a fit:** If your business needs a custom internal workflow or proprietary code tailored specifically to unique internal logic that off-the-shelf software doesn't support, **PaaS** or **IaaS** makes more sense.

---

### 3. Hands-On Practical Lab (Zero Paid Cloud Needed)

You can practice **SaaS identity, access, and session awareness** right on your Windows laptop (`RAMAYANA`) or inside `LAB-DC01` at ₹0 cost:

1. **Audit Active Browser Sessions & Permissions:**
* Open your browser settings/profile and check which accounts are signed in, where active sessions exist, and which third-party apps have access permissions.
* Note how a SaaS app works purely through authentication and authorization over HTTPS—no local VM required.


2. **Practice Local Account & Group Hygiene (SysAdmin Habit):**
* On your Windows PC (`RAMAYANA`) or `LAB-DC01` (with one VM running at a time so CPU stays smooth), inspect local users/groups via PowerShell:
```powershell
Get-LocalUser | Select-Object Name, Enabled, LastLogon
Get-LocalGroup | Select-Object Name, Description

```


* Connect this mentally to SaaS/cloud access: even when software runs in the cloud, **who gets access** and **what they can do** stays a core IT responsibility.


3. **Log Your Notes:** In `Day-14-Software-as-a-Service-SaaS/README.md`, write down 2 SaaS examples, 2 things the vendor manages, and 2 things the customer still manages.

---

### 4. Exam, Interview & Revision Wrap-Up

#### 🎯 AZ-900 Exam Points

* SaaS delivers complete, provider-managed applications over the internet, requiring the least infrastructure/OS management from the customer.
* In the **Shared Responsibility Model**, the provider manages servers, OS, runtime, and app maintenance, while the customer remains responsible for their **data, user accounts, and access**.
* SaaS is ideal when a finished application meets business needs out of the box without custom infrastructure buildout.

#### 💼 Interview Questions

1. *What is the main difference between PaaS and SaaS from an IT administrator's perspective?*
2. *In a SaaS model, why is user access management and data protection still the customer's responsibility?*

#### 📝 Mini Quiz

1. True or False: With SaaS, your IT team must manually patch the underlying virtual machines hosting the application.
2. Which cloud service model provides a finished application ready to use over the internet—IaaS, PaaS, or SaaS?
3. Give one scenario where SaaS is a great choice and one where it is not.
4. Who owns and is responsible for protecting the business data stored inside a SaaS application?

#### ⚠️ Common Mistakes to Avoid

* Thinking SaaS means "zero IT responsibility"—account lifecycle, MFA/access controls, and data governance still matter.
* Calling every cloud-hosted app "PaaS" just because it runs on the internet—if it's a finished end-user product rather than a platform for deploying your own code, it's **SaaS**.

#### ✅ Day-14 Checklist

* [ ] Explain SaaS clearly in plain language.
* [ ] Identify what SaaS providers manage vs. what customers manage.
* [ ] Complete the session/local user audit lab and save notes in `Day-14-Software-as-a-Service-SaaS`.

---

### 📝 LinkedIn & Social Media Post Template (Day 14)

> **🚀 Day 14 of my AZ-900 Cloud Journey!**
> Today, I wrapped up the core cloud service models by studying **Software as a Service (SaaS)**—how finished applications are delivered over the internet and why identity and data protection still rest with the customer.
> **What I learned & practiced today:**
> 💼 **SaaS Fundamentals:** Using ready-to-run cloud applications without managing underlying servers, OS patches, or hosting infrastructure.
> 🔐 **Customer Responsibility in SaaS:** Managing user access, account hygiene, and data security even when the vendor runs the application stack.
> 🛠️ **Practical Lab:** Audited active browser sessions/app access and ran local user/group checks via PowerShell to reinforce access-control habits.
> Documenting my daily notes and labs in my GitHub repo:
> 👉 **GitHub Repo:** `AZ900-Certificate-Course` (`Day-14-Software-as-a-Service-SaaS`)
> #MicrosoftAzure #AZ900 #CloudComputing #SaaS #SysAdmin #LearningEveryday #DevOpsJourney

---

[IaaS vs PaaS vs SaaS cloud service models](https://www.youtube.com/watch?v=6MqLx1rk54c)

This video walks through IaaS, PaaS, and SaaS concepts and use cases for the AZ-900 exam.