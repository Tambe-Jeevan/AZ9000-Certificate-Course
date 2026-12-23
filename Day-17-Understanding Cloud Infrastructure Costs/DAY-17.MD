## 🚀 AZ-900 — Day 17

**Azure Management Hierarchy: Resources, Resource Groups, Subscriptions & Management Groups**

Welcome to **Day 17** of your AZ-900 journey! Yesterday you mapped Azure's physical footprint—Regions, Region Pairs, and Availability Zones. Today we move one layer up into **logical organization**, which sits right in the **Azure Architecture and Services (35–40%)** domain of the exam guide.

---

### 📂 GitHub Repository Folder Name & Social Media Ready Tag

* **Folder Name:** `Day-17-Azure-Hierarchy-Resources-Subscriptions-Management-Groups`
* **LinkedIn Post Headline Suggestion:** `Day 17 of my AZ-900 Cloud Journey: Mastering Azure's Management Hierarchy (Resources to Management Groups) 🏗️☁️`

---

### 🕑 Today's 2-Hour Plan

| Time | Activity |
| --- | --- |
| 0–30 min | Resources & Resource Groups (lifecycle, scope & naming rules) |
| 30–55 min | Subscriptions (billing boundary & access scope) |
| 55–80 min | Management Groups (enterprise policy & governance inheritance) |
| 80–105 min | Practical Lab: Hierarchy mapping + local PowerShell/CLI JSON tagging exercise |
| 105–120 min | AZ-900 exam points, interview questions, mini quiz & checklist |

---

### 1. The Four Levels (Top to Bottom)

Azure organizes everything inside a strict four-tier hierarchy so you can apply access control, policies, and cost tracking at the right scope:

1. **Management Groups:** Optional containers above subscriptions used to group multiple subscriptions (for example, `Prod-Subs` vs. `Dev-Test-Subs`) and apply Azure Policy or RBAC consistently.
2. **Subscriptions:** The primary **billing and administrative boundary**. Each subscription has its own usage limits/quotas and payment/credit linkage.
3. **Resource Groups:** Logical folders that hold related **Resources**. Every resource belongs to **one and only one** resource group.
4. **Resources:** Individual Azure instances—such as a Virtual Machine, Virtual Network, NIC, Public IP, or Storage Account.

---

### 2. Rules & Traps AZ-900 Loves to Test

* **Cross-resource-group placement:** A resource group can contain resources from **different Azure regions** (for example, a VM in Central India and a backup vault in South India).
* **Moving vs. deleting:** You can move many (not all) resources from one resource group or subscription to another, and deleting a resource group deletes **every resource inside it**.
* **Inheritance:** Permissions (RBAC) and policies assigned at a higher scope (like a Management Group or Subscription) flow **downward** to child scopes.

| Level | Primary Job | Typical Example |
| --- | --- | --- |
| **Management Group** | Group subscriptions for governance | `Engineering-MG` |
| **Subscription** | Billing, quotas, service boundary | `Pay-As-You-Go-Dev` |
| **Resource Group** | Shared lifecycle & cleanup | `rg-hr-portal-prod` |
| **Resource** | Actual workload component | `vm-hr-web-01`, `vnet-hr-01` |

---

### 3. Hands-On Practical Lab (Zero Paid Cloud Needed)

Even without an active Azure subscription, you can practice **resource-group thinking** right on `RAMAYANA` and in your GitHub repo:

1. **Group Your Local Lab Mentally & on Disk:** Create a `lab-inventory.json` file inside `Day-17-Azure-Hierarchy-Resources-Subscriptions-Management-Groups/` modeling a mini Azure hierarchy for your lab:
```json
{
  "managementGroup": "mg-home-lab",
  "subscription": "sub-zero-cost-study",
  "resourceGroup": "rg-hyperv-core-pune",
  "resources": [
    {"name": "LAB-DC01", "type": "Microsoft.Compute/virtualMachines", "role": "AD-DS"},
    {"name": "UBUNTU-SRV01", "type": "Microsoft.Compute/virtualMachines", "role": "Apache-Lab"}
  ]
}

```


2. **Verify Local Folder & Git Hygiene:** In PowerShell on `RAMAYANA`, confirm your repo files are saved cleanly before committing (remembering 0-byte unsaved files and matching `git config user.email` keep your GitHub commit graph accurate):
```powershell
Get-ChildItem .\Day-17-Azure-Hierarchy-Resources-Subscriptions-Management-Groups | Select-Object Name, Length, LastWriteTime

```


3. **Cleanup Habit:** Write down one reason you would put `LAB-DC01` and `UBUNTU-SRV01` in separate resource groups (independent lifecycle/deletion) versus the same one (shared project teardown).

---

### 4. Exam, Interview & Revision Wrap-Up

#### 🎯 AZ-900 Exam Points

* Hierarchy order: **Management Groups → Subscriptions → Resource Groups → Resources**.
* A resource group is a logical container, **not** a geographic lock—its resources can live in different regions.
* Deleting a resource group cascades to all resources inside it.

#### 💼 Interview Questions

1. *Why would an enterprise split Dev/Test and Production across separate subscriptions instead of just separate resource groups?*
2. *If you assign an RBAC role at the Subscription level, what happens to the Resource Groups inside it?*

#### 📝 Mini Quiz

1. Can a single Azure resource live in two resource groups at the same time?
2. Which level acts as the main billing and quota boundary in Azure?
3. What happens when you delete a Resource Group?

#### ✅ Day-17 Checklist

* [ ] Recite the 4-tier Azure hierarchy from top to bottom.
* [ ] Save `lab-inventory.json` and your notes in `Day-17-Azure-Hierarchy-Resources-Subscriptions-Management-Groups`.

---

### 📝 LinkedIn & Social Media Post Template (Day 17)

> **🚀 Day 17 of my AZ-900 Cloud Journey!**
> Mapped Azure's management hierarchy today—Management Groups, Subscriptions, Resource Groups, and Resources—and how inheritance and lifecycle cleanup work in real environments.
> 👉 **GitHub Repo:** `AZ900-Certificate-Course` (`Day-17-Azure-Hierarchy-Resources-Subscriptions-Management-Groups`)
> #MicrosoftAzure #AZ900 #CloudGovernance #AzureArchitecture #SysAdmin