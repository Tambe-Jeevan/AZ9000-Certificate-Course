AZ-900 — Day 14: SaaS (Software as a Service)

Practical-focused lesson
 Beginner to intermediate

Today we're following your original 60-day AZ-900 roadmap: Day 14 — SaaS, with Microsoft 365, Gmail and Microsoft Teams as examples.

So far, you've learned:
- Day 12: IaaS — rent infrastructure such as virtual machines.
- Day 13: PaaS — use a managed platform to host applications.
- Day 14: SaaS — use ready-made software over the internet.
Today's goal is to understand how SaaS works, what the cloud provider manages, what the customer is still responsible for, and how to identify SaaS in real-world IT environments.

You don't need an Azure, AWS or paid cloud account for today's practical exercises.
1. What is SaaS?
Let's start with something you probably use every day.

Imagine you want to send an email.

You open Gmail in your browser, sign in, write an email and click Send.

Did you:
- Purchase a physical server?
- Install Linux or Windows Server?
- Install an email server?
- Configure SMTP and IMAP?
- Maintain the email server?
- Install software updates on the provider's servers?
No. You simply opened Gmail and used it.

That is the basic idea of SaaS.
SaaS — Software as a Service
Definition

SaaS is a cloud computing model in which a provider delivers ready-to-use software over the internet. Customers access the application without having to manage the underlying servers, operating systems or application infrastructure.

Examples:
- Microsoft 365
- Gmail
- Microsoft Teams
- Google Drive
- Salesforce
Simple meaning: You use the software. The provider operates and maintains the service.
2. Why do companies use SaaS?
Imagine a company with 500 employees.

Every employee needs:
- Email
- Calendar
- Online meetings
- Document creation
- File storage
- Team collaboration
If the company built and hosted every application itself, it would need to maintain servers, applications, storage, updates and availability.

Instead, it can subscribe to a SaaS solution such as Microsoft 365.

Employees access the applications through a browser or installed application.

The organization can focus on using the applications and managing its users rather than operating all the underlying infrastructure.
Real-world example: A new employee joins your company
Suppose a new employee, Rahul, joins the IT department.

The company provides:
1. A user account.
2. Access to Outlook.
3. Access to Microsoft Teams.
4. OneDrive storage.
5. Permission to use SharePoint.
Rahul opens Outlook and sends an email.

The company does not need to build its own email server just to provide this functionality.

That's SaaS in action.
3. How does SaaS actually work?
Let's understand what happens when you open Gmail.
SaaS request flow
Your laptop

You open a web browser

Internet

Your request travels to the service

Provider's cloud infrastructure

Application, servers, storage, databases and networking

Email application

You read, write and send emails


Let's break this down.

Step 1 — Client device

Your laptop, mobile or desktop computer is the client.

Step 2 — Internet connection

Your device connects to the SaaS provider's service.

Step 3 — Provider infrastructure

The provider runs the application on its infrastructure. This includes computing, storage, networking and the software itself.

Step 4 — Application access

You interact with the application through a browser or installed client.

Step 5 — Data storage

Your emails, documents and other data are stored and processed by the service according to its design and configuration.

Important: SaaS does not mean the application runs entirely inside your laptop. Much of the service is operated in the provider's environment.
4. SaaS examples you should recognize
Microsoft Outlook

Email, calendars, contacts and scheduling.

Open Outlook on the web


Microsoft Teams

Chat, meetings, calls and collaboration.

Open Microsoft Teams




Microsoft OneDrive

Store, synchronize and share files.

Open OneDrive


Gmail

Email service accessible through a browser or app.

Open Gmail




Google Drive

Cloud file storage and sharing.

Open Google Drive



A small distinction: Microsoft 365 is a collection of services, not just one application. It includes different SaaS offerings, depending on the subscription and configuration.
5. What does the SaaS provider manage?
This is an important AZ-900 concept.

Imagine your company uses Microsoft 365.

Who manages the physical servers? Who maintains the application? Who controls employee access?

Let's compare responsibilities.
Responsibility	SaaS provider	Customer
Physical data center	Provider	
Physical servers	Provider	
Networking infrastructure	Provider	
Virtualization	Provider	
Operating system	Provider	
Application platform and software	Provider	
User accounts and access configuration		Customer
Data and sharing decisions		Customer
Device security		Customer
Appropriate use of the service		Customer
This is a simplified view; exact responsibilities depend on the SaaS product and its settings.

Very important: Even when the provider manages the application, the customer is still responsible for managing its users, access, data and security configuration.

For example, if an employee leaves your company, the IT team must ensure that their account and access are handled correctly.

The SaaS provider does not automatically know every employment decision your organization makes.
6. SaaS vs IaaS vs PaaS — understand all three together
Now let's compare all three models.
IaaS — Infrastructure as a Service
oreilly.com


Example: Azure Virtual Machines.

You rent a virtual computer. You manage its operating system, applications and data.

PaaS — Platform as a Service
emergentsoftware.net


Example: Azure App Service.

You deploy your application to a managed platform. The provider manages the OS and hosting platform.

SaaS — Software as a Service
scalingo.com


Example: Microsoft 365 and Gmail.

You use ready-made software. The provider manages the application and underlying infrastructure.


Responsibility comparison
Layer	IaaS	PaaS	SaaS
Data and access	You	You	You
Application	You	You	Provider
Runtime/platform	You	Provider	Provider
Operating system	You	Provider	Provider
Virtualization	Provider	Provider	Provider
Physical infrastructure	Provider	Provider	Provider
This table is a simplified study model. In every cloud model, security and responsibility are shared in some form.

Exam shortcut:
- IaaS = You manage the OS.
- PaaS = You manage your application.
- SaaS = You use the software.
7. Real-world IT Support scenario
Let's connect SaaS with your IT Service Desk work.

Imagine an employee reports:
"I cannot access Outlook. It is asking me to sign in again."

As an IT Support Engineer, what would you check?
1. Is the internet working?
2. Can the employee access other websites?
3. Is the correct account being used?
4. Is the account enabled?
5. Is the password expired or incorrect?
6. Is MFA causing a sign-in issue?
7. Does the user have the required license?
8. Is there a service outage?
9. Is the issue limited to Outlook desktop or does Outlook on the web also fail?
Notice something important.

You are troubleshooting the SaaS application and the user's access. You do not normally troubleshoot Microsoft's physical email servers.

That is one of the major differences between traditional on-premises IT support and SaaS-based IT support.
8. Hands-on practical lab — Experience SaaS yourself
No Azure account required
For this lab, we'll use browser-based software rather than installing a server.

Use a personal account or an account you are authorized to use. Do not upload company documents, customer information or confidential work data.
Lab A — Explore Outlook on the web
mailmeteor.com


1. Open Outlook on the web.
2. Sign in if you have access.
3. Look at the inbox, calendar, contacts and settings.
4. Open a test email or draft a message to an account you control.
5. Notice that you didn't install or configure an email server.
Answer these questions:
- Where do you access Outlook?
- Do you manage the physical server?
- Do you install Microsoft Exchange Server on your laptop?
- Who maintains the service?
If you don't have an account, you can simply inspect the public sign-in page. Do not create a paid subscription just for this exercise.
Lab B — Explore cloud file storage
guidingtech.com


1. Open OneDrive.
2. Sign in with an account you control, if available.
3. Create a folder named AZ900-Day14-Practical.
4. Create or upload a harmless test text file.
5. Open the file from the browser.
6. Look at the sharing options, but don't share it publicly.
What did you learn?
- The file is accessible through a cloud service.
- You don't manage the provider's storage hardware.
- You decide how your file is shared.
- Your account and permissions affect access.
Lab C — Explore Microsoft Teams
design-sites.botubot.ru


Open Microsoft Teams.

Explore the sign-in page or application if you have access.

Identify:
- Chat
- Meetings
- Teams/channels
- File collaboration
- User profile and settings
Again, you do not need a paid plan to understand the SaaS concept.
Lab D — Compare SaaS with your local Hyper-V environment
This is the most important comparison for your understanding.
Your local lab	SaaS example
You start LAB-DC01	Provider operates its application infrastructure
You configure Windows Server	Provider maintains the SaaS application environment
You manage the server OS	You don't manage the SaaS provider's OS
You create local users in AD	You manage users and access through the SaaS service's identity controls
You maintain your server	Provider maintains the service
Think about this: When you log in to Outlook, you are not logging in to a Windows Server VM that you personally manage. You are accessing a provider-operated application.
9. Common misconceptions
Misconception	Correct understanding
SaaS means software installed on my laptop	SaaS is delivered as a service; a browser or client app can be used to access it
SaaS means no internet is required	Most SaaS services require connectivity for their cloud features
SaaS means the customer has no responsibility	Customers still manage data, users, access and appropriate security settings
SaaS always means free	Many SaaS services are subscription-based or have paid plans
SaaS and PaaS are the same	PaaS provides a platform; SaaS provides ready-to-use software
Microsoft 365 is IaaS	Microsoft 365 is an example of SaaS
10. Real-world scenario exercise
Imagine a company has 100 employees and needs the following services:
Requirement	Possible solution
Employee email	Microsoft 365 / Outlook
Video meetings	Microsoft Teams
Online document editing	Microsoft 365
Cloud file storage	OneDrive / SharePoint
Customer management	Salesforce
These are SaaS examples.

Now imagine the same company wants to host its own custom-built Python application.
- If it rents a VM and manages Linux, that's IaaS.
- If it deploys the application to Azure App Service, that's PaaS.
- If employees use a ready-made hosted CRM application, that's SaaS.
You should now be able to identify the service model from the business requirement.
11. AZ-900 exam revision
Today's key points:
1. SaaS stands for Software as a Service.
2. SaaS delivers ready-to-use applications over the internet.
3. Microsoft 365 is an example of SaaS.
4. Gmail is an example of SaaS.
5. Microsoft Teams is an example of SaaS.
6. The provider manages the application and underlying infrastructure.
7. The customer manages its users, data and access configuration.
8. SaaS reduces the need to maintain application infrastructure.
9. SaaS can be accessed through a browser or application client.
10. SaaS does not remove all customer security responsibilities.
Interview questions
Try to explain these in your own words:
1. What is SaaS?
2. Give five examples of SaaS applications.
3. What is the difference between SaaS and PaaS?
4. Why do companies use Microsoft 365?
5. Who manages the operating system in SaaS?
6. Does a SaaS customer still need to manage users?
7. What is the difference between local file storage and cloud file storage?
8. What would you check if an employee cannot sign in to Outlook?
9. Is Gmail SaaS? Explain why.
10. What are the advantages and limitations of SaaS?
12. Day 14 interactive quiz
Day 14 knowledge test
0/10 answered

Q1. What does SaaS stand for?
Software as a Service
Storage as a Service
Server as a Service
Security as a Service


Q2. Which is an example of SaaS?
Hyper-V
Microsoft 365
Windows Server ISO
Physical switch


Q3. Who normally manages the underlying OS in SaaS?
Customer
End user
Cloud provider
Internet provider


Q4. What does the customer still need to manage?
Physical server cooling
User access and data
Provider's hypervisor
Provider's data center


Q5. Which is an example of SaaS email?
Gmail
Hyper-V Manager
Windows Server DNS
PowerShell


Q6. Which cloud model lets you deploy your own application to a managed hosting platform?
IaaS
PaaS
SaaS
On-premises only


Q7. In which model do you manage the guest operating system?
IaaS
PaaS
SaaS
All three equally


Q8. An employee cannot sign in to Outlook. What should IT Support check?
Microsoft's physical server room
Account, password, MFA and license
The employee's laptop RAM only
The Azure hypervisor


Q9. Does SaaS always mean free software?
Yes
No


Q10. What is the main benefit of SaaS?
Customer must maintain all servers
Provider operates the application service
Customer must install a data center
No security responsibilities exist


Submit answers
13. GitHub documentation
Your repository: AZ900-Certificate-Course
Folder name

Day-14-SaaS-and-Software-as-a-Service/

README title

Day 14 – Software as a Service (SaaS)

Suggested structure
Day-14-SaaS-and-Software-as-a-Service/
│
├── README.md
├── Notes/
│   ├── SaaS-Concepts.md
│   ├── SaaS-vs-PaaS-vs-IaaS.md
│   ├── SaaS-Shared-Responsibility.md
│   └── Real-World-SaaS-Examples.md
│
├── Practical-Lab/
│   ├── Microsoft-365-Exploration.md
│   ├── OneDrive-Exploration.md
│   └── SaaS-vs-HyperV-Comparison.md
│
└── Screenshots/
    ├── 01-Outlook-Web.png
    ├── 02-OneDrive-Web.png
    ├── 03-Teams-Web.png
    └── 04-SaaS-Comparison.png


 Copy folder structure
LinkedIn headline
Day 14 | AZ-900: Understanding Software as a Service (SaaS)

Today I explored how SaaS applications work and why organizations use cloud-based software instead of maintaining their own application infrastructure.

Key learning:
- Understood the SaaS cloud computing model.
- Explored Microsoft 365, Outlook, Teams and OneDrive.
- Compared IaaS, PaaS and SaaS.
- Learned the shared responsibility model.
- Connected SaaS concepts with real-world IT Service Desk scenarios.
Learning cloud computing through practical examples.

#AZ900 #MicrosoftAzure #SaaS #Microsoft365 #CloudComputing #ITSupport #CloudFundamentals




Short social headline: Day 14: SaaS — Understanding Microsoft 365 and Cloud-Based Applications.
14. Day 14 completion checklist
Your progress
0/10

[ ] I understand SaaS from the basics.
[ ] I can explain how SaaS works.
[ ] I explored Outlook or its web sign-in page.
[ ] I explored OneDrive or its web sign-in page.
[ ] I explored Microsoft Teams or its web sign-in page.
[ ] I understand SaaS provider versus customer responsibilities.
[ ] I can explain IaaS vs PaaS vs SaaS.
[ ] I completed the real-world IT Support scenario.
[ ] I completed the quiz.
[ ] I documented Day 14 in GitHub.

Your assignment before Day 15
Answer these three questions in your own words:
1. Why is Microsoft 365 considered SaaS, even though you can install desktop applications such as Word and Outlook?
2. If Microsoft manages the cloud infrastructure, why does your company's IT team still need to manage employee accounts and permissions?
3. Your company has a Windows Server VM, a Python application hosted on Azure App Service, and Microsoft 365. Identify which one is IaaS, PaaS and SaaS.
Next lesson — Day 15: IaaS vs PaaS vs SaaS. We'll compare all three in depth and solve real-world company scenarios so you can confidently identify the correct cloud service model.

Today's key takeaway: IaaS gives you infrastructure, PaaS gives you a managed application platform, and SaaS gives you ready-to-use software.