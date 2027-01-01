# Windows 11 Pro Deployment and Domain Integration

## Project Overview

I deployed a new Windows 11 Pro virtual machine on my HP OmniBook using Microsoft Hyper-V.

The objective was to establish a domain-joined workstation within the Alpha6 Active Directory environment while preserving my existing Alpha5 virtual machines.

<p align="center">
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/172813c2-8c70-474b-a163-6460f7ea2576" />
</p>
<p align="center">
This project demonstrates Windows operating system deployment, virtual networking, Active Directory integration, Group Policy administration and technical troubleshooting.
</p>
## Project Information

| Record | Details |
|---|---|
| Hypervisor | Microsoft Hyper-V |
| Hyper-V Host | HP OmniBook (DAVID) |
| VM Name | WIN11PRO#2 |
| Computer Name | WIN11-ALPHA6-01 |
| Operating System | Windows 11 Pro |
| Virtual Switch | AD-LAB-NAT |
| Domain | CMDCenter.Alpha6.net |
| Domain Controller | Windows Server 2025 |
| Status | Installed, domain joined and authenticated |

## Phase 1 - Virtual Machine Installation

I created a new Windows 11 virtual machine using Hyper-V Manager and attached the Windows 11 installation ISO.

I completed the operating system installation using a local Net-Admin account before joining the workstation to Active Directory.

### Hyper-V Virtual Machine Verification

From the HP OmniBook:

```powershell
Get-VM -Name "WIN11PRO#2"

Get-VMProcessor -VMName "WIN11PRO#2"

Get-VMMemory -VMName "WIN11PRO#2"

Get-VMHardDiskDrive -VMName "WIN11PRO#2"

Get-VMDvdDrive -VMName "WIN11PRO#2"

Get-VMFirmware -VMName "WIN11PRO#2"

Get-VMSecurity -VMName "WIN11PRO#2"
```

<p align="center">
   <img width="737" height="249" alt="image" src="https://github.com/user-attachments/assets/924567d0-0b61-44f9-a72c-2254c5b0fd76" />
</p>

<p align="center">
  <em> Traceroute from Hyper-V Windows 11 Active Directory client on the 192.168.2.0/24 network, communicating with the Proxmox-hosted Windows Server 2025 domain controller on the 192.168.3.0/24 network.</em>
</p>

### Installation Troubleshooting

During installation, the virtual machine initially experienced unresponsive keyboard and mouse input.

I paused and resumed the virtual machine, which restored input functionality and allowed me to complete the Windows installation.

The exact root cause of the input issue was not established.

## Phase 2 - Hyper-V Virtual Network Configuration

My existing Hyper-V infrastructure uses an internal virtual switch named AD-LAB-NAT with Network Address Translation.

### Existing Hyper-V Configuration

```powershell
Get-VMSwitch |
    Format-Table Name,SwitchType

Get-NetNat |
    Format-Table Name,InternalIPInterfaceAddressPrefix

Get-VMNetworkAdapter -VMName "WIN11PRO#2" |
    Format-Table VMName,SwitchName,Status
```

The new Windows 11 virtual machine was initially connected to the Default Switch.

<p align="center">
  <img width="776" height="589" alt="Hyper-V NAT network configuration" src="https://github.com/user-attachments/assets/8e843116-6615-469f-85f4-19d7a6851e05" />
</p>

<p align="center">
  <em>Windows NAT configuration using the dedicated Hyper-V 192.168.2.0/24 private subnet, separate from the physical management network at 192.168.1.0/24.</em>
</p>

I connected the virtual machine to the existing AD-LAB-NAT internal switch to establish communication with the Alpha6 network.

```powershell
Connect-VMNetworkAdapter `
    -VMName "WIN11PRO#2" `
    -SwitchName "AD-LAB-NAT"
```

### Virtual Switch Verification

```powershell
Get-VM | Get-VMNetworkAdapter |
    Format-Table VMName,SwitchName,IPAddresses -AutoSize
```

## Phase 3 - Hyper-V Gateway Configuration

I configured an additional gateway address on the OmniBook's AD-LAB-NAT virtual network adapter while preserving the existing IPv4 address used by my legacy lab.

```powershell
New-NetIPAddress `
    -InterfaceAlias "vEthernet (AD-LAB-NAT)" `
    -IPAddress "192.168.2.1" `
    -PrefixLength 24
```

### Gateway and NAT Verification

```powershell
Get-NetIPAddress `
    -InterfaceAlias "vEthernet (AD-LAB-NAT)" `
    -AddressFamily IPv4

Get-NetNat
```

| Network Setting | Configuration |
|---|---|
| Virtual Switch | AD-LAB-NAT |
| NAT Network | 192.168.2.0/24 |
| Existing Host Address | 192.168.2.36 |
| New Workstation Gateway | 192.168.2.1 |
| NAT Status | Active |

This configuration preserved the existing Alpha5 virtual environment without requiring a separate NAT network.

<p align="center">
  <img width="721" height="755" alt="Hyper-V gateway and NAT verification" src="https://github.com/user-attachments/assets/7a488ba2-845c-4e01-94b3-d3280ace39aa" />
</p>

<p align="center">
  <em>PowerShell verification of the AD-LAB-NAT gateway addresses and active NAT configuration.</em>
</p>

## Phase 4 - Windows 11 Network Configuration

Inside the new Windows 11 virtual machine, I configured static IPv4 addressing and assigned the Alpha6 domain controller as the DNS server.

| Network Setting | Configuration |
|---|---|
| Network Adapter | Ethernet |
| IPv4 Address | 192.168.2.52 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.2.1 |
| DNS Server | 192.168.3.254 |
| Virtual Switch | AD-LAB-NAT |

### Static IPv4 Configuration

```powershell
New-NetIPAddress `
    -InterfaceAlias "Ethernet" `
    -IPAddress "192.168.2.52" `
    -PrefixLength 24 `
    -DefaultGateway "192.168.2.1"
```

### DNS Configuration

```powershell
Set-DnsClientServerAddress `
    -InterfaceAlias "Ethernet" `
    -ServerAddresses "192.168.3.254"

Clear-DnsClientCache

Get-NetIPConfiguration
```

The virtual workstation communicates with the Alpha6 domain controller through Hyper-V NAT, the OmniBook's persistent static route and the Proxmox stateful firewall.

### Network Traffic Flow

```mermaid
flowchart TD
    A["WIN11-ALPHA6-01<br/>192.168.2.52"]
    B["Hyper-V AD-LAB-NAT<br/>192.168.2.1"]
    C["HP OmniBook<br/>192.168.1.197"]
    D["Proxmox pve01<br/>192.168.1.250"]
    E["vmbr1<br/>192.168.3.1"]
    F["CMDCenter<br/>192.168.3.254"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

<p align="center">
  <img width="917" height="238" alt="Windows 11 static IPv4 and DNS configuration" src="https://github.com/user-attachments/assets/7ba9d21a-b9a8-47e2-bc4a-0a094ca833a4" />
</p>

<p align="center">
  <em>Windows 11 domain client IPv4 address, default gateway and Active Directory DNS configuration.</em>
</p>

## Phase 5 - Active Directory Connectivity Verification

Before joining the domain, I verified network connectivity to the Windows Server 2025 domain controller.

```powershell
$Ports = 53,88,135,389,445,464,3268

foreach ($Port in $Ports) {
    [PSCustomObject]@{
        Port = $Port
        Reachable = Test-NetConnection `
            -ComputerName 192.168.3.254 `
            -Port $Port `
            -InformationLevel Quiet
    }
}
```

### Connectivity Results

| TCP Port | Service | Result |
|---|---|---|
| 53 | DNS | True |
| 88 | Kerberos | True |
| 135 | RPC Endpoint Mapper | True |
| 389 | LDAP | True |
| 445 | SMB | True |
| 464 | Kerberos Password Change | True |
| 3268 | Global Catalog | True |

### DNS and Domain Controller Discovery

```powershell
Resolve-DnsName "_ldap._tcp.dc._msdcs.CMDCenter.Alpha6.net" `
    -Type SRV

nltest /dsgetdc:CMDCenter.Alpha6.net /force
```

All seven TCP connectivity tests passed, and the workstation successfully discovered the Alpha6 domain controller.

<!-- Insert Active Directory connectivity and DNS verification screenshot -->

## Phase 6 - Computer Naming and Domain Join

I renamed the Windows 11 virtual workstation to follow my Alpha6 workstation naming convention.

```powershell
Rename-Computer -NewName "WIN11-ALPHA6-01" -Restart
```

### Computer Name Verification

```powershell
Get-CimInstance Win32_ComputerSystem |
    Format-List Name,Domain,PartOfDomain
```

### PowerShell Domain Join Attempt

I initially attempted to join the workstation to the domain using PowerShell.

```powershell
Add-Computer `
    -DomainName "CMDCenter.Alpha6.net" `
    -Credential (Get-Credential "CommandCenter\Administrator")
```

The initial domain join returned an Access Denied error. The exact cause was not established.

### Domain Join Troubleshooting

I completed the domain join through the Windows System Properties interface.

```powershell
sysdm.cpl
```

1. Select the Computer Name tab.
2. Click Change.
3. Select Domain.
4. Enter CMDCenter.Alpha6.net.
5. Enter authorized domain credentials when prompted.
6. Confirm successful domain membership.
7. Restart the workstation.

The domain join completed successfully.

### Cross-Platform Remote Administration

My HP OmniBook serves as a management workstation for both Hyper-V and Proxmox.

Using SSH local port forwarding through pve01, I established Remote Desktop access to Windows Server 2025.

```powershell
ssh -N -L 127.0.0.1:13389:192.168.3.254:3389 root@192.168.1.250
```

From a separate PowerShell window:

```powershell
mstsc /v:127.0.0.1:13389
```

<p align="center">
 <img width="1918" height="1199" alt="image" src="https://github.com/user-attachments/assets/a5c89f4a-3626-4d9d-83e0-ae1594ba2ce3" />
</p>

<p align="center">
  <em>PowerShell validation of a multi-host virtualization environment demonstrating IPv4 routing across three network segments:

HP OmniBook: Windows management workstation hosting Hyper-V and the Windows 11 Alpha6 domain client (192.168.2.0/24).
BOSGAME Mini PC: Dedicated Proxmox VE Type 1 hypervisor hosting Windows Server 2025 (CMDCenter), the Active Directory Domain Controller and DNS server (192.168.3.254).
Physical Management Network: 192.168.1.0/24, connecting the OmniBook and Proxmox host.

The screenshot documents host identification, IPv4 routing tables, and domain controller configuration across separate physical virtualization hosts..</em>
</p>

## Phase 7 - Active Directory Computer Management

After joining the domain, I organized the workstation within my Active Directory Workstations organizational unit.

### Domain Controller Verification

From CMDCenter:

```powershell
Get-ADComputer -Identity "WIN11-ALPHA6-01" |
    Format-List Name,DNSHostName,Enabled,DistinguishedName

Get-ADOrganizationalUnit -Filter 'Name -eq "Workstations"'
```

Organizing the computer within the Workstations OU allowed me to apply dedicated computer configuration Group Policies.

<p align="center">
  <img width="1457" height="662" alt="Active Directory Workstations organizational unit" src="https://github.com/user-attachments/assets/5a1fb5d8-9c7a-4b23-bf78-5b7a1aec0726" />
</p>

<p align="center">
  <em>Active Directory Users and Computers displaying the Workstations organizational unit.</em>
</p>

## Phase 8 - Remote Desktop Access Group Policy

I manually created a Group Policy Object named Remote Desktop Access and linked it to the Workstations OU.

The policy adds authorized departmental security groups to the local Remote Desktop Users group on member workstations.

### Group Policy Configuration

```text
Computer Configuration
└── Preferences
    └── Control Panel Settings
        └── Local Users and Groups
```

| Setting | Configuration |
|---|---|
| GPO Name | Remote Desktop Access |
| Linked OU | Workstations |
| Action | Update |
| Local Group | Remote Desktop Users |
| Delete Existing Members | Disabled |

### Authorized Security Groups

- CommandCenter\IT Users
- CommandCenter\HR Users
- CommandCenter\Test Users

### Group Policy Verification

From elevated PowerShell on WIN11-ALPHA6-01:

```powershell
gpupdate /force

Get-LocalGroupMember -Group "Remote Desktop Users"

gpresult /r /scope computer
```

<p align="center">
  <img width="947" height="821" alt="Remote Desktop Access Group Policy verification" src="https://github.com/user-attachments/assets/d17fad4b-9948-42dd-b854-0771ea4755b1" />
</p>

<p align="center">
  <em>Verification of the Remote Desktop Access computer configuration GPO and authorized departmental security group memberships.</em>
</p>

Additional Group Policy configuration and RSAT deployment are documented separately.

## Phase 9 - Domain User Authentication

I successfully authenticated to the Windows 11 virtual workstation using a migrated Alpha6 domain user account belonging to the IT Users security group.

The authentication test was performed through Hyper-V Virtual Machine Connection.

### User Authentication Verification

```powershell
whoami

$env:LOGONSERVER

Get-CimInstance Win32_ComputerSystem |
    Format-List Name,Domain,PartOfDomain

Test-ComputerSecureChannel -Verbose

Test-Path "\\CMDCenter.Alpha6.net\SYSVOL"
```

### User Group Policy and Security Group Verification

```powershell
gpresult /r /scope user
```

### Deployment Results

| Verification | Result |
|---|---|
| Computer Name | WIN11-ALPHA6-01 |
| Domain | CMDCenter.Alpha6.net |
| Computer Domain Membership | True |
| Domain User Authentication | Successful |
| IT Users Security Group | Verified |
| Computer Group Policy | Verified |
| Hyper-V Console Login | Successful |

<p align="center">
  <img width="691" height="987" alt="Windows 11 Alpha6 domain validation" src="https://github.com/user-attachments/assets/59c6c698-33b2-4d03-b79b-07045f809657" />
</p>

<p align="center">
  <em>PowerShell verification of Windows 11 domain membership, SYSVOL connectivity and IT Users security group membership.</em>
</p>

## Phase 10 - Hyper-V Integration Services

Windows 11 includes Hyper-V integration components that support guest management and communication with the virtualization host.

### Integration Services Verification

From the HP OmniBook:

```powershell
Get-VMIntegrationService -VMName "WIN11PRO#2" |
    Format-Table Name,Enabled,PrimaryStatusDescription
```

Hyper-V Enhanced Session Mode provides additional capabilities, including clipboard sharing, display configuration and device redirection.

Direct Remote Desktop connectivity from the OmniBook to the virtual machine was not required for this deployment because successful domain authentication was verified through Hyper-V.

<!-- Insert Hyper-V Integration Services screenshot -->

## Skills Demonstrated

- Windows 11 Pro installation
- Hyper-V virtual machine provisioning
- Virtual hardware management
- Internal virtual switch configuration
- Network Address Translation
- Static IPv4 addressing
- DNS configuration and troubleshooting
- Active Directory domain integration
- Computer account administration
- Organizational unit management
- Group Policy configuration
- Security group administration
- Domain user authentication
- SSH tunneling
- Cross-platform remote administration
- PowerShell troubleshooting
- Technical documentation

## Project Outcome

Successfully deployed a Windows 11 Pro virtual workstation within the Alpha6 Active Directory environment.

The workstation communicates with a Proxmox-hosted Windows Server 2025 domain controller through the HP OmniBook's Hyper-V NAT network, demonstrating interoperability between two virtualization platforms.

## Future Improvements

- Independent virtual machine backup and recovery testing
- Additional workstation Group Policy configuration
- RSAT deployment
- Centralized endpoint management
- Software deployment and patch management
- Additional help desk troubleshooting scenarios

---

[Return to Alpha6 Help Desk Lab](../../README.md)
