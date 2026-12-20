# **AZ-900 — Day 15: IaaS vs PaaS vs SaaS — Complete Practical Comparison**



Practical-focused lesson

Cloud fundamentals



Welcome to Day 15!

During the previous lessons, you learned three important cloud computing models:

- **Day 12:** IaaS — Infrastructure as a Service.
- **Day 13:** PaaS — Platform as a Service.
- **Day 14:** SaaS — Software as a Service.

Today, we're going to connect all three concepts and understand how companies actually choose between them.

Our goal is not just to memorize definitions. By the end of this lesson, you should be able to look at a real company requirement and decide whether it needs IaaS, PaaS or SaaS.

## **1. First, understand the three models with one example**

Imagine you want to open a restaurant.

There are three ways to do it.

## **IaaS — Rent an empty restaurant building**

[1/280 Olsen Ave, Parkwood, QLD 4214 - Shop & Retail Property For Lease - realcommercial](https://images.openai.com/static-rsc-4/DUVV0C9YIeyysg8jq1k9MIW0pZObtc5TM2g5GXBqvMFuDjn9vQ3ZfTqV5ctBd7K4xETDMuPlbCo1cCVsE0TbHxCb7jGsT8F1v4SXzg9pYklcGgDoMyDsWlilBeNv3etx-iMxxdl_53QTYLgyUqtX4m1zCgT-TCPPzNQhG7wNDrU?purpose=inline)

[realcommercial.com.au](https://www.realcommercial.com.au/for-lease/property-1-280-olsen-ave-parkwood-qld-4214-505001212?utm_source=chatgpt.com)

You get the building and basic infrastructure.

You arrange the kitchen equipment, furniture, staff and operations.

**Cloud meaning:** You rent a virtual server and manage the operating system and applications.

## **PaaS — Rent a ready-to-use restaurant kitchen**

[Restoran Mutfak Malzemeleri Listesi (Restoran Kurulum Rehberi) - MutPro](https://images.openai.com/static-rsc-4/OSm-u9b_ryIslbOdStQCIYFHaF6mYrIeEq2rzE-gwJMQ-es0lAebKhgOINX1EKJ_cnoX5KbitP_0GzzJwCUANI1wvPBPAujUcgmqKxgn0O-ZMw2hbBLOnA3feil0GX4HTKb_9GsSdGdC-TUKe4bnaxwThDVoC_sg6kdI7Ng7JAg?purpose=inline)

[mutpro.com](https://mutpro.com/blog/restoran-mutfak-malzemeleri-listesi?utm_source=chatgpt.com)

The kitchen infrastructure and equipment are already maintained.

You bring your recipes, prepare food and manage your business.

**Cloud meaning:** You get a managed platform and deploy your application.

## **SaaS — Order food from an existing restaurant**

[Top Food-Delivery Offers You Should Not Miss in 2026 | Feedback Daily](https://images.openai.com/static-rsc-4/tmM7JrKZ4eiH-3cN2NN0TEzPJGnvm8PKVjwe5WIDwWIqAlAyuJk-zHnSrpwe_RMpSgk3l1HkK-n3njGlKGMIYyrFpRDtqo-USWEeSHRRsoU5bwU8q6-grcmjnMEpOsjzJ_LbjyiPvt_1A1TLTCP3mhDogVPauYHbkUldcvOgmFs?purpose=inline)

[feedbackdaily.com](https://www.feedbackdaily.com/blog/top-food-delivery-offers-you-should-not-miss-in-2026?utm_source=chatgpt.com)

The restaurant prepares and serves the food. You simply use the service.

**Cloud meaning:** You use ready-made software such as Microsoft 365 or Gmail.

This is just an analogy, but it helps you understand the difference.

## **2. What does each cloud model actually provide?**

Let's use Azure examples.

[Adding a Data Disk to a Windows Virtual Machine through the Azure Portal](https://images.openai.com/static-rsc-4/Hly02X2luvkR92euUB6N4-Fb7paILTnh8eHNNlyh80jgxW_Cls9MfCcP5dfL4FAfJqJfb0zUoCVGeW3Ca-HKU4bikgc7HzO9AVSBGX9CXGEvj3kDksI1744-pIrkSU8awWCSfPIoU0jBNP5w3exL_ZZWdo70oHwAxxQ3A9AZuyE?purpose=inline)

**IaaS — Azure Virtual Machines**

You get a virtual computer. You manage its guest OS, applications and configurations.

[Azure Virtual Machines](https://azure.microsoft.com/products/virtual-machines/?utm_source=chatgpt.com)

[Azure App Service - Connectors | Microsoft Learn](https://images.openai.com/static-rsc-4/N0QjE3OQaswyHvOW5E4neN6RVxnoMohfubs04I1Pe8jnM0XrgTQKFr_NVMOCrzHIXMYSXWEMmS7nXhtGR1OyEi--euQ5Et1Kc0kTrRPXfrZpxC6pMER6lvzGQaG2ncCSJj1ojuRZPAfFWSlvg165djz7otQZhRIUDA6hogkWU6M?purpose=inline)

**PaaS — Azure App Service**

You deploy your application to a managed application hosting platform.

[Azure App Service](https://azure.microsoft.com/products/app-service/?utm_source=chatgpt.com)

[Microsoft 365 | Integrations | OneTrust](https://images.openai.com/static-rsc-4/gGIaa6Ca9ks3NLjvjKLNoz_-p8Znw5_45Tl2fCPii6JnGPFPkg1S1NfTPd7fI575fATau8-r18BtnohVjJVdm3BMU0LixA2VDYQAqTyutb_HCFx-Y_sw5e9EJcEk9DqxpjRqcX4KsUee1GCwjtldrwMJ4X1oDBphV6EWjPhfg3Y?purpose=inline)

**SaaS — Microsoft 365**

You use ready-made applications such as Outlook, Word, Excel and Teams.

[Microsoft 365](https://www.microsoft.com/microsoft-365?utm_source=chatgpt.com)

### **Simple understanding**

| Model | What you receive    | What you mainly do              |
| ----- | ------------------- | ------------------------------- |
| IaaS  | Infrastructure      | Manage OS and applications      |
| PaaS  | Managed platform    | Develop and deploy applications |
| SaaS  | Ready-made software | Use and configure the software  |

## **3. Shared responsibility — Who manages what?**

This is one of the most important concepts in cloud computing.

When you use cloud services, the provider and customer share responsibilities.

Let's understand this through a responsibility table.

[Considerazioni sulla resilienza per la strategia cloud - Cloud Adoption Framework | Microsoft Learn](https://images.openai.com/static-rsc-4/GUqaaTbt7MWvsI45q5fOj4c10xf0B2OPlHrApQypgwFkIvRuLf609ep2RDMySgp1SEiK3ppTSIhmsAjpiCxInuIiE1l_gFJexOjDyNu25gc-1V9L0bDqKBjQWMxnssyT2cGTV07vaRo9Tjbuv7-RQu4QRlxWdbuQhEygqhcI3wY?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/it-it/azure/cloud-adoption-framework/strategy/inform/resiliency?utm_source=chatgpt.com)

| Component                 | On-premises | IaaS     | PaaS     | SaaS     |
| ------------------------- | ----------- | -------- | -------- | -------- |
| Physical data center      | You         | Provider | Provider | Provider |
| Physical servers          | You         | Provider | Provider | Provider |
| Network infrastructure    | You         | Provider | Provider | Provider |
| Virtualization            | You         | Provider | Provider | Provider |
| Operating system          | You         | You      | Provider | Provider |
| Runtime                   | You         | You      | Provider | Provider |
| Application               | You         | You      | You      | Provider |
| Data and access decisions | You         | You      | You      | You      |

*Simplified study model: exact responsibilities depend on the service and its configuration.*

### **Understand with a real example**

Suppose your company uses an Azure Windows Server VM.

Your company is responsible for:

- Installing Windows Server updates.
- Managing local administrator accounts.
- Configuring Windows Firewall.
- Installing application software.
- Monitoring the guest OS.
- Managing application data.

Microsoft is responsible for:

- Physical server maintenance.
- Data center infrastructure.
- Physical networking.
- Hypervisor and virtualization infrastructure.

Now suppose your company uses Microsoft 365.

Microsoft manages the application and its infrastructure, while your company still manages employee accounts, permissions, data sharing and security settings.

**Important:** Moving to the cloud does not mean transferring every security responsibility to Microsoft.

## **4. Understand the difference through your own Hyper-V lab**

You already have two virtual machines:

- `UBUNTU-SRV01`
- `LAB-DC01`

Let's connect your actual environment to cloud computing.

[Is HyperV a Viable Option for Working on the Road -- Redmondmag.com](https://images.openai.com/static-rsc-4/ZxJ6PHG5OH10Bxt_qUd2BloLqVyfC13CgRLrSPodgUneL7GqgQTmSAx_IZcpHoKqw-IJnmlarjfsTm4bI6zcyAxngWdAyOsmaImQ2qDJk1YKFuM5GaTJirCgDyyfc8pebe7QDWZyuU8Oqcvh4GGZHtMWRyc5z-4cM-g5QvsWjVA?purpose=inline)

[redmondmag.com](https://redmondmag.com/articles/2025/06/10/is-hyperv-a-viable-option-for-working-on-the-road.aspx?utm_source=chatgpt.com)

Your architecture is:

**Physical laptop — RAMAYANA**

Windows 11 Pro · 32 GB RAM · 512 GB SSD

**Hyper-V hypervisor**

Creates and runs virtual machines

**LAB-DC01**

Windows Server

AD DS / DNS

**UBUNTU-SRV01**

Ubuntu Server

Linux

### **Is this the same as Azure Virtual Machines?**

**Conceptually, yes. Technically, not exactly.**

Your Hyper-V virtual machine and an Azure VM both provide virtualized computing environments.

But their physical infrastructure is different.

| Feature           | Your Hyper-V VM               | Azure VM                                  |
| ----------------- | ----------------------------- | ----------------------------------------- |
| Physical hardware | Your laptop                   | Microsoft's data center                   |
| Hypervisor        | Hyper-V                       | Azure virtualization infrastructure       |
| CPU and RAM       | Allocated from your laptop    | Allocated from cloud infrastructure       |
| Storage           | Your SSD                      | Azure-managed storage infrastructure      |
| Network           | Hyper-V virtual switch        | Azure virtual networking                  |
| OS management     | You                           | You                                       |
| Cost              | Your electricity and hardware | Azure billing based on selected resources |

This is a very important connection:

**Your Hyper-V lab is an excellent way to practise the administration skills you will use on Azure VMs.**

For example, you can practise:

- Installing Windows Server.
- Creating Active Directory users.
- Configuring DNS.
- Managing IP addresses.
- Installing Linux services.
- Configuring firewalls.
- Troubleshooting network connectivity.
- Managing server resources.

The same concepts are useful when managing cloud virtual machines.

### **But is your local VM actually cloud computing?**

Not by itself.

Your Hyper-V environment is local virtualization.

You own and operate the physical laptop, and Hyper-V creates virtual computers on it.

A cloud provider operates a much larger infrastructure and offers computing resources as a service over a network, with service management, provisioning and billing capabilities.

## **5. Practical Lab 1 — Compare all three using your Ubuntu VM**

No cloud account needed

We will use your Ubuntu VM as an IaaS-style server and compare it with PaaS and SaaS.

### **Step 1 — Start your Ubuntu VM**

Open Hyper-V Manager.

1. Select `UBUNTU-SRV01`.
2. Click Start.
3. Click Connect.
4. Log in.

### **Step 2 — Check server information**

Run:

```
hostname
```

```
hostnamectl
```

```
free -h
```

```
df -h
```

```
ip addr
```

Understand what each command tells you:

| Command       | Purpose                                      |
| ------------- | -------------------------------------------- |
| `hostname`    | Displays computer name                       |
| `hostnamectl` | Displays system information                  |
| `free -h`     | Displays RAM usage                           |
| `df -h`       | Displays disk usage                          |
| `ip addr`     | Displays network interfaces and IP addresses |

### **Step 3 — Check whether Apache is installed**

If you completed Day 13, run:

```
sudo systemctl status apache2
```

If Apache is not installed, you can install it:

```
sudo apt update
sudo apt install apache2 -y
```

### **Step 4 — Check the web server**

Run:

```
curl http://localhost
```

If Apache is running, you should receive an HTML response.

You are managing:

- The operating system.
- The web server.
- The service.
- The application content.

This is your IaaS-style hosting example.

### **Step 5 — Think about how PaaS would change this**

Imagine instead that your application is hosted using Azure App Service.

You would not normally install Apache and maintain the underlying operating system yourself.

You would deploy the supported application to the managed platform.

### **Step 6 — Think about how SaaS would change this**

Imagine your company uses a ready-made attendance application.

You don't build the web server or host the application.

You simply sign in and use the application.

**Your learning comparison**

- Ubuntu + Apache on your VM = IaaS-style hosting.
- Azure App Service = PaaS.
- Ready-made hosted attendance software = SaaS.

## **6. Practical Lab 2 — Learn the difference through a company scenario**

Imagine a company called ABC Technologies.

It has 300 employees and wants the following:

1. A Windows Server to run a custom application.
2. A platform to host its Python web application.
3. Email and document collaboration for employees.

Your job is to select the cloud model.

| Company requirement                  | Best-fit model | Example           |
| ------------------------------------ | -------------- | ----------------- |
| Full control over Windows Server     | IaaS           | Azure VM          |
| Host a custom Python web application | PaaS           | Azure App Service |
| Employee email and collaboration     | SaaS           | Microsoft 365     |

Now let's add three more situations.

| Requirement                                     | Best-fit model |
| ----------------------------------------------- | -------------- |
| Install and manage your own Linux server        | IaaS           |
| Deploy application code without managing the OS | PaaS           |
| Use a ready-made CRM application                | SaaS           |

**Your rule:** Don't select a service just because it is in Azure. Understand what the company wants to manage and what it wants the provider to manage.

## **7. Practical Lab 3 — Understand cloud service selection**

Try this decision process whenever a company asks for a cloud solution.

## **Cloud service decision process**

**What does the company need?**

**Ready-made software?**

Email, CRM, collaboration

Yes

**SaaS**

No

**Continue**

**Does it need to deploy custom application code?**

Yes, managed platform

**PaaS**

No, needs server control

**IaaS**

This is a simplified decision aid. Real architecture choices also depend on compatibility, security, performance, networking, availability and cost.

## **8. Important AZ-900 concepts: Deployment models**

Until now, we've discussed service models: IaaS, PaaS and SaaS.

There is another concept you must understand: **cloud deployment models**.

There are three important deployment models.

### **A. Public cloud**

[What is public cloud, where it is used and its benefits](https://images.openai.com/static-rsc-4/dVrcVdxckk-Y3om16a7MElhxCjHY_HFG-jXRZuOXyNVyhDB4dUve_P65_gVKqZexmyVy7aOdTbQcHqjoGOAuJ3ugLe2igBtcKasXjypa43MQ_7vM-2bd-LXFfTdY9zCMBbL3cnBkoH2r6Y3M3b9qzntu3CSLaz_MOyuMRzvW3A0?purpose=inline)

[blog.colobridge.net](https://blog.colobridge.net/en/2023/09/public-cloud-en/?utm_source=chatgpt.com)

A cloud provider offers services over the internet using its cloud infrastructure.

Examples:

- Microsoft Azure
- Amazon Web Services
- Google Cloud

You can provision resources without owning the provider's physical data center.

### **B. Private cloud**

[Modern Cloud Architecture: When to Use Private, Hybrid, and Multi-Cloud Computing | MOBIA](https://images.openai.com/static-rsc-4/YRKMlzCvnEXExBP-2uwivx_-RR-d3RQJ9-uqBJvW53vv_vHtVb8btY3-7dwG1onOXhnWDjtDKexkZ2wAkREie6lMkXeWVM8WSVGzkbqWI5fpVGZOBh7qCBGytOiLH_wNk6SppCpfRc0mfxN7TcJNunhL2vP8WUuDDsWrm5nUFG4?purpose=inline)

[mobia.io](https://www.mobia.io/blog/modern-cloud-architecture-when-to-use-private-hybrid-and-multi-cloud-computing?utm_source=chatgpt.com)

Cloud infrastructure is dedicated to a single organization.

It may be operated by the organization itself or by a service provider.

Example:

A large bank operates a private cloud environment for its internal applications.

### **C. Hybrid cloud**

[Hybrid Cloud Architecture This diagram will illustrate the core components of a hybrid cloud: your on-premises data center, a public cloud provider, and the secure connection between them. Key… | Sukhen Tiwari](https://images.openai.com/static-rsc-4/Kcb7Zs8qchtPfdY8NIH40hOH-xHbUzopHjtmJbNbQSG7VnO-ot18ymK18-4eGA79cyYKIndFXs6P4i2aaK47eVIxDQb5KHHuMYXpiilZ1JrzeTf4YMF225wTvG4TaDOMrQYPpfKmI3XCrSALAkmNRZck0WJ0Mzx_Xz-84HqppWM?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/sukhen-tiwari-48022916_hybrid-cloud-architecture-this-diagram-will-activity-7391595783415881729-HrPm?utm_source=chatgpt.com)

Hybrid cloud combines private or on-premises infrastructure with public cloud services.

Example:

A company maintains its Active Directory servers on-premises but uses Microsoft Azure for selected applications and other workloads.

### **Compare deployment models**

| Model         | Meaning                                             | Example                      |
| ------------- | --------------------------------------------------- | ---------------------------- |
| Public cloud  | Provider's cloud services used by customers         | Azure                        |
| Private cloud | Cloud dedicated to one organization                 | Organization's private cloud |
| Hybrid cloud  | Combination of private/on-premises and public cloud | On-prem AD + Azure workloads |

### **Important distinction**

Do not confuse these two groups:

| Service model | Deployment model |
| ------------- | ---------------- |
| IaaS          | Public cloud     |
| PaaS          | Private cloud    |
| SaaS          | Hybrid cloud     |

They are not direct alternatives.

- Service model tells you **what type of service you receive**.
- Deployment model tells you **how the cloud infrastructure is deployed and used**.

For example, you can have an IaaS VM in a public cloud or an IaaS VM in a private cloud.

## **9. Practical Lab 4 — Map your current environment to hybrid cloud**

Let's use your existing AD lab.

You have:

- Windows Server 2025 VM `LAB-DC01`.
- Active Directory domain `lab.local`.
- Ubuntu Server VM `UBUNTU-SRV01`.
- Windows 11 physical laptop.

Your current setup is a local virtualized lab, not a hybrid cloud.

But you can design a hypothetical hybrid architecture:

## **Example hybrid architecture**

**On-premises / Private environment**

**LAB-DC01**

Active Directory and DNS

Secure connectivity

**Public cloud — Azure**

Example: Azure VM or App Service

In a real hybrid deployment, organizations might use VPN or ExpressRoute to connect on-premises infrastructure with Azure.

For now, don't try to connect your local AD domain to Azure. This is an architecture exercise only; actual hybrid identity and network integration need careful configuration.

## **10. Common mistakes and misconceptions**

| Mistake                                                       | Correct understanding                                                                           |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Hyper-V is a cloud provider                                   | Hyper-V is a virtualization platform                                                            |
| Every virtual machine is a cloud VM                           | A VM can be local or cloud-hosted                                                               |
| PaaS means no application management                          | You still manage your application                                                               |
| SaaS means no security responsibilities                       | Customers still manage accounts, access and data                                                |
| Public cloud means everybody can see my data                  | Public cloud describes the service infrastructure model, not public access to your private data |
| Hybrid cloud means two laptops connected                      | Hybrid cloud involves integrated private/on-premises and public cloud environments              |
| Azure VM and Hyper-V VM are completely different technologies | Both use virtualization concepts, but their infrastructure and management environments differ   |

## **11. Day 15 exam revision**

Memorize these concepts:

1. IaaS provides virtualized computing infrastructure.
2. PaaS provides a managed application development and hosting platform.
3. SaaS provides ready-to-use software.
4. Azure Virtual Machines are IaaS.
5. Azure App Service is PaaS.
6. Microsoft 365 is SaaS.
7. In IaaS, the customer manages the guest operating system.
8. In PaaS, the provider manages the underlying OS and platform.
9. In SaaS, the provider manages the application and underlying infrastructure.
10. Customers retain responsibilities for data and access configuration.
11. Public cloud provides services through a cloud provider.
12. Private cloud is dedicated to a single organization.
13. Hybrid cloud combines private/on-premises infrastructure with public cloud services.
14. Service models and deployment models describe different aspects of cloud computing.

## **12. Interview questions**

Try answering without looking at the lesson.

1. Explain IaaS, PaaS and SaaS with examples.
2. What is the difference between Azure VM and Azure App Service?
3. Is Hyper-V the same as Azure?
4. What is the shared responsibility model?
5. Who manages the OS in IaaS?
6. What is public cloud?
7. What is private cloud?
8. What is hybrid cloud?
9. Can an organization use IaaS and SaaS together?
10. Why might an organization choose PaaS over IaaS?

## **13. Day 15 practical knowledge test**

**AZ-900 Day 15 quiz**

0/10 answered

**Q1. Your company wants full control over a Windows Server VM in Azure. Which model?**

IaaS

PaaS

SaaS

**Q2. Your company wants to deploy Python application code without maintaining the underlying OS. Which model?**

SaaS

PaaS

IaaS

**Q3. Your company wants employee email and collaboration software.**

IaaS

PaaS

SaaS

**Q4. Who manages the guest operating system in IaaS?**

Cloud provider

Customer

End user only

**Q5. Which deployment model combines on-premises and public cloud?**

Private

Hybrid

Public

**Q6. Your Hyper-V VM is running on your own laptop. What is it?**

Local virtualization

Public cloud

SaaS

**Q7. Which of these is a PaaS service?**

Azure App Service

Azure Virtual Machines

Microsoft 365

**Q8. What does SaaS mainly provide?**

Physical servers

A ready-to-use application

A hypervisor

**Q9. What does public cloud mean?**

Everyone can access your private files

Cloud services are provided using a provider's cloud infrastructure

The cloud must be in your office

**Q10. Can a company use SaaS and IaaS at the same time?**

Yes

No

Submit answers

## **14. GitHub documentation — Day 15**

Repository: `AZ900-Certificate-Course`

**Folder name**

`Day-15-IaaS-PaaS-SaaS-Comparison/`

**README title**

`Day 15 – Complete Comparison of IaaS, PaaS and SaaS`

**Folder structure**

```
Day-15-IaaS-PaaS-SaaS-Comparison/
│
├── README.md
│
├── Notes/
│   ├── IaaS-vs-PaaS-vs-SaaS.md
│   ├── Shared-Responsibility-Model.md
│   ├── Public-Private-Hybrid-Cloud.md
│   └── Real-World-Cloud-Scenarios.md
│
├── Practical-Lab/
│   ├── HyperV-IaaS-Style-Hosting.md
│   ├── Ubuntu-Server-Comparison.md
│   └── Hybrid-Cloud-Architecture-Exercise.md
│
└── Screenshots/
    ├── 01-HyperV-Manager.png
    ├── 02-Ubuntu-Server-Information.png
    ├── 03-Apache-Service-Status.png
    ├── 04-Local-Web-Hosting-Test.png
    └── 05-Cloud-Service-Model-Comparison.png
```

&#x20;Copy folder structure

**LinkedIn post**

Day 15 | AZ-900: Understanding IaaS, PaaS and SaaS

Today I explored the three major cloud service models and their real-world use cases.

Key learning:

- Compared IaaS, PaaS and SaaS.
- Understood the shared responsibility model.
- Learned public, private and hybrid cloud deployment models.
- Connected my local Hyper-V environment with Azure Virtual Machine concepts.
- Practised Ubuntu Server administration and Apache web hosting.
- Explored how organizations select cloud services based on their requirements.

My focus is on building practical cloud knowledge alongside certification preparation.

\#AZ900 #MicrosoftAzure #IaaS #PaaS #SaaS #CloudComputing #HyperV #SystemAdministration

**Short social headline:** `Day 15: IaaS vs PaaS vs SaaS — Understanding Cloud Service Models Through Practical Examples.`

## **15. Day 15 completion checklist**

**Your progress**

## **0/12**

I understand IaaS, PaaS and SaaS.

I can explain the shared responsibility model.

I understand local Hyper-V versus Azure VM.

I started Ubuntu Server.

I checked CPU, RAM, storage and network information.

I checked Apache service status.

I understand public cloud.

I understand private cloud.

I understand hybrid cloud.

I completed the company scenario exercise.

I completed the quiz.

I documented my practical learning in GitHub.

## **Your assignment before Day 16**

Answer these five questions in your own words:

1. What is the difference between your Hyper-V VM and an Azure VM?
2. Why is your Ubuntu + Apache setup considered IaaS-style hosting?
3. Why is Azure App Service PaaS?
4. What is the difference between public cloud and hybrid cloud?
5. A company wants to use Microsoft 365, host a Python application and maintain a Windows Server. Which service model would you choose for each?

**My recommendation for your learning:** Continue using your existing Hyper-V environment as your local practice infrastructure. Your 32 GB RAM is useful for running multiple lab VMs, so don't rush into paid Azure or AWS resources just to practise basic server administration.

**Next: Day 16 — Cloud Benefits: High Availability, Scalability, Elasticity, Reliability and Predictability.**

These concepts will help you understand why organizations move workloads from their own data centers to cloud platforms.