# **AZ-900: Last 15 Days — Complete Revision Notes**

Here is your quick revision guide covering **Day 1 to Day 15**, with the three things you requested:

1. **What is it?**
2. **Why is it used?**
3. **How is it used in real life?**

I've kept the explanations short, practical and interview-friendly.

# **Part 1 — IT and Cloud Fundamentals**

## **Day 1: Basic IT and Cloud Concepts**

| Topic           | What is it?                                                   | Why is it used?                                                        | How is it used?                                        |
| --------------- | ------------------------------------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------ |
| Server          | A computer that provides services to other computers.         | To share applications, files and resources.                            | A Windows Server provides AD services to company PCs.  |
| Client          | A device or application requesting a service.                 | To access server resources.                                            | Your laptop accesses a company file server.            |
| IP Address      | A logical address assigned to a network interface.            | To identify and communicate with devices.                              | Your laptop uses an IP such as `192.168.1.10`.         |
| DNS             | Domain Name System translates domain names into IP addresses. | To locate services using names.                                        | `google.com` resolves to an IP address.                |
| DHCP            | Automatically assigns network configuration to devices.       | To avoid manually configuring every device.                            | Your router assigns your laptop an IP address.         |
| Virtualization  | Creating virtual computers using physical hardware.           | To run multiple systems on one physical machine.                       | Hyper-V runs Ubuntu and Windows Server on your laptop. |
| Cloud Computing | Delivering computing services over a network.                 | To access infrastructure and services without owning all the hardware. | A company rents virtual machines from Azure.           |

## **Day 2: Networking Fundamentals**

| Topic           | What is it?                                                      | Why is it used?                                       | How is it used?                                           |
| --------------- | ---------------------------------------------------------------- | ----------------------------------------------------- | --------------------------------------------------------- |
| IPv4            | A 32-bit IP addressing system.                                   | To identify devices on IPv4 networks.                 | `192.168.1.10`                                            |
| Subnet Mask     | Defines the network and host portions of an IPv4 address.        | To identify which devices belong to a subnet.         | `255.255.255.0`                                           |
| Default Gateway | The router address used to reach other networks.                 | To communicate outside the local network.             | Your laptop sends internet traffic through the router.    |
| MAC Address     | A network interface's link-layer hardware address.               | To identify interfaces on a local network.            | A switch learns MAC addresses to forward Ethernet frames. |
| TCP             | A connection-oriented transport protocol.                        | Reliable, ordered data delivery.                      | HTTPS connections commonly use TCP.                       |
| UDP             | A connectionless transport protocol.                             | Efficient communication with low overhead.            | DNS queries commonly use UDP.                             |
| Port            | A logical number identifying an application or service endpoint. | To direct network traffic to the correct application. | HTTPS commonly uses TCP port 443.                         |

**Important:** A USB port and a TCP/UDP network port are different things. A USB port is a physical connection; a network port is a logical communication endpoint.

## **Day 3: Subnetting and CIDR**

| Topic      | What is it?                                      | Why is it used?                                                                 | How is it used?                                     |
| ---------- | ------------------------------------------------ | ------------------------------------------------------------------------------- | --------------------------------------------------- |
| Subnetting | Dividing a larger network into smaller networks. | To organize networks and manage traffic.                                        | Separate office departments into different subnets. |
| CIDR       | Notation showing the network prefix length.      | To represent network sizes efficiently.                                         | `192.168.1.0/24`                                    |
| Private IP | An IP address used inside private networks.      | To communicate internally without using public IPv4 addresses for every device. | Home devices use `192.168.1.x`.                     |
| Public IP  | An internet-routable IP address.                 | To communicate across the public internet.                                      | A public-facing web server can use a public IP.     |

## **Day 4: DNS and Azure DNS**

| Topic           | What is it?                                        | Why is it used?                                      | How is it used?                               |
| --------------- | -------------------------------------------------- | ---------------------------------------------------- | --------------------------------------------- |
| DNS             | Translates domain names into IP addresses.         | Humans remember names more easily than IP addresses. | Browser looks up `microsoft.com`.             |
| DNS A Record    | Maps a name to an IPv4 address.                    | To locate IPv4-hosted services.                      | `app.lab.local → 192.168.10.50`.              |
| DNS AAAA Record | Maps a name to an IPv6 address.                    | To locate IPv6 services.                             | A website's IPv6 address.                     |
| CNAME           | Maps one DNS name to another DNS name.             | To create aliases.                                   | `www.example.com` points to another hostname. |
| Azure DNS       | Azure service for hosting DNS domains and records. | To manage DNS records using Azure.                   | Configure records for a company's domain.     |

Useful commands:

```powershell
nslookup microsoft.com
```

```powershell
Resolve-DnsName microsoft.com
```

## **Day 5: Azure Global Infrastructure**

| Topic             | What is it?                                                                 | Why is it used?                                                    | How is it used?                                        |
| ----------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------ |
| Azure Region      | A geographical area containing Azure data centers.                          | To deploy resources geographically.                                | Choose an appropriate Azure region for an application. |
| Region Pair       | Two regions paired within Azure's regional architecture.                    | Supports certain disaster recovery and platform update strategies. | Plan recovery using another supported region.          |
| Availability Zone | A physically separate location within a region.                             | To improve availability and resilience.                            | Deploy application instances across zones.             |
| Sovereign Region  | A cloud region designed for specific government or regulatory requirements. | To meet particular legal and operational requirements.             | Government workloads use an eligible sovereign cloud.  |

## **Day 6: Azure Core Architecture**

| Topic            | What is it?                                            | Why is it used?                                | How is it used?                                   |
| ---------------- | ------------------------------------------------------ | ---------------------------------------------- | ------------------------------------------------- |
| Resource         | An individual Azure service or object.                 | To build cloud solutions.                      | Create a virtual machine.                         |
| Resource Group   | A logical container for Azure resources.               | To organize and manage related resources.      | Group a VM, disk and network together.            |
| Subscription     | A billing and management boundary for Azure resources. | To manage access, billing and resource limits. | Separate development and production environments. |
| Management Group | A container for multiple Azure subscriptions.          | To apply governance across subscriptions.      | Apply policies across departments.                |

**Remember the hierarchy**

Management Group → Subscription → Resource Group → Resources

## **Day 7: Azure Resource Manager and Management Tools**

| Topic                        | What is it?                                       | Why is it used?                                            | How is it used?                          |
| ---------------------------- | ------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------- |
| Azure Resource Manager (ARM) | Azure's deployment and management layer.          | To create, update and manage Azure resources.              | Deploy a VM using an ARM template.       |
| Azure Portal                 | Web-based graphical management interface.         | To manage Azure without command-line knowledge.            | Create and inspect a resource group.     |
| Azure CLI                    | Command-line tool for Azure.                      | To automate Azure management.                              | Create resources using commands.         |
| Azure PowerShell             | PowerShell modules for Azure management.          | To automate administration tasks.                          | Manage Azure resources with scripts.     |
| Cloud Shell                  | Browser-accessible command-line environment.      | To run Azure CLI or PowerShell without local installation. | Execute Azure commands in the portal.    |
| Control Plane                | Manages cloud resources and their configuration.  | To provision and manage infrastructure.                    | Create or resize an Azure VM.            |
| Data Plane                   | Accesses and operates the actual resource's data. | To use the service itself.                                 | Read or write data in a storage account. |

## **Day 8: Azure Compute Services**

| Topic                     | What is it?                                       | Why is it used?                            | How is it used?                        |
| ------------------------- | ------------------------------------------------- | ------------------------------------------ | -------------------------------------- |
| Azure Virtual Machine     | A virtual computer hosted in Azure.               | To run operating systems and applications. | Host Windows Server or Ubuntu.         |
| Container                 | A packaged application with its dependencies.     | To run applications consistently.          | Run an application using Docker.       |
| Azure Container Instances | A managed service for running containers.         | To run containers without managing VMs.    | Start a containerized application.     |
| Azure Functions           | Serverless compute service for event-driven code. | To execute code without managing servers.  | Run code when a file is uploaded.      |
| VM Scale Sets             | Manage groups of similar VMs.                     | To scale and manage VM instances.          | Add instances during increased demand. |

## **Day 9: Azure VM and Application Hosting**

| Topic        | What is it?                                            | Why is it used?                               | How is it used?                     |
| ------------ | ------------------------------------------------------ | --------------------------------------------- | ----------------------------------- |
| VM Image     | A template used to create a VM.                        | To deploy an operating system consistently.   | Create an Ubuntu VM from an image.  |
| VM Size      | Defines allocated compute capacity.                    | To select appropriate CPU and memory.         | Choose a VM size based on workload. |
| Managed Disk | Azure-managed persistent storage for VMs.              | To store OS and application data.             | Attach a data disk to a VM.         |
| Public IP    | An internet-routable IP assigned to an Azure resource. | To enable public connectivity where required. | Expose a public web endpoint.       |
| RDP          | Remote Desktop Protocol.                               | To access Windows machines remotely.          | Connect to a Windows Server VM.     |
| SSH          | Secure Shell.                                          | To access Linux servers remotely.             | Connect to Ubuntu using SSH.        |

## **Day 10: Azure Virtual Networking**

| Topic                  | What is it?                            | Why is it used?                         | How is it used?                                    |
| ---------------------- | -------------------------------------- | --------------------------------------- | -------------------------------------------------- |
| Virtual Network (VNet) | A logically isolated network in Azure. | To connect Azure resources privately.   | Create a VNet for application servers.             |
| Subnet                 | A smaller network inside a VNet.       | To separate workloads.                  | Create frontend and backend subnets.               |
| NSG                    | Network Security Group.                | To control network traffic.             | Allow TCP port 80 to a web subnet.                 |
| VNet Peering           | Connects two Azure VNets privately.    | To enable communication between VNets.  | Connect application and database VNets.            |
| Private IP             | An internal IP address.                | To communicate within private networks. | Application server connects to database privately. |
| Public IP              | An internet-facing IP address.         | To provide public connectivity.         | Customers access a public website.                 |

Example network design:

```plaintext
VNet: 10.10.0.0/16

Frontend: 10.10.1.0/24
Backend:  10.10.2.0/24
```

## **Day 11: VPN, Endpoints and Connectivity**

| Topic             | What is it?                                                                  | Why is it used?                               | How is it used?                                                           |
| ----------------- | ---------------------------------------------------------------------------- | --------------------------------------------- | ------------------------------------------------------------------------- |
| VPN               | Encrypted connection over another network.                                   | To securely connect remote networks or users. | Employee connects to office through VPN.                                  |
| Point-to-Site VPN | Connects an individual device to an Azure VNet.                              | Remote employee access.                       | Laptop connects securely to Azure.                                        |
| Site-to-Site VPN  | Connects an on-premises network to an Azure VNet.                            | Hybrid network connectivity.                  | Office network communicates with Azure.                                   |
| ExpressRoute      | Private connectivity between an organization's network and Microsoft cloud.  | For private, predictable connectivity.        | Connect a company's data center to Azure through a connectivity provider. |
| Public Endpoint   | Accesses a service through its public network endpoint.                      | Public or internet-based service access.      | Public website accesses a service endpoint.                               |
| Private Endpoint  | Provides private IP connectivity to supported Azure services through a VNet. | Reduce exposure to public networks.           | Access Azure Storage privately.                                           |

# **Part 2 — Cloud Service Models and Benefits**

## **Day 12–14: IaaS, PaaS and SaaS**

| Topic | What is it?                  | Why is it used?                                            | How is it used?                         |
| ----- | ---------------------------- | ---------------------------------------------------------- | --------------------------------------- |
| IaaS  | Infrastructure as a Service. | To rent computing infrastructure with OS-level control.    | Azure VM running Windows Server.        |
| PaaS  | Platform as a Service.       | To deploy applications without managing the underlying OS. | Host a Python app on Azure App Service. |
| SaaS  | Software as a Service.       | To use ready-made software.                                | Use Microsoft 365, Gmail or Teams.      |

### **Shared responsibility model**

| Responsibility            | IaaS     | PaaS     | SaaS     |
| ------------------------- | -------- | -------- | -------- |
| Physical infrastructure   | Provider | Provider | Provider |
| Virtualization            | Provider | Provider | Provider |
| Operating system          | Customer | Provider | Provider |
| Application               | Customer | Customer | Provider |
| Data and access decisions | Customer | Customer | Customer |

**Remember:**

- IaaS = Manage infrastructure and OS.
- PaaS = Manage application and data.
- SaaS = Use ready-made software.

## **Day 15: Cloud Deployment Models**

| Topic         | What is it?                                                       | Why is it used?                                          | How is it used?                               |
| ------------- | ----------------------------------------------------------------- | -------------------------------------------------------- | --------------------------------------------- |
| Public Cloud  | Cloud infrastructure offered by a provider to multiple customers. | To access cloud services without owning the data center. | Use Azure or AWS.                             |
| Private Cloud | Cloud environment dedicated to one organization.                  | To maintain greater organizational control.              | A bank operates its private cloud.            |
| Hybrid Cloud  | Combines on-premises/private infrastructure with public cloud.    | To integrate existing systems with cloud services.       | On-premises AD connects with Azure workloads. |

# **Part 3 — Cloud Computing Benefits**

## **Day 16: Cloud Benefits**

| Topic              | What is it?                                              | Why is it used?                                   | How is it used?                               |
| ------------------ | -------------------------------------------------------- | ------------------------------------------------- | --------------------------------------------- |
| High Availability  | Designing services to minimize downtime.                 | To keep applications accessible.                  | Multiple servers with load balancing.         |
| Scalability        | Ability to adjust capacity for workload changes.         | To handle increased or decreased workloads.       | Upgrade a VM from 2 to 8 vCPUs.               |
| Vertical Scaling   | Increasing existing server capacity.                     | To improve the capacity of one instance.          | Increase VM RAM and CPU.                      |
| Horizontal Scaling | Adding or removing instances.                            | To distribute workloads.                          | Add more web servers.                         |
| Elasticity         | Dynamically adjusting resources with demand.             | To avoid unnecessary resources during low demand. | Automatically add and remove VM instances.    |
| Reliability        | Dependable operation and recovery from failures.         | To maintain correct and consistent service.       | Backups and recovery mechanisms.              |
| Fault Tolerance    | Continuing operation despite certain component failures. | To reduce the impact of failures.                 | Redundant infrastructure.                     |
| Predictability     | Estimating performance and costs.                        | To plan capacity and budgets.                     | Azure Pricing Calculator and cost monitoring. |
| Security           | Protecting systems, applications and data.               | To prevent unauthorized access and threats.       | Entra ID, encryption and Defender for Cloud.  |
| Governance         | Applying organizational rules and controls.              | To maintain compliance and control.               | Azure Policy and resource locks.              |
| Manageability      | Managing, monitoring and automating resources.           | To simplify administration.                       | Azure Portal, CLI and Azure Monitor.          |

# **Important commands — Practical revision**

These are useful commands from your networking and server labs.

| Command                                      | What does it do?                             |
| -------------------------------------------- | -------------------------------------------- |
| `ipconfig`                                   | Shows Windows IP configuration.              |
| `ipconfig /all`                              | Shows detailed network information.          |
| `ping 8.8.8.8`                               | Tests IP connectivity.                       |
| `nslookup microsoft.com`                     | Tests DNS resolution.                        |
| `tracert microsoft.com`                      | Shows the route toward a destination.        |
| `Test-NetConnection microsoft.com -Port 443` | Tests connectivity to TCP port 443.          |
| `hostname`                                   | Displays computer name.                      |
| `systeminfo`                                 | Displays Windows system information.         |
| `Get-Service`                                | Lists Windows services using PowerShell.     |
| `lscpu`                                      | Displays Linux CPU information.              |
| `free -h`                                    | Displays Linux memory usage.                 |
| `df -h`                                      | Displays Linux disk usage.                   |
| `ip addr`                                    | Displays Linux network interfaces.           |
| `systemctl status apache2`                   | Checks Apache service status.                |
| `top`                                        | Monitors Linux processes and resource usage. |

# **Important ports — Interview revision**

| Port  | Protocol | Used for         |
| ----- | -------- | ---------------- |
| 20/21 | TCP      | FTP data/control |
| 22    | TCP      | SSH              |
| 23    | TCP      | Telnet           |
| 25    | TCP      | SMTP             |
| 53    | TCP/UDP  | DNS              |
| 67/68 | UDP      | DHCP             |
| 80    | TCP      | HTTP             |
| 110   | TCP      | POP3             |
| 123   | UDP      | NTP              |
| 143   | TCP      | IMAP             |
| 389   | TCP/UDP  | LDAP             |
| 443   | TCP      | HTTPS            |
| 445   | TCP      | SMB              |
| 3389  | TCP/UDP  | RDP              |
| 587   | TCP      | SMTP submission  |
| 636   | TCP      | LDAPS            |

# **Final quick revision — Test yourself**

## **AZ-900 revision test**

15 questions

0/15 answered

**1. Which service automatically assigns IP addresses?**

DNS

DHCP

HTTP



**2. What translates domain names into IP addresses?**

DNS

DHCP

FTP



**3. Which Azure service provides a virtual computer?**

Azure VM

Azure DNS

Azure Policy



**4. Which model provides a ready-to-use application?**

IaaS

PaaS

SaaS



**5. Which model allows you to manage the guest OS?**

IaaS

PaaS

SaaS



**6. Which service provides a managed application hosting platform?**

Azure VM

Azure App Service

Azure DNS



**7. What is a VNet?**

Azure virtual network

A storage disk

An email application



**8. What does an NSG control?**

Network traffic

Employee salaries

Disk capacity



**9. What does elasticity mean?**

Dynamically adjusting resources with demand

Only increasing disk space

Creating user accounts



**10. Which service helps enforce Azure resource rules?**

Azure Policy

Outlook

Hyper-V



**11. Which cloud model combines on-premises and public cloud?**

Private

Hybrid

Public



**12. Which protocol is used for secure remote Linux administration?**

SSH

FTP

SMTP



**13. What is vertical scaling?**

Adding more servers

Increasing an existing server's capacity

Deleting a VM



**14. What is a private endpoint used for?**

Private connectivity to a supported Azure service

Creating an email account

Increasing CPU



**15. What is the Azure Resource Manager hierarchy?**

Subscription → Resource → Management Group → Resource Group

Management Group → Subscription → Resource Group → Resource

Resource Group → Management Group → Subscription → Resource



Submit test

## **How to use these notes**

My suggestion is to revise in this order:

1. Read one day's topics.
2. Explain each topic aloud using the three questions: What, Why and How.
3. Practise the relevant command or lab.
4. Try to explain the topic as if you are teaching a junior IT engineer.
5. Take the revision test.

**Your main goal:** Don't just memorize Azure definitions. Be able to explain how the concept connects to your Windows Server, Ubuntu, Hyper-V, networking and IT Support experience.

You can use this as your AZ-900 Days 1–16 revision sheet.&#x20;