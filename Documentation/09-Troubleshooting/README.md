# Infrastructure Troubleshooting and Project Validation

## Project Overview

Throughout the development of my Alpha6 home lab, I encountered several technical issues involving virtualization, network connectivity, DNS, Active Directory, Group Policy and Linux administration.

I applied a structured troubleshooting methodology to identify problems, investigate probable causes, implement corrective actions and validate system functionality.

## Troubleshooting Methodology

My troubleshooting procedures follow the CompTIA troubleshooting methodology:

1. Identify the problem.
2. Establish a theory of probable cause.
3. Test the theory to determine the cause.
4. Establish a plan of action and implement the solution.
5. Verify full system functionality and implement preventive measures.
6. Document findings, actions and outcomes.

## Incident Summary

| Incident | Category | Status |
|---|---|---|
| Kali Linux read-only filesystem | Linux Administration | Resolved |
| Kali Linux Remote Desktop session closing | Remote Administration | Resolved, user verified |
| Active Directory domain naming mismatch | Windows Server | Resolved |
| OmniBook unable to reach domain controller | Networking | Resolved |
| Active Directory DNS resolution failure | DNS | Resolved |
| Hyper-V administrative access | Identity and Access Management | Resolved |
| Windows 11 installation input failure | Virtualization | Resolved |
| Hyper-V workstation network connectivity | Networking | Resolved |
| Windows 11 domain join failure | Active Directory | Resolved |
| Server Manager data retrieval errors | Remote Management | Partial resolution |
| Group Policy refresh access denied | Group Policy | Access restored; further review required |

---

<details>
<summary><strong>Incident 01 - Kali Linux Read-Only Filesystem</strong></summary>

### Problem Identification

The Kali Linux virtual machine experienced a read-only root filesystem, preventing normal system operations and service initialization.

### Probable Cause

The root filesystem was not being remounted with read-write permissions during system startup.

### Diagnostic Commands

<details>
<summary><strong>View Linux filesystem and service diagnostics</strong></summary>

```bash
lsblk -f

findmnt /

df -h

cat /etc/fstab

systemctl --failed

systemctl status systemd-remount-fs.service

journalctl -b -u systemd-remount-fs.service
```

</details>

### Corrective Action

I investigated the filesystem mount configuration, systemd remount service and affected service dependencies.

After correcting the startup and service configuration, I restored normal read-write filesystem operation.

### Verification

```bash
findmnt /

systemctl --failed

systemctl status docker --no-pager

systemctl status smbd --no-pager
```

### Outcome

Normal filesystem access and service operation were restored. The precise initiating cause of the filesystem issue was not established.

<!-- Insert Kali filesystem recovery screenshot -->

</details>

---

<details>
<summary><strong>Incident 02 - Kali Linux Remote Desktop Session Closing</strong></summary>

### Problem Identification

The Windows Remote Desktop client successfully connected to Kali Linux, but the graphical session immediately closed after authentication.

I initially investigated the SSH tunnel and possible Windows Defender interference.

### Diagnostic Commands

From the HP OmniBook:

```powershell
Test-NetConnection 127.0.0.1 -Port 23389
```

From Kali Linux:

```bash
sudo tail -n 30 /var/log/xrdp-sesman.log
sudo tail -n 30 /var/log/xrdp.log
tail -n 30 ~/.xsession-errors
loginctl list-sessions
```

### Diagnostic Findings

The SSH tunnel was functioning, and the XRDP service successfully authenticated the Linux user.

However, the XRDP session logs reported:

```text
Window manager exited with non-zero exit code 127.
Window manager exited quickly.
Xorg server closed connection.

/home/david/.xsession: 1: exec: xfce-session: not found
```

An additional private-key permission warning was observed in the XRDP log.

### Root Cause

The XFCE session startup command within the user's `.xsession` configuration file contained a typographical error.

| Configuration | Command |
|---|---|
| Incorrect | `exec xfce-session` |
| Correct | `exec xfce4-session` |

The missing character `4` prevented XRDP from locating the correct XFCE session executable, causing the graphical session to terminate immediately after authentication.

### Corrective Action

I corrected the executable name within the following configuration file:

```text
/home/david/.xsession
```

The corrected configuration was:

```bash
exec xfce4-session
```

### Outcome

- Successfully restored Remote Desktop connectivity to Kali Linux.
- Verified that the XFCE desktop environment initialized correctly.
- Confirmed that the remote desktop session remained active.
- Preserved the existing SSH tunnel and network segmentation.
- Identified the issue as a Linux session configuration error rather than Windows Defender interference.

### Skills Demonstrated

- Linux log analysis
- XRDP troubleshooting
- SSH tunnel verification
- Linux configuration file management
- Root cause analysis
- Remote desktop administration

</details>

---

<details>
<summary><strong>Incident 03 - Active Directory Domain Naming Mismatch</strong></summary>

### Problem Identification

During the initial Windows Server 2025 Active Directory deployment, the configured domain naming information did not match my intended Alpha6 domain structure.

### Diagnostic Commands

```powershell
Get-ADDomain |
    Format-List DNSRoot,NetBIOSName,DistinguishedName

Get-ADForest |
    Format-List Name,RootDomain

Get-ADDomainController
```

### Corrective Action

Before migrating users and computer accounts, I removed the incorrectly configured disposable lab forest and rebuilt Active Directory using the intended domain naming configuration.

### Final Domain Configuration

| Setting | Configuration |
|---|---|
| DNS Domain | CMDCenter.Alpha6.net |
| NetBIOS Name | CommandCenter |
| Domain Controller | CMDCenter |
| IPv4 Address | 192.168.3.254 |

### Verification

```powershell
Get-ADDomain

Get-ADForest

dcdiag /test:DNS

Get-SmbShare -Name SYSVOL,NETLOGON
```

### Outcome

The corrected Active Directory forest was successfully established and validated before the Alpha5 identity migration.

<!-- Insert Active Directory domain and forest verification screenshot -->

</details>

---

<details>
<summary><strong>Incident 04 - OmniBook Unable to Reach the Domain Controller</strong></summary>

### Problem Identification

My HP OmniBook could not communicate with the Windows Server 2025 domain controller hosted on Proxmox.

The two systems were located on separate IPv4 subnets.

### Probable Cause

The required static route and authorized firewall forwarding path were missing.

### Diagnostic Commands

From the OmniBook:

```powershell
Get-NetIPConfiguration

route print -4

tracert -d 192.168.3.254

Test-NetConnection 192.168.3.254 -Port 53
```

From Proxmox:

```bash
ip route

ip -br -4 addr show

sysctl net.ipv4.ip_forward

iptables -L FORWARD -n -v --line-numbers
```

### Corrective Action

I configured a persistent static route through the Proxmox management interface and implemented a stateful firewall exception for the authorized OmniBook-to-domain-controller traffic.

<details>
<summary><strong>View original network configuration commands</strong></summary>

The following commands document the original configuration changes, before the Comcast management network migration.

From elevated PowerShell on the OmniBook:

```powershell
route -p add 192.168.3.0 mask 255.255.255.0 192.168.1.250
```

From Proxmox:

```bash
iptables -I FORWARD 1 -i vmbr0 -o vmbr1 \
-s 192.168.1.197/32 -d 192.168.3.254/32 \
-m conntrack --ctstate NEW,ESTABLISHED,RELATED \
-j ACCEPT
```

</details>

### Verification

```powershell
Test-NetConnection 192.168.3.254 -Port 53

Test-NetConnection 192.168.3.254 -Port 389

Test-NetConnection 192.168.3.254 -Port 445
```

### Outcome

Network connectivity between the physical management workstation and the Alpha6 domain controller was restored.

<!-- Insert routing and firewall verification screenshot -->

</details>

---

<details>
<summary><strong>Incident 05 - Active Directory DNS Resolution Failure</strong></summary>

### Problem Identification

The OmniBook could communicate with the Active Directory DNS server directly, but ordinary domain discovery initially failed.

### Observed Errors

```text
DNS_ERROR_RCODE_NAME_ERROR

1355 ERROR_NO_SUCH_DOMAIN
```

### Diagnostic Commands

<details>
<summary><strong>View DNS troubleshooting commands</strong></summary>

```powershell
Get-DnsClientServerAddress

Resolve-DnsName "CMDCenter.CMDCenter.Alpha6.net" `
    -Server 192.168.3.254

Resolve-DnsName "_ldap._tcp.dc._msdcs.CMDCenter.Alpha6.net" `
    -Type SRV -Server 192.168.3.254

nltest /dsgetdc:CMDCenter.Alpha6.net /force

Get-DnsClientNrptPolicy -Effective
```

</details>

### Root Cause

The OmniBook retained IPv6 DNS resolver addresses supplied by the home router.

These DNS servers did not resolve the internal Alpha6 Active Directory namespace consistently.

### Corrective Action

I configured the domain controller as the IPv4 DNS server and implemented a namespace-specific Name Resolution Policy Table rule.

```powershell
Add-DnsClientNrptRule `
    -Namespace @("CMDCenter.Alpha6.net",".CMDCenter.Alpha6.net") `
    -NameServers "192.168.3.254" `
    -DisplayName "Alpha6 Active Directory DNS"

Clear-DnsClientCache
```

### Verification

```powershell
Resolve-DnsName "_ldap._tcp.dc._msdcs.CMDCenter.Alpha6.net" `
    -Type SRV

nltest /dsgetdc:CMDCenter.Alpha6.net /force
```

### Outcome

Active Directory DNS resolution and domain controller discovery were restored without disabling IPv6.

<!-- Insert DNS resolution failure and successful DC discovery screenshots -->

</details>

---

<details>
<summary><strong>Incident 06 - Hyper-V Administrative Access</strong></summary>

### Problem Identification

After joining my HP OmniBook to the Alpha6 domain, my domain user account required access to the existing Hyper-V infrastructure.

### Diagnostic Commands

```powershell
whoami

whoami /groups

Get-LocalGroupMember -Group "Hyper-V Administrators"
```

### Corrective Action

I added my authorized domain account to the local Hyper-V Administrators group.

```powershell
Add-LocalGroupMember `
    -Group "Hyper-V Administrators" `
    -Member "CommandCenter\DSiuba"
```

### Verification

```powershell
Get-LocalGroupMember -Group "Hyper-V Administrators"

Get-VM

Get-VM | Get-VMHardDiskDrive |
    Format-Table VMName,Path -AutoSize
```

### Outcome

Hyper-V administrative access was restored without reinstalling or importing the existing Alpha5 virtual machines.

<!-- Insert Hyper-V Administrators membership screenshot -->

</details>

---

<details>
<summary><strong>Incident 07 - Windows 11 Installation Input Failure</strong></summary>

### Problem Identification

During Windows 11 installation, the Hyper-V virtual machine experienced unresponsive keyboard and mouse input.

### Corrective Action

I paused and resumed the affected virtual machine through Hyper-V Manager.

### Verification

```powershell
Get-VM -Name "WIN11PRO#2"
```

### Outcome

Keyboard and mouse functionality returned, allowing the Windows 11 installation to complete successfully.

The precise root cause was not established.

</details>

---

<details>
<summary><strong>Incident 08 - Hyper-V Workstation Network Connectivity</strong></summary>

### Problem Identification

The newly installed Windows 11 virtual machine could not reach the Alpha6 domain controller.

### Diagnostic Findings

| Network Setting | Initial Configuration | Corrected Configuration |
|---|---|---|
| Virtual Switch | Default Switch | AD-LAB-NAT |
| IPv4 Address | 172.27.130.163 | 192.168.2.52 |
| Default Gateway | 172.27.128.1 | 192.168.2.1 |
| DNS Server | Default Switch DNS | 192.168.3.254 |

### Diagnostic Commands

```powershell
Get-VMSwitch

Get-NetNat

Get-VMNetworkAdapter -VMName "WIN11PRO#2"

Get-NetIPConfiguration
```

### Corrective Action

I connected the virtual machine to the existing AD-LAB-NAT switch, configured the additional Hyper-V gateway address and assigned static IPv4 and Active Directory DNS settings.

### Verification

<details>
<summary><strong>View Active Directory connectivity test</strong></summary>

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

</details>

### Outcome

All seven tested Active Directory TCP ports became reachable, and the Windows 11 workstation successfully discovered the Alpha6 domain controller.

<!-- Insert Windows 11 connectivity verification screenshot -->

</details>

---

<details>
<summary><strong>Incident 09 - Windows 11 Domain Join Failure</strong></summary>

### Problem Identification

The Windows 11 workstation initially failed to join the Alpha6 domain through PowerShell.

### Observed Error

```text
Failed to join domain CMDCenter.Alpha6.net
Access is denied.
```

### Diagnostic Commands

```powershell
Get-CimInstance Win32_ComputerSystem |
    Format-List Name,Domain,PartOfDomain

nltest /dsgetdc:CMDCenter.Alpha6.net /force

Get-Content "$env:windir\debug\NetSetup.log" -Tail 80
```

### Corrective Action

I verified Active Directory connectivity and completed the domain join through Windows System Properties.

I corrected the domain name entered in the domain field and supplied authorized domain credentials at the separate authentication prompt.

```powershell
sysdm.cpl
```

The exact cause of the original PowerShell access-denied error remained unconfirmed.

### Verification

```powershell
Get-CimInstance Win32_ComputerSystem |
    Format-List Name,Domain,PartOfDomain

Test-ComputerSecureChannel -Verbose

whoami
```

### Outcome

WIN11-ALPHA6-01 successfully joined the Alpha6 domain and authenticated a migrated domain user through Hyper-V Virtual Machine Connection.

<!-- Insert successful domain join screenshot -->

</details>

---

<details>
<summary><strong>Incident 10 - Server Manager Remote Data Retrieval Failure</strong></summary>

### Problem Identification

Server Manager detected the Windows Server 2025 domain controller as online but reported configuration and event log retrieval failures.

### Observed Errors

| Error | Description |
|---|---|
| WMI Access Denied | Remote CIM information could not be retrieved by the standard user |
| WS-Management Envelope Error | Response exceeded the permitted packet size |
| Event Log Access Warning | One or more event logs were inaccessible |

### Diagnostic Commands

<details>
<summary><strong>View WinRM, WMI and Server Manager diagnostics</strong></summary>

```powershell
Test-NetConnection 192.168.3.254 -Port 5985

Test-WSMan CMDCenter.CMDCenter.Alpha6.net `
    -Authentication Kerberos

Get-Service WinRM,Winmgmt

Get-Item WSMan:\localhost\MaxEnvelopeSizekb

Get-WinEvent -ListLog "*ServerManager*" |
    Format-Table LogName,IsEnabled,RecordCount
```

### CIM Session Verification

```powershell
$Session = New-CimSession `
    -ComputerName "CMDCenter.CMDCenter.Alpha6.net" `
    -Authentication Kerberos

Get-CimInstance -CimSession $Session `
    -ClassName Win32_OperatingSystem |
    Select-Object CSName,Caption,Version

Remove-CimSession $Session
```

</details>

### Corrective Action

I configured standard-user Server Manager remoting permissions and investigated WMI namespace authorization, WinRM configuration and event log access.

### Outcome

WinRM connectivity, Kerberos authentication and administrative CIM retrieval were successfully verified.

Complete standard-user Server Manager data retrieval remains a follow-up task.

<!-- Insert Server Manager error notifications screenshot -->

</details>

---

<details>
<summary><strong>Incident 11 - Group Policy Refresh Access Denied</strong></summary>

### Problem Identification

The domain user account on my OmniBook experienced failed user Group Policy updates.

### Observed Error

```text
Event ID: 7320

Error code: 0x5

Group Policy refresh access check failed.
```

### Diagnostic Commands

<details>
<summary><strong>View Group Policy event log and security diagnostics</strong></summary>

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Microsoft-Windows-GroupPolicy/Operational"
    Level = 2,3
    StartTime = (Get-Date).AddHours(-1)
} -MaxEvents 15 |
    Format-List TimeCreated,Id,Message

whoami

$env:USERDOMAIN

whoami /groups

Get-LocalGroupMember -Group "Administrators"

Test-ComputerSecureChannel -Verbose

Test-Path "\\CMDCenter.Alpha6.net\SYSVOL"
```

</details>

### Diagnostic Findings

- Domain controller discovery was successful.
- SYSVOL connectivity was available.
- The computer secure channel was healthy.
- User Group Policy processing returned an access-denied error.
- The local administrator account and domain account operated under different security contexts.

### Corrective Action

I investigated administrative group membership, security tokens, Group Policy delegation and the distinction between local and domain administrator accounts.

Administrative access was restored after changing account membership.

### Verification Commands

```powershell
gpupdate /target:user /force

gpresult /r /scope user

whoami /groups |
    Select-String "Domain Admins|Administrators"
```

### Outcome

Administrative access was restored in the lab. The exact minimum permissions required to resolve the policy refresh failure remain under investigation.

Granting Domain Admins membership is not an appropriate permanent solution for ordinary workstation users. Dedicated administrative accounts and least-privilege delegation remain future improvements.

<!-- Insert Group Policy event log and security token screenshots -->

</details>

---

## Final Infrastructure Validation

### Proxmox Host

```bash
qm list
ip route
ip -br -4 addr show
iptables -L FORWARD -n -v --line-numbers
iptables -t nat -S
qm listsnapshot 100
qm listsnapshot 101
```

### Windows Server 2025

```powershell
Get-ADDomain
Get-ADForest
Get-ADDomainController
Get-ADComputer -Filter *
Get-GPO -All
dcdiag /test:DNS
w32tm /query /status
```

### Windows 11 Domain Workstations

```powershell
hostname
whoami
Get-NetIPConfiguration
Test-ComputerSecureChannel -Verbose
Test-Path "\\CMDCenter.Alpha6.net\SYSVOL"
gpresult /r
```

## Project Validation Results

| Infrastructure Component | Result |
|---|---|
| Proxmox Management | Verified |
| IPv4 Routing | Verified |
| Stateful Firewall | Verified |
| NAT Masquerading | Verified |
| Active Directory DNS | Verified |
| Alpha5 Identity Migration | Verified |
| OmniBook Domain Integration | Verified |
| Hyper-V Workstation Deployment | Verified |
| Domain User Authentication | Verified |
| Computer and User Group Policies | Verified |
| Core RSAT Installation | Verified |
| Standard-User Server Manager Access | Further validation required |
| Independent Backup and Recovery | Future testing |

## Skills Demonstrated

- Structured technical troubleshooting
- Root cause analysis
- Linux system administration
- Windows Server troubleshooting
- PowerShell diagnostics
- Event log analysis
- IPv4 routing and subnetting
- DNS troubleshooting
- Stateful firewall administration
- Hyper-V troubleshooting
- Active Directory authentication
- Group Policy troubleshooting
- Identity and access management
- WinRM, WMI and CIM diagnostics
- Infrastructure validation
- Incident documentation

## Project Outcome

My Alpha6 home lab provides an enterprise-style environment for developing practical IT infrastructure, help desk and systems administration experience.

Each troubleshooting incident strengthened my ability to diagnose technical problems, evaluate possible causes, implement corrective actions and document verified results.

---

[Return to Alpha6 Help Desk Lab](../../README.md)
