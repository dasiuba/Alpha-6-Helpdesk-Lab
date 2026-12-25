# Proxmox VE Installation and Configuration

## Project Overview

Installed and configured a bare-metal Proxmox VE Type 1
hypervisor on a dedicated BOSGAME mini PC to expand my
enterprise-style IT home lab.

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

<img width="658" height="370" alt="BIOSBootOrderMiniPC" src="https://github.com/user-attachments/assets/7e818ac8-68a7-4c81-8446-328cfa4eeaec" />

 BIOS boot sequence set to  USB Device. 

## Phase 2 - Bootable Installation Media

I downloaded the Proxmox VE ISO and used Rufus to create
a bootable USB flash drive.

After inserting the USB drive into the mini PC, I booted
into the Proxmox installer.

<img width="359" height="637" alt="image" src="https://github.com/user-attachments/assets/88526a2c-5367-433a-a0d4-536b85ac6ee4" />

Creation of bootable Proxmox VE installation media using Rufus.

## Phase 3 - Proxmox Installation

I selected the 512 GB internal SSD as the installation
destination and verified the target drive before accepting
destructive partitioning.

The resulting installation used LVM-thin storage for
virtual machine storage management.

### SSH Remote Administration

Connected to the Proxmox host from Windows PowerShell: ssh root@192.168.1.250

<img width="560" height="315" alt="ProxMoxInfopng" src="https://github.com/user-attachments/assets/77c0bf50-65d5-482d-8487-4e0e4cc58244" />

Verification of Proxmox installation and storage configuration.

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

<img width="559" height="138" alt="image" src="https://github.com/user-attachments/assets/2e93d1c9-d4a7-4ca2-88f7-775dfc907928" />

Static IPv4 addressing and management bridge configuration.

## Phase 5 - Remote Management

After completing the installation, I successfully accessed
the Proxmox web management interface from my HP OmniBook.

I also established SSH connectivity for command-line
administration and infrastructure verification.

<img width="839" height="497" alt="image" src="https://github.com/user-attachments/assets/010c48a1-dab2-4994-a5cc-808b05c29287" />

Remote infrastructure administration from the HP OmniBook.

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
<img width="1061" height="938" alt="image" src="https://github.com/user-attachments/assets/83f65332-a2b2-434a-b20b-1ecf9648e532" />

Command-line validation of system resources, networking and virtual machine inventory.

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
