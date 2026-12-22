# **AZ-900 — Day 16: Cloud Computing Benefits**



Practical-focused learning

AZ-900 fundamentals



Welcome to Day 16!

Today we're going to understand **why companies move their infrastructure and applications to cloud platforms such as Microsoft Azure, AWS and Google Cloud.**

Until now, you've learned:

- Day 12: IaaS.
- Day 13: PaaS.
- Day 14: SaaS.
- Day 15: IaaS vs PaaS vs SaaS and deployment models.

Today, we'll focus on the benefits of cloud computing:

1. High availability
2. Scalability
3. Elasticity
4. Reliability
5. Predictability
6. Security
7. Governance
8. Manageability

Our main objective is to understand these concepts through real-world examples and practical exercises using your existing Hyper-V environment.

## **1. Why do companies use cloud computing?**

Imagine a company named ABC Technologies.

It has:

- 500 employees.
- 100 physical computers.
- 10 physical servers.
- An internal business application.
- An employee attendance system.
- A website used by customers.

Initially, the company hosts everything inside its own office.

[How To Learn Backend Development: A Guide To Get Started | WBS CODING SCHOOL](https://images.openai.com/static-rsc-4/GJi0PKJQjdxeDBF2ykU210oJeo8aYJLYo2APj38gOnfrfBI7H0mFGxLKSrlTSnkpQPxBssU0RT0AK2jMurhEvasODxpxl-OEIrbRmlbAkm27juOqwzcBeUyuHqyQa8jJJKQ29-kcob0tzihMnqvpvzKtFXVrHvnBaC8PP5uenhI?purpose=inline)

[wbscodingschool.com](https://www.wbscodingschool.com/blog/how-to-start-learning-backend-development/?utm_source=chatgpt.com)

Now imagine these problems:

- The server crashes.
- The office loses electricity.
- The company suddenly receives 10,000 website visitors.
- Storage becomes full.
- A server needs maintenance.
- The company opens another office in a different country.

Managing everything becomes difficult.

This is where cloud computing can help.

[Embracing the Cloud: How Cloud Computing is Shaping the Future of Telecommunications — All Day Cable Inc](https://images.openai.com/static-rsc-4/AVWBlWjv22qgKyQJkXGrRY23gWTuRPFCgpBMCEq5m1V7tCSUS27IEeJ5RbheSWgC2OsxqTwPV7NpTof1Emunt2IOyRBGXGUxj1pFcctYkuTRpTQoYFc_wE15kwdEpAH4iydHr5RWRloljXJFfQuDJeKhNxzFrIevjzXVM_-0JIU?purpose=inline)

[alldaycableinc.com](https://www.alldaycableinc.com/blog/embracing-the-cloud-how-cloud-computing-is-shaping-the-future-of-telecommunications?utm_source=chatgpt.com)

Cloud providers offer infrastructure and services that can help organizations improve availability, scale resources, recover from failures and manage costs.

But remember: **cloud computing does not automatically solve every problem.** Correct architecture and configuration are still necessary.

# **2. High Availability (HA)**

Important AZ-900 concept

### **First, what does availability mean?**

Availability means that a system or service is accessible and working when users need it.

Imagine your company's application is used by 100 employees.

At 9 AM, everyone logs in.

Suddenly, the server stops working.

Nobody can access the application.

This is an availability problem.

### **What is High Availability?**

High Availability means designing a system to minimize downtime and keep the service available, even when certain components fail.

Let's understand with an example.

**Without High Availability**

**100 employees**

**Single application server**

Server failure

**Application unavailable**

The company has only one server. If that server fails, the application becomes unavailable.

This is called a **single point of failure**.

**With High Availability**

**100 employees**

**Load balancer**

Distributes incoming requests

**Server 1**

Running

**Server 2**

Running

If one server fails, the architecture can direct traffic to the healthy server, assuming the application and dependencies are designed for this.

Now, if Server 1 fails, the load balancer can direct requests to Server 2.

The service can continue working.

### **Azure examples**

Azure provides services and features that help build highly available architectures:

- Availability Zones
- Availability Sets
- Azure Load Balancer
- Azure Virtual Machine Scale Sets
- Azure App Service availability features

We'll study these services in more detail in later lessons.

### **Important: Availability Zones**

An Availability Zone is a physically separate location within an Azure region, with independent power, cooling and networking infrastructure.

[Qu’est-ce que les zones de disponibilité Azure ? | Microsoft Learn](https://images.openai.com/static-rsc-4/B0GyrDglEurrMl4E-64n5owBSGqX8cDhi7iRaaBYdEbxHJzLCUWVPw7UugVxP5yf2Tq0D43bfoQzqtX2kHAdfEQ3SCLZeMCksezoEA6CLb_Ts86Zjdtb2LBi-bG05zAo_8MPjdes9kTNWIPj2femH1n4xym_ZZ60A4QQbVe0TQc?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/fr-fr/azure/reliability/availability-zones-overview?utm_source=chatgpt.com)

For example, imagine an Azure region has three Availability Zones:

- Zone 1
- Zone 2
- Zone 3

If one zone experiences an infrastructure failure, workloads distributed across other zones may continue operating.

However, your application must be configured correctly to use those zones.

**Remember:** Simply creating one VM in Azure does not automatically make your application highly available.

# **3. Scalability**

Let's understand scalability using a real-world example.

Imagine your company operates an online shopping website.

On a normal day:

- 500 people visit the website.
- 50 people purchase products.
- The application works smoothly.

But during a festival sale:

- 50,000 people visit.
- Thousands of customers browse products.
- Many customers place orders simultaneously.

Your existing infrastructure may not handle the increased workload.

This is where scalability becomes important.

### **What is Scalability?**

Scalability is the ability of a system to handle an increase or decrease in workload by adjusting available resources.

There are two main types.

### **A. Vertical Scaling (Scale Up / Scale Down)**

Vertical scaling means increasing or decreasing the capacity of an existing server.

For example:

## **Before scaling**

**VM 1**

CPU

**2 vCPUs**

RAM

**4 GB**

## **After scaling up**

**VM 1**

CPU

**8 vCPUs**

RAM

**16 GB**

You increased the capacity of the same virtual machine.

This is vertical scaling.

**Real-world example:** Your database server needs more memory and CPU, so you move it to a larger VM size.

### **B. Horizontal Scaling (Scale Out / Scale In)**

Horizontal scaling means adding or removing server instances.

For example:

**Before scaling out**

**One application server**

**After scaling out**

**Load balancer**

**Server 1**

**Server 2**

**Server 3**

You added more servers to handle more requests.

This is horizontal scaling.

### **Vertical vs Horizontal scaling**

| Vertical scaling                                         | Horizontal scaling                         |
| -------------------------------------------------------- | ------------------------------------------ |
| Increase existing server capacity                        | Add more server instances                  |
| Scale up / scale down                                    | Scale out / scale in                       |
| More CPU or RAM                                          | More servers                               |
| May require downtime depending on platform and operation | Can often add instances while service runs |

# **4. Elasticity**

This is another important concept. Many beginners confuse elasticity with scalability.

Let's understand the difference.

### **What is Elasticity?**

Elasticity means automatically or dynamically increasing and decreasing resources based on current demand.

Imagine your shopping website:

| Time  | Website visitors | Required servers |
| ----- | ---------------- | ---------------- |
| 8 AM  | 500              | 1                |
| 10 AM | 5,000            | 2                |
| 12 PM | 20,000           | 5                |
| 3 PM  | 3,000            | 2                |
| 8 PM  | 500              | 1                |

With elasticity, resources can increase when demand increases and decrease when demand falls.

Illustrative workload and required server count over a day, not actual Azure measurements.

VisitorsServers

05K10K15K20K8 AM10 AM12 PM3 PM8 PM

### **Difference between scalability and elasticity**

| Scalability                            | Elasticity                                          |
| -------------------------------------- | --------------------------------------------------- |
| Ability to handle changing workloads   | Ability to adjust resources dynamically with demand |
| Can involve planned changes            | Often automated                                     |
| Can be manual or automatic             | Usually dynamic or automated                        |
| Example: upgrade VM from 4 GB to 16 GB | Example: automatically add and remove instances     |

**Remember this:**

- Scalability = Can the system grow?
- Elasticity = Can the system adjust resources as demand changes?

Elasticity is closely related to automatic scaling, but not every scaling operation is automatic.

# **5. Reliability**

### **What is Reliability?**

Reliability means a system can perform its intended function consistently and recover appropriately when failures happen.

Imagine a company has an application that stores employee attendance.

If the application frequently crashes or loses data, it is unreliable.

A reliable architecture should be designed to:

- Handle component failures.
- Recover from failures.
- Protect data.
- Restore services.
- Maintain expected operation.

### **High Availability vs Reliability**

These concepts are related, but not identical.

| High Availability                       | Reliability                                      |
| --------------------------------------- | ------------------------------------------------ |
| Focuses on keeping a service accessible | Focuses on dependable and correct operation      |
| Minimizes downtime                      | Handles failures and maintains expected behavior |
| Uses redundancy and failover            | Uses resilience, recovery and fault handling     |

**Example:**

A website might remain online because another server takes over when one fails. That's high availability.

But if the website consistently processes payments incorrectly, it is not reliable.

### **What is Fault Tolerance?**

Fault tolerance means a system can continue operating even when certain components fail.

For example, a system may have redundant power supplies, network connections or servers.

A highly available system may recover quickly from failures, while a fault-tolerant system aims to continue operation without interruption despite certain failures.

# **6. Predictability**

Cloud computing also provides predictability.

It has two important dimensions:

1. Performance predictability.
2. Cost predictability.

### **A. Performance predictability**

You can select resources based on workload requirements and monitor their performance.

For example:

A company runs a database application.

It needs:

- 8 vCPUs.
- 32 GB RAM.
- Suitable storage performance.

The company can choose a VM size and monitor its CPU, memory and disk performance.

It can then adjust resources if the workload changes.

### **B. Cost predictability**

Cloud services provide pricing information and cost-management tools.

Organizations can estimate expenses based on:

- VM size.
- Running hours.
- Storage consumption.
- Network data transfer.
- Service tier.
- Licensing.
- Other service-specific charges.

For example, a VM that runs continuously for a month generally costs more than the same VM that runs only for a few hours, although exact pricing depends on the VM and billing arrangement.

**Important:** Cloud does not automatically mean cheaper. Poorly managed cloud resources can become expensive.

Azure provides tools such as:

- Azure Pricing Calculator
- Azure Cost Management
- Budgets and cost alerts

We'll explore these in a later lesson.

# **7. Security**

Security is another major cloud benefit.

Cloud providers invest in security capabilities such as:

- Physical data center security.
- Network security.
- Encryption capabilities.
- Identity and access management.
- Threat detection and monitoring.
- Security compliance programs.

Azure provides security services and features such as:

- Microsoft Entra ID
- Azure Key Vault
- Microsoft Defender for Cloud
- Network Security Groups
- Microsoft Sentinel

[Introduction - KodeKloud](https://images.openai.com/static-rsc-4/I1VT8bgY_-nZqdRQIVPQ1Z3X6cUG_bu31vY9jKS_OnsgZyXH0PTV-29KmpnAzl0KIZXYfSIIWpeYiLnEpIB50ehwUORwG-HqIeSChauWAYJHzIvZI_MBOkk1zlPElEKAo3gukrn--il8xQhbry7ZG6VqqKukON5JL-kRrHNnAXw?purpose=inline)

[notes.kodekloud.com](https://notes.kodekloud.com/docs/Microsoft-Azure-Security-Technologies-AZ-500/Database-Security/Introduction/page?utm_source=chatgpt.com)

But remember the shared responsibility model from Day 15.

Microsoft securing its infrastructure does not automatically mean your application, accounts and data are secure.

For example, if your IT team gives every employee Global Administrator access, that is a customer-side security problem.

**Security is a shared responsibility.**

# **8. Governance**

### **What is Governance?**

Governance means creating rules, policies and controls to ensure that cloud resources are used correctly and according to company requirements.

Imagine a company has 50 IT engineers.

Without governance:

- Anyone might create expensive VMs.
- Employees may deploy resources in unauthorized regions.
- Unapproved resource configurations may be used.
- Nobody may know who owns a resource.
- Costs may become difficult to control.

Governance helps organizations maintain control.

### **Azure governance examples**

| Azure feature     | Purpose                                          |
| ----------------- | ------------------------------------------------ |
| Azure Policy      | Enforce or audit resource rules                  |
| Resource Locks    | Help prevent accidental deletion or modification |
| Management Groups | Organize subscriptions                           |
| RBAC              | Control who can access resources                 |
| Tags              | Categorize and identify resources                |

### **Real-world example**

Imagine your company wants all virtual machines to be deployed only in approved Azure regions.

An administrator can create an Azure Policy to audit or deny deployments outside approved regions, depending on the policy effect.

This is governance.

# **9. Manageability**

Manageability means being able to manage, monitor and maintain cloud resources effectively.

For example, imagine your organization has:

- 20 virtual machines.
- 5 storage accounts.
- 3 virtual networks.
- 2 application services.

Managing each resource manually can become difficult.

Azure offers management tools.

| Tool                       | Purpose                             |
| -------------------------- | ----------------------------------- |
| Azure Portal               | Graphical management                |
| Azure CLI                  | Command-line management             |
| Azure PowerShell           | PowerShell-based management         |
| Azure Resource Manager     | Deploy and manage resources         |
| Azure Monitor              | Monitor metrics and logs            |
| Microsoft Azure Automation | Automate supported management tasks |

[Azure Virtual Machines | Microsoft Azure](https://images.openai.com/static-rsc-4/u4zcZvKW1ZnAweoq05h1dEyLejqusdukadPkmnftQjzKcvQ991ZDzcz-GjaFTg8z9RD2VOrZVonQBpj21x0FOUE4UMJcFP9S3vwtddyjUV8z8u1koyYWbmOZe98W3p5o3qK-uDdByl7SKUK4z_RZaoEY7S_CJBr5NEYtdGDR3uk?purpose=inline)

[azure.microsoft.com](https://azure.microsoft.com/en-in/products/virtual-machines/?utm_source=chatgpt.com)

You can use these tools to:

- Create resources.
- Configure services.
- Monitor performance.
- Automate repetitive tasks.
- Review logs.
- Apply governance rules.

This is particularly relevant to your future System Administrator work.

# **10. Understand all eight benefits together**

| Benefit           | Simple meaning                       | Example                                    |
| ----------------- | ------------------------------------ | ------------------------------------------ |
| High availability | Keep services accessible             | Multiple healthy application instances     |
| Scalability       | Handle growing workloads             | Increase VM capacity                       |
| Elasticity        | Adjust resources with demand         | Add/remove instances automatically         |
| Reliability       | Dependable operation and recovery    | Backup and recovery design                 |
| Predictability    | Estimate performance and costs       | Azure cost estimation                      |
| Security          | Protect infrastructure and workloads | Identity, encryption and threat protection |
| Governance        | Apply rules and controls             | Azure Policy                               |
| Manageability     | Manage and monitor resources         | Azure Portal and Monitor                   |

# **11. Practical Lab — Use your local laptop to understand cloud benefits**

No Azure or AWS account required

Now let's do something practical.

Your laptop has:

- 32 GB RAM.
- 512 GB SSD.
- Windows 11 Pro.
- Hyper-V enabled.
- Windows Server VM.
- Ubuntu Server VM.

This is enough to demonstrate several important concepts.

However, remember: **a local VM lab cannot reproduce cloud-provider availability across separate physical data centers.** We can observe resource allocation, simulate workloads and understand failure scenarios.

## **Lab A — Understand scalability using Hyper-V**

### **Step 1: Open Hyper-V Manager**

1. Open Start.
2. Search for Hyper-V Manager.
3. Open it.
4. Select your Ubuntu Server VM.
5. Right-click and select Settings.

### **Step 2: Inspect processor settings**

Open:

`Settings → Processor`

Check how many virtual processors are allocated.

For example:

- Your laptop has 4 logical processors.
- Your Ubuntu VM may have 2 virtual processors allocated.

Do not assume a VM gets dedicated physical CPU cores. Hyper-V schedules virtual processors onto the host's available processing resources.

### **Step 3: Inspect memory settings**

Open:

`Settings → Memory`

Check:

- Startup RAM.
- Minimum RAM.
- Maximum RAM.
- Dynamic Memory configuration, if enabled.

Do not change these settings yet.

### **Step 4: Understand the scaling operation**

Imagine Ubuntu currently has:

- 2 virtual processors.
- 2 GB RAM.

If you increase its configured memory to 4 GB, you have performed a vertical scaling operation.

If you create a second Ubuntu VM with a similar application setup, you have added another instance — a horizontal scaling concept.

**Assignment:** Take screenshots of your current VM processor and memory settings.

## **Lab B — Monitor your Ubuntu VM**

Start Ubuntu and run these commands.

**1. Check CPU information**

```
lscpu
```

**2. Check memory**

```
free -h
```

**3. Check storage**

```
df -h
```

**4. Monitor live resource usage**

```
top
```

Press `q` to exit.

**5. Check running services**

```
systemctl --type=service --state=running
```

These commands help you understand how administrators monitor the resources allocated to a server.

## **Lab C — Simulate a workload**

We can generate a small CPU workload to observe resource usage.

First, check whether `stress-ng` is installed:

```
which stress-ng
```

If it is not installed and your Ubuntu VM has internet access, you can install it:

```
sudo apt update
sudo apt install stress-ng -y
```

Now open one terminal and run:

```
stress-ng --cpu 1 --timeout 60s
```

Open another terminal and run:

```
top
```

Observe the CPU usage.

**What should you observe?**

- Before the workload, CPU usage may be low.
- During the workload, CPU usage should increase.
- After 60 seconds, the workload stops.
- CPU usage should return toward its normal level.

This is a small demonstration of workload changes and resource monitoring.

It does not automatically scale your VM. You are observing how workload affects resource consumption.

**Safety:** Run only one worker for this exercise. Stop the workload if the laptop becomes slow or overheats.

## **Lab D — Understand high availability through failure simulation**

Let's use a harmless example.

1. Start Ubuntu.
2. Start Apache if installed.
3. Open its local website using `curl http://localhost`.
4. Stop Apache:

```
sudo systemctl stop apache2
```

5\. Test again:

```
curl http://localhost
```

The website should no longer respond.

6\. Start Apache again:

```
sudo systemctl start apache2
```

7\. Test again:

```
curl http://localhost
```

You have just observed a service failure and recovery.

**What did you learn?**

A single application server with a single web service can become unavailable when that service stops.

In a production high-availability design, additional instances, health checks, load balancing and appropriate application architecture can reduce this risk.

Do not mistake restarting one service for implementing high availability.

## **Lab E — Understand reliability with backups**

On Ubuntu, create a test directory and file:

```
mkdir -p ~/AZ900-Day16
echo "This is my Day 16 backup test" > ~/AZ900-Day16/test.txt
```

Create a backup:

```
cp ~/AZ900-Day16/test.txt ~/AZ900-Day16/test-backup.txt
```

Verify:

```
cat ~/AZ900-Day16/test-backup.txt
```

Now delete the original:

```
rm ~/AZ900-Day16/test.txt
```

Restore it from the backup:

```
cp ~/AZ900-Day16/test-backup.txt ~/AZ900-Day16/test.txt
```

Verify again:

```
cat ~/AZ900-Day16/test.txt
```

You have demonstrated a simple backup and restore process.

In real environments, backup and disaster recovery require more than copying a file to the same VM. Backups should be protected and stored separately, and restoration must be tested.

# **12. Real-world troubleshooting scenarios**

Let's apply what you've learned.

### **Scenario 1 — Application unavailable**

Your company has one application VM. It crashes, and users cannot access the application.

**Question:** Which cloud benefit is most relevant?

Answer: High availability.

A suitable design could use multiple application instances and a load balancer, along with failure detection.

### **Scenario 2 — Website traffic increases**

Your shopping website normally handles 1,000 users, but suddenly receives 50,000 visitors.

**Question:** Which benefit is needed?

Answer: Scalability.

The system needs more capacity to handle the increased workload.

### **Scenario 3 — Traffic increases and decreases every day**

The website receives high traffic during the day and low traffic at night.

**Question:** Which benefit is most relevant?

Answer: Elasticity.

Resources can increase and decrease based on demand.

### **Scenario 4 — Company wants to control cloud spending**

The organization is worried about unexpected VM and storage bills.

**Question:** Which benefit is relevant?

Answer: Predictability, supported by cost estimation, monitoring and budgets.

### **Scenario 5 — Employees have excessive permissions**

Every employee has administrator access to cloud resources.

**Question:** Which benefits or controls are relevant?

Answer: Security and governance.

The company should apply least privilege, role-based access and appropriate policies.

# **13. AZ-900 exam revision**

Remember these differences:

- High availability: Minimize downtime.
- Scalability: Increase or decrease capacity to meet workload requirements.
- Elasticity: Dynamically adjust resources with demand.
- Reliability: Keep systems dependable and recover from failures.
- Predictability: Estimate and manage performance and costs.
- Security: Protect infrastructure, applications, identities and data.
- Governance: Enforce organizational rules and policies.
- Manageability: Monitor, administer and automate resources.

**Exam trap:** Scalability and elasticity are related, but not identical. Availability and reliability are also related, but not identical.

# **14. Day 16 interactive quiz**

Try to answer without checking the notes.

**Day 16 knowledge test**

0/10 answered

**Q1. What does high availability primarily aim to achieve?**

Increase storage

Minimize downtime

Reduce employee count

Increase internet speed

**Q2. Increasing an existing VM from 2 vCPUs to 8 vCPUs is called:**

Horizontal scaling

Vertical scaling

Elasticity only

Governance

**Q3. Adding three more application servers is called:**

Vertical scaling

Horizontal scaling

Predictability

Security

**Q4. Automatically adding servers when website traffic increases is an example of:**

Elasticity

Governance

Private cloud

Encryption

**Q5. Which benefit focuses on dependable operation and recovery from failures?**

Reliability

Scalability

Cost predictability

Governance

**Q6. Which Azure tool helps organizations enforce resource rules?**

Azure Policy

Notepad

Hyper-V Manager

Windows Calculator

**Q7. A company wants to estimate its cloud expenses. Which benefit is relevant?**

High availability

Predictability

Fault tolerance

Horizontal scaling

**Q8. What is a single point of failure?**

A component whose failure can bring down a service

A backup server

A healthy load balancer

A monitoring dashboard

**Q9. What does manageability include?**

Monitoring and administering resources

Only buying hardware

Removing all security controls

Disabling backups

**Q10. Does creating a single Azure VM automatically provide high availability?**

Yes, always

No, architecture and configuration are required

Submit answers

# **15. GitHub documentation — Day 16**

Repository: `AZ900-Certificate-Course`

**Folder name**

`Day-16-Cloud-Computing-Benefits/`

**README title**

`Day 16 – Benefits of Cloud Computing`

**Folder structure**

```
Day-16-Cloud-Computing-Benefits/
│
├── README.md
│
├── Notes/
│   ├── High-Availability.md
│   ├── Scalability-and-Elasticity.md
│   ├── Reliability-and-Fault-Tolerance.md
│   ├── Predictability.md
│   ├── Cloud-Security.md
│   ├── Cloud-Governance.md
│   └── Cloud-Manageability.md
│
├── Practical-Lab/
│   ├── HyperV-Resource-Monitoring.md
│   ├── Ubuntu-CPU-Workload-Test.md
│   ├── Apache-Service-Failure-Test.md
│   └── Ubuntu-Backup-and-Restore.md
│
└── Screenshots/
    ├── 01-HyperV-VM-Settings.png
    ├── 02-Ubuntu-CPU-Memory-Usage.png
    ├── 03-CPU-Workload-Test.png
    ├── 04-Apache-Service-Failure.png
    └── 05-Backup-Restore-Test.png
```

&#x20;Copy folder structure

**LinkedIn post**

Day 16 | AZ-900: Understanding the Benefits of Cloud Computing

Today I explored why organizations use cloud platforms and how cloud computing helps improve infrastructure management.

Key learning:

- High Availability and Reliability
- Vertical and Horizontal Scaling
- Scalability vs Elasticity
- Performance and Cost Predictability
- Cloud Security and Governance
- Cloud Resource Manageability

Practical exercises:

- Monitored Ubuntu Server CPU, RAM and storage.
- Generated a controlled CPU workload.
- Simulated an Apache service failure and recovery.
- Practised a basic backup and restore process.

Continuing to build practical cloud and system administration knowledge.

\#AZ900 #MicrosoftAzure #CloudComputing #HighAvailability #Scalability #Elasticity #Linux #SystemAdministration

**Short social headline:** `Day 16: Cloud Computing Benefits — Availability, Scalability, Elasticity and Reliability.`

# **16. Day 16 completion checklist**

**Your learning progress**

## **0/16**

I understand High Availability.

I understand Vertical Scaling.

I understand Horizontal Scaling.

I understand Elasticity.

I can explain Scalability vs Elasticity.

I understand Reliability and Fault Tolerance.

I understand Predictability.

I understand Cloud Security.

I understand Governance and Azure Policy.

I understand Manageability.

I inspected Hyper-V VM resources.

I monitored Ubuntu CPU, RAM and storage.

I performed the controlled CPU workload test.

I tested Apache service failure and recovery.

I performed the backup and restore exercise.

I completed the quiz and documented my work.

## **Your assignment before Day 17**

Please answer these five questions in your own words:

1. What is the difference between High Availability and Reliability?
2. What is the difference between Vertical Scaling and Horizontal Scaling?
3. If a website automatically adds servers during high traffic and removes them when traffic decreases, what is this called?
4. Why is one application VM a potential single point of failure?
5. Can your local Hyper-V laptop demonstrate real cloud high availability across separate data centers? Explain why.

**My recommendation:** Complete the Ubuntu practical exercises before moving forward. Understanding CPU, RAM, services, failure and recovery will help you later when working with Azure VMs and production servers.

**Next lesson — Day 17: Cloud Infrastructure Costs — CapEx vs OpEx, Consumption-Based Pricing and Azure Pricing Calculator.**