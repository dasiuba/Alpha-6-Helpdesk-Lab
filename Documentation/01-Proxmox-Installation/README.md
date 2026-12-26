# Proxmox VE Installation and Configuration

## Project Overview

Installed and configured a bare-metal Proxmox VE Type 1
hypervisor on a dedicated BOSGAME mini PC to expand my
enterprise-style IT home lab.

<p align="center">
  <img width="450" alt="Alpha6 Proxmox Infrastructure"
  src="https://github.com/user-attachments/assets/c7a91ae8-e2ce-4494-b809-0a3c5141757c" />
</p>

<p align="center">
  <em>Alpha6 Home Lab – Proxmox Virtualization Infrastructure</em>
</p>

## Project Information

| Record | Details |
|---|---|
| Hostname | pve01 |
| Status | Installed and operational |
| Hypervisor | Proxmox VE 9.3-1 |
| Management IP | 192.168.1.250 |
| Storage | LVM-thin |
| Purpose | Virtualization and infrastructure administration |

## Hardware Specifications

| Component | Specification |
|---|---|
| Computer | BOSGAME P6 Neo Mini PC |
| Processor | AMD Ryzen 7 6800H |
| Memory | 24 GB LPDDR5X RAM |
| Storage | 512 GB NVMe SSD |
| Management Computer | HP OmniBook |
| Network Switch | SODOLA Managed Switch |

## Phase 1 - BIOS Configuration

I accessed the mini PC's BIOS and verified that CPU
virtualization was enabled and USB boot was available.

<p align="center">
  <img width="658" height="370" alt="BIOS Boot Order"
  src="https://github.com/user-attachments/assets/7e818ac8-68a7-4c81-8446-328cfa4eeaec" />
</p>

<p align="center">
  <em>BIOS boot order configured to prioritize the USB installation device.</em>
</p>

## Phase 2 - Bootable Installation Media

I downloaded the Proxmox VE ISO and used Rufus to create
a bootable USB flash drive.

After inserting the USB drive into the mini PC, I booted
into the Proxmox installer.
<p align="center">
  <img width="359" height="637" alt="Proxmox Installation"
  src="https://github.com/user-attachments/assets/88526a2c-5367-433a-a0d4-536b85ac6ee4" />
</p>

<p align="center">
  <em>Creation of bootable Proxmox VE installation media using Rufus.</em>
</p>

### Rufus Configuration

| Setting | Value |
|---|---|
| Device | USB flash drive |
| Boot selection | Proxmox VE ISO |
| Persistence | None (if available) |
| Write mode | DD Image mode |

Click Start and select DD Image mode when prompted.
Verify the selected USB drive before proceeding, as
this process will erase its contents.


## Phase 3 - Proxmox Installation

I selected the 512 GB internal SSD as the installation
destination and verified the target drive before accepting
destructive partitioning.

The resulting installation used LVM-thin storage for
virtual machine storage management.

<p align="center">
  <img width="560" height="315" alt="Proxmox Storage Configuration"
  src="https://github.com/user-attachments/assets/77c0bf50-65d5-482d-8487-4e0e4cc58244" />
</p>

<p align="center">
  <em>Verification of Proxmox installation and storage configuration.</em>
</p>

## Phase 4 - Initial Host Configuration

During installation, I configured the hostname, time zone,
management network and administrative credentials.

| Network Setting | Configuration |
|---|---|
| Hostname | pve01 |
| IPv4 Address | 192.168.1.250/24 |
| Default Gateway | 192.168.1.1 |
| Management Bridge | vmbr0 |
| Time Zone | America/Chicago |

<p align="center">
  <img width="559" height="138" alt="Proxmox Network Configuration"
  src="https://github.com/user-attachments/assets/2e93d1c9-d4a7-4ca2-88f7-775dfc907928" />
</p>

<p align="center">
  <em>Static IPv4 addressing and management bridge configuration.</em>
</p>

## Phase 5 - Remote Management

After completing the installation, I successfully accessed
the Proxmox web management interface from my HP OmniBook.
https://192.168.1.250:8006

I also established SSH connectivity for command-line
administration and infrastructure verification.
ssh root@192.168.1.250

<p align="center">
  <img width="839" height="497" alt="Proxmox Remote Management"
  src="https://github.com/user-attachments/assets/010c48a1-dab2-4994-a5cc-808b05c29287" />
</p>

<p align="center">
  <em>Remote infrastructure administration from the HP OmniBook.</em>
</p>

## Phase 6 - Installation Verification

```bash
hostnamectl
pveversion
uname -r
free -h
lsblk
pvesm status
ip -br addr
ip route
qm list
```

<p align="center">
  <img width="1061" height="938" alt="Proxmox CLI Verification"
  src="https://github.com/user-attachments/assets/83f65332-a2b2-434a-b20b-1ecf9648e532" />
</p>

<p align="center">
  <em>Command-line validation of system resources, networking and virtual machine inventory.</em>
</p>

## Skills Demonstrated

- Bare-metal hypervisor installation
- BIOS and hardware virtualization configuration
- Bootable installation media creation
- Linux system administration
- Static IPv4 network configuration
- LVM-thin storage management
- SSH remote administration
- Infrastructure verification
- Technical documentation

## Future Improvements

- Backup and recovery testing
- Storage expansion
- Additional virtual machine deployment
- Infrastructure monitoring

---

[Return to Alpha6 Help Desk Lab](../../README.md)
