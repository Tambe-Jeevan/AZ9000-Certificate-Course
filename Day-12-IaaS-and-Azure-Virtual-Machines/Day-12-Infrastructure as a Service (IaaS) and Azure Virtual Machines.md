AZ-900 — Day 12: Azure Network Security and Connectivity Troubleshooting

Practical-focused lesson
 Beginner to intermediate

Today we'll build on Day 10 (Virtual Networking) and Day 11 (DNS, VPN and endpoints).

Today's goal: Understand how network traffic is protected in Azure, how to control which systems can communicate, and how to troubleshoot connectivity problems using practical exercises on your own Hyper-V lab.

You do not need an Azure account for the local exercises. We'll distinguish between what you can practise on your laptop and what you can only configure in Azure.

One correction before we start: I checked the AZ-900 learning roadmap available in your saved study material. It lists Day 12 as IaaS (Infrastructure as a Service), not network security. So we'll follow that sequence today. We'll cover network security in the appropriate later lesson.
Day 12 — IaaS: Infrastructure as a Service
Today's practical topic
Main objective: Understand what IaaS means, how Azure Virtual Machines work, how a cloud VM is created, and how your existing Hyper-V VMs compare with Azure VMs.

Today's learning structure:
Activity	Time
Concepts from zero	40 min
Real-world scenarios	20 min
Hands-on Hyper-V lab	45 min
Revision and quiz	15 min


Part 1 — What is IaaS?
Let's start with a simple question.

Imagine you want to start a small IT company. You need:
- One Windows Server
- One Ubuntu Linux server
- Storage
- Network connectivity
- A firewall
- An application running on a server
How can you get these resources?

There are two approaches.

Option A: Buy your own physical infrastructure

You purchase physical servers, CPU, RAM, SSDs, networking equipment, UPS, racks and cooling systems.

You install Windows Server or Ubuntu and configure everything yourself.

This is called an on-premises infrastructure.

Option B: Rent infrastructure from a cloud provider
<img width="1536" height="1024" alt="1" src="https://github.com/user-attachments/assets/39818e5b-347a-4ed3-8a83-487ef95fce43" />


Instead of purchasing physical servers, you rent virtual machines, storage and networking from Microsoft Azure.

You configure the operating system, applications, users and other settings.

This is called IaaS.
IaaS — Infrastructure as a Service








scalingo.com


Simple definition:

IaaS is a cloud computing model where a cloud provider supplies computing infrastructure such as virtual machines, storage and networking over the internet.

Understand the word Infrastructure
Infrastructure means the basic technology resources required to run IT systems.

For example:
Infrastructure component	Purpose
Compute	CPU and RAM to run applications
Storage	Store files, operating systems and databases
Networking	Connect computers and servers
Virtual machines	Run Windows or Linux operating systems
Network security	Control and protect network traffic

In IaaS, the cloud provider supplies the underlying infrastructure. You configure and manage many of the resources running on it.
Part 2 — What does Azure provide in IaaS?
Let's say a company wants a Windows Server for its internal application.

In Azure, it can create an Azure Virtual Machine.

<img width="1115" height="700" alt="2" src="https://github.com/user-attachments/assets/3e2336c9-4a72-4f68-b5fb-3e8c45f51f41" />

learn.microsoft.com


An Azure VM has several important components.
Component	Meaning
VM size	Determines CPU and RAM capacity
Operating system	Windows Server or Linux
OS disk	Stores the operating system
Data disk	Additional storage for application data
Network interface (NIC)	Connects the VM to a network
Private IP	Communication inside a private network
Public IP	Internet-facing connectivity, when configured
NSG	Filters network traffic

Let's understand these one by one.
1. VM size
A VM needs CPU and RAM.

For example, imagine a cloud VM with:
- 2 vCPUs
- 8 GB RAM
- 128 GB OS disk
This is its virtual hardware configuration.

In your Hyper-V environment, you configure virtual processors and memory through VM Settings.

In Azure, you select a VM size when creating the VM.

Remember: A larger VM size generally provides more computing capacity and can cost more.
2. Operating system
The operating system runs inside the VM.

Examples:
- Windows Server 2022
- Windows Server 2025
- Ubuntu Server
- Red Hat Enterprise Linux
This is similar to your existing LAB-DC01 and UBUNTU-SRV01 machines.
3. OS disk and data disk
Imagine you create a Windows Server VM.

Its OS disk contains:
- Windows Server operating system
- System files
- Installed applications
- Configuration files
You can attach another disk for application data.

For example:
Azure Virtual Machine
       |
       +---- OS Disk (C:)
       |       Windows Server
       |
       +---- Data Disk (D:)
               Employee Documents
               Application Data


In Hyper-V, the virtual hard disk is commonly stored as a .vhdx file.

Azure managed disks are cloud storage resources managed through Azure.
4. Network interface
A VM needs a network connection to communicate with other systems.

In Azure, its network interface connects the VM to an Azure Virtual Network.

For example:
Azure Virtual Network
       |
       +---- Subnet: 10.10.1.0/24
                  |
                  +---- VM01
                         Private IP: 10.10.1.4


The address is an illustrative example.
5. Public IP and private IP
A private IP is used for communication within private networks.

A public IP allows communication with the VM from outside its private network when the appropriate routing and security rules permit it.

A public IP does not automatically make every port accessible. Network security rules and the VM's own firewall still matter.

Part 3 — Who manages what in IaaS?
This is an important AZ-900 concept.

Suppose you create a Windows Server VM in Azure.

Who manages the physical server? Who manages Windows Server? Who installs the applications?

In IaaS, the responsibilities are shared.



datadoghq.com


Responsibility	Microsoft Azure	Customer
Physical data center	Microsoft	
Physical servers	Microsoft	
Physical networking	Microsoft	
Virtualization infrastructure	Microsoft	
Operating system configuration		Customer
OS updates and patches		Customer
Application installation		Customer
Application configuration		Customer
Data and access management		Customer

The important distinction:

Microsoft manages the underlying cloud infrastructure. You manage the guest operating system and what you run on it.

There are additional shared security responsibilities, so this table is a simplified learning example.
Part 4 — Your Hyper-V VM versus Azure VM
This is where your practical learning becomes valuable.



eltima.com


You already have two virtual machines:
- UBUNTU-SRV01
- LAB-DC01
Let's compare them with Azure.
Your Hyper-V lab	Azure equivalent
Hyper-V Manager	Azure Portal
New Virtual Machine wizard	Create Azure VM
Virtual CPU	Azure vCPU
Startup RAM	Azure VM memory
VHDX file	Azure Managed Disk
Hyper-V Virtual Switch	Azure Virtual Network
VM Network Adapter	Azure Network Interface
VM Checkpoint	Not a direct equivalent to Azure Backup
Connect to VM	RDP / SSH

Notice that the fundamental concepts are very similar.

But Azure offers more than your local Hyper-V because it provides access to Microsoft's large-scale global infrastructure and cloud-managed services.

Part 5 — Hands-on Lab: Understand your existing VMs
No Azure account or payment required
Today, don't create another VM. First understand the two you already have.
Lab 1: Inspect your Windows Server VM
Open Hyper-V Manager.
1. Right-click LAB-DC01.
2. Select Settings.
3. Inspect the following settings.
![Uploading 5.jpg…]()

guru-solutions.net


Setting	What you need to understand
Memory	How much RAM is assigned?
Processor	How many virtual processors?
SCSI Controller	What devices are connected?
Hard Drive	Where is the virtual disk stored?
Network Adapter	Which virtual switch is connected?
Firmware	Boot configuration

Write down the actual values. Don't change anything yet.
Lab 2: Inspect your Ubuntu VM
Repeat the same process for UBUNTU-SRV01.

Compare its CPU, memory, disk and network settings with LAB-DC01.

Ask yourself:
- Why does Ubuntu need RAM?
- Why does it have a virtual disk?
- How does it communicate with Windows Server?
- What happens if I increase its RAM?
- What happens if I disconnect its network adapter?
These are the kinds of questions a system administrator should understand.
Lab 3: Understand your virtual disk
In Hyper-V Manager:
1. Select your VM.
2. Open Settings.
3. Select its virtual hard drive.
4. Check its location.
5. Note the file extension, usually .vhdx.
You can also inspect it using PowerShell.

Open PowerShell as Administrator:
Get-VM

Get-VM -Name "LAB-DC01" |
Format-List Name, State, Generation, MemoryAssigned, ProcessorCount

Get-VMHardDiskDrive -VMName "LAB-DC01"

Get-VMNetworkAdapter -VMName "LAB-DC01"


Run the same commands for Ubuntu by replacing the VM name.

What are we learning?

We're learning how to inspect a virtual computer's resources programmatically, rather than depending only on the graphical interface.

This is useful in real IT administration.
Lab 4: Understand the Azure VM creation process without deploying anything



dev.to


Imagine you are creating an Azure VM.

These are the configuration decisions you would make:
Azure setting	Example
Subscription	Your Azure subscription
Resource group	AZ900-Day12-RG
VM name	AZ900-VM01
Region	Central India
Image	Windows Server
Size	2 vCPU, 8 GB RAM (illustrative)
Authentication	SSH key or password, depending on OS and configuration
OS disk	Managed disk
Virtual network	AZ900-VNet01
Subnet	10.10.1.0/24
Public IP	Optional, depending on access requirement
NSG	Controls permitted network traffic

You don't have to create these resources today. We are learning the decisions behind VM provisioning.

Important: Azure resource deployment can incur charges. Do not deploy a VM just to complete today's lesson.

Part 6 — Real-world troubleshooting scenarios
Imagine your company has an Azure Windows Server VM, but employees cannot connect.

How would you troubleshoot it?
Scenario 1: RDP is not connecting
RDP normally uses TCP port 3389.

Possible checks:
1. Is the VM running?
2. Is the VM's network interface connected?
3. Is the correct IP address being used?
4. Does the NSG allow the required inbound traffic?
5. Does Windows Firewall allow RDP?
6. Is the Remote Desktop service running?
7. Are the credentials correct?
A blocked network rule, incorrect address, stopped service or authentication problem could each cause a connection failure.
Scenario 2: Ubuntu SSH is not connecting
SSH normally uses TCP port 22.

On Ubuntu, you can inspect the SSH service:
sudo systemctl status ssh


Check whether the SSH service is listening:
sudo ss -tlnp | grep :22


From another Linux system, test the connection:
ssh username@192.168.50.20


Replace the IP with your actual Ubuntu VM address.
Scenario 3: VM has no internet access
Check:
- IP address
- Subnet mask or prefix
- Default gateway
- DNS server
- Routing
- Firewall rules
- Virtual switch configuration
Useful Windows commands:
ipconfig /all

ping 127.0.0.1

ping <your-default-gateway>

nslookup microsoft.com

Test-NetConnection microsoft.com -Port 443


A successful DNS lookup doesn't prove that the website is reachable. Each test checks a different part of the connection.

Part 7 — IaaS versus PaaS versus SaaS preview
We'll study PaaS and SaaS in more detail in upcoming lessons. For now, understand the basic difference.
IaaS
More customer management
Example: Azure Virtual Machines

You manage the OS, applications and data. Microsoft manages the physical infrastructure and virtualization layer.


PaaS
Less infrastructure management
Example: Azure App Service

You deploy and manage your application and data. The cloud provider manages more of the platform and underlying infrastructure.


SaaS
Ready-to-use software
Examples: Microsoft 365, Gmail

You use the software. The provider manages the application and underlying infrastructure.


Think about it this way:
- IaaS: Rent a computer.
- PaaS: Rent an application platform.
- SaaS: Use ready-made software.

Part 8 — AZ-900 exam revision
Remember these points:
1. Azure Virtual Machines are an example of IaaS.
2. IaaS provides computing, storage and networking infrastructure.
3. The customer manages the guest operating system in IaaS.
4. The cloud provider manages physical infrastructure.
5. VM size determines available compute capacity.
6. Managed disks provide storage for Azure VMs.
7. Network interfaces connect VMs to virtual networks.
8. RDP is commonly used for Windows remote access.
9. SSH is commonly used for Linux remote access.
10. Azure VMs can run Windows or Linux.

Part 9 — Interview questions
Try answering these without looking at the explanations.
1. What is IaaS?
2. What is the difference between a physical server and a virtual machine?
3. Is Azure VM an IaaS, PaaS or SaaS service?
4. What is the difference between an OS disk and a data disk?
5. What is a VM size?
6. Who manages the operating system in Azure IaaS?
7. What is the purpose of a network interface?
8. What is the difference between a public IP and a private IP?
9. Why would a company choose Azure VM instead of purchasing a physical server?
10. What are the first things you would check if RDP is not connecting to an Azure VM?

Part 10 — Day 12 quiz
Your Day 12 test
0 / 8 answered

Q1. Which Azure service is an example of IaaS?

Azure Virtual Machines

Microsoft 365

Gmail

Azure App Service



Q2. Who manages the physical servers in Azure?

Customer

Microsoft

Application developer

End user



Q3. Who normally manages the guest OS updates in an IaaS VM?

Microsoft only

Customer

Internet provider

No one



Q4. What is a VHDX in your Hyper-V lab?

A network protocol

A virtual hard disk file

A firewall rule

A DNS record



Q5. Which port is commonly used by RDP?

22

53

3389

443



Q6. Which port is commonly used by SSH?

22

80

3389

25



Q7. What does an Azure VM size determine?

Only its hostname

Compute capacity such as vCPU and memory

Its domain name

The user's password



Q8. Which is an example of SaaS?

Hyper-V

Azure VM

Microsoft 365

Virtual network


Submit answers

Part 11 — GitHub and LinkedIn documentation
Your repository: AZ900-Certificate-Course

Create today's folder:
Folder name

Day-12-IaaS-and-Azure-Virtual-Machines/

README title

Day 12 – Infrastructure as a Service (IaaS) and Azure Virtual Machines

Practical lab folder

Practical-Lab/

Suggested evidence files
Day-12-IaaS-and-Azure-Virtual-Machines/
│
├── README.md
├── Notes/
│   ├── IaaS-Concepts.md
│   ├── HyperV-vs-Azure-VM.md
│   └── Shared-Responsibility.md
│
├── Practical-Lab/
│   ├── HyperV-VM-Inspection.md
│   └── VM-Inspection-Commands.ps1
│
└── Screenshots/
    ├── 01-HyperV-Manager.png
    ├── 02-Windows-Server-VM-Settings.png
    ├── 03-Ubuntu-VM-Settings.png
    ├── 04-Virtual-Disk-Details.png
    └── 05-PowerShell-VM-Inspection.png


 Copy folder structure
LinkedIn headline:
Day 12 | AZ-900: Understanding Infrastructure as a Service (IaaS) and Azure Virtual Machines

Today I explored how IaaS works, how Azure Virtual Machines are structured, and how cloud infrastructure compares with local Hyper-V virtualization.

Hands-on learning:
- Inspected Windows Server and Ubuntu VMs.
- Explored virtual CPU, memory, storage and network adapters.
- Compared Hyper-V virtual machines with Azure VMs.
- Practised PowerShell commands for VM inspection.
- Learned the shared responsibility model.
Learning by understanding, practising and troubleshooting.

#AZ900 #MicrosoftAzure #CloudComputing #IaaS #Virtualization #HyperV #ITInfrastructure




Short social headline: Day 12: IaaS & Azure Virtual Machines — Learning Cloud Infrastructure Practically.
Day 12 completion checklist
Progress
0/9



[ ] I understand what IaaS means.
[ ] I can explain how Azure VMs work.
[ ] I inspected LAB-DC01 settings.
[ ] I inspected UBUNTU-SRV01 settings.
[ ] I checked virtual CPU, RAM and disks.
[ ] I ran the PowerShell inspection commands.
[ ] I understand Azure VM versus Hyper-V VM.
[ ] I completed the quiz.
[ ] I documented my practical work on GitHub.

Your practical task before moving to Day 13: Open Hyper-V Manager and inspect both VMs. Share screenshots of the LAB-DC01 and UBUNTU-SRV01 Settings windows, especially Memory, Processor, Hard Drive and Network Adapter. I'll help you understand what each configuration means and whether anything needs adjustment.

The key lesson today: Azure VM is not a completely different concept from your Hyper-V VM. You are learning the same underlying virtualization principles, but Azure provides them as a cloud service.
