# Group Policy and RSAT Administration

## Project Overview

I implemented centralized Windows workstation administration within my Alpha6 Active Directory environment using Group Policy Objects, PowerShell automation and Remote Server Administration Tools (RSAT).

Rather than importing Group Policy Objects from my previous Alpha5 environment, I manually recreated and configured policies to develop practical experience with policy deployment, security filtering, delegation and troubleshooting.

## Project Information

| Record | Details |
|---|---|
| Active Directory Domain | CMDCenter.Alpha6.net |
| Domain Controller | CMDCenter |
| Operating System | Windows Server 2025 Datacenter |
| Management Workstation | HP OmniBook (DAVID) |
| Test Workstation | WIN11-ALPHA6-01 |
| Administration Tools | GPMC, ADUC, Server Manager, PowerShell |
| Deployment Method | Active Directory Group Policy |

## Group Policy Inventory

| Group Policy Object | Configuration Scope | Purpose |
|---|---|---|
| Remote Desktop Access | Computer | Authorized remote desktop group membership |
| Computer Privacy & Telemetry | Computer | Reduce optional diagnostic data and activity tracking |
| User Privacy GPO | User | Configure user privacy preferences |
| Windows 11 - RSAT Deployment | Computer | Automated RSAT installation |
| RSAT Desktop Shortcuts | User | Administrative tool shortcuts |
| UAC Security Settings | Computer | Control administrative elevation |

<details>
<summary><strong>View Group Policy Management Console</strong></summary>

<p align="center">
  <img width="1918" height="1199" alt="Alpha6 Group Policy Management Console" src="https://github.com/user-attachments/assets/ed5cf72e-a6ca-4e62-90e0-1af2ff87a6d0" />
</p>

<p align="center">
  <em>Centralized Group Policy administration within the Alpha6 Active Directory domain.</em>
</p>

</details>

## Phase 1 - Remote Desktop Access

I created a Remote Desktop Access GPO and linked it to the Workstations organizational unit.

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
| Action | Update |
| Group Name | Remote Desktop Users |
| Delete Existing Members | Disabled |
| Linked OU | Workstations |

### Authorized Security Groups

- CommandCenter\IT Users
- CommandCenter\HR Users
- CommandCenter\Test Users

### Policy Verification

From elevated PowerShell on WIN11-ALPHA6-01:

```powershell
gpupdate /force

Get-LocalGroupMember -Group "Remote Desktop Users"

gpresult /r /scope computer |
    Select-String "Applied Group Policy Objects" -Context 0,8
```

<details>
<summary><strong>View Remote Desktop Access GPO</strong></summary>

<p align="center">
  <img width="1916" height="1138" alt="Remote Desktop Access Group Policy configuration" src="https://github.com/user-attachments/assets/acc85789-d080-400a-a449-0bf6edeee504" />
</p>

<p align="center">
  <em>Computer configuration Group Policy for authorized Remote Desktop Users group membership.</em>
</p>

</details>

## Phase 2 - Computer Privacy and Telemetry

I configured computer-level privacy policies to reduce optional Windows diagnostic data and restrict activity history features.

### Diagnostic Data Configuration

```text
Computer Configuration
└── Policies
    └── Administrative Templates
        └── Windows Components
            └── Data Collection and Preview Builds
```

| Policy | Configuration |
|---|---|
| Allow Diagnostic Data | Required diagnostic data |
| Registry Value | AllowTelemetry = 1 |

Required Windows diagnostic data remains enabled. This configuration reduces optional telemetry rather than disabling all Microsoft communications.

### Activity History Configuration

```text
Computer Configuration
└── Policies
    └── Administrative Templates
        └── System
            └── OS Policies
```

| Policy | Configuration |
|---|---|
| Enables Activity Feed | Disabled |
| Allow publishing of User Activities | Disabled |
| Allow upload of User Activities | Disabled |

### Registry Verification

```powershell
Get-ItemProperty `
    "HKLM:\SOFTWARE\Policies\Microsoft\Windows\DataCollection" |
    Select-Object AllowTelemetry

Get-ItemProperty `
    "HKLM:\SOFTWARE\Policies\Microsoft\Windows\System" |
    Select-Object EnableActivityFeed,PublishUserActivities,UploadUserActivities
```

### Verification Results

| Registry Value | Result |
|---|---|
| AllowTelemetry | 1 |
| EnableActivityFeed | 0 |
| PublishUserActivities | 0 |
| UploadUserActivities | 0 |

<details>
<summary><strong>View Computer Privacy and Telemetry Policy Evidence</strong></summary>

<p align="center">
  <img width="1918" height="1199" alt="Windows privacy Group Policy settings" src="https://github.com/user-attachments/assets/5b4e975b-96df-4ed7-85b2-893ad5506daf" />
</p>

<p align="center">
  <em>Windows privacy policy configuration within Group Policy Management.</em>
</p>

</details>

## Phase 3 - User Privacy GPO

I created a separate user-level Group Policy Object to manage privacy preferences for domain users.

The policy was linked to the Company Users organizational unit.

### Group Policy Scope

```text
User Configuration
└── Policies
    └── Administrative Templates
```

User privacy settings were intended to reduce advertising personalization, tailored recommendations and application usage tracking.

### User Policy Verification

From the domain user account:

```powershell
gpupdate /target:user /force

gpresult /r /scope user |
    Select-String "Applied Group Policy Objects" -Context 0,8
```

The User Privacy GPO appeared in the applied Group Policy Objects list.

<details>
<summary><strong>View User Privacy GPO</strong></summary>

<p align="center">
  <img width="1916" height="1199" alt="User Privacy Group Policy" src="https://github.com/user-attachments/assets/73bfc2bb-52d4-487e-99a2-1ece5184418f" />
</p>

<p align="center">
  <em>User-level privacy policy configuration for the Alpha6 domain environment.</em>
</p>

</details>

## Phase 4 - Automated RSAT Deployment

I deployed Remote Server Administration Tools using a PowerShell startup script assigned through Group Policy.

This allows authorized Windows 11 management workstations to receive administrative tools without requiring individual manual installations.

### Group Policy Configuration

```text
Computer Configuration
└── Policies
    └── Windows Settings
        └── Scripts (Startup/Shutdown)
            └── Startup
                └── PowerShell Scripts
```

| Setting | Configuration |
|---|---|
| GPO Name | Windows 11 - RSAT Deployment |
| Configuration | Computer |
| Script Name | Install-RSAT.ps1 |
| Execution Context | Local SYSTEM |
| Target | Authorized RSAT workstations |

### RSAT Installation Script

<details>
<summary><strong>View PowerShell RSAT Installation Script</strong></summary>

The following script is a reusable reconstruction of my deployment logic. It checks installed capabilities before installing missing tools and records installation progress.

```powershell
$Log = "C:\ProgramData\Alpha6\Logs\RSAT-Installation.log"

New-Item -ItemType Directory `
    -Path (Split-Path $Log) `
    -Force | Out-Null

$Capabilities = @(
    "Rsat.ServerManager.Tools~~~~0.0.1.0"
    "Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0"
    "Rsat.GroupPolicy.Management.Tools~~~~0.0.1.0"
    "Rsat.Dns.Tools~~~~0.0.1.0"
    "Rsat.DHCP.Tools~~~~0.0.1.0"
    "Rsat.IPAM.Client.Tools~~~~0.0.1.0"
)

Start-Transcript -Path $Log -Append

try {
    foreach ($Capability in $Capabilities) {
        try {
            $Feature = Get-WindowsCapability `
                -Online -Name $Capability

            if ($Feature.State -ne "Installed") {
                Write-Host "Installing $Capability"

                Add-WindowsCapability `
                    -Online `
                    -Name $Capability `
                    -ErrorAction Stop
            }
            else {
                Write-Host "$Capability is already installed"
            }
        }
        catch {
            Write-Warning "$Capability : $_"
        }
    }
}
finally {
    Stop-Transcript
}
```

</details>

### RSAT Installation Verification

From elevated PowerShell on the Windows 11 workstation:

```powershell
Get-WindowsCapability -Online -Name "RSAT*" |
    Where-Object State -eq "Installed" |
    Format-Table Name,State -AutoSize
```

### Installation Log Verification

```powershell
Get-Content "C:\ProgramData\Alpha6\Logs\RSAT-Installation.log"
```

### Confirmed Installation Results

| RSAT Capability | Status |
|---|---|
| Server Manager | Installed |
| Active Directory DS/LDS Tools | Installed |
| Group Policy Management | Installed |
| DNS Server Tools | Installed |
| DHCP Server Tools | Completion not yet verified |
| IPAM Tools | Completion not yet verified |

The PowerShell transcript confirmed execution under the SYSTEM account on WIN11-ALPHA6-01.

<details>
<summary><strong>View RSAT Administration Tools</strong></summary>

<p align="center">
  <img width="1919" height="1079" alt="RSAT Active Directory administration tools" src="https://github.com/user-attachments/assets/889c4253-c6e3-45d8-aceb-49f7ba503820" />
</p>

<p align="center">
  <em>Active Directory Users and Computers and Group Policy Management running under an authorized administrator account on a domain-joined workstation.</em>
</p>

</details>

## Phase 5 - Group Policy Security Filtering and Delegation

I configured Group Policy permissions to control which users and computers could receive specific policies.

Computer configuration policies were scoped to authorized workstation computer accounts, while user configuration policies were scoped to appropriate domain users.

### Policy Targeting

| Policy | Target |
|---|---|
| Computer Privacy & Telemetry | Workstations |
| Remote Desktop Access | Workstations |
| RSAT Deployment | RSAT Admin Workstation security group |
| User Privacy GPO | Company Users |
| RSAT Desktop Shortcuts | Authorized IT user |

### Delegation Principles

- Grant Read and Apply Group Policy to intended policy recipients.
- Retain necessary Read permissions for computers processing user policies.
- Restrict GPO editing permissions to authorized administrators.
- Use item-level targeting for individual Group Policy Preference items when needed.
- Keep policy application permissions separate from administrative permissions.

### Security Group Verification

From the domain controller:

```powershell
Get-ADGroupMember "RSAT Admin Workstation" |
    Format-Table Name,SamAccountName,ObjectClass
```

<details>
<summary><strong>View Group Policy Permissions and Delegation</strong></summary>

<p align="center">
  <img width="1542" height="371" alt="Group Policy delegation and permissions" src="https://github.com/user-attachments/assets/e6724b03-3db2-4752-a1fe-ef55ebf7be1b" />
</p>

<p align="center">
  <em>Group Policy security filtering and delegated permissions for authorized users and computers.</em>
</p>

</details>

## Phase 6 - Remote Server Manager Administration

I configured remote Server Manager access from my Windows 11 management workstation to the Windows Server 2025 domain controller.

### Server Manager Delegation

From elevated PowerShell on CMDCenter:

```powershell
Enable-ServerManagerStandardUserRemoting `
    -User "CommandCenter\DSiuba"
```

### Delegated Security Groups

| Security Group | Purpose |
|---|---|
| Remote Management Users | Authorized remote management access |
| Event Log Readers | Access to permitted event logs |
| Performance Log Users | Performance monitoring access |

### Membership Verification

```powershell
Get-ADPrincipalGroupMembership DSiuba |
    Format-Table Name,GroupScope -AutoSize
```

### WinRM Connectivity Verification

From the Windows 11 workstation:

```powershell
Test-NetConnection 192.168.3.254 -Port 5985

Test-WSMan CMDCenter.CMDCenter.Alpha6.net `
    -Authentication Kerberos
```

### Remote CIM Verification

```powershell
$Session = New-CimSession `
    -ComputerName "CMDCenter.CMDCenter.Alpha6.net" `
    -Authentication Kerberos

Get-CimInstance -CimSession $Session `
    -ClassName Win32_OperatingSystem |
    Select-Object CSName,Caption,Version

Remove-CimSession $Session
```

The WinRM connectivity and Kerberos authentication tests succeeded. An administrator CIM query successfully retrieved Windows Server 2025 operating system information.

<details>
<summary><strong>View Remote Server Manager Administration</strong></summary>

<p align="center">
  <img width="1919" height="1079" alt="Remote Windows Server management" src="https://github.com/user-attachments/assets/14173d1d-32c6-4f79-9049-0ae29439f39d" />
</p>

<p align="center">
  <em>Remote administration of the Alpha6 Windows Server 2025 environment using RSAT.</em>
</p>

</details>

## Phase 7 - WMI and Server Manager Troubleshooting

During remote administration testing, I encountered several Server Manager data retrieval errors.

### Troubleshooting Findings

| Issue | Investigation |
|---|---|
| WMI Access Denied | Reviewed namespace permissions |
| WS-Management response size exceeded | Reviewed WinRM envelope size settings |
| Event log access warnings | Reviewed Server Manager event logs and delegated permissions |
| Missing security group access in current session | Reviewed authentication context and group membership |

### WMI Namespace Permissions

From the domain controller:

```powershell
wmimgmt.msc
```

```text
WMI Control (Local)
└── Properties
    └── Security
        └── Root
            └── CIMV2
```

| Permission | Purpose |
|---|---|
| Enable Account | Access to the WMI namespace |
| Remote Enable | Remote access to the namespace |
| Read Security | Read namespace security information |
| Edit Security | Modify namespace permissions |
| Execute Methods | Execute permitted WMI methods |

### Service and Event Log Verification

```powershell
Get-Service WinRM,Winmgmt |
    Format-Table Name,Status,StartType

Get-WinEvent -ListLog "*ServerManager*" |
    Format-Table LogName,IsEnabled,RecordCount -AutoSize
```

The initial standard-user CIM query returned Access Denied despite successful WinRM connectivity. This demonstrated the distinction between network connectivity, authentication and authorization.

Complete standard-user Server Manager data retrieval remained a follow-up validation task.

<details>
<summary><strong>View WMI and Server Manager Troubleshooting Evidence</strong></summary>

<p align="center">
  <img width="867" height="473" alt="WMI and Server Manager troubleshooting" src="https://github.com/user-attachments/assets/64c902be-9d4a-4640-9143-07d144e78499" />
</p>

<p align="center">
  <em>Investigation of remote administration and authorization-related errors.</em>
</p>

</details>

## Phase 8 - RSAT Desktop Shortcuts

I created a user configuration GPO to deploy desktop shortcuts for administrative management tools.

The GPO was linked to the IT organizational unit and security-filtered to my authorized domain account.

### Group Policy Configuration

```text
User Configuration
└── Preferences
    └── Windows Settings
        └── Shortcuts
```

| Shortcut | Target |
|---|---|
| Server Manager | %SystemRoot%\System32\ServerManager.exe |
| Group Policy Management | %SystemRoot%\System32\gpmc.msc |
| Active Directory Users and Computers | %SystemRoot%\System32\dsa.msc |
| Windows PowerShell | %SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe |

### Administrative PowerShell Shortcut

For the administrative PowerShell shortcut, the following argument requests UAC elevation:

```powershell
-NoProfile -Command "Start-Process powershell.exe -Verb RunAs"
```

Shortcut deployment does not grant administrative permissions. Users must already possess the appropriate privileges or provide authorized administrator credentials.

### Shortcut Verification

```powershell
gpresult /r /scope user |
    Select-String "Applied Group Policy Objects" -Context 0,8

Get-ChildItem ([Environment]::GetFolderPath("Desktop")) `
    -Filter *.lnk |
    Select-Object Name
```

<details>
<summary><strong>View RSAT Desktop Shortcut Configuration</strong></summary>

<p align="center">
  <img width="1913" height="1194" alt="RSAT desktop shortcut security filtering" src="https://github.com/user-attachments/assets/724c4308-c8c7-4a60-9efd-78d352c9f4e5" />
</p>

<p align="center">
  <em>Security filtering of the RSAT Desktop Shortcuts user configuration GPO to the authorized DSiuba account.</em>
</p>

<p align="center">
  <img width="1918" height="1199" alt="RSAT Group Policy Preferences desktop shortcuts" src="https://github.com/user-attachments/assets/cab0f96d-f504-4c79-ae9f-10fbbff85705" />
</p>

<p align="center">
  <em>RSAT administrative shortcuts configured through Group Policy Preferences and linked to the IT organizational unit.</em>
</p>

</details>

## Phase 9 - User Account Control Configuration

I configured User Account Control settings to maintain separation between standard user sessions and administrative operations.

### Group Policy Configuration

```text
Computer Configuration
└── Policies
    └── Windows Settings
        └── Security Settings
            └── Local Policies
                └── Security Options
```

| UAC Policy | Configuration |
|---|---|
| Run all administrators in Admin Approval Mode | Enabled |
| Behavior of elevation prompt for administrators | Prompt for consent |
| Behavior of elevation prompt for standard users | Prompt for credentials on the secure desktop |
| Switch to the secure desktop when prompting for elevation | Enabled |

### Administrative Elevation Verification

```powershell
Start-Process powershell.exe -Verb RunAs
```

From the new PowerShell window:

```powershell
([Security.Principal.WindowsPrincipal] `
    [Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole(
    [Security.Principal.WindowsBuiltInRole]::Administrator)
```

This verifies whether the current PowerShell process is running with administrative privileges.

## Phase 10 - Group Policy Troubleshooting

While configuring RSAT shortcuts and administrative accounts on my OmniBook, I encountered a user Group Policy refresh failure.

### Group Policy Operational Log

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Microsoft-Windows-GroupPolicy/Operational"
    Level = 2,3
    StartTime = (Get-Date).AddHours(-1)
} -MaxEvents 15 |
    Format-List TimeCreated,Id,Message
```

### Observed Error

| Event | Description |
|---|---|
| Event ID | 7320 |
| Error Code | 0x5 |
| Error | Access Denied |
| Component | Group Policy refresh access check |

### Authentication and Domain Verification

```powershell
whoami

$env:USERDOMAIN

nltest /dsgetdc:CMDCenter.Alpha6.net /force

Test-ComputerSecureChannel -Verbose

Test-Path "\\CMDCenter.Alpha6.net\SYSVOL"
```

### Administrative Group Verification

```powershell
Get-LocalGroupMember -Group "Administrators"

whoami /groups |
    Select-String "Domain Admins|Administrators"
```

I investigated local versus domain administrator authentication, group membership, and the current user's administrative security token.

Administrative access was subsequently restored in my lab. Further testing is required to establish the minimum permissions needed without relying on Domain Admins membership.

## Phase 11 - Group Policy Backup and Documentation

The following commands provide a method for creating independent GPO backups and configuration reports.

From CMDCenter:

```powershell
$Backup = "C:\Alpha6\GPO-Backups"

New-Item -ItemType Directory `
    -Path $Backup -Force

Backup-GPO -All -Path $Backup

Get-GPOReport `
    -All `
    -ReportType Html `
    -Path "$Backup\GPO-Report.html"
```

### Group Policy Inventory

```powershell
Get-GPO -All |
    Format-Table DisplayName,GpoStatus -AutoSize
```

### Computer and User Policy Validation

```powershell
gpresult /r /scope computer

gpresult /r /scope user
```

### HTML Group Policy Reports

```powershell
gpresult /scope computer /h "$env:USERPROFILE\Desktop\Computer-GPO.html" /f

gpresult /scope user /h "$env:USERPROFILE\Desktop\User-GPO.html" /f
```

These reports provide detailed evidence of applied policies and the resultant set of policy settings for the computer and user.

A separate Group Policy backup provides recovery options before future configuration changes.

## Skills Demonstrated

- Active Directory Group Policy administration
- Computer and user policy configuration
- Group Policy Preferences
- Security filtering and delegation
- Item-level targeting
- Windows privacy and telemetry management
- PowerShell startup script deployment
- RSAT installation and administration
- Remote Server Manager configuration
- Windows Remote Management
- Kerberos authentication
- WMI and CIM administration
- User Account Control
- Administrative security tokens
- Event log analysis
- Group Policy troubleshooting
- Infrastructure change management

## Project Outcome

This project expanded my Alpha6 home lab from basic domain authentication into a centrally administered Windows workstation environment.

I verified computer and user policy application, automated RSAT installation, configured remote management permissions and investigated authorization-related Group Policy and Server Manager errors.

## Future Improvements

- Implement dedicated administrative accounts
- Refine least-privilege delegation
- Confirm remaining RSAT installations
- Complete standard-user Server Manager validation
- Verify administrative shortcut targeting
- Implement software deployment through Group Policy
- Configure centralized endpoint management
- Test Group Policy backup and recovery

---

[Return to Alpha6 Help Desk Lab](../../README.md)
