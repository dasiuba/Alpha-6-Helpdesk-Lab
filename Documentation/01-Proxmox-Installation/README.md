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



## Phase 2 - Bootable Installation Media

I downloaded the Proxmox VE ISO and used Rufus to create
a bootable USB flash drive.

After inserting the USB drive into the mini PC, I booted
into the Proxmox installer.

## Phase 3 - Proxmox Installation

I selected the 512 GB internal SSD as the installation
destination and verified the target drive before accepting
destructive partitioning.

The resulting installation used LVM-thin storage for
virtual machine storage management.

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

## Phase 5 - Remote Management

After completing the installation, I successfully accessed
the Proxmox web management interface from my HP OmniBook.

I also established SSH connectivity for command-line
administration and infrastructure verification.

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
