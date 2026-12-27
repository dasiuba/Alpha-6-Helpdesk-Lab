# Windows Server 2025 Installation and Configuration

## Project Overview

I deployed Windows Server 2025 on my BOSGAME Proxmox host to establish the foundation for the Alpha6 Active Directory environment and develop practical Windows Server administration, networking, virtualization and remote management skills.

## Project Information

| Record | Details |
|---|---|
| Proxmox host | pve01 |
| VM ID | 101 |
| VM name | CMD-Center |
| Windows hostname | CMDCenter |
| Operating system | Windows Server 2025 Datacenter |
| Installation type | Desktop Experience |
| Status | Installed and operational |
| Purpose | Windows Server and Active Directory infrastructure |

## Virtual Hardware Specifications

| Component | Configuration |
|---|---|
| Memory | 12 GB (12288 MiB) |
| Virtual disk | 250 GiB |
| Storage | LVM-thin |
| Disk controller | VirtIO SCSI |
| Network adapter | VirtIO |
| Network bridge | vmbr1 |

## Phase 1 - Installation Media

I prepared the Windows Server 2025 installation ISO and VirtIO driver media for deployment on Proxmox.

1. Download Windows Server 2025 from the Microsoft Evaluation Center.
2. Obtain the appropriate signed VirtIO Windows drivers.
3. Upload both ISO files to Proxmox storage.

<p align="center">
  <img width="1908" height="456" alt="Screenshot 2026-12-25 231709" src="https://github.com/user-attachments/assets/b932e260-8a36-4296-aa1a-28c8ba06e989" />
center">

<p align="center">
  <em>Windows Server 2025 installation and VirtIO driver media available in Proxmox.</em>
</p>

## Phase 2 - Virtual Machine Configuration

I created VM 101 on pve01, allocated memory and virtual storage, and connected its VirtIO network adapter to vmbr1.

The vmbr1 bridge provides a dedicated network segment for the Alpha6 domain infrastructure.

<p align="center">
  <img width="945" height="555" alt="Screenshot 2026-12-25 234229" src="https://github.com/user-attachments/assets/77f2a856-95f2-4065-abf6-435e347d7158" />
</p>

<p align="center">
  <em>Windows Server virtual machine resource allocation and network bridge assignment.</em>
</p>

## Phase 3 - Windows Server Installation

I booted the Windows Server 2025 installation ISO from the Proxmox console and selected Windows Server Datacenter Evaluation with Desktop Experience.

During installation, the VirtIO driver media was available to provide the required virtual storage and network drivers.

After completing the operating system installation, I configured the Administrator account and installed the applicable VirtIO drivers.

### Operating System and Storage Verification

```powershell
hostname

Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption,Version,BuildNumber

Get-Disk
Get-Volume
```

<p align="center">
  <img width="787" height="219" alt="Windows Server Operating System Verification" src="https://github.com/user-attachments/assets/caeff8cd-032e-4384-baa3-60d1dafb5683" />
</p>

<p align="center">
  <em>Microsoft Windows Server 2025 Datacenter operating system verification, build 26100.</em>
</p>

## Phase 4 - Initial Server and Network Configuration

I configured the computer name, time zone and static IPv4 addressing for the dedicated Alpha6 network.

| Network Setting | Configuration |
|---|---|
| Computer name | CMDCenter |
| Network bridge | vmbr1 |
| Subnet | 192.168.3.0/24 |
| IPv4 address | 192.168.3.254/24 |
| Default gateway | 192.168.3.1 |
| DNS server after AD DS and DNS installation | 192.168.3.254 |
| Time zone | Central Standard Time |

### Initial Computer Configuration

The following configuration commands are intended for a fresh server before domain controller promotion. They should not be rerun on the existing domain controller.

```powershell
Set-TimeZone -Id "Central Standard Time"

Rename-Computer -NewName "CMDCenter" -Restart
```

### Static IPv4 Configuration

I verified the network adapter and existing address configuration before assigning the static IPv4 address.

```powershell
Get-NetAdapter
Get-NetIPConfiguration
```

For a fresh installation, after confirming the interface alias and address availability:

```powershell
New-NetIPAddress `
    -InterfaceAlias "Ethernet" `
    -IPAddress 192.168.3.254 `
    -PrefixLength 24 `
    -DefaultGateway 192.168.3.1
```

After installing and configuring the Active Directory DNS service:

```powershell
Set-DnsClientServerAddress `
    -InterfaceAlias "Ethernet" `
    -ServerAddresses 192.168.3.254
```

### Network Verification

```powershell
Get-NetAdapter
Get-NetIPConfiguration
Get-TimeZone
ipconfig /all
Test-NetConnection 192.168.3.1
Resolve-DnsName www.microsoft.com
```

<p align="center">
  <img width="1115" height="725" alt="Windows Server Network Configuration" src="https://github.com/user-attachments/assets/e4ff579e-9990-463b-ba67-287fd0b635b3" />
</p>

<p align="center">
  <em>Static IPv4 configuration and recognition of the Red Hat VirtIO Ethernet Adapter.</em>
</p>

## Phase 5 - Remote Management

After completing the operating system installation and network configuration, I established remote administration from my HP OmniBook.

I used Server Manager to administer the Windows Server environment and Remote Desktop to access the server across my routed lab network.

<p align="center">
  <img width="1918" height="755" alt="Windows Server Virtual Machine Verification" src="https://github.com/user-attachments/assets/c9b96e36-dd6a-4801-9394-9dbd2b19a548" />
</p>

<p align="center">
  <em>Windows Server Manager administration and infrastructure management.</em>
</p>

### Remote Desktop Connectivity

From Windows PowerShell on the OmniBook:

```powershell
Test-NetConnection 192.168.3.254 -Port 3389

mstsc /v:192.168.3.254
```

### Remote Desktop Through an SSH Tunnel

An alternative remote management method uses SSH local port forwarding through the Proxmox host.

```powershell
ssh -N -L 127.0.0.1:13389:192.168.3.254:3389 root@192.168.1.250
```

With the SSH tunnel active, open another PowerShell window:

```powershell
mstsc /v:127.0.0.1:13389
```

Remote management traffic is controlled by stateful firewall rules on the Proxmox host.

<p align="center">
  <img width="1358" height="691" alt="Windows Server Remote Desktop" src="https://github.com/user-attachments/assets/ef1d672c-120c-4fe3-b2ce-7768bcf4cc82" />
</p>

<p align="center">
  <em>Remote Desktop administration through a Proxmox SSH tunnel.</em>
</p>

## Phase 6 - Installation Verification

### Proxmox Host (pve01)

```bash
qm list
qm config 101
qm listsnapshot 101
```

<p align="center">
  <img width="1445" height="795" alt="image" src="https://github.com/user-attachments/assets/d08c14dd-71d9-4ec3-81bf-165d627dcd15" />
</p>
<p align="center">
  <em>Proxmox CLI verification of Windows Server 2025 virtual hardware, resource allocation, network bridge assignment and snapshot-based recovery points.</em>
</p>

### Windows Server Guest

```powershell
hostname

Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption,Version,BuildNumber

Get-NetIPConfiguration

Get-WindowsFeature |
    Where-Object Installed

Get-NetFirewallProfile
```

### Snapshot Management

Before configuring the Active Directory environment, I created a snapshot named:

`CMDCenter_Pre_AD_Configuration`

This established a baseline recovery point before making further infrastructure changes.

```bash
qm listsnapshot 101
```

Snapshots provide convenient recovery points but are not independent backups.

## Skills Demonstrated

- Windows Server 2025 installation
- Proxmox virtual machine provisioning
- VirtIO storage and network driver configuration
- Virtual hardware and resource management
- Static IPv4 network configuration
- PowerShell administration
- Server Manager administration
- Remote Desktop and SSH port forwarding
- Snapshot-based change management
- Infrastructure verification
- Technical documentation

## Future Improvements

- Independent backup and restoration testing
- Infrastructure performance monitoring
- Verification of QEMU Guest Agent operation
- Least-privilege administrative access
- Continued Active Directory and Group Policy development

---

[Return to Alpha6 Help Desk Lab](../../README.md)
