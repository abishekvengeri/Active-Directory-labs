#  Active Directory Lab Setup & Demonstration

This repository documents my hands-on setup and demonstration of **Active Directory (AD)** in a virtual lab environment.  
The project replicates how enterprises use AD to manage users, groups, authentication, and policies across a network.

---

##  Project Overview
Active Directory is Microsoft’s directory service that provides:
- **Centralized authentication** → One username/password across the network.  
- **Centralized management** → Admins manage computers, users, and policies in one place.  
- **Resource organization** → Printers, file shares, and applications are managed centrally.  

This lab demonstrates how to install, configure, and use Active Directory in a simulated enterprise setup.

---

##  Lab Setup
- **Domain Controller** → Windows Server (with AD DS role)  
- **Domain** → `redteam.corp`  
- **Clients** → Windows 10 machines joined to the domain  
- **Networking** → Static IPs for DC/DNS, DHCP for clients  
- **Organizational Units (OUs)** → HR, IT, Management  
- **Group Policy Example** → Disable Control Panel for HR users  


---

##  Key Learning Objectives
- Understand **Active Directory Domain Services (AD DS)** installation & configuration  
- Configure **DNS** and static IPs in an AD environment  
- Create and manage **OUs, users, and groups**  
- Join client machines to the AD domain  
- Apply and test **Group Policy Objects (GPOs)** for centralized control  

---

##  Example Lab Structure
├── HR
│ └── Alice (HR Officer)
├── IT
│ └── Joe (IT Support)
└── Management
└── Martin (Manager)



