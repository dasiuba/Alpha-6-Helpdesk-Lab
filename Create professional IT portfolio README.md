# Alpha-5-Helpdesk-Lab
Enterprise-style IT home lab showcasing hands-on experience in IT support, system administration, networking, cybersecurity, virtualization, Active Directory, Windows Server, Linux, endpoint management, and real-world help desk troubleshooting scenarios.
# Alpha5 Help Desk Lab

## Professional Introduction

IT professional with an Associate Degree in IT Security and CompTIA A+ and Network+ certifications. Passionate about IT infrastructure, technical support, system administration, networking, and cybersecurity.

This portfolio demonstrates my hands-on technical experience, problem-solving abilities, and commitment to continuous professional development.

## Project Overview

The Alpha5 Help Desk Lab is a simulated enterprise IT environment designed to develop practical skills through real-world technical support scenarios, infrastructure administration, security implementation, and troubleshooting.
## Network Architecture
![alt text](Home-LabDiagram.png)
## Certifications

- CompTIA A+
- CompTIA Network+

### Certifications in Progress / Future Goals

- CompTIA Security+
- Cisco CCNA
- CompTIA AI+

## Technologies and Tools

| Category | Technologies |
|---|---|
| Virtualization | Proxmox VE, Microsoft Hyper-V |
| Operating Systems | Windows Server, Windows 11, Kali Linux |
| Identity Management | Active Directory, Group Policy |
| Networking | DNS, DHCP, TCP/IP, SMB |
| IT Service Management | ManageEngine ServiceDesk Plus, ServiceNow, Spiceworks |
| Endpoint Management | ManageEngine Endpoint Central |
| Automation | PowerShell, Command Prompt |
| Cybersecurity | AD CS, PKI, SSL/TLS, OpenSSL |
| Email Services | hMailServer, SMTP, IMAP |
| Software Deployment | Microsoft 365, MSI, Group Policy |

## Hands-On Projects

### IT Infrastructure and Administration

- Windows Server administration
- Active Directory domain configuration
- User accounts and security groups
- DNS and DHCP configuration
- Group Policy management
- Network file shares and permissions
#### Proxmox Type 1 Virtual Environment
![alt text](<proxmox routing and NAT.png>)
I added a BOSGAME mini PC and Sodola managed switch to my home-lab environment and installed a type  1 Proxmox hypervisor. The hypervisor also acts as a network router with stateful firewall and NAT capabilities. So far I installed Windows Server 2025 Edition and Kali Linux. My Proxmox host has direct connections to three different subnets with the help of my VLAN Assighnments from the Sodola switch: VMBR0(1.0/24), VMBR1,(3.0/24), and VMBR4(4.0). I created stateful firewall rules to 1.) allow HP 0mniBook traffic, 2.) allow network access between my servers, 3.) Allow established and related connections, 4-10 Accept/Drop routing rules for Kali Linux, 11-13 prevent new connections from entering my home-lab network without a proper firewall rule acception, 14-15 Allow outbound/return traffic on my Windows Server, 16 & 17 blocks remaining forwarding traffic entering or leaving VMBR1. When the two VM's pass through vmbr0, masquerading(NAT) translates their source IP addresses to the outgoing interface's IP address. Finally I validated login between a Hyper-V workstation environment and a Windows Server 2025 Active Directory domain controller. 
### Help Desk and Technical Support

- Employee onboarding
- Network connectivity troubleshooting
- Mapped network drive troubleshooting
- Windows performance troubleshooting
- Malware and adware remediation
- Software installation and deployment
- Incident documentation and ticket management

### Cybersecurity and Certificate Management

- Active Directory Certificate Services
- Internal Certificate Authority configuration
- SSL/TLS certificate implementation
- Trusted root certificate deployment
- Secure application and email communication

### Endpoint Management

- Centralized endpoint administration
- Software deployment
- Patch management
- Microsoft 365 deployment
- Endpoint connectivity troubleshooting

### Virtualization and Infrastructure Development

- Hyper-V virtual environments
- Proxmox VE infrastructure
- Virtual machine provisioning
- Windows and Linux environments
- Virtual networking

## Troubleshooting Methodology

Technical support scenarios follow the CompTIA troubleshooting methodology:

1. Identify the problem.
2. Establish a theory of probable cause.
3. Test the theory to determine the cause.
4. Establish a plan of action and implement the solution.
5. Verify full system functionality and implement preventive measures.
6. Document findings, actions, and outcomes.

## Project Status

**Active Development**

This lab is continuously expanding to incorporate additional enterprise technologies, security practices, infrastructure improvements, and technical support scenarios.

## Career Objectives

Seeking opportunities in:

- IT Help Desk
- Technical Support
- Desktop Support
- IT Infrastructure Support
- Junior System Administration
- Network Support

## Connect With Me

- LinkedIn: www.linkedin.com/in/dawid-s-2a7747140
- GitHub: [dasiuba](https://github.com/dasiuba)

---

*Building practical IT skills through hands-on experience, continuous learning, documentation, and real-world problem-solving.*
