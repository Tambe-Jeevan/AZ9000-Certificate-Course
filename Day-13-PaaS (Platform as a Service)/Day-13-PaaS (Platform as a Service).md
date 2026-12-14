# **AZ-900 — Day 13: PaaS (Platform as a Service)**



Practical-focused lesson

Beginner to intermediate



Yesterday, Day 12, you learned about **IaaS — Infrastructure as a Service** and Azure Virtual Machines.

Today, we'll learn **PaaS — Platform as a Service**.

The main difference is:

- **IaaS:** You rent a virtual computer and manage its operating system and applications.
- **PaaS:** You get a managed platform to build, deploy and run applications without managing the underlying server operating system.
- **SaaS:** You use ready-made software.

Our goal today is to understand why companies use PaaS, how it works, and how it differs from the Ubuntu and Windows Server VMs you already have.

## **1. First, understand the problem PaaS solves**

Imagine a company wants to develop an employee attendance website.

The website needs:

- A web application
- A programming language such as Python
- A runtime environment
- A web server
- An operating system
- CPU and RAM
- Storage
- Networking

There are two ways to host this application.

### **Option A — Host it using IaaS**

The company creates an Azure Virtual Machine.

Then its IT team must:

1. Configure the VM.
2. Install Windows Server or Linux.
3. Install Python or another runtime.
4. Install and configure a web server.
5. Deploy the application.
6. Configure security and networking.
7. Maintain operating system updates.
8. Monitor the server.

[SaaS, PaaS, and IaaS](https://images.openai.com/static-rsc-4/5PDjDyF8vXoxDHwvt8qiQ2JBkxgbiKBF93CEQk5RfBt98CqnIsK1BD8R_Pg6dQgJ5tv06_5a9i_m75r5owny0LvMpPmMQgJsL2tQUgHZaW8bBxssO73YYD9tHD6T8EASpghYcI__F2Ttt7eoNkBCAb9mZwVZfMLzGXZ90PiKybY?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/saas-paas-iaas-darshika-srivastava-hlouc?utm_source=chatgpt.com)

The company has more control, but it also has more server administration work.

### **Option B — Host it using PaaS**

Instead of creating and maintaining a virtual machine, the company uses a managed application platform such as Azure App Service.

The company provides its application code and configures the platform.

Azure manages the underlying infrastructure and much of the application hosting platform.

[Cloud Application Service (IaaS, PaaS, SaaS) | TRooTech](https://images.openai.com/static-rsc-4/vhcqgGTlze5OH1-0o-shDIp7mDL-P3rj8x2qpzJpLeYUIl_bjJ1M9C7kL1UOmQyjuGoxhKhYAbI3yi3ZJbAm9UEKU6YHiu4WCnPNZEgXNPDVkUtaulH8YArDjRkFFgxPgjjkdLRs6iFpRTSYQcLRQIDngyI8ZsUoANcvwdGLKG0?purpose=inline)

[trootech.com](https://www.trootech.com/blog/cloud-application-service-iaas-paas-saas-easy-explanation-for-business-people?utm_source=chatgpt.com)

The company can focus more on developing the application instead of maintaining the server.

**This is the main purpose of PaaS.**

## **2. What exactly is PaaS?**

# **PaaS — Platform as a Service**

[Platform as a Service (PaaS): Pengertian, Cara Kerja, dan Contoh | Blog Roofel](https://images.openai.com/static-rsc-4/CBm226ZxTCG0kIOq-FYNs812GgMNEtnSMckhKP4YMAje1paepuxbchNwUNrq9NlOecIPHKB53HYjgmAaAoDkfUylMLIkrbecViGihtIaOjrFVc2Fe_HW5I7hRgUpJbmV5WDWmWZbcA4H30VeUYVfnafLmiBDhELgnJ7U1Ccx4Wc?purpose=inline)

[roofel.com](https://roofel.com/blog/pengertian-paas?utm_source=chatgpt.com)

**Definition:**

PaaS is a cloud computing model that provides a managed platform for developing, deploying and running applications without requiring customers to manage the underlying physical infrastructure and operating system.

Let's understand the word *platform*.

A platform is an environment where an application can run.

For example, suppose you develop an application using Python.

Your application needs:

- Python runtime
- Required libraries
- Application hosting environment
- Computing resources
- Network connectivity

A PaaS service provides a managed environment for hosting your application.

You focus on the application, while the cloud provider manages more of the infrastructure and platform.

## **3. Meet Azure App Service**

[Hosting a sveltekit app on azure app service - Jef Meijvis](https://images.openai.com/static-rsc-4/C01ZS5NzfjbF7uKS8MSA3u81vvN65-GaEZq-mp-7zXiuepH5dKHAiwJ3idRUVR_TsLQPIdRw3UHdyj5ahurae5oHqY3pMxtv5LTGiPrIDRNukxTbxQy0KRtLloggp3q_V5Z6vIw56tKD0LtfQcGBBHNw3FyZgpeni59Kw_zWjU4?purpose=inline)

**Azure App Service**

A Platform as a Service offering from Microsoft Azure.

[Official Azure App Service website](https://azure.microsoft.com/products/app-service/?utm_source=chatgpt.com)

Azure App Service lets you host:

- Websites
- Web applications
- REST APIs
- Backend services

For example, imagine you develop an employee management application.

You write the application code, configure the required runtime and deploy it to Azure App Service.

Azure provides the managed hosting environment.

### **How does it work?**

[Elevate Business with Azure: Flexibility & Security Insights by Assemblysoft](https://images.openai.com/static-rsc-4/ewi1TIfhyqexWCWE5wux1VzdzCnYcE2CWMXg1Irs7c2o0YBjie9ZJOY7Z0p97tJTb9qrW92U0fB6H2MGdDzh3HUH7oxagt4AkK9Mruo-q7B4jcMovCROmPUG9ULEwkz97WuPPADMG68Xd-PKNZJnp3zLVz9mHE4HsxpDE9e4M0M?purpose=inline)

[assemblysoft.com](https://assemblysoft.com/blog/post/what-is-azure-and-why-should-i-use-it?utm_source=chatgpt.com)

The process is conceptually:

1. Developer writes application code.
2. Developer deploys the code to Azure App Service.
3. Azure hosts the application.
4. Users access the application through a web address.
5. Azure manages the underlying hosting infrastructure.

For example:

```
Developer
    |
    | Develops Python application
    |
    v
Azure App Service
    |
    | Hosts the application
    |
    v
Internet / Web Browser
    |
    v
Employee Attendance Website
```

Notice something important:

In this example, the developer doesn't need to create a Windows Server or Ubuntu VM just to host the application.

That's the benefit of PaaS.

## **4. IaaS vs PaaS — Who manages what?**

This is one of the most important concepts in today's lesson.

Let's compare a traditional virtual machine with Azure App Service.

| Responsibility               | Azure VM (IaaS) | App Service (PaaS)         |
| ---------------------------- | --------------- | -------------------------- |
| Physical data center         | Microsoft       | Microsoft                  |
| Physical server              | Microsoft       | Microsoft                  |
| Virtualization               | Microsoft       | Microsoft                  |
| Operating system             | Customer        | Microsoft                  |
| Runtime/platform maintenance | Customer        | Microsoft manages platform |
| Application code             | Customer        | Customer                   |
| Application configuration    | Customer        | Customer                   |
| Data                         | Customer        | Customer                   |

This is a simplified comparison. Exact responsibilities depend on the service configuration.

**Remember this:**

With IaaS, you manage the guest operating system.

With PaaS, the provider manages the operating system and more of the hosting platform, so you can focus on your application.

## **5. Real-world example: Your employee attendance application**

Suppose your company has 500 employees.

It wants a website where employees can:

- Log in.
- Mark attendance.
- View attendance history.
- Submit leave requests.

The development team creates a Python application.

Now compare the hosting choices.

**Option 1: Azure VM — IaaS**

More server control

- Create Azure Linux VM.
- Install Python.
- Configure web server.
- Deploy application.
- Maintain OS and server.

**Option 2: Azure App Service — PaaS**

Managed application hosting

- Create App Service.
- Select supported runtime.
- Deploy application code.
- Configure application settings.
- Manage application and data.

Which one should the company choose?

If it needs extensive operating system control or special server-level configuration, an Azure VM may be more suitable.

If it wants to host a supported web application without managing the underlying server, App Service may be a better fit.

PaaS is not automatically better for every workload. The right choice depends on control, compatibility, cost, security and maintenance requirements.

# **6. Practical Lab — Host a website on your Ubuntu VM**

No Azure account required

Now let's use your existing `UBUNTU-SRV01` VM.

One important distinction: this exercise uses Ubuntu and Apache to simulate the application-hosting experience. **It is still IaaS-style self-managed hosting, not actual PaaS.** We'll use it to understand exactly what Azure App Service takes care of for you.

### **Lab architecture**

**Your Windows 11 laptop**

Hyper-V host

**Hyper-V virtual network**

**UBUNTU-SRV01**

Ubuntu Server

Apache Web Server

Your test website

**Windows 11 browser**

Opens the website using the Ubuntu VM's IP address

### **Step 1 — Start Ubuntu**

Open Hyper-V Manager.

1. Select `UBUNTU-SRV01`.
2. Click Start.
3. Click Connect.
4. Log in to Ubuntu.

### **Step 2 — Check your IP address**

Run:

```
ip addr
```

Look for an IPv4 address such as:

```
inet 192.168.50.20/24
```

Your address will probably be different. Use your actual address.

If the address begins with `169.254`, stop and investigate your virtual network configuration before continuing.

### **Step 3 — Update Ubuntu**

Run:

```
sudo apt update
```

This refreshes Ubuntu's package information.

### **Step 4 — Install Apache**

Run:

```
sudo apt install apache2 -y
```

Apache is a web server.

A web server receives HTTP requests and responds with website content.

### **Step 5 — Check Apache service**

Run:

```
sudo systemctl status apache2
```

You should see:

```
Active: active (running)
```

If it isn't running:

```
sudo systemctl enable --now apache2
```

### **Step 6 — Create your own webpage**

Run:

```
sudo nano /var/www/html/index.html
```

Add this HTML:

```
<!DOCTYPE html>
<html>
<head>
    <title>My Cloud Learning Lab</title>
</head>
<body>
    <h1>Welcome to My Server!</h1>
    <p>AZ-900 Day 13 Practical Lab</p>
    <p>Hosted on Ubuntu Server using Apache.</p>
</body>
</html>
```

Save with `Ctrl + O`, press Enter, and exit with `Ctrl + X`.

### **Step 7 — Test locally on Ubuntu**

Run:

```
curl http://localhost
```

You should see the HTML content you created.

### **Step 8 — Test Apache from Windows 11**

On your Windows laptop, open PowerShell.

Run:

```
Test-NetConnection <UBUNTU-IP> -Port 80
```

Replace `<UBUNTU-IP>` with the actual IP address of your Ubuntu VM.

For example:

```
Test-NetConnection 192.168.50.20 -Port 80
```

If `TcpTestSucceeded` is `True`, the TCP connection to port 80 succeeded.

Then open a browser:

```
http://192.168.50.20
```

Replace the example address with your own.

[How to Install Apache on Ubuntu 22.04 – Its Linux FOSS](https://images.openai.com/static-rsc-4/WJzo_MYKD87bSPwuqREDc_0-fx-lqHKCjBViWAIFumB2AxsbQC0xg4Zw4DqZmKIVeGgY1G4JCL3wjfNXceekvTJE8ukMucax_rU_-VzXfwKAz7mhc6I80bZvj2NPPENCf5LbV_hQY2jCQRgfe7oWkQjmNyAsqMtIJHuCqeDOI8g?purpose=inline)

[itslinuxfoss.com](https://itslinuxfoss.com/install-apache-ubuntu-22-04/?utm_source=chatgpt.com)

You should now see your website.

### **Step 9 — Understand what you just did**

You manually:

- Managed an operating system.
- Installed a web server.
- Created application content.
- Started a hosting service.
- Tested network connectivity.
- Published a webpage on your local network.

This is similar to what an IT administrator or developer might do on an IaaS virtual machine.

Now compare it with PaaS:

| Task                                       | Ubuntu + Apache   | Azure App Service      |
| ------------------------------------------ | ----------------- | ---------------------- |
| Provision underlying server infrastructure | You manage the VM | Azure                  |
| Maintain guest OS                          | You               | Azure                  |
| Install/manage web hosting platform        | You               | Azure manages platform |
| Deploy application                         | You               | You                    |
| Maintain application code                  | You               | You                    |
| Manage application data                    | You               | You                    |

This comparison is the real learning outcome of the lab.

## **7. Other Azure PaaS services you should recognize**

Azure App Service is not the only PaaS offering.

[Microsoft Azure SQL Database MCP Server | Pipedream](https://images.openai.com/static-rsc-4/0BZcuVpUQnZVMpoX4EnnNjbiDBlewlF97fKPv3d0Oic2U0kOGMcPf2MNEI54JT0k2orFeduQArMmqTAlx2v5WMhVH037IAbAW2w5pAGIQG1q-dEA1E8HZoDFBNluDq1u6yT9oh8KbzduAOaj06tKNWFvSnPdSDsMLAMs-tjHOhg?purpose=inline)

**Azure SQL Database**

Managed relational database. You work with databases and data rather than managing the database server infrastructure.

[Official product page](https://azure.microsoft.com/products/azure-sql/database/?utm_source=chatgpt.com)

[Azurefunctions logo - Icono gratis PNG, SVG](https://images.openai.com/static-rsc-4/6DLazLhYTUcs5CNDw6aGfcVDLvZhPi4hwWgG4VNrfNss3m7XbJi-0vg7IgM1K66HCCbgXHEIaMvLRQL8n6pFSrcCGirOdKW_RqaLL-HdtarZs_nspV68fT6GW7pt9PxDHb_oEyV1rTzVulVA2It_1oXPutX52ezCm-n_RuyxWQE?purpose=inline)

**Azure Functions**

Run code in response to events without managing traditional application servers. Often described as serverless compute.

[Official product page](https://azure.microsoft.com/products/functions/?utm_source=chatgpt.com)

[Azure Container Apps Icon & Logo | Dashboard Icons & Logos](https://images.openai.com/static-rsc-4/GrZPq0WZssHvK5u6THQrf4CoSPK1LtgCqB9q-adqzwbaXZKSn-EZswHSJepFpI8J2EvbT3Yn3m3Hqeg0kAf_4gd_xZ_TxlsN-ovmKhqd77AeVeXZsY_dqFfVwlwjgoVXR7xb22Ek8usPRvJxkrJKcSIlDwGoDU6gNeumojOToKk?purpose=inline)

**Azure Container Apps**

Run containerized applications using a managed platform.

[Official product page](https://azure.microsoft.com/products/container-apps/?utm_source=chatgpt.com)

For AZ-900, understand what these services do and their use cases. You don't need to become an expert in deploying all of them today.

## **8. Real-world troubleshooting**

Imagine you deployed a Python application to a PaaS hosting platform, but the website isn't working.

What would you check?

| Problem                     | What to investigate                                |
| --------------------------- | -------------------------------------------------- |
| Website not opening         | Application availability and URL                   |
| Application error           | Application logs                                   |
| Runtime error               | Supported runtime version and configuration        |
| Database connection failure | Connection string and database availability        |
| Authentication issue        | Identity and application authentication settings   |
| Slow application            | Performance, capacity and application dependencies |

A key point: PaaS reduces your server-management responsibilities, but it does not remove your responsibility to troubleshoot your application.

## **9. Day 13 exam revision**

Remember these concepts:

1. PaaS stands for Platform as a Service.
2. PaaS provides a managed application development and hosting platform.
3. Azure App Service is a PaaS service.
4. Customers focus on application code, configuration and data.
5. The provider manages the underlying infrastructure and operating system.
6. Azure SQL Database is a managed database service.
7. Azure Functions provides event-driven serverless compute.
8. PaaS generally requires less infrastructure management than IaaS.
9. PaaS does not mean the customer has no responsibilities.
10. PaaS is useful when an organization wants to focus on application development rather than managing servers.

## **10. Interview questions**

Try answering these in your own words:

1. What is PaaS?
2. What is the difference between IaaS and PaaS?
3. What is Azure App Service?
4. Why would a company use Azure App Service instead of an Azure VM?
5. Who manages the operating system in PaaS?
6. Does PaaS mean you don't need to manage application code?
7. What is the difference between Apache on Ubuntu and Azure App Service?
8. What is Azure SQL Database?
9. What is serverless computing?
10. Can PaaS applications still have performance and connectivity problems?

## **11. Day 13 interactive quiz**

**Day 13 test**

0/8 answered

**1. What does PaaS stand for?**

Platform as a Service

Private as a Service

Processing as a Service

Program as a Service

**2. Which Azure service is a PaaS offering for hosting web applications?**

Azure Virtual Machines

Azure App Service

Azure Virtual Network

Azure Disk Storage

**3. In a typical PaaS model, who manages the underlying operating system?**

Customer

End user

Cloud provider

Website visitor

**4. What does the customer still manage in PaaS?**

Physical servers

Application code and data

Data-center cooling

Hypervisor hardware

**5. What did we install on Ubuntu in today's lab?**

IIS

Apache

Azure App Service

Active Directory

**6. Is hosting Apache on your own Ubuntu VM the same as Azure App Service?**

Yes, exactly the same

No, it is self-managed VM hosting

It is SaaS

It is a Microsoft 365 service

**7. Which is a managed relational database service?**

Azure SQL Database

Hyper-V

Ubuntu Desktop

Windows Firewall

**8. Does PaaS remove the need to troubleshoot application errors?**

Yes

No

Submit answers

## **12. GitHub and LinkedIn documentation**

Your repository: `AZ900-Certificate-Course`

**Folder name**

`Day-13-PaaS-and-Azure-App-Service/`

**README title**

`Day 13 – Platform as a Service (PaaS) and Azure App Service`

**Suggested structure**

```
Day-13-PaaS-and-Azure-App-Service/
│
├── README.md
├── Notes/
│   ├── PaaS-Concepts.md
│   ├── IaaS-vs-PaaS.md
│   └── Azure-App-Service.md
│
├── Practical-Lab/
│   ├── Ubuntu-Apache-Web-Hosting.md
│   └── index.html
│
└── Screenshots/
    ├── 01-Ubuntu-VM-Running.png
    ├── 02-Apache-Service-Status.png
    ├── 03-Website-HTML-Code.png
    ├── 04-Website-From-Windows-Browser.png
    └── 05-Network-Connectivity-Test.png
```

&#x20;Copy folder structure

**LinkedIn headline**

Day 13 | AZ-900: Understanding Platform as a Service (PaaS)

Today I learned how PaaS simplifies application hosting by reducing the need to manage underlying infrastructure.

Practical learning:

- Understood Azure App Service.
- Compared IaaS and PaaS.
- Installed Apache on an Ubuntu Server VM.
- Created and hosted a test webpage.
- Tested connectivity from my Windows 11 host.
- Explored how self-managed hosting differs from managed cloud hosting.

Learning cloud concepts through hands-on practice.

\#AZ900 #MicrosoftAzure #PaaS #AzureAppService #CloudComputing #Linux #Apache #ITInfrastructure

**Short social headline:** `Day 13: PaaS & Azure App Service — Understanding Managed Application Hosting.`

## **13. Day 13 completion checklist**

**Completion**

## **0/10**

I understand what PaaS means.

I can explain Azure App Service.

I understand IaaS versus PaaS.

I started UBUNTU-SRV01.

I checked its IP address.

I installed Apache.

I created my own HTML webpage.

I tested the webpage from Windows.

I understand why the Ubuntu lab is not actual PaaS.

I completed the quiz and documented my work.

**Your practical task:** Host the webpage on your Ubuntu VM and open it from your Windows 11 laptop. Share a screenshot of the webpage and the Apache service status. I'll help you troubleshoot if it doesn't work.

The most important thing to remember today:

**IaaS gives you a virtual server to manage. PaaS gives you a managed platform to run your application.**