# Alpha-6-Helpdesk-Lab

Enterprise-style IT home lab showcasing hands-on experience in IT support, system administration, networking, cybersecurity, virtualization, Active Directory, Windows Server, Linux, endpoint management, and real-world help desk troubleshooting scenarios.

## Professional Introduction

IT professional with an Associate Degree in IT Security and CompTIA A+ and Network+ certifications. Passionate about IT infrastructure, technical support, system administration, networking, and cybersecurity.

This portfolio demonstrates my hands-on technical experience, problem-solving abilities, and commitment to continuous professional development.

## Project Overview

The Alpha6 Help Desk Lab is a simulated enterprise IT environment designed to develop practical skills through real-world technical support scenarios, infrastructure administration, security implementation, and troubleshooting.

## Network Architecture

<p align="center">
  <img width="1536" height="1024" alt="Alpha6 Home Lab Network Architecture" src="https://github.com/user-attachments/assets/6b13add1-c45e-4edc-8576-020761552e00" />
</p>

<p align="center">
  <em>Alpha6 enterprise-style home lab network architecture.</em>
</p>

My Proxmox host connects three separate subnets using Linux virtual bridges, a managed SODOLA switch, and an isolated internal network for Kali Linux.

## Project Documentation

## Project Documentation

- [01 - Proxmox VE Installation and Configuration](https://github.com/dasiuba/Alpha-6-Helpdesk-Lab/blob/Documentation/Documentation/01-Proxmox-Installation/README.md)
- [02 - Routing, NAT, Firewall and VLAN Configuration](https://github.com/dasiuba/Alpha-6-Helpdesk-Lab/blob/Documentation/Documentation/02-Routing-NAT-Firewall-VLAN/README.md)
- [03 - Kali Linux Installation and Configuration](https://github.com/dasiuba/Alpha-6-Helpdesk-Lab/blob/Documentation/Documentation/03-Kali-Linux/README.md)
- [04 - Windows Server 2025 Installation and Configuration](https://github.com/dasiuba/Alpha-6-Helpdesk-Lab/blob/Documentation/Documentation/04-Windows-Server-2025/README.md)
- [05 - Alpha5 to Alpha6 Active Directory Migration](https://github.com/dasiuba/Alpha-6-Helpdesk-Lab/blob/Documentation/Documentation/05-Active-Directory-Migration/README.md)
- [06 - HP OmniBook Domain Integration](https://github.com/dasiuba/Alpha-6-Helpdesk-Lab/blob/Documentation/Documentation/06-OmniBook-Domain-Integration/README.md)
- [07 - Windows 11 Pro Deployment](https://github.com/dasiuba/Alpha-6-Helpdesk-Lab/blob/Documentation/Documentation/07-Windows-11-Deployment/README.md)
- [08 - Group Policy and RSAT Administration](https://github.com/dasiuba/Alpha-6-Helpdesk-Lab/blob/Documentation/Documentation/08-Group-Policy-and-RSAT/README.md)
- [09 - Infrastructure Troubleshooting and Validation](https://github.com/dasiuba/Alpha-6-Helpdesk-Lab/blob/Documentation/Documentation/09-Troubleshooting/README.md)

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

<p align="center">
  <img width="885" height="509" alt="Proxmox Routing and NAT Diagram" src="https://github.com/user-attachments/assets/6da5238d-8233-4004-ab19-110825a0aa4b" />
</p>

<p align="center">
  <em>Proxmox network segmentation, stateful firewall, routing and NAT configuration.</em>
</p>

I added a BOSGAME mini PC and SODOLA managed switch to my home-lab environment and installed a type 1 Proxmox hypervisor. The hypervisor also acts as a network router with stateful firewall and NAT capabilities. So far I installed Windows Server 2025 Edition and Kali Linux.

My Proxmox host has direct connections to three separate subnets through virtual network bridges with the help of the SODOLA switch.

| Interface / Subnet | Network Role |
|---|---|
| vmbr0 (192.168.1.0/24) | Management Network |
| vmbr1 (192.168.3.0/24) | Alpha6 Domain Network |
| vmbr2 (192.168.4.0/24) | Kali Linux Cybersecurity Network |

I implemented stateful firewall rules using iptables to authorize communication between my HP OmniBook and the Alpha6 domain controller while maintaining network segmentation.

Firewall configuration:

- Allows authorized HP OmniBook traffic to the domain controller.
- Permits specific communication between my servers.
- Allows established and related connections.
- Restricts unauthorized forwarding traffic for Kali Linux.
- Restricts new outbound connections from the Alpha6 network to private IP ranges.
- Permits internet connectivity for Windows Server and Kali Linux.
- Blocks remaining unauthorized forwarding traffic entering or leaving the isolated network segments.

When outbound traffic from the two virtual machines passes through vmbr0, NAT masquerading translates their source IP addresses to the outgoing network interface's IP address.

Finally, I successfully validated Active Directory domain authentication from my Hyper-V Windows 11 workstation to my Proxmox-hosted Windows Server 2025 domain controller.

<p align="center">
  <img width="691" height="987" alt="Windows 11 Domain Validation" src="https://github.com/user-attachments/assets/59c6c698-33b2-4d03-b79b-07045f809657" />
</p>

<p align="center">
  <em>PowerShell verification confirming WIN11-ALPHA6-01 domain membership in CMDCenter.Alpha6.net, SYSVOL connectivity, and IT Users security group membership.</em>
</p>

This project continues to strengthen my hands-on experience in virtualization, network administration, cybersecurity, and enterprise IT infrastructure.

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

- **LinkedIn:** [linkedin.com/in/dawid-siuba-it](https://www.linkedin.com/in/dawid-siuba-it)


[def]: https://github.com/dasiuba/Alpha-6-Helpdesk-Lab/blob/Documentation/Documentation/02-Routing-NAT-Firewall-VLAN/README.md- **GitHub:** [github.com/dasiuba](https://github.com/dasiuba)

---

*Building practical IT skills through hands-on experience, continuous learning, documentation, and real-world problem-solving.*