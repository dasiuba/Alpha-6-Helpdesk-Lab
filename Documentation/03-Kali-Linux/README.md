# Kali Linux Installation and Configuration

## Project Overview

I deployed a Kali Linux virtual machine on my BOSGAME Proxmox host to develop practical Linux administration, networking, storage management and controlled cybersecurity skills. Kali is connected to a dedicated virtual network, separate from the Alpha6 Active Directory network.

## Project Information

| Record | Details |
|---|---|
| Proxmox host | pve01 |
| VM ID | 100 |
| VM name | Kali |
| Guest hostname | Kali01 |
| Operating system | Kali Linux |
| Status | Installed; network and SSH validated |
| Purpose | Linux administration, storage and cybersecurity lab |

## Virtual Hardware Specifications

| Component | Configuration |
|---|---|
| CPU | 2 virtual CPU cores |
| Memory | 4 GB (4096 MiB) |
| Virtual disk | 80 GiB |
| Storage | local-lvm (LVM-thin) |
| Network adapter | VirtIO |
| Network bridge | vmbr2 |

## Phase 1 - Installation Media

I prepared the Kali Linux installer ISO for deployment on Proxmox.

1. Obtain the installer from the [official Kali Linux download page](https://www.kali.org/get-kali/).
2. Verify the downloaded ISO checksum against the published checksum.
3. Upload the ISO to an ISO-capable Proxmox storage location.

<p align="center">
  <img width="1914" height="248" alt="Screenshot 2026-12-25 225502" src="https://github.com/user-attachments/assets/075db678-575c-48e3-81b1-b3b807ce6fb3" />
</p>

<p align="center">
  <em>Kali Linux installation media available in Proxmox.</em>
</p>

## Phase 2 - Virtual Machine Configuration

I created VM 100 on pve01, assigned memory and virtual storage, and connected its virtual network adapter to vmbr2.

I used a dedicated internal Linux bridge so the Kali network could be controlled separately from the management and domain networks.

<p align="center">
  <img width="780" height="432" alt="Screenshot 2026-12-25 225603" src="https://github.com/user-attachments/assets/d80da209-a304-4911-ab9a-1a51bb25f640" />
</p>

<p align="center">
  <em>Kali virtual machine hardware and network bridge configuration.</em>
</p>

## Phase 3 - Kali Linux Installation

I booted the installation ISO from the Proxmox console, configured the hostname, user account and time zone, and partitioned the virtual disk.

The installed guest used an EFI system partition, an ext4 root filesystem and swap.

The installer completed successfully, and the guest was bootable from its virtual disk.

<p align="center">
  <img width="598" height="331" alt="Kali Linux Installation" src="https://github.com/user-attachments/assets/8f9c4fdf-715c-4353-a26f-20b1a29feedb" />
</p>

<p align="center">
  <em>Kali Linux operating system installation.</em>
</p>

## Phase 4 - Initial Network Configuration

I configured static IPv4 addressing for Kali rather than relying on DHCP.

| Network Setting | Configuration |
|---|---|
| Proxmox bridge | vmbr2 |
| Subnet | 192.168.4.0/24 |
| Guest IPv4 address | 192.168.4.250/24 |
| Default gateway | 192.168.4.1 |
| DNS resolver | 1.1.1.1 |

<p align="center">
<img width="1068" height="250" alt="Screenshot 2026-12-25 230058" src="https://github.com/user-attachments/assets/fbc1a81b-7ea5-45e1-8606-7b4fef5eba14" />
</p>

<p align="center">
  <em>Seperate Network Bridges for vmbr1(CMD Center) & Kali Linux(vmbr2) with firewall=1(ACTIVE).</em>
</p>

### Network Verification

```bash
hostname
nmcli connection show
ip -br -4 addr show
ip route
cat /etc/resolv.conf
ping -c 4 192.168.4.1
```

<p align="center">
  <img width="957" height="666" alt="Kali Network Verification" src="https://github.com/user-attachments/assets/63e63aa6-8ceb-4a42-9913-cc3589ee089a" />
</p>

<p align="center">
  <em>Static IPv4 configuration and gateway connectivity.</em>
</p>

## Phase 5 - Remote Management and Guest Integration

I installed the QEMU Guest Agent and OpenSSH server for guest management and remote administration.

### Package Installation and Service Configuration

From the Kali console:

```bash
sudo apt update
sudo apt install qemu-guest-agent openssh-server
sudo systemctl enable --now ssh
sudo systemctl start qemu-guest-agent
systemctl status ssh --no-pager
systemctl status qemu-guest-agent --no-pager
```

Enable the QEMU Guest Agent option for VM 100 in Proxmox and verify its operation from the host.

### SSH Remote Administration

I used the Proxmox host as an SSH jump host to access Kali from my HP OmniBook without opening unrestricted access between the home network and Kali.

From Windows PowerShell:

```powershell
ssh -J root@192.168.1.250 david@192.168.4.250
```

SSH host keys should be verified before accepting new connections. A dedicated non-root jump account is a future hardening improvement.

<p align="center">
  <img width="876" height="464" alt="Kali SSH Remote Administration" src="https://github.com/user-attachments/assets/79fc60aa-00e6-4a0f-8a97-dd28e4013ba2" />
</p>

<p align="center">
  <em>Remote Linux administration through the Proxmox SSH jump host.</em>
</p>

## Phase 6 - Installation Verification

### Proxmox Host (pve01)

```bash
qm list
qm config 100
qm agent 100 ping
qm agent 100 get-osinfo
qm listsnapshot 100
```

<p align="center">
  <img width="798" height="162" alt="Proxmox Host Verification" src="https://github.com/user-attachments/assets/199f77db-8133-4065-9dfa-11762443d948" />
</p>

<p align="center">
  <em>Proxmox virtual machine verification.</em>
</p>

### Kali Linux Guest

```bash
hostnamectl
ip -br -4 addr show
ip route
lsblk
df -h
free -h
systemctl --failed
```

<p align="center">
  <img width="736" height="665" alt="Kali Linux Guest Verification" src="https://github.com/user-attachments/assets/4c3a14a4-9914-4172-ba9a-15a177c71dba" />
</p>

<p align="center">
  <em>Linux operating system, network, storage and service verification.</em>
</p>

### Snapshot Management

The lab's earlier baseline verified static networking, SSH and guest-agent operation. I also recorded clean-install and secure-network snapshots to establish recovery points for future infrastructure changes.

Snapshots provide convenient recovery points but are not independent backups.

<p align="center">
  <img width="1908" height="456" alt="Kali Linux Snapshots" src="https://github.com/user-attachments/assets/1ef59f31-bbc7-467d-8141-1dfeb29f2c3a" />
</p>

<p align="center">
  <em>Kali Linux snapshot management and recovery points.</em>
</p>

## Skills Demonstrated

- Linux operating system installation
- Proxmox virtual machine provisioning
- Virtual storage and filesystem administration
- Static IPv4 network configuration
- Linux package and service management
- SSH remote administration and jump-host access
- QEMU Guest Agent integration
- Snapshot management
- Network troubleshooting and technical documentation

## Future Improvements

- Maintain restricted access between lab network segments
- Implement a dedicated non-root SSH jump account
- Perform independent backup and restoration testing
- Document Samba, SFTP and Docker separately
- Continue cybersecurity exercises on authorized lab systems only

---

[Return to Alpha6 Help Desk Lab](../../README.md)
