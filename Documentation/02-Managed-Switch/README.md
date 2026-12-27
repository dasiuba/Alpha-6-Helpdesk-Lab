# Network Architecture, Routing and Firewall Configuration

## Project Overview

Once I installed my home lab infrastructure, I configured four separate IPv4 subnets to manage internal and external network traffic across my Proxmox and Hyper-V environments.

## Network Addressing

| Network | Purpose |
|---|---|
| 192.168.1.0/24 | Home network and infrastructure management |
| 192.168.2.0/24 | Hyper-V virtual workstation network |
| 192.168.3.0/24 | Alpha6 Active Directory network |
| 192.168.4.0/24 | Kali Linux cybersecurity network |

## Infrastructure Components

| Device | IPv4 Address | Role |
|---|---|---|
| Linksys Router | 192.168.1.1 | Internet gateway |
| HP OmniBook | 192.168.1.197 | Management workstation and Hyper-V host |
| SODOLA Managed Switch | — | Physical network connectivity and VLAN management |
| Proxmox pve01 | 192.168.1.250 | Hypervisor, router, firewall and NAT |
| AD-LAB-NAT | 192.168.2.1 | Hyper-V NAT gateway |
| Windows 11 Pro | 192.168.2.52 | Alpha6 domain workstation |
| Windows Server 2025 | 192.168.3.254 | Active Directory and DNS |
| Kali Linux | 192.168.4.250 | Linux administration and cybersecurity |

## Phase 1 - Windows Routing Configuration

I began by configuring IPv4 forwarding on my Windows 11 HP OmniBook using administrative PowerShell.

```powershell
Set-NetIPInterface -AddressFamily IPv4 -Forwarding Enabled
```

Next, I added a persistent static route to the Alpha6 network.

```powershell
route -p add 192.168.3.0 mask 255.255.255.0 192.168.1.250
```

This instructs my OmniBook to use the Proxmox host at 192.168.1.250 as the next-hop router for the Alpha6 subnet, supporting Remote Desktop, Active Directory authentication and other authorized network services.

### Routing Verification

```powershell
route print -4
Find-NetRoute -RemoteIPAddress 192.168.3.254
```

<p align="center">
  <img width="1069" height="162" alt="Windows Persistent Routing Table" src="https://github.com/user-attachments/assets/07e38cc9-16e4-47bb-a4bb-4be783816b56" />
</p>

<p align="center">
  <em>Verification of the Windows IPv4 routing table and persistent static route.</em>
</p>

## Phase 2 - SODOLA Managed Switch and Network Segmentation

I configured a SODOLA managed switch to organize physical network connectivity and implemented VLAN 20 as part of my Proxmox network configuration.

<p align="center">
  <img src="../../Screenshot 2026-12-26 191308.png" alt="VLAN 20 courtesy SODOLA Managed Switch" />
</p>

<p align="center">
  <em>VLAN 20 courtesy SODOLA Managed Switch</em>
</p>

Within Proxmox, I configured separate Linux virtual bridges for the management, Windows Server and Kali Linux networks.

| Bridge | Network | Interface Address |
|---|---|---|
| vmbr0 | Management network | 192.168.1.250/24 |
| vmbr1 | Alpha6 domain network | 192.168.3.1/24 |
| vmbr2 | Kali Linux cybersecurity network | 192.168.4.1/24 |

The Kali network uses an internal virtual bridge without an assigned physical network adapter.

Communication between network segments is controlled by Proxmox routing and firewall rules.

### Proxmox Network Verification

```bash
ip -br -4 addr show
ip route
cat /etc/network/interfaces
bridge vlan show
```
<p align="center">
  <img src="../../image-1.png" alt="Proxmox network verification" />
</p>

## Phase 3 - Stateful Firewall and NAT Configuration

After installing Proxmox, Kali Linux and Windows Server 2025, I configured a Linux stateful firewall using iptables and persistent firewall rule management.

### Firewall Package Installation

```bash
apt update
apt install iptables iptables-persistent netfilter-persistent
```
<p align="center">
  <img src="../../image-3.png" alt="Firewall package installation" />
</p>

### Enable IPv4 Forwarding

```bash
sysctl -w net.ipv4.ip_forward=1
```

### Firewall Configuration Components

- IPv4 packet forwarding
- Linux virtual bridges
- Stateful connection tracking
- Authorized firewall exceptions
- Private network traffic restrictions
- NAT masquerading
- Persistent firewall rules

The Linux routing table determines the destination path of network traffic, while iptables determines whether forwarded traffic is permitted or denied.

### Stateful Firewall Objectives

- Authorize communication between the HP OmniBook and the Alpha6 domain controller.
- Allow specifically authorized communication between server networks.
- Permit established and related connections.
- Restrict unauthorized access between private network segments.
- Permit outbound internet connectivity for both server virtual machines.
- Block remaining unauthorized forwarding traffic entering or leaving the server networks.

<p align="center">
  <img src="../../image-5.png" alt="IP route and iptables verification" />
</p>

<p align="center">
  <em>IP route and iptables commands displaying destination addresses and accepted/blocked network traffic.</em>
</p>

### NAT Masquerading

NAT masquerading allows both server virtual machines to access external networks through the outgoing Proxmox management interface.

```bash
iptables -t nat -A POSTROUTING \
-s 192.168.3.254/32 -o vmbr0 -j MASQUERADE

iptables -t nat -A POSTROUTING \
-s 192.168.4.250/32 -o vmbr0 -j MASQUERADE
```
<p align="center">
  <img src="../../image-4.png" alt="NAT masquerading verification" />
</p>

<p align="center">
  <em>Security addition: 4.250 and 3.254 are hiding behind vmbr0 (192.168.1.0 network).</em>
</p>

When outbound traffic passes through vmbr0, NAT translates the source IPv4 addresses to the outgoing interface address of 192.168.1.250.

### Save Firewall Configuration

```bash
netfilter-persistent save
```

### Firewall Verification

```bash
qm list
ip route
iptables -L FORWARD -n -v --line-numbers
iptables -t nat -S
systemctl is-enabled netfilter-persistent
```



## Phase 4 - Server Network Configuration

Both server virtual machines were configured with static IPv4 addresses.

| Network Setting | Windows Server 2025 | Kali Linux |
|---|---|---|
| VM ID | 101 | 100 |
| Hostname | CMDCenter | Kali01 |
| IPv4 Address | 192.168.3.254 | 192.168.4.250 |
| Subnet Mask | 255.255.255.0 | 255.255.255.0 |
| Default Gateway | 192.168.3.1 | 192.168.4.1 |
| DNS Server | 192.168.3.254 | 1.1.1.1 |
| Network Bridge | vmbr1 | vmbr2 |

Windows Server 2025 provides DNS services for my Alpha6 Active Directory environment.

### Windows Server Network Verification

```powershell
Get-NetIPConfiguration
Get-NetRoute -AddressFamily IPv4
Get-DnsClientServerAddress
```

<p align="center">
  <img src="../../image-6.png" alt="Windows Server network verification" />
</p>

### Kali Linux Network Verification

```bash
nmcli connection show
ip -br -4 addr show
ip route
```
<p align="center">
  <img src="../../image-7.png" alt="Kali Linux network verification" />
</p>

## Phase 5 - SSH Jump Host and Remote Desktop

To maintain restricted direct access to the Kali network, I configured remote administration through the Proxmox SSH jump host.

### Proxmox SSH Administration

From my HP OmniBook:

```powershell
ssh root@192.168.1.250
```

### Kali Linux SSH Jump Host

```powershell
ssh -J root@192.168.1.250 david@192.168.4.250
```

This allows me to access Kali Linux through Proxmox without permitting unrestricted forwarding between the management and cybersecurity networks.

### Remote Desktop Through SSH Tunneling

I established SSH local port forwarding for both server virtual machines.

```powershell
ssh -N -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 `
-L 127.0.0.1:13389:192.168.3.254:3389 `
-L 127.0.0.1:23389:192.168.4.250:3389 `
root@192.168.1.250
```

| Server | Local RDP Address | Destination |
|---|---|---|
| Windows Server 2025 | 127.0.0.1:13389 | 192.168.3.254:3389 |
| Kali Linux | 127.0.0.1:23389 | 192.168.4.250:3389 |

With the SSH tunnel running, I opened a separate PowerShell window to establish Remote Desktop connections.

### Windows Server Remote Desktop

```powershell
mstsc /v:127.0.0.1:13389
```

### Kali Linux Remote Desktop

```powershell
mstsc /v:127.0.0.1:23389
```

### SSH Tunnel Verification

```powershell
Test-NetConnection 127.0.0.1 -Port 13389
Test-NetConnection 127.0.0.1 -Port 23389
```
<p align="center">
  <img src="../../image-8.png" alt="SSH tunnel verification" />
</p>

## Phase 6 - Hyper-V Network Integration

I integrated my Hyper-V Windows 11 Pro workstation with the Alpha6 domain using an internal virtual switch named AD-LAB-NAT and Windows Network Address Translation.

### Hyper-V Host Configuration

The AD-LAB-NAT network uses the 192.168.2.0/24 subnet.

I configured the Hyper-V virtual network adapter with the gateway address of 192.168.2.1.

```powershell
New-NetIPAddress `
    -InterfaceAlias "vEthernet (AD-LAB-NAT)" `
    -IPAddress "192.168.2.1" `
    -PrefixLength 24
```

The existing NAT configuration was named AD-LAB-NAT.

### Hyper-V Network Verification

```powershell
Get-VMSwitch
Get-NetNat
Get-NetIPConfiguration
```
<p align="center">
  <img src="../../image-9.png" alt="Hyper-V network verification" />
</p>

<p align="center">
  <em>OmniBook AD-Lab-NAT for Hyper-V internet address information.</em>
</p>

### Virtual Machine Network Adapter

I connected my Windows 11 Pro virtual machine to the AD-LAB-NAT virtual switch.

```powershell
Connect-VMNetworkAdapter `
    -VMName "WIN11PRO#2" `
    -SwitchName "AD-LAB-NAT"
```

### Virtual Network Adapter Verification

```powershell
Get-VMNetworkAdapter -VMName "WIN11PRO#2" |
    Format-Table VMName,SwitchName,Status
```
<p align="center">
  <img src="../../image-10.png" alt="Hyper-V virtual machine switch name" />
</p>

<p align="center">
  <em>WIN11PRO#2 Hyper-V virtual machine switch name.</em>
</p>

## Phase 7 - Windows 11 Domain Workstation Configuration

Inside my Windows 11 Pro Hyper-V virtual machine, I configured static IPv4 addressing and assigned the Alpha6 domain controller as the DNS server.

| Network Setting | Configuration |
|---|---|
| Computer Name | WIN11-ALPHA6-01 |
| Virtual Switch | AD-LAB-NAT |
| IPv4 Address | 192.168.2.52 |
| Prefix Length | 24 |
| Default Gateway | 192.168.2.1 |
| DNS Server | 192.168.3.254 |
| Domain | CMDCenter.Alpha6.net |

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
```
<p align="center">
  <img src="../../image-11.png" alt="Domain workstation network configuration" />
</p>

Hyper-V NAT translates outbound virtual workstation traffic through the HP OmniBook, which uses its persistent static route to reach the Alpha6 domain controller through Proxmox.

## Phase 8 - Network and Domain Connectivity Verification

### Active Directory TCP Port Verification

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

### DNS Service Record Verification

```powershell
Resolve-DnsName "_ldap._tcp.dc._msdcs.CMDCenter.Alpha6.net" `
    -Type SRV
```

### Domain Controller Discovery

```powershell
nltest /dsgetdc:CMDCenter.Alpha6.net /force
```

### Domain Membership and Authentication

```powershell
Get-CimInstance Win32_ComputerSystem |
    Format-List Name,Domain,PartOfDomain

Test-ComputerSecureChannel -Verbose

Test-Path "\\CMDCenter.Alpha6.net\SYSVOL"

whoami

gpresult /r
```

I successfully validated network communication, DNS resolution, domain membership and user authentication between my Hyper-V Windows 11 workstation and my Proxmox-hosted Windows Server 2025 domain controller.

<p align="center">
  <img width="691" height="987" alt="Windows 11 Domain Validation" src="https://github.com/user-attachments/assets/59c6c698-33b2-4d03-b79b-07045f809657" />
</p>

<p align="center">
  <em>PowerShell validation of Alpha6 domain membership, SYSVOL connectivity and security group membership.</em>
</p>

## Skills Demonstrated

- IPv4 addressing and subnetting
- Static and persistent routing
- Managed switch administration
- VLAN configuration
- Network segmentation
- Linux virtual bridge configuration
- Proxmox infrastructure administration
- Hyper-V virtual networking
- Stateful firewall administration
- iptables and connection tracking
- Network Address Translation
- SSH jump host configuration
- SSH local port forwarding
- Remote Desktop administration
- Active Directory connectivity
- DNS troubleshooting
- PowerShell and Linux administration
- Infrastructure verification
- Technical documentation

## Future Improvements

- Verify end-to-end VLAN configuration
- Review and optimize firewall rules
- Implement centralized network monitoring
- Configure firewall logging
- Validate IPv6 network security
- Perform firewall backup and recovery testing
- Implement dedicated non-root SSH administrative accounts

---

[Return to Alpha6 Help Desk Lab](../../README.md)
