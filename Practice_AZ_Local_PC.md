Yes! **You can practice a large part of Azure, AWS, and cloud administration on your own laptop without creating an Azure or AWS account.** And with your 32 GB RAM and 512 GB SSD, you have a very good local lab for learning practical System Administration, networking, Linux, Windows Server, and many cloud-related concepts.

The most important thing is to understand this:

> You have already created a small private data center on your laptop using Hyper-V.

Your Ubuntu Server and Windows Server VMs are not just ordinary applications. They are virtual computers that can run operating systems and services independently of your Windows 11 host.

Let's understand it from the beginning.

## **1. What have you created using Hyper-V?**

[Master Hyper V Virtualization: 2026 Expert Guide - Cloudvara](https://images.openai.com/static-rsc-4/UoNdBavye0f02bA8R7VLCCwjOxCBFs82Tv5wwdjB-0-AM_t7AsqpxaHYI4x9rGNA-mnrHxGykRmE7Q4eE2E84nZw2wWjzJj8aoOgY5I85jPEaUHXf-EVhGO1NSwjB_rcu-jWYSpIxA7zuiG-4Ep3A8pCQyUbulAuMZGKhJQMk6c?purpose=inline)

[Setup Hyper-V Server 2019 in My Home PC - Edi Wang](https://images.openai.com/static-rsc-4/6KM1DFLc8f0gByTjMf4AR601tW6WgqqhSSS_x8yExukmO8JJdEj3pE8iPdVkBIyvxqtmJ1ERTYJANEKEaC7tXcmF4xeT60odyxygp-8PtNAkv1iA23lCq5_lRaGIeYQ2lk7OR7IY2q5MqxqUGvDXq5raTu3HHK-09lDsWCr41Ks?purpose=inline)

From your screenshot, I can see:

- `UBUNTU-SRV01` — Ubuntu Server VM
- `LAB-DC01` — Windows Server VM, your Active Directory Domain Controller
- Both VMs are currently powered off.
- Their configuration version is 12.0.
- Ubuntu VM is Generation 2.

Your setup is approximately like this:

**Physical laptop**

HP EliteBook 840 G3 · Windows 11 Pro · 32 GB RAM · 512 GB SSD

**Hyper-V hypervisor**

Creates and runs virtual computers using your physical hardware

**VM 1**

Ubuntu Server

Linux server

Can run SSH, web server, DNS, etc.

**VM 2**

Windows Server

Active Directory DC

Can manage users, computers, domain login

This is called **virtualization**.

### **What is virtualization?**

Imagine you have one physical computer.

Normally, you might install only Windows 11 on it. But virtualization allows you to divide its available hardware resources among multiple virtual computers.

For example, you could allocate:

| Resource | Physical laptop     | Ubuntu VM    | Windows Server VM |
| -------- | ------------------- | ------------ | ----------------- |
| RAM      | 32 GB               | 4 GB         | 4–6 GB            |
| CPU      | 2 cores / 4 threads | Virtual CPU  | Virtual CPU       |
| Storage  | 512 GB SSD          | Virtual disk | Virtual disk      |
| Network  | Physical Wi-Fi/LAN  | Virtual NIC  | Virtual NIC       |

These are example allocations, not necessarily your current VM settings.

Each VM has its own virtual CPU, RAM, disk, network adapter, and operating system. The VMs share your physical laptop's resources.

Your Windows 11 host remains the main operating system, while Hyper-V manages the virtual machines.

## **2. Are your local VMs the same as Azure or AWS instances?**

**Conceptually, yes. Technically, not exactly.**

This is the most important comparison for your cloud learning.

[Microsoft Azure: Cloud Compute](https://images.openai.com/static-rsc-4/W8hJeYunNyQUJVnAMSRzDIvCQYm5Nhc4Z0ZQtVXRu-dTcIZOCmQnjJ4y0lMM-U3nU6oJMEy1I3WFWIi78k9-fBzVd3-SAPQNqvhQATUBPqEKU0JQ0AF67HjXo9n_BFvZPbrpwgAmAa9xGdDbdwL624jUOLmk5n2Lg3_r63SzHoE?purpose=inline)

[Understanding Virtualization: Types, Benefits, and Layers | Dulaj Chamikara posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/aSqMHFYqflNIY7vb4_57uY_NPZdCzcL5w04ONli-EC5gIWMcPt_ZBxQ1w2zkgsMPKIGNRWHDhFIJa3sG41NYQO0p2ljVP3T6yu8Tny6481SEltY4mC5Pv7Z_ERqu7hUgpBHNrNCm-bIB0t_Xe8GOM6UjUG2kWtAdmBa76zMzE00?purpose=inline)

[Optimizing Cybersecurity Education: A Comparative Study of On-Premises and Cloud-Based Lab Environments Using AWS EC2](https://images.openai.com/static-rsc-4/quIpzafbBpaMenz7wbBemYNmkE6Dvbgz6tKCQJb3BN1-HGi0tSzkgRWIRJf1LoXnMaBthxU6vudhr77Ba4tfOM7J1HRIFoiKjOwxpw5jMqTOqeZ4n1C-LHJhh7gLM-Bz1m8RLMBX9xT5cC7-2qDozFQ840-xR3rAUBhfcVrTSeE?purpose=inline)

When you create a virtual machine in Azure, Microsoft creates a virtual computer on hardware inside one of its data centers.

When you create a VM in Hyper-V, your laptop creates a virtual computer using your own hardware.

| Concept              | Your local Hyper-V lab                      | Azure cloud                                        |
| -------------------- | ------------------------------------------- | -------------------------------------------------- |
| Physical computer    | Your HP laptop                              | Microsoft data-center server                       |
| Virtualization       | Hyper-V                                     | Microsoft's cloud virtualization infrastructure    |
| Virtual machine      | Ubuntu-SRV01 / LAB-DC01                     | Azure Virtual Machine                              |
| Virtual CPU          | CPU resources from your laptop              | CPU resources from Azure host                      |
| RAM                  | Your laptop's physical RAM                  | RAM provided by Azure VM size                      |
| Virtual disk         | VHDX file on your SSD                       | Azure managed disk                                 |
| Virtual network      | Hyper-V virtual switch                      | Azure Virtual Network (VNet)                       |
| Network security     | Windows Firewall / virtual network settings | Network Security Group (NSG), Azure Firewall, etc. |
| Physical location    | Your home or lab                            | Azure region                                       |
| Hardware maintenance | You maintain your laptop                    | Microsoft maintains the cloud infrastructure       |

For example:

Your local VM:

```
Hyper-V
  └── Ubuntu-SRV01
       ├── Ubuntu Server
       ├── 4 GB RAM (example)
       ├── 2 virtual CPUs (example)
       ├── Virtual disk
       └── Virtual network adapter
```

Azure VM:

```
Azure
  └── Virtual Machine
       ├── Ubuntu Server
       ├── 4 GB RAM (example)
       ├── 2 vCPUs (example)
       ├── Azure Managed Disk
       └── Azure Virtual Network adapter
```

The operating system and many administration tasks are almost identical.

If you learn how to install Ubuntu, configure SSH, install Apache, manage users, configure DNS, troubleshoot network connectivity, and secure a Linux server locally, those skills will transfer to an Azure Linux VM.

The same applies to Windows Server.

### **What is different?**

In Azure, you don't normally manage the physical server or install Hyper-V yourself.

Microsoft handles the underlying hardware, physical networking, power, cooling, and much of the virtualization infrastructure.

You manage the virtual resources that Azure provides to you.

That is one of the main ideas behind cloud computing: **use computing resources without owning and maintaining the physical infrastructure yourself.**

## **3. What exactly is the Azure cloud platform?**

[Azure Infrastructure #2: Understanding Azure Regions, Region Pairs, and Availability Zones – Designing Resilient Cloud Architectures](https://images.openai.com/static-rsc-4/HxA4E6UGoVKwn18MPiRrZCs8sNz42Ps0zSpS-FJRRstviM-ku4oeKnu-N3gc2YiVE_PA7THzWUjr5wJyzR4WwP3MhIGHeyNM10HV-nCfFNddHmnddnMqFS4X0xRfrlTopDpFm2kh2ooVqGI1Oc6TPm-hFT_8MZkY5gouDqELuGo?purpose=inline)

[Azure Virtual Machines | Microsoft Azure](https://images.openai.com/static-rsc-4/u4zcZvKW1ZnAweoq05h1dEyLejqusdukadPkmnftQjzKcvQ991ZDzcz-GjaFTg8z9RD2VOrZVonQBpj21x0FOUE4UMJcFP9S3vwtddyjUV8z8u1koyYWbmOZe98W3p5o3qK-uDdByl7SKUK4z_RZaoEY7S_CJBr5NEYtdGDR3uk?purpose=inline)

[A Brief Introduction To Azure Resource Group](https://images.openai.com/static-rsc-4/Cel3bBQBDKjOvsCOzVMnwhHjzFOYWVYl1b16QsZx6lemYt5nS66XMuAN_gNAO7npU8E_5HHh5v3HBYtKSsrgLZ0jvFbZ9T85cjyyGcTIkU6V93oT2Dune2Xx8wGxj3kBvcGHyZ3mVQFgOXCCyEUR_pKorlLdXbb1UE8dtOXRHlk?purpose=inline)

Azure is not just a website where you create virtual machines.

It is a large cloud platform operated by Microsoft. It provides many types of services through Microsoft's global infrastructure.

For example:

## **Azure services**

[Microsoft, Azure Kubernetes Service (AKS) için Azure Linux 3.0'ı Tanıttı | ÇözümPark Bilişim Portalı](https://images.openai.com/static-rsc-4/BxAxT63xyHD1052kzWShUnWUlb6Cb5xI1h3sOZ6grl0Mi6x-RAC5hS9bFXWiuO0D9d5j-yimZptQKKJjvCqGOrmJE6ehi2JJyUgzVEMyJ_pfQqhjR-fzeaNzSMIJz3QGpvj8twNX2ic6A-eqgXIj1NClnt4tNgBQWJnBHo5hedQ?purpose=inline)

**Compute**

Azure Virtual Machines, App Service, Azure Functions

[罗博网联 丨 矿山无人驾驶解决方案服务商](https://images.openai.com/static-rsc-4/UZR_XfDzOkn1t6Kv23pEnu51meb0CQj6Stui8Qh1UyKD8Rxm3_ysHwcopRZ2bocmYXs0mjSmGtXlVEqK5ByEDfgEumpEQt4NPw-MMSKjmylNCTIeDzZdKbSuUbfUGQzO8xhQYtwGxNAEfcudZ-UQVRJyriOGUKCa9bdmNkE90-0?purpose=inline)

**Networking**

Virtual Network, VPN Gateway, Load Balancer, DNS

[Openai azure logo Icons, Logos, Symbols – Free Download PNG, SVG](https://images.openai.com/static-rsc-4/pKuGW_vvUCsic9rd6sP4tgO02wFRV7DAQ6eIhJf4qDO4CLaHb6hLHCRgP2mb0gL8qpzKg6yDgZ6zPKSMJakseMMoYxTTmjKtKNL13pwh-nrdDjAlQ2hM8TbpMOHw7oOIBvHI3T4bHXXUvLwBwUI6_iYLWqEU3X5f76H1rBDJdqA?purpose=inline)

**Storage**

Blob Storage, Files, managed disks

[File:Microsoft Entra ID color icon.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/Dlpi2-mzEzSJE_F6kXS3JV_T5Uf9HIRAYDdWk2P8RhGxiEXbmA5e3lzLkqMzCW1oUMOu2VOyoiaq39pz3I1z2-u8Z7SHxSAjKOheNvXIcD92FgyI0fv1aHQJVDipoDltGrva_FSgyK11wgUQZhgkAvvUdc7eHSW5W7J6n6Lkv4k?purpose=inline)

**Identity and security**

Microsoft Entra ID, RBAC, access control

[bigdoorsolutions](https://images.openai.com/static-rsc-4/oi8XM71RkZG4mH1SggRmK9eVEv49lTry-B24wwY8iXVBac8u2ZRNDIB_gghosJ9NzFhiWz_uG3GukkGsUL20LdBwlE09AvcCVpifsFL06grhKTZt63-bRSxZ3TUk--9nF5MGgMxV1Y48W9vPeFzqAf29CnjZ24Z6WOJD8ZYsI5M?purpose=inline)

**Management and monitoring**

Azure Monitor, Azure Policy, Cost Management

When you use the Azure Portal, you are using a web-based management interface to control these services.

For example, when you click **Create a virtual machine**:

1. Azure receives your request.
2. Azure checks your permissions and configuration.
3. Azure allocates the required cloud resources.
4. Azure creates the VM and connects it to the selected network and disk.
5. You can then connect to the VM and manage its operating system.

Your laptop's Hyper-V Manager performs a similar type of management for your local VMs, but it manages your own hardware rather than Microsoft's cloud infrastructure.

## **4. Can you practice Azure without an Azure account?**

Yes. You can practice a significant amount of the underlying technology locally.

But there is an important distinction:

- **Cloud skills:** You can practice many of them locally.
- **Azure-specific operations:** You need Azure access to actually create and manage Azure resources.

For example, you can learn what a VNet is, how subnets work, how routing works, how a firewall works, and how a server connects to a network using Hyper-V.

However, you cannot genuinely create an Azure VNet, configure an Azure NSG, or deploy an Azure VM without interacting with Azure itself.

The good news is that you don't need to rush into a paid cloud account. Your local lab is a good place to build the foundation.

## **5. Your laptop is enough for a serious practical lab**

Your configuration:

| Component      | Your laptop                         |
| -------------- | ----------------------------------- |
| CPU            | Intel i5-6300U, 2 cores / 4 threads |
| RAM            | 32 GB                               |
| SSD            | 512 GB                              |
| OS             | Windows 11 Pro                      |
| Virtualization | Hyper-V enabled                     |

Your **32 GB RAM is excellent for a home lab**. Your CPU is older and has only 2 physical cores, so you should avoid running too many CPU-heavy VMs simultaneously. Your SSD is enough to start, but keep free space for Windows updates and VM disks.

You can comfortably begin with this setup:

## **Recommended starting lab**

| **VM**            | **Purpose**                  | **RAM** |
| ----------------- | ---------------------------- | ------- |
| LAB-DC01          | Windows Server / AD DS / DNS | 4 GB    |
| UBUNTU-SRV01      | Linux / SSH / Apache         | 2–4 GB  |
| Windows Client VM | Domain join / user testing   | 4–6 GB  |

Example allocations. Check the actual memory assigned to each VM in Hyper-V Settings. Leave enough RAM for Windows 11 and your applications.

You already have the first two VMs. You don't need to delete them or start again.

## **6. Build a local cloud-like environment step by step**

This is the practical path I recommend.

Learn one concept, implement it locally, troubleshoot it, then understand how Azure provides the equivalent service.

1. **Step 1 — Understand your existing VMs**

   Open Hyper-V Manager and inspect both VMs.

   For each VM, open **Settings** and check:
   - Memory
   - Processor
   - Virtual hard disk
   - Network adapter
   - Generation

   Understand what each setting does before changing it.
2. **Step 2 — Create a private virtual network**

   In Hyper-V Manager, open **Virtual Switch Manager**.

   Create an **Internal** virtual switch named:

   `AZ-LAB-Internal`

   An Internal switch allows your host Windows computer and VMs to communicate through a virtual network.

   It is a good starting point for a safe lab. It does not automatically provide internet access.
3. **Step 3 — Connect your VMs**

   Open each VM's Settings → Network Adapter.

   Connect both Ubuntu and Windows Server to `AZ-LAB-Internal`.

   Start the VMs and check their IP addresses.

   On Windows Server:
   ```
   ipconfig
   ```
   On Ubuntu:
   ```
   ip addr
   ```
   If you see addresses beginning with `169.254`, the VMs have not received a normal DHCP address. This is an APIPA address, not a usable indication that your lab network is correctly configured.
4. **Step 4 — Configure networking**

   Create a simple lab network such as:
   | Device               | Example IP    |
   | -------------------- | ------------- |
   | Host virtual adapter | 192.168.50.1  |
   | LAB-DC01             | 192.168.50.10 |
   | UBUNTU-SRV01         | 192.168.50.20 |
   | Windows client VM    | 192.168.50.30 |
   These are example addresses for a private lab. Make sure the subnet does not conflict with your home or work network.

   Configure the Domain Controller as the DNS server for your lab machines, then test connectivity.
5. **Step 5 — Build real server services**

   On Ubuntu, practice:
   ```
   sudo apt update
   sudo apt install openssh-server apache2
   systemctl status ssh
   systemctl status apache2
   ```
   On Windows Server, practice:
   - Active Directory users and groups
   - DNS records
   - Group Policy
   - File sharing
   - Windows Firewall

   Then test access between the machines.
6. **Step 6 — Add a Windows client**

   Create a Windows 10/11 client VM if you have installation media and a valid license or evaluation option.

   Join it to your `lab.local` domain. Then practice domain login, password reset, group membership, GPO, and troubleshooting.

   This is a very useful real-world System Administrator lab.

## **7. What Azure services can you simulate locally?**

Here is the practical mapping you should learn.

| Azure concept             | Local practice                                         |
| ------------------------- | ------------------------------------------------------ |
| Azure Virtual Machine     | Hyper-V VM                                             |
| Azure Managed Disk        | VHDX virtual disk                                      |
| Azure Virtual Network     | Hyper-V virtual switch + IP configuration              |
| Azure Subnet              | IP subnet configured in your lab                       |
| Network Security Group    | Windows Firewall + network filtering concepts          |
| Azure DNS                 | Windows DNS Server or Linux DNS                        |
| Azure VPN Gateway         | Learn VPN concepts; use a local VPN lab if appropriate |
| Azure Storage             | Local file shares, MinIO, or Azurite                   |
| Azure App Service         | IIS or Apache/Nginx on a VM                            |
| Azure Functions           | Azure Functions Core Tools locally                     |
| Azure Container Instances | Docker containers locally                              |
| Azure Kubernetes Service  | Local Kubernetes using kind or Minikube                |
| Azure Monitor             | Windows Event Viewer, Linux logs, Prometheus/Grafana   |

Remember: these are **learning equivalents**, not exact Azure replicas.

For example, Windows Firewall is not an Azure NSG. But learning firewall rules, ports, inbound/outbound traffic, and troubleshooting locally will make NSGs much easier to understand.

## **8. Tools you can use without a cloud account**

[Docker Guide for .NET Developers - Step-by-Step Tutorial for Beginners - codewithmukesh](https://images.openai.com/static-rsc-4/h9VbwzmOV-P0VpbyQyt6cEibndgAn1YlkxY2KcoM0UfNtgNkMl7D3Uj-th6yXwehc4XCjVA_tp5hCZp1OW31tHm3th1HC3BL3P4b1YPUl_OHBBI9dElnu-Qsp0nyqKM-oKtlChYdyvrkzcluZlJWewfc6LP4a9FM4-r9lpUUGS4?purpose=inline)

[codewithmukesh.com](https://codewithmukesh.com/blog/docker-guide-for-dotnet-developers/?utm_source=chatgpt.com)

**Docker**

Run applications in containers locally instead of creating a full VM for every application.

Useful for Azure Container Instances, container apps, and DevOps fundamentals.

[What to Bring on Your First Date with Azure Storage as a Developer | Edhouse](https://images.openai.com/static-rsc-4/NvLuJBB2OjtqkjqYJyzUSAdkd5r8UtCdiRcq_bQUaP9H2F7LxqHhPU59WBx84FpR6Wdv0VPCqNngqtGuNUi3AmPHVZcjV7LWH2_1YYHrqa2xHzNi1uC1B4JrbTISltAYjyRXWEcirlnYK8rSpjk2Z75e5gNbt9rU4ltKWqiwC8E?purpose=inline)

[edhouse.eu](https://www.edhouse.eu/en/blog/detail/what-to-bring-on-your-first-date-with-azure-storage-as-a-developer/?utm_source=chatgpt.com)

**Azurite**

A local emulator for several Azure Storage APIs.

Practice Blob, Queue, and Table storage development without an Azure Storage account.

[Develop Azure Functions by using Visual Studio Code | Microsoft Learn](https://images.openai.com/static-rsc-4/2l6sh6XG-jPd2xZxjDFN4aF6e4exXP2XqkD9RA_hEipDWsxemNpLDCW-NSZ01kz534eaxnsaY0ozfqqy_H0ls6CPJ_LulACAwCSYOhwoANIfMTtDRP_6U2h5WmcDZpKeDKKkqFt9Is5Q56viXZYVO4J7rh3gqNwv55e12Dy5uFo?purpose=inline)

[learn.microsoft.com](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code?utm_source=chatgpt.com)

**Azure Functions Core Tools**

Develop and run Azure Functions locally.

Learn serverless application behavior on your own computer.

[A Step-by-Step Guide on Creating a Resource Group, Virtual Network and Subnet in Azure with Terraform. - DEV Community](https://images.openai.com/static-rsc-4/srTiX2XQX9x1zHE38Xt8Y2KDmcMCzb4uEWNebzYPGwrz8EV-UgBUxyMEKTZPFeTTQrGDCXB9zxpPacgDij7ccwmN0FxO0IB3zQtUHVXwgxcFL24cyPT7PkUhLcfTwR26zM3PCvWDmCRFQR614Fbx34kkfHRcUKuTriXWcmH4ECM?purpose=inline)

[dev.to](https://dev.to/donhadley22/a-step-by-step-guide-on-creating-a-resource-group-virtual-network-and-subnet-in-azure-with-terraform-4b7c?utm_source=chatgpt.com)

**Terraform**

Learn infrastructure-as-code syntax and workflows.

You can practice configuration and use local providers, but Azure resource deployment requires Azure credentials.

For your current stage, I would not install all these tools at once. First understand Hyper-V, IP addressing, DNS, servers, and networking. Then add Docker and local Azure development tools.

## **9. A real-world project you can build on your laptop**

[Active Directory Homelab - DEV Community](https://images.openai.com/static-rsc-4/dRWL1NWCCtPxL8pBNVfKCpISKshIgWwnR_4zkxUGyY2yLop-TNOk3jW6vPXKfkCbm3UoT7V-QJtXU0Duv3_HaqdLhwHUGDVgc0XvWZ96voQGrljPK39oaddPXEqa51ZmyRFUPzVJjjXquoWV03MYpJ3LBgID6IpB6WVER18QJD0?purpose=inline)

Build a small company infrastructure.

Imagine a company with 20 employees.

It needs:

- Centralized user accounts
- Windows domain login
- DNS
- A file server
- A Linux web server
- Network security
- Remote administration
- Monitoring and troubleshooting

Your lab can represent that company:

```
                  Windows 11 Host
                       |
                Hyper-V Switch
                       |
          +------------+------------+
          |            |            |
      LAB-DC01     Ubuntu-SRV01   WinClient
      Windows       Linux         Windows
      Server        Server        Client
          |            |
       AD DS        Apache
       DNS           SSH
       Users        Website
```

Then complete these tasks:

1. Create a user named `testuser`.
2. Add the user to a security group.
3. Join the Windows client to your domain.
4. Log in as `testuser`.
5. Create a shared folder on Windows Server.
6. Access the shared folder from the client.
7. Host a website on Ubuntu.
8. Access the website from the Windows client.
9. Block a port using a firewall.
10. Troubleshoot why the website is no longer reachable.
11. Collect logs and explain the root cause.
12. Document the whole project on GitHub.

This is real hands-on IT infrastructure practice. It will help with System Administrator interviews and give you practical experience that you can later map to Azure.

## **10. How to connect your local lab knowledge to AZ-900**

Use this learning method for every Azure topic:

### **Understand → Practice → Map to Azure**

- Understand the technology on your laptop.
- Build and troubleshoot it using Hyper-V.
- Learn the Azure service that provides a similar capability.
- Understand what Microsoft manages and what you manage.
- Document the differences and the real-world use case.

Example:

**Topic: Azure Virtual Network**

1. Learn IP addresses and subnets.
2. Create a Hyper-V virtual switch.
3. Connect two VMs.
4. Configure IP addresses.
5. Test ping and DNS.
6. Troubleshoot a failed connection.
7. Study Azure VNet, subnet, NSG, and peering concepts.
8. Write a short comparison in your AZ-900 GitHub repository.

This approach will give you a much stronger understanding than memorizing Azure service definitions.

## **My recommendation**

Don't think of your Hyper-V VMs as something separate from cloud learning. They are your **local cloud and infrastructure practice environment**.

Your Windows Server VM is already a useful server lab, and your Ubuntu VM can become a Linux server, web server, or application server.&#x20;

For now, focus on:

1. Understanding how Hyper-V works.
2. Understanding your VM settings.
3. Building a working virtual network.
4. Making Windows Server, Ubuntu, and a Windows client communicate.
5. Practicing server administration and troubleshooting.
6. Mapping each skill to the corresponding Azure service.

You can build a strong practical foundation without paying for Azure or AWS. Later, when you feel comfortable, you can use a cloud account for the specific Azure operations that cannot be fully reproduced locally.