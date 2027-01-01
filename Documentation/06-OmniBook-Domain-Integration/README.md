# HP OmniBook Domain Integration

## Project Overview

I integrated my HP OmniBook management workstation into my new Alpha6 Active Directory environment while preserving my existing Hyper-V infrastructure.

The project involved configuring persistent network routing, stateful firewall exceptions, DNS resolution, domain authentication and local Hyper-V management permissions.

<p align="center">
    <img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/e6880d9a-7ddb-482c-a4cc-0e8fd33167eb" />
</p>
<p align="center">
 <em> Architecture overview of my Alpha6 home lab, integrating Microsoft Hyper-V and Proxmox VE across separate physical hosts. The environment includes a Windows 11 domain client, Windows Server 2025 Active Directory Domain Controller, and an isolated Kali Linux security-testing VM. Proxmox provides inter-subnet routing, stateful firewall controls, and NAT for the segmented 192.168.3.0/24 and 192.168.4.0/24 networks.</em>
</p>

## Project Information

| Record | Details |
|---|---|
| Computer | HP OmniBook |
| Hostname | DAVID |
| Operating System | Windows 11 Pro |
| Previous Membership | WORKGROUP |
| Domain | CMDCenter.Alpha6.net |
| Domain Controller | CMDCenter |
| Domain Controller IP | 192.168.3.254 |
| Proxmox Host | pve01 |
| Status | Domain joined and authenticated |

## Phase 1 - Workstation Preparation

Before joining the Alpha6 domain, I verified my existing computer configuration, network adapters, local administrator access and BitLocker status.

```powershell
Get-CimInstance Win32_ComputerSystem |
    Format-List Name,Domain,PartOfDomain

Get-NetIPConfiguration

Get-LocalGroupMember -Group "Administrators"

manage-bde -status C:
```

<!-- Insert workstation baseline screenshot -->

## Phase 2 - Network Routing Configuration

My HP OmniBook and Windows Server 2025 domain controller reside on separate IPv4 subnets.

| Network Setting | Configuration |
|---|---|
| OmniBook Interface | Ethernet 2 |
| OmniBook IPv4 Address | 192.168.1.197 |
| Default Gateway | 192.168.1.1 |
| Proxmox Management IP | 192.168.1.250 |
| Alpha6 Network | 192.168.3.0/24 |
| Domain Controller | 192.168.3.254 |

I configured a persistent static route so traffic destined for the Alpha6 network would use Proxmox as the next-hop router.

```powershell
route -p add 192.168.3.0 mask 255.255.255.0 192.168.1.250
```

### Routing Verification

```powershell
route print -4

Find-NetRoute -RemoteIPAddress 192.168.3.254

tracert -d 192.168.3.254
```

<p align="center">
  <img width="1138" height="436" alt="Windows routing and traceroute verification" src="https://github.com/user-attachments/assets/428052cf-652b-4f80-ba54-0b1c5502f254" />
</p>

<p align="center">
  <em>PowerShell verification of the persistent IPv4 route and traceroute from the OmniBook through Proxmox to the Alpha6 domain controller.</em>
</p>

## Phase 3 - Proxmox Firewall Configuration

The existing Proxmox forwarding rules initially prevented my OmniBook from communicating with the Alpha6 domain controller.

I created a stateful firewall exception permitting traffic between the authorized management workstation and domain controller.

The following command documents the original firewall configuration change.

```bash
iptables -I FORWARD 1 -i vmbr0 -o vmbr1 \
-s 192.168.1.197/32 -d 192.168.3.254/32 \
-m conntrack --ctstate NEW,ESTABLISHED,RELATED \
-j ACCEPT
```

### Firewall Verification

```bash
iptables -L FORWARD -n -v --line-numbers
iptables -S FORWARD
iptables -t nat -S
systemctl is-enabled netfilter-persistent
```

The existing established and related connection rule permitted return traffic from the domain controller.

<p align="center">
  <img width="1164" height="461" alt="Proxmox firewall rule verification" src="https://github.com/user-attachments/assets/cdf8ecb1-2321-4732-ad74-c3fa561afb18" />
</p>

<p align="center">
  <em>Stateful forwarding exception permitting the authorized OmniBook to communicate with Windows Server on the Alpha6 subnet. The rule is scoped by host addresses and interfaces, not by individual service ports.</em>
</p>

## Phase 4 - Active Directory Network Connectivity

After configuring routing and firewall exceptions, I verified connectivity to the domain controller using PowerShell.

```powershell
$Ports = 53,88,135,389,445,464,3268,3389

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
| 53 | DNS | Successful |
| 88 | Kerberos | Successful |
| 135 | RPC Endpoint Mapper | Successful |
| 389 | LDAP | Successful |
| 445 | SMB / SYSVOL | Successful |
| 464 | Kerberos Password Change | Successful |
| 3268 | Global Catalog | Successful |
| 3389 | Remote Desktop | Successful |

<p align="center">
  <img width="781" height="561" alt="Active Directory TCP connectivity tests" src="https://github.com/user-attachments/assets/37dbabc4-684a-45c9-b721-4c1e033e783c" />
</p>

<p align="center">
  <em>Successful TCP connectivity tests to the domain controller, including DNS, Kerberos, LDAP, SMB and Remote Desktop.</em>
</p>

## Phase 5 - DNS Configuration and Troubleshooting

I configured the Alpha6 domain controller as the DNS server for my OmniBook.

```powershell
Set-DnsClientServerAddress `
    -InterfaceAlias "Ethernet 2" `
    -ServerAddresses 192.168.3.254

Clear-DnsClientCache
```

### DNS Verification

```powershell
Resolve-DnsName "CMDCenter.CMDCenter.Alpha6.net" `
    -Type A -Server 192.168.3.254

Resolve-DnsName "_ldap._tcp.dc._msdcs.CMDCenter.Alpha6.net" `
    -Type SRV -Server 192.168.3.254
```

### DNS Resolution Issue

Although direct DNS queries against the domain controller succeeded, ordinary domain name resolution initially failed.

The OmniBook retained IPv6 DNS server addresses supplied by my home router, which caused inconsistent resolution of the Alpha6 domain namespace.

### Name Resolution Policy Table (NRPT)

I configured a namespace-specific DNS resolution policy to direct Alpha6 domain queries to the internal Active Directory DNS server without disabling IPv6.

```powershell
Add-DnsClientNrptRule `
    -Namespace @("CMDCenter.Alpha6.net",".CMDCenter.Alpha6.net") `
    -NameServers "192.168.3.254" `
    -DisplayName "Alpha6 Active Directory DNS"
```

### NRPT and Domain Controller Verification

```powershell
Get-DnsClientNrptPolicy -Effective

Clear-DnsClientCache

Resolve-DnsName "CMDCenter.CMDCenter.Alpha6.net"

nltest /dsgetdc:CMDCenter.Alpha6.net /force
```

The domain controller was successfully discovered after resolving the DNS configuration issue.

## Phase 6 - Active Directory Domain Join

Before joining the domain, I verified time synchronization with the domain controller.

```powershell
w32tm /stripchart /computer:192.168.3.254 /samples:5 /dataonly
```

<p align="center">
  <img width="1810" height="1064" alt="Domain discovery DNS and time verification" src="https://github.com/user-attachments/assets/b976cb1a-7283-460b-8c91-6e7eb1c0a59d" />
</p>

<p align="center">
  <em>DNS A and SRV record resolution, successful domain controller discovery and pre-join time verification.</em>
</p>

I then joined my OmniBook to the Alpha6 Active Directory domain using authorized domain credentials.

```powershell
Add-Computer `
    -DomainName "CMDCenter.Alpha6.net" `
    -Credential (Get-Credential) `
    -Restart
```

After restarting, I successfully authenticated using my migrated Alpha6 domain account.

### Domain Login Verification

```powershell
whoami

$env:LOGONSERVER

Get-CimInstance Win32_ComputerSystem |
    Format-List Name,Domain,PartOfDomain

Test-ComputerSecureChannel -Verbose

Test-Path "\\CMDCenter.Alpha6.net\SYSVOL"
```

### Verification Results

| Verification | Result |
|---|---|
| Computer Name | DAVID |
| Domain | CMDCenter.Alpha6.net |
| Part of Domain | True |
| Domain Authentication | Successful |
| Secure Channel | Healthy |
| SYSVOL Connectivity | Successful |

## Phase 7 - Active Directory Computer Verification

From CMDCenter, I verified that my physical OmniBook was registered as an Active Directory computer object.

```powershell
Get-ADComputer -Filter * |
    Format-Table Name,DNSHostName,Enabled
```

<!-- Optional: insert Active Directory computer inventory screenshot -->

## Phase 8 - Restore Hyper-V Administration

After joining my OmniBook to the new domain, I needed to retain administrative access to my original Hyper-V lab environment.

I assigned my domain account to the local Hyper-V Administrators group.

```powershell
Add-LocalGroupMember `
    -Group "Hyper-V Administrators" `
    -Member "CommandCenter\DSiuba"
```

### Local Group Verification

```powershell
Get-LocalGroupMember -Group "Hyper-V Administrators"

whoami /groups |
    Select-String "Hyper-V Administrators"
```

### Existing Virtual Machine and Storage Verification

```powershell
Get-VM

Get-VM | Get-VMHardDiskDrive |
    Format-Table VMName,Path -AutoSize

Get-Volume -DriveLetter S
```

My existing Alpha5 virtual machines remained available through Hyper-V, with virtual storage located on my external SSK SSD.

<p align="center">
  <img width="1337" height="805" alt="Hyper-V administration verification" src="https://github.com/user-attachments/assets/b5c459df-84cb-4127-b45e-fccd123d60b1" />
</p>

<p align="center">
  <em>Verification of continued access to the existing Hyper-V lab after joining the Alpha6 domain.</em>
</p>

## Phase 9 - Group Policy Verification

I verified domain user settings, applied Group Policy Objects and security group memberships.

```powershell
gpresult /r /scope user
```

<p align="center">
  <img width="883" height="942" alt="User Group Policy results" src="https://github.com/user-attachments/assets/b3f0db8c-9d3f-418e-b678-5402ccec3082" />
</p>

<p align="center">
  <em>User-side Group Policy results and security group membership.</em>
</p>

For computer configuration policies, from elevated PowerShell:

```powershell
gpresult /r /scope computer
```

Custom Group Policy Objects and RSAT deployment are documented separately.

<p align="center">
  <img width="850" height="698" alt="Computer Group Policy results" src="https://github.com/user-attachments/assets/383b608f-998b-4eea-99b2-73856702711c" />
</p>

<p align="center">
  <em>Computer-side Group Policy results from an elevated PowerShell session.</em>
</p>

## Skills Demonstrated

- Windows workstation domain integration
- Active Directory authentication
- Persistent IPv4 routing
- Stateful firewall administration
- DNS configuration and troubleshooting
- Name Resolution Policy Table (NRPT)
- Kerberos connectivity verification
- Active Directory computer management
- Secure channel validation
- Local security group administration
- Hyper-V management
- PowerShell administration
- Technical troubleshooting and documentation

## Project Outcome

Successfully integrated my HP OmniBook into the Alpha6 Active Directory domain while maintaining access to my existing Hyper-V lab and Proxmox infrastructure.

The OmniBook now serves as a centralized management workstation for both virtualization environments.

## Future Improvements

- Verify firewall and routing persistence after restart
- Implement least-privilege administrative access
- Configure dedicated workstation Group Policies
- Deploy RSAT management tools
- Implement centralized endpoint management

---

[Return to Alpha6 Help Desk Lab](../../README.md)
