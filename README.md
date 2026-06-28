# 🌐 Windows Server Infrastructure with Active Directory & IIS Web Hosting

## 📋 Project Overview
This project focuses on deploying a Windows Server–based infrastructure on AWS EC2, where Active Directory Domain Services (AD DS) is configured for centralized identity management and IIS Web Server is used to host a static website. The objective was to gain hands-on experience with Windows Server administration, domain management, and web hosting in a cloud environment, simulating a real-world enterprise setup.

## 🎥 Project Demonstration
Watch the full implementation and Active Directory setup here:  
**[▶️ Watch Project Video on My Portfolio](https://d2wzfn8f9c4zw5.cloudfront.net/project-08.html)**

**Project Context:** Corporate Identity & Access Management  
**Timeline:** 4 Weeks (Configuration & Integration)  
**Environment:** Enterprise Windows Domain Setup  
**Core Tech Stack:** Active Directory Domain Services (AD DS), IIS Web Server, Windows Server 2019/2022, AWS EC2  

## 🎯 Objectives
- Launch a Windows Server EC2 instance.
- Configure Active Directory Domain Services (AD DS).
- Create and manage users and domain structure.
- Install and configure IIS Web Server.
- Host a static website using IIS.
- Understand Windows-based server administration in the cloud.

## 🌍 Environment Details
- ☁️ **Cloud Provider:** AWS
- ☁️ **Region:** ap-south-1 (Mumbai)
- ☁️ **Availability Zones:** ap-south-1a, ap-south-1b
- ☁️ **Network:** Custom VPC with public and private subnets

## 🏗️ Architecture Diagram
![Windows Server AD & IIS Architecture Diagram](1.png)

## 🧱 Architecture Components
- 🏗️ **Windows Server EC2:**
  - Windows Server 2019 / 2022
  - Public subnet with public IP
  - RDP access enabled
- 🏗️ **Active Directory Domain Services (AD DS):**
  - Configured a new domain (example: corp.local)
  - Promoted the server as Domain Controller
  - Created Organizational Units (OUs)
  - Created and managed domain users
- 🏗️ **IIS Web Server:**
  - Installed IIS role on Windows Server
  - Configured default website
  - Hosted static website (HTML, CSS)
  - Verified access via public IP / DNS
- 🏗️ **Security Groups:**
  - RDP (3389) restricted strictly to trusted IPs
  - HTTP (80) allowed for website access
  - Optional HTTPS (443)

## 🔁 Traffic Flow
* **Inbound Traffic:** Users access the website using a browser.
* **Routing:** Request reaches the EC2 public IP or DNS.
* **Processing:** IIS Web Server processes the request.
* **Delivery:** Static content is served to users.
* **Identity & Auth:** Active Directory manages authentication and identity services internally.

## 🔐 Security & Best Practices Implemented
- 🛡️ Restricted RDP access strictly using security groups.
- 🛡️ Centralized identity management using Active Directory.
- 🛡️ Role-based separation (AD + IIS on same server for learning).
- 🛡️ Strong password policies enforced via AD.

## 🧪 Validation & Testing
- [x] Verified domain controller promotion.
- [x] Tested user creation and login via AD.
- [x] Confirmed IIS default page loads successfully.
- [x] Tested static website access from a browser.
- [x] Validated security group restrictions.

## 💡 Key Learnings & Why This Project Matters
Through this project, I gained practical experience with Windows Server administration in a cloud environment. I learned how to configure Active Directory Domain Services for centralized identity and access management, manage users and organizational units, and deploy IIS Web Server to host a static website. 

This project demonstrates hands-on experience with Windows Server, Active Directory, and IIS, which are critical skills in enterprise IT and cloud environments. It shows the ability to manage identity services and host web applications using Windows-based infrastructure on AWS.
