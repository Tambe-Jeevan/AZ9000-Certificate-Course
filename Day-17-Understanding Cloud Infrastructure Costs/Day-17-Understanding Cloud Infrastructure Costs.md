# **AZ-900 — Day 17: Cloud Infrastructure Costs**



Day 17 of 60

Beginner to practical



**Today's topic:** CapEx vs OpEx, Consumption-Based Pricing, Azure Pricing Calculator and Total Cost of Ownership (TCO).

**Duration:** 2 hours\
**Level:** Absolute beginner\
**Practical approach:** Understand how a company pays for traditional IT infrastructure versus cloud infrastructure.

In Day 16, you learned why companies use cloud computing: high availability, scalability, elasticity, reliability, predictability, security, governance and manageability.

Today, we'll understand an equally important question:

> **If a company moves its servers to Azure, how does it pay for them, and how can it estimate the cost before deploying anything?**

We'll use examples from a company IT environment and your existing Hyper-V lab. No paid Azure deployment is required.

## **1. Today's learning objectives**

By the end of this lesson, you should be able to:

1. Explain CapEx and OpEx in simple language.
2. Compare traditional infrastructure costs with cloud costs.
3. Explain consumption-based pricing.
4. Understand pay-as-you-go pricing.
5. Identify the main factors that affect Azure costs.
6. Explain the difference between the Azure Pricing Calculator and TCO Calculator.
7. Estimate a hypothetical cloud infrastructure cost.

## **2. First understand: Why does IT infrastructure cost money?**

Imagine ABC Technologies has 100 employees.

The company needs:

- 100 desktop computers.
- 2 physical servers.
- 1 network switch.
- 1 router and firewall.
- Internet connectivity.
- Server storage.
- UPS and electricity.
- Cooling and maintenance.
- IT support engineers.

All these things require money.

But there are two different ways the company can arrange and pay for its infrastructure.

**Option A:** Buy and own the equipment.

**Option B:** Rent computing infrastructure from a cloud provider such as Microsoft Azure.

These two approaches introduce our first concepts: CapEx and OpEx.

## **3. What is CapEx? (Capital Expenditure)**

**Definition:** CapEx is money spent to purchase or improve long-term assets that a company owns and uses over time.

In simple language:

> Buy something today, own it, and use it for several years.

### **Real-world example**

Suppose ABC Technologies purchases a physical server.

[HPE ProLiant DL380 G10 2U Rack Server - 1 x Xeon Silver 4214R - 32 GB RAM HDD SSD - Serial ATA/600, 12Gb/s SAS Controller - 2 Processor Support - 16 MB Graphic Card - P24842-B21 | Novatech](https://images.openai.com/static-rsc-4/oqXi4PFB11dMjlwvXkRtKHatlIc2uhKxV0rmbnNgziOyUk0JyyylSnHldugH-cD7WWlqvh4rd8F-iOAVcqgpyPF3ePDIXdYq__wBy57rIwPViVVtFXKjRqaxNR3KlLrqhDLoIwEnysk5FqxgvzQnoqzr3risWi80uzqupoJB1xc?purpose=inline)

[novatech.co.uk](https://www.novatech.co.uk/products/hpe-proliant-dl380-g10-2u-rack-server-1-x-xeon-silver-4214r-32-gb-ram-hdd-ssd-serial-ata600-12gbs-sas-controller-2-processor-support-16-mb-graphic-card/p24842-b21.html?utm_source=chatgpt.com)

| Item                   | Example cost  |
| ---------------------- | ------------- |
| Physical server        | ₹3,00,000     |
| UPS                    | ₹40,000       |
| Network equipment      | ₹50,000       |
| Initial setup          | ₹20,000       |
| **Initial investment** | **₹4,10,000** |

These are illustrative figures, not current market quotations.

The company spends ₹4,10,000 to purchase and set up its infrastructure.

It owns the equipment.

This is an example of **Capital Expenditure (CapEx)**.

### **Why do companies use CapEx?**

- They want to own their hardware.
- They want long-term control over infrastructure.
- They have a suitable data center or server room.
- They expect to use the equipment for several years.

### **Disadvantages of CapEx**

- Large initial investment.
- Hardware maintenance.
- Replacement costs.
- Electricity and cooling expenses.
- Hardware can become outdated.
- Expanding capacity may require buying additional equipment.

**Important:** CapEx does not mean the company never pays again. Maintenance, electricity, software licensing and other operating costs may continue.

## **4. What is OpEx? (Operational Expenditure)**

**Definition:** OpEx is money spent on the ongoing operation of a business or service.

In simple language:

> Pay regularly for the services and resources you use.

### **Real-world example**

Instead of purchasing a physical server, ABC Technologies rents a virtual machine from Azure.

[HCLTech Sovereign Cloud for AI-Ready Control | HCLTech](https://images.openai.com/static-rsc-4/5EbUHrUa9O6M9RwmuhvFWmE9BPF_5apsjGscac2zHKVScnYa4WmzofZaLFzIat8jpAo8MDGjvMw1BJ89gYJZ_sk9PCB1EOXyO6rhUG8EBq4GcsHytT1hZZ8pLNBgaS5BoZEbFLz_0U4yGYKkDZp2ArraExxGzWxsk7CCrQDohzs?purpose=inline)

[hcltech.com](https://www.hcltech.com/sovereign-cloud-ai-control?utm_source=chatgpt.com)

The company may pay for:

- Virtual machine compute.
- Storage.
- Network usage.
- Backup.
- Other services.

For example, imagine its monthly cloud bill is ₹15,000.

It pays for the resources according to the applicable pricing and billing arrangement.

This is an example of an operating expense (OpEx).

### **Why do companies use OpEx?**

- Less initial hardware investment.
- Easier to increase or reduce resources.
- No need to purchase physical servers.
- Pay for services based on their billing model.
- Easier to start projects without buying all infrastructure first.

**Important:** Cloud spending is often treated as OpEx, but actual accounting treatment depends on the nature of the expense and applicable accounting rules.

## **5. CapEx vs OpEx — Main difference**

[Tower or Rack Server for Office: What to Choose and Why](https://images.openai.com/static-rsc-4/INzZwd9bxoe_eQ_28ms6nyxOByia4AfiEyTYCDnfyv_xuCqrIZEncrOx01sSJtDFYfMzgjA9S3IWjuwW4HZMtPNEonPrwNctqUzdnAfeMA4HWk8LFbpJK_O1q7lLgCpcHs3XLA2OAn6BDC5RV1mWoHaik4GuYKmoVFjymBFkSSY?purpose=inline)

**CapEx**

# **Buy**

Own the physical equipment.

[Microsoft, Amazon, and Google operate half the world’s 600 hyperscale data centers - DCD](https://images.openai.com/static-rsc-4/5IkdFdBYX5x3dnbJrXseluzg55GQtRxEQElpRp1UfMMkvABfBxmyNIN9VA8YRoRoup2tzAHDjtrHlkeONmgwdIMGR1yKwnurYwjT4OQb3C95unPCRqMWCKn1_5sr27FR-AnzJ80zi-xYJJSeQX8b1xrl2R290yuZH7NwEPYasEA?purpose=inline)

**OpEx**

# **Use**

Pay for services and operations.

| CapEx                                                | OpEx                                     |
| ---------------------------------------------------- | ---------------------------------------- |
| Purchase assets                                      | Pay ongoing expenses                     |
| Usually larger initial investment                    | Often lower initial investment           |
| Company owns hardware                                | Provider owns cloud hardware             |
| Hardware maintenance is the company's responsibility | Provider manages physical infrastructure |
| Capacity expansion may require purchases             | Resources can often be adjusted          |

**Remember for the exam:**

- CapEx = upfront investment in physical assets.
- OpEx = ongoing operational spending.
- Cloud computing often shifts spending from CapEx toward OpEx.

## **6. What is Consumption-Based Pricing?**

This is one of the most important cloud pricing concepts.

**Definition:** Consumption-based pricing means you pay according to the amount of a service or resource you consume, subject to that service's billing rules.

Think about your mobile phone.

Suppose you recharge with a plan that gives you a certain amount of data.

You use that data as needed.

Cloud services have similar usage-based billing models, although the exact billing unit depends on the service.

### **Azure example**

Imagine you create an Azure virtual machine.

Its charges may depend on:

- VM size (CPU and RAM).
- Operating system and licensing.
- How long compute is billed.
- Disk type and capacity.
- Public IP configuration.
- Network data transfer.
- Additional services.

For example:

| Resource        | Possible billing basis                |
| --------------- | ------------------------------------- |
| Virtual machine | Compute usage and VM configuration    |
| Managed disk    | Provisioned disk type and size        |
| Storage account | Capacity, operations and redundancy   |
| Bandwidth       | Data transfer and routing conditions  |
| Backup          | Protected instances and storage usage |

The exact charging rules differ by service and region.

### **A simple example**

Imagine a hypothetical Azure compute service costs ₹10 per hour.

- Used for 1 hour = ₹10.
- Used for 10 hours = ₹100.
- Used for 100 hours = ₹1,000.

Illustrative arithmetic only. ₹10/hour is not an actual Azure price.

The basic idea is that greater usage can mean greater charges.

### **Why is consumption-based pricing useful?**

Imagine your company needs a test server for only 5 hours.

With traditional infrastructure, the company may need to purchase and maintain hardware even when it is not being used.

With an eligible cloud billing model, it may pay for only the billable usage period, plus any other applicable charges.

**Important exam point:** Stopping or deallocating a VM can stop its compute charges, but attached disks, backups, reserved IP resources and other services may still incur costs.

## **7. What is Pay-As-You-Go?**

Pay-As-You-Go (PAYG) is a cloud purchasing model in which you pay for eligible services based on usage, without committing to a long-term fixed purchase for those services.

For example:

- Create a VM.
- Use it for your workload.
- Stop or delete it when no longer required.
- Pay according to the applicable billing rules.

### **PAYG vs traditional server purchase**

| Traditional server                  | Pay-As-You-Go cloud                    |
| ----------------------------------- | -------------------------------------- |
| Purchase hardware first             | Provision resources when required      |
| Large initial payment               | Usage-based charges                    |
| Capacity planned in advance         | Capacity can be adjusted               |
| Physical equipment owned by company | Cloud infrastructure owned by provider |

Azure also offers other purchasing options, including reservations and savings plans for eligible services. These may offer discounts in exchange for commitments.

**Exam reminder:** Pay-As-You-Go is flexible, but it does not automatically guarantee the lowest price.

## **8. What factors affect Azure costs?**

Let's imagine you are the IT administrator of ABC Technologies.

Your manager asks:

> "How much will it cost to run our application in Azure?"

You cannot answer just by saying, "We need one VM."

You need to understand several cost factors.

**1. Region**

[This map details the spread of Azure data centers across the world | Windows Central](https://images.openai.com/static-rsc-4/ZsF3biKA8vfcXVqrcp_nzz01NpSo68nD_mqU_ycGFtSCJG2jEfTxa_dlPZY69tCfJbzhcrNvBot_jivjPFmRrZnlQDDH7FvIW_hKU_eE_iuybol9Y_zxdWTmn7XY_JoZz4ZpBxlI5qmX80AsVjVI5faFtVuKclZwZ8HtC32b7LU?purpose=inline)

[windowscentral.com](https://www.windowscentral.com/map-details-spread-azure-data-centers-across-world?utm_source=chatgpt.com)

Azure resource prices can differ between regions. The same type of resource may have different prices depending on where it is deployed.

**2. VM size**

[Один AMD EPYC 7543 способен тягаться с двумя Intel Xeon Platinum 8280 — i2HARD](https://images.openai.com/static-rsc-4/XY99p8BsEmktFi-m8utbXC27BHD6_NTziMSran545zDuJjYJNQ4KhKJdZHJCbyvNQvS5P54ZeE9TwYV4-ItuGcOR6mDykk0pAYxWtyp13HBMvPol0f954auQWGzbbnnINDSXVHSIKEylEZD__kpsSpgKWAemUy8H6lgN-FpEisY?purpose=inline)

[i2hard.ru](https://i2hard.ru/publications/26545/?utm_source=chatgpt.com)

A VM with more vCPUs and RAM generally costs more than a smaller VM of the same family.

**3. Storage**

[Hard disk field - cloud computing](https://images.openai.com/static-rsc-4/9bkn4yz5f8_fGBCvfCX_8cH8iMykuHv7tdsvgOnodQ_4CrYUHRiXsOzaVEtQqnJWMLXqqNhy2ZQR1iYE6RbaEicprSp0VbZD1ObGPB2IX76Cnf6AF_EW617QEVwGlDxbZRS3OtSHKc9NSpmZlV1P5bEtEAgi0QqydEwI00ArzYcAoO7HeNHW_VW80y63Slej?purpose=inline)

Storage costs depend on capacity, type, performance tier and redundancy.

**4. Running time**

A resource billed by time may cost more when it runs longer.

**5. Network usage**

Data transfer and network-related services can create additional charges.

**6. Licensing and extra services**

Operating system licensing, backup, monitoring and security features may affect the total bill.

## **9. What is the Azure Pricing Calculator?**

Important AZ-900 tool

The **Azure Pricing Calculator** is an online tool that helps estimate the cost of Azure services before deploying them.

Official website: [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/?utm_source=chatgpt.com).

Imagine your company wants:

- 1 Windows VM.
- 1 managed disk.
- 1 storage account.
- A particular Azure region.

Before creating those resources, you can use the calculator to estimate their expected charges.

### **How to use it**

1. Open the Azure Pricing Calculator.
2. Select the relevant region.
3. Search for Virtual Machines.
4. Select a suitable VM configuration.
5. Enter the expected usage.
6. Add storage if required.
7. Add other services.
8. Review the estimated monthly cost.

[Quick Guide to Azure Pricing Calculator in 2026](https://images.openai.com/static-rsc-4/6XEQGy6Dyy1bgfcqPSTZbzXMKF13yyvIM4MmzYDlYJnsa-ZaOg5s1wLBA5wvQOjw-EU-aSiK9uS0pXxSglfgR6QewEf_YYvFwD4g1J1h1R1StJJ-uI03b96oFhvE9aT5bsidSFHne86wJONmWQGwD64Wfk96a0iP2IB8PD1KFP4?purpose=inline)

[finout.io](https://www.finout.io/blog/quick-guide-to-azure-pricing-calculator-in-2026?utm_source=chatgpt.com)

**Important:** Calculator results are estimates. Actual bills can vary based on configuration, consumption, currency, taxes, discounts and other applicable charges.

## **10. What is the Azure Total Cost of Ownership (TCO) Calculator?**

The **TCO Calculator** helps organizations estimate potential cost savings when comparing their existing on-premises infrastructure with Azure.

Official website: [Azure TCO Calculator](https://azure.microsoft.com/pricing/tco/calculator/?utm_source=chatgpt.com).

### **Understand with an example**

ABC Technologies currently has:

- 5 physical servers.
- 50 TB of storage.
- Networking equipment.
- Electricity and cooling.
- Server maintenance.
- IT infrastructure costs.

Management wants to understand whether moving workloads to Azure could reduce the overall cost.

The TCO Calculator helps estimate and compare costs such as:

- On-premises hardware.
- Electricity.
- Maintenance.
- Datacenter operations.
- Software costs.
- Estimated Azure costs.

[【AZ-900】Tools for Estimating and Managing Costs in Azure｜AZ START | Azure Getting Started Blog](https://images.openai.com/static-rsc-4/3n-Kk3EgBIT2Q-ZHNFp-T9NCCo8q6k3QHOYKx9unSXbUUubaRnn8DoEEQEmAzOIDODgQ3-ddUG8FyXsvcQErD3SrJUmNmBrsKwNqlTqhP_hMKoGbwSdI55YTMHKua1ldDQ0Krj5zTD4O0Pgqu7zbpos9nGIKviLiMXVC_It5eQA?purpose=inline)

[az-start.com](https://az-start.com/en/cost-calculator-and-billing-management/?utm_source=chatgpt.com)

### **Pricing Calculator vs TCO Calculator**

| Pricing Calculator                      | TCO Calculator                         |
| --------------------------------------- | -------------------------------------- |
| Estimates Azure service costs           | Compares on-premises costs with Azure  |
| Useful before deploying Azure resources | Useful when planning cloud migration   |
| Focuses on selected Azure services      | Considers broader infrastructure costs |

**Easy memory trick:**

- Pricing Calculator = How much might Azure services cost?
- TCO Calculator = How might moving from on-premises to Azure affect total costs?

## **11. Practical Lab — Understand cloud costs without deploying Azure resources**

No Azure account or paid deployment required

Your existing Hyper-V environment is enough to understand resource usage and create a basic cost-comparison exercise.

We'll do two exercises:

- Lab A: Understand how resource usage affects cost.
- Lab B: Compare a traditional server setup with a hypothetical Azure setup.

### **Lab A — Understand the cost of running a VM**

Open **Hyper-V Manager** on your Windows 11 laptop.

1. Select your Ubuntu Server VM.
2. Open **Settings**.
3. Note the allocated virtual processors.
4. Note the startup RAM.
5. Note the virtual hard disk size.
6. Check whether the VM is currently running.

Record your observations:

| Resource              | Your VM                 |
| --------------------- | ----------------------- |
| Virtual processors    | Write your actual value |
| Startup RAM           | Write your actual value |
| Virtual disk capacity | Write your actual value |
| VM status             | Running / Off           |

**What does this teach you?**

When you select a cloud VM, you also select resources such as CPU, RAM and storage. These selections influence the price.

Remember, your Hyper-V VM does not generate an Azure bill. This is a local demonstration of the resources that cloud providers offer.

### **Lab B — Calculate hypothetical cloud usage**

Let's imagine a company uses a cloud VM with an illustrative compute price of ₹10 per billable hour.

Calculate the cost:

| Usage     | Calculation | Cost   |
| --------- | ----------- | ------ |
| 1 hour    | 1 × ₹10     | ₹10    |
| 5 hours   | 5 × ₹10     | ₹50    |
| 10 hours  | 10 × ₹10    | ₹100   |
| 100 hours | 100 × ₹10   | ₹1,000 |
| 730 hours | 730 × ₹10   | ₹7,300 |

This is a teaching example, not an actual Azure quotation. It excludes disks, networking, licensing, taxes and other charges.

The formula is:

\\[ \text{Compute cost} = \text{Billable hours} \times \text{Hourly rate} \\]

**Your task:** If a hypothetical VM costs ₹12 per hour and runs for 20 billable hours, what is the compute cost?

### **Lab C — Explore the Azure Pricing Calculator**

You can do this without signing in or creating a VM.

1. Open the [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/?utm_source=chatgpt.com).
2. Find **Virtual Machines**.
3. Add it to your estimate.
4. Select a region.
5. Explore the operating system options.
6. Explore VM categories and sizes.
7. Change the estimated running hours.
8. Observe how the estimate changes.
9. Explore the managed disk options.
10. Do not deploy anything.

[Estimación de costos con la calculadora de precios de Azure - Microsoft Cost Management | Microsoft Learn](https://images.openai.com/static-rsc-4/-6ofwmtTOrBoNNFJd8TTsIaWy2WD1k8s7OMxUM2w-cOClxLKJS-Jzt3KH6V1tG-tHgqyXzYOOiADqw-aFzBIweuVIaQfZ8sxJ6CEVasR46WqSBNRJFFHRLhswsZHy2H-RWUodB4e3uHFNYV922r-sYF0jQKRua-Gwes3DfC9ppU?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/es-es/azure/cost-management-billing/costs/pricing-calculator?utm_source=chatgpt.com)

**Observe these things:**

- Does changing the VM size change the estimated price?
- Does changing the number of hours change the estimate?
- Does adding storage affect the total?
- Does selecting a different region affect the estimate?

Take screenshots of your exploration, but do not treat an estimate as a final bill.

### **Lab D — Compare on-premises and cloud costs**

Imagine ABC Technologies currently owns a physical server.

These are fictional figures for learning.

| On-premises expense                             | Annual cost   |
| ----------------------------------------------- | ------------- |
| Server purchase (₹3,00,000 spread over 5 years) | ₹60,000       |
| Electricity and cooling                         | ₹24,000       |
| Maintenance                                     | ₹20,000       |
| Hardware support                                | ₹15,000       |
| **Illustrative annual total**                   | **₹1,19,000** |

Now imagine the company receives an Azure estimate of ₹12,000 per month.

\\[ ₹12,000 \times 12 = ₹1,44,000 \\]

| Comparison          | Annual cost |
| ------------------- | ----------- |
| On-premises example | ₹1,19,000   |
| Azure example       | ₹1,44,000   |
| Difference          | ₹25,000     |

**What do you conclude?**

In this simplified example, Azure costs ₹25,000 more per year.

Does that automatically mean the company should avoid Azure? No.

The comparison is incomplete. The company must also consider:

- Scalability.
- Availability requirements.
- Disaster recovery.
- Hardware replacement.
- Datacenter space.
- Staff effort.
- Migration expenses.
- Security and compliance requirements.

This is why a company should evaluate its **Total Cost of Ownership (TCO)** rather than compare only the server purchase price.

## **12. Real-world IT support scenario**

Imagine your manager asks:

> "We have an internal application running on an office server. We want to move it to Azure. How will we estimate the cost?"

As an IT support engineer moving toward System Administration, you should think in this order:

1. Identify the current server configuration.
2. Find the CPU and RAM requirements.
3. Check storage capacity and growth.
4. Identify the operating system and licensing.
5. Understand the application's network requirements.
6. Estimate how many hours the VM needs to run.
7. Identify backup and monitoring requirements.
8. Estimate the Azure resources using the Pricing Calculator.
9. Compare existing costs and Azure costs using a TCO approach.
10. Monitor actual spending after deployment.

**Important:** Never promise that cloud migration will reduce costs without analyzing the workload and the complete costs.

## **13. Important AZ-900 exam revision**

| Question                           | Answer                                                                              |
| ---------------------------------- | ----------------------------------------------------------------------------------- |
| What is CapEx?                     | Upfront spending on long-term assets                                                |
| What is OpEx?                      | Ongoing operational spending                                                        |
| What is consumption-based pricing? | Paying according to service usage and its billing rules                             |
| What is Pay-As-You-Go?             | Paying for eligible services based on usage without a long-term purchase commitment |
| What is the Pricing Calculator?    | Estimates the cost of Azure services                                                |
| What is the TCO Calculator?        | Compares on-premises costs with estimated Azure costs                               |
| Does cloud always cost less?       | No                                                                                  |
| What can affect Azure costs?       | Region, VM size, running time, storage, network and other services                  |

### **Important concepts not to confuse**

- **CapEx vs OpEx:** How expenditure is categorized.
- **Consumption-based pricing:** How usage affects charges.
- **Pay-As-You-Go:** A flexible purchasing model.
- **Pricing Calculator:** Estimates Azure service costs.
- **TCO Calculator:** Compares broader on-premises and cloud costs.

## **14. Day 17 interactive quiz**

Try answering without looking at your notes.

**Day 17 knowledge test**

0/10 answered

**Q1. A company purchases a physical server for ₹3 lakh. Which expenditure is this?**

OpEx

CapEx

Consumption-based pricing

Pay-As-You-Go

**Q2. A company pays monthly for an Azure VM. This is generally treated as:**

CapEx

OpEx

Hardware depreciation

Physical asset ownership

**Q3. What does consumption-based pricing mean?**

Paying according to usage

Buying a physical server

Paying only once

Using unlimited resources free

**Q4. Which tool estimates the cost of Azure services?**

Azure Policy

Azure Pricing Calculator

Azure Monitor

Microsoft Entra ID

**Q5. Which calculator compares on-premises costs with Azure?**

TCO Calculator

Pricing Calculator

Azure Advisor

Cloud Shell

**Q6. Does cloud computing always cost less than on-premises infrastructure?**

Yes, always

No, it depends on usage and requirements

Only for large companies

Only for Windows VMs

**Q7. Which factor can affect the cost of an Azure VM?**

VM size

Region

Running hours

All of the above

**Q8. A company uses a VM for 10 billable hours at an illustrative rate of ₹10/hour. What is the compute cost?**

₹10

₹50

₹100

₹1,000

**Q9. What may still incur charges after a VM is deallocated?**

Every compute charge always continues

Attached managed disks

Nothing ever

The laptop keyboard

**Q10. What is the best way to compare cloud migration costs?**

Compare only the server purchase price

Compare only monthly VM charges

Evaluate total cost of ownership

Ignore maintenance costs

Submit answers

## **15. GitHub documentation — Day 17**

Repository: `AZ900-Certificate-Course`

**Folder name**

`Day-17-Cloud-Infrastructure-Costs/`

**README title**

`Day 17 – Cloud Infrastructure Costs: CapEx vs OpEx`

**Folder structure**

```plaintext
Day-17-Cloud-Infrastructure-Costs/
│
├── README.md
│
├── Notes/
│   ├── CapEx-vs-OpEx.md
│   ├── Consumption-Based-Pricing.md
│   ├── Pay-As-You-Go.md
│   ├── Azure-Cost-Factors.md
│   ├── Azure-Pricing-Calculator.md
│   └── Azure-TCO-Calculator.md
│
├── Practical-Lab/
│   ├── HyperV-Resource-Inventory.md
│   ├── Cloud-Compute-Cost-Exercise.md
│   └── OnPrem-vs-Azure-Cost-Comparison.md
│
├── Screenshots/
│   ├── 01-HyperV-VM-Resources.png
│   ├── 02-Azure-Pricing-Calculator.png
│   ├── 03-VM-Pricing-Configuration.png
│   └── 04-Cost-Comparison.png
│
└── Quiz/
    └── Day-17-AZ900-Quiz.md
```

**LinkedIn headline**

**Day 17 | AZ-900: Understanding Cloud Infrastructure Costs**

Today I learned how organizations manage infrastructure spending and how cloud computing changes the traditional IT cost model.

Key learning:

- Capital Expenditure (CapEx) vs Operational Expenditure (OpEx)
- Consumption-Based Pricing
- Pay-As-You-Go model
- Azure cost factors
- Azure Pricing Calculator
- Azure Total Cost of Ownership (TCO) Calculator

Practical exercises:

- Inspected local Hyper-V VM resources.
- Calculated hypothetical cloud compute costs.
- Explored Azure Pricing Calculator.
- Compared on-premises and cloud infrastructure costs.

Continuing my journey toward Microsoft Azure certification and practical System Administration skills.

\#AZ900 #MicrosoftAzure #CloudComputing #CapEx #OpEx #CloudCostManagement #SystemAdministration

**Short social headline:** `Day 17: Cloud Infrastructure Costs — CapEx, OpEx, Pay-As-You-Go & Azure Pricing.`

## **16. Day 17 completion checklist**

**Your learning progress**

# **0/12**

I understand CapEx.

I understand OpEx.

I can explain CapEx vs OpEx.

I understand consumption-based pricing.

I understand Pay-As-You-Go.

I know what affects Azure costs.

I explored the Azure Pricing Calculator.

I understand the TCO Calculator.

I calculated hypothetical VM usage costs.

I compared on-premises and cloud costs.

I completed the quiz.

I documented my practical work in GitHub.

## **17. Assignment before Day 18**

Answer these five questions in your own words:

1. What is the difference between CapEx and OpEx? Give one IT example of each.
2. Why do companies use consumption-based pricing?
3. What happens to the compute cost when a billable VM runs for more hours?
4. What is the difference between Azure Pricing Calculator and TCO Calculator?
5. If Azure costs more than an existing on-premises server in a simple comparison, does that automatically mean cloud migration is a bad decision? Explain.

**One calculation:**

A hypothetical cloud VM costs ₹15 per billable hour. It runs for 40 billable hours.

- What is its compute cost?
- What other costs should the company consider?

## **What comes next?**

[Cloud Computing Models: Public, Private, Hybrid Explained | Gangarapu Sreenivasulu posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/dGPKiGGzKyid48bXYVxnrLjtSoyhY-79qzWlFSFMLEOWIgkJqn7EYVWlbSs48qHW4VeacqLp8bAB61v7ExN9BLmrTy-rOMRQ4_Vb1SUz-ykRYSbahbKbluL-A1CUq4XV_VJMiu5k-FaHFT5XmzP48PUYPliw4qT95KUlkyuJYBM?purpose=inline)

**Day 18 — Cloud Scalability, Elasticity and Agility**

We'll revisit these concepts at a deeper level, understand cloud agility, and learn how companies respond to changing business demands.

**Today's learning principle:** Understand the cost before creating the resource. In real IT environments, a good administrator must understand not only how to deploy infrastructure, but also how to manage its cost.