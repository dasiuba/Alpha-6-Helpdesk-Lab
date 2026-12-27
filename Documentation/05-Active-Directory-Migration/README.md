# Alpha5 to Alpha6 Active Directory Migration

<p align="center">
<img width="1536" height="1024" alt="Designer (1)" src="https://github.com/user-attachments/assets/774df058-b103-411c-a293-217611055c41" />
</p>
<p align="center">This diagram illustrates the Active Directory architecture of my CMDCenter.Alpha6.net home lab environment, deployed on Windows Server 2025 Datacenter. It highlights the forest and domain structure, organizational containers, DNS configuration, and domain controller at 192.168.3.254. Using PowerShell, I verified the domain configuration, Global Catalog status, and all five FSMO roles, demonstrating hands-on experience in Active Directory administration, identity management, and Windows Server infrastructure validation. </p>
## Project Overview

I migrated my existing Alpha5 Active Directory environment from Microsoft Hyper-V to a new Windows Server 2025 domain controller hosted on Proxmox VE.

I used PowerShell automation to recreate organizational units, user accounts, security groups and group memberships in the new Alpha6 domain.

Group Policy Objects were intentionally excluded from the migration so I could recreate and configure them manually.

## Migration Environment

| Configuration | Source | Destination |
|---|---|---|
| Domain | Alpha5.net | CMDCenter.Alpha6.net |
| Domain Controller | DC01 | CMDCenter |
| IPv4 Address | 192.168.2.254 | 192.168.3.254 |
| Hypervisor | Microsoft Hyper-V | Proxmox VE |
| Management Workstation | HP OmniBook | HP OmniBook |

## Phase 1 - Migration Preparation

Before migrating my Active Directory objects, I verified the health of the new Windows Server 2025 domain controller.

```powershell
Get-ADDomain
Get-ADForest
Get-ADDomainController
Get-WindowsFeature AD-Domain-Services,DNS,GPMC
Get-SmbShare -Name SYSVOL,NETLOGON
dcdiag
```
<p align="center">
<img width="1115" height="923" alt="image" src="https://github.com/user-attachments/assets/bf7b501e-0403-4887-b0f8-6cce8583442f" />
</p>
<p align="center">Active-Directory Information via powershell</p>

I also verified my existing Proxmox recovery snapshots.

```bash
qm listsnapshot 101
```
Recovery Snapshot via "ssh root@192.168.1.250" command.

<p align="center">
<img width="938" height="220" alt="image" src="https://github.com/user-attachments/assets/136e1491-4985-40fc-9a14-769b2b3c5fe9" />
</p>
<p align="center">Snapshot of Windows Server 2025 VM on Proxmox Hypervisor PC </p>


## Phase 2 - Export Alpha5 Active Directory Objects

I exported my existing organizational units, user accounts, security groups and group memberships from DC01 into CSV files.

| File | Purpose |
|---|---|
| OUs.csv | Organizational unit structure |
| Users.csv | User accounts and attributes |
| SecurityGroups.csv | Custom security groups |
| GroupMemberships.csv | User-to-group membership assignments |

The export excluded built-in administrative groups, passwords, computer accounts and existing Group Policy configurations.

<details>
<summary><strong>View PowerShell Active Directory Migration Script</strong></summary>

```powershell
# 
# Alpha5.net Active Directory Export
# Run on the original domain controller

$ErrorActionPreference = "Stop"

Import-Module ActiveDirectory
Import-Module GroupPolicy

$Domain = Get-ADDomain

if ($Domain.DNSRoot -ne "alpha5.net") {
    throw "Incorrect domain. Run this on Alpha5.net."
}

$ExportPath = "C:\Alpha5-Migration"
$GPOPath = "$ExportPath\GPO-Backup"

New-Item -ItemType Directory -Path $ExportPath -Force
New-Item -ItemType Directory -Path $GPOPath -Force

# Export domain information
$Domain | Export-Clixml "$ExportPath\Domain.xml"

# Export organizational units
Get-ADOrganizationalUnit -Filter * -Properties * |
    Export-Clixml "$ExportPath\OUs.xml"

# Export user accounts
Get-ADUser -Filter * -Properties * |
    Export-Clixml "$ExportPath\Users.xml"

# Export groups
Get-ADGroup -Filter * -Properties * |
    Export-Clixml "$ExportPath\Groups.xml"

# Export group memberships
$Memberships = foreach ($Group in Get-ADGroup -Filter *) {
    foreach ($Member in Get-ADGroupMember -Identity $Group) {
        [PSCustomObject]@{
            Group = $Group.SamAccountName
            Member = $Member.SamAccountName
            ObjectClass = $Member.ObjectClass
            DistinguishedName = $Member.DistinguishedName
        }
    }
}

$Memberships |
    Export-Csv "$ExportPath\GroupMemberships.csv" -NoTypeInformation

# Export computer inventory
Get-ADComputer -Filter * -Properties * |
    Export-Clixml "$ExportPath\Computers.xml"

# Back up all Group Policy Objects
Backup-GPO -All -Path $GPOPath

# Export GPO reports
Get-GPOReport -All -ReportType Xml `
    -Path "$ExportPath\GPO-Report.xml"

Get-GPOReport -All -ReportType Html `
    -Path "$ExportPath\GPO-Report.html"

# Export GPO inventory
Get-GPO -All |
    Export-Clixml "$ExportPath\GPO-Inventory.xml"

# Export GPO links and inheritance
$Targets = @($Domain.DistinguishedName)

$Targets += Get-ADOrganizationalUnit -Filter * |
    Select-Object -ExpandProperty DistinguishedName

$GPOLinks = foreach ($Target in $Targets) {
    $Inheritance = Get-GPInheritance -Target $Target

    [PSCustomObject]@{
        Target = $Target
        BlockInheritance = $Inheritance.GpoInheritanceBlocked
        Links = @($Inheritance.GpoLinks)
    }
}

$GPOLinks |
    Export-Clixml "$ExportPath\GPO-Links.xml"

# Export GPO permissions
$Permissions = foreach ($GPO in Get-GPO -All) {
    [PSCustomObject]@{
        GPO = $GPO.DisplayName
        ID = $GPO.Id
        Permissions = @(
            Get-GPPermission -Guid $GPO.Id -All
        )
    }
}

$Permissions |
    Export-Clixml "$ExportPath\GPO-Permissions.xml"

# Back up Group Policy Central Store
$CentralStore = "\\alpha5.net\SYSVOL\alpha5.net\Policies\PolicyDefinitions"

if (Test-Path $CentralStore) {
    Copy-Item -Path $CentralStore `
        -Destination "$ExportPath\PolicyDefinitions" `
        -Recurse -Force
}

Write-Host ""
Write-Host "Alpha5 export completed." -ForegroundColor Green
Write-Host "Backup location: $ExportPath" -ForegroundColor Cyan

```
</details>
## Phase 3 - Transfer Migration Files

I transferred the exported Active Directory data from my original Hyper-V environment to the new Proxmox-hosted domain controller.

The migration files were stored in:

<p align="center">
<img width="1125" height="309" alt="image" src="https://github.com/user-attachments/assets/201b0c82-ff20-42af-9a5d-ea4422df67e9" />
</p>
<p align="center">AD Migration Files</p>

```text
C:\AD-Migration
```

I reviewed the exported data before importing it into Alpha6.

```powershell
Get-ChildItem C:\AD-Migration

Import-Csv C:\AD-Migration\Users.csv

Import-Csv C:\AD-Migration\SecurityGroups.csv

Import-Csv C:\AD-Migration\GroupMemberships.csv
```



## Phase 4 - PowerShell Migration Automation

I executed a single PowerShell import script on CMDCenter to rebuild the Alpha5 directory structure within the Alpha6 domain.

The script automated the following tasks:

1. Read the exported CSV files.
2. Convert Alpha5 distinguished names to Alpha6 distinguished names.
3. Recreate organizational units.
4. Create custom security groups.
5. Create user accounts.
6. Restore security group memberships.

### Distinguished Name Conversion

| Environment | Distinguished Name |
|---|---|
| Alpha5 | DC=Alpha5,DC=net |
| Alpha6 | DC=CMDCenter,DC=Alpha6,DC=net |

### PowerShell Cmdlets Used

| Cmdlet | Purpose |
|---|---|
| Import-Csv | Import exported directory data |
| New-ADOrganizationalUnit | Create organizational units |
| New-ADUser | Create domain user accounts |
| New-ADGroup | Create security groups |
| Add-ADGroupMember | Restore group memberships |
| Set-ADAccountPassword | Configure new account passwords |
| Enable-ADAccount | Enable imported accounts |

<details>
<summary><strong>View PowerShell Active Directory Migration Script</strong></summary>

```powershell
# & {
    $ErrorActionPreference = "Stop"
    Import-Module ActiveDirectory

    $Domain = Get-ADDomain
    $OldDN = "DC=Alpha5,DC=net"
    $NewDN = "DC=CMDCenter,DC=Alpha6,DC=net"
    $Path = "C:\AD-Migration"

    if ($Domain.DNSRoot -ne "CMDCenter.Alpha6.net") {
        throw "Incorrect destination domain."
    }

    $ApprovedUsers = @(
        "DSiuba"
        "KHollins"
        "TUser1"
        "Tuser2"
        "TOliver"
        "DStunt"
        "JMaguire"
        "TVela"
        "MJWatson"
    )

    $ApprovedGroups = @(
        "IT Users"
        "HR Users"
        "Test Users"
        "Zoom Install"
        "GG_EndpointUsers"
        "GG_ServiceDeskTechs"
        "GG_HelpDesk"
    )

    $Users = @(Import-Csv "$Path\Users.csv")
    $Groups = @(Import-Csv "$Path\SecurityGroups.csv" |
        Where-Object { $_.Name -in $ApprovedGroups })
    $OUs = @(Import-Csv "$Path\OUs.csv")
    $Memberships = @(Import-Csv "$Path\GroupMemberships.csv")

    # Validate source records

    if ($Users.Count -ne 9 -or
        @($ApprovedUsers | Where-Object {
            $_ -notin $Users.SamAccountName
        }).Count -gt 0) {
        throw "Unexpected user inventory."
    }

    if ($Groups.Count -ne 7 -or
        @($ApprovedGroups | Where-Object {
            $_ -notin $Groups.Name
        }).Count -gt 0) {
        throw "Unexpected security group inventory."
    }

    if ($Memberships.Count -ne 10) {
        throw "Unexpected membership count."
    }

    function Convert-DN {
        param([string]$DN)

        if ($DN -notlike "*,$OldDN") {
            throw "Invalid source DN: $DN"
        }

        $DN -replace ([regex]::Escape($OldDN) + '$'), $NewDN
    }

    function Get-ParentDN {
        param([string]$DN)
        $DN -replace '^(?:\\.|[^,])+,', ''
    }

    # Inventory existing destination objects

    $Existing = @{}
    $ExistingSam = @{}
    $Existing[$NewDN] = $true

    Get-ADObject -Filter * -Properties sAMAccountName |
        ForEach-Object {
            $Existing[$_.DistinguishedName] = $true

            if ($_.sAMAccountName) {
                $ExistingSam[$_.sAMAccountName] = $true
            }
        }

    $OUPlan = @{}

    function Add-OUPath {
        param([string]$DN)

        if ($Existing.ContainsKey($DN) -or
            $OUPlan.ContainsKey($DN)) {
            return
        }

        if ($DN -match '^OU=([^,\\]+),(.+)$') {
            $Name = $Matches[1]
            $Parent = $Matches[2]

            Add-OUPath $Parent

            $OUPlan[$DN] = @{
                Name = $Name
                Path = $Parent
            }
        }
        else {
            throw "Missing or unsupported container: $DN"
        }
    }

    # Plan original organizational units

    foreach ($OU in $OUs) {
        if ($OU.DistinguishedName -like "*,$OldDN") {
            Add-OUPath (Convert-DN $OU.DistinguishedName)
        }
        else {
            Write-Warning "Skipping non-Alpha5 OU record: $($OU.Name)"
        }
    }

    # Validate users and groups before changing AD

    $PlannedSam = @{}

    foreach ($Object in @($Users + $Groups)) {
        $DN = Convert-DN $Object.DistinguishedName
        $Sam = $Object.SamAccountName

        if (-not $Sam) {
            throw "Missing account name."
        }

        if ($Existing.ContainsKey($DN) -or
            $ExistingSam.ContainsKey($Sam) -or
            $PlannedSam.ContainsKey($Sam)) {
            throw "Existing or duplicate object: $Sam"
        }

        $PlannedSam[$Sam] = $true

        Add-OUPath (Get-ParentDN $DN)
    }

    foreach ($Membership in $Memberships) {
        if ($Membership.Group -notin $Groups.SamAccountName -or
            $Membership.Member -notin $Users.SamAccountName -or
            $Membership.ObjectClass -ne "user") {
            throw "Unexpected group membership."
        }
    }

    # Preview migration

    Write-Host "`nMIGRATION PREVIEW" -ForegroundColor Cyan
    Write-Host "Domain: $($Domain.DNSRoot)"
    Write-Host "Users: $($Users.Count)"
    Write-Host "Groups: $($Groups.Count)"
    Write-Host "Memberships: $($Memberships.Count)"
    Write-Host "New OUs: $($OUPlan.Count)"

    $OUPlan.Keys | Sort-Object Length

    $Groups | Format-Table Name,GroupScope,DistinguishedName

    if ((Read-Host "Type IMPORT to continue") -cne "IMPORT") {
        Write-Host "Migration cancelled."
        return
    }

    # Create organizational units

    foreach ($DN in ($OUPlan.Keys | Sort-Object Length)) {
        $Params = $OUPlan[$DN]

        New-ADOrganizationalUnit @Params -ProtectedFromAccidentalDeletion $true

        Write-Host "Created OU: $DN" -ForegroundColor Green
    }

    # Create security groups

    foreach ($Group in $Groups) {
        $DN = Convert-DN $Group.DistinguishedName

        $Params = @{
            Name = $Group.Name
            SamAccountName = $Group.SamAccountName
            GroupScope = $Group.GroupScope
            GroupCategory = "Security"
            Path = Get-ParentDN $DN
        }

        if ($Group.Description) {
            $Params.Description = $Group.Description
        }

        New-ADGroup @Params

        Write-Host "Created group: $($Group.Name)" -ForegroundColor Green
    }

    # Create disabled user accounts

    foreach ($User in $Users) {
        $DN = Convert-DN $User.DistinguishedName

        $Params = @{
            Name = $User.Name
            SamAccountName = $User.SamAccountName
            UserPrincipalName = "$($User.SamAccountName)@CMDCenter.Alpha6.net"
            Path = Get-ParentDN $DN
            Enabled = $false
        }

        $Attributes = @(
            "GivenName"
            "Surname"
            "DisplayName"
            "Description"
            "Department"
            "Title"
            "Company"
            "Office"
            "EmailAddress"
        )

        foreach ($Attribute in $Attributes) {
            if ($User.$Attribute) {
                $Params[$Attribute] = $User.$Attribute
            }
        }

        New-ADUser @Params

        Write-Host "Created user: $($User.SamAccountName)" -ForegroundColor Green
    }

    # Restore group memberships

    foreach ($Membership in $Memberships) {
        Add-ADGroupMember -Identity $Membership.Group -Members $Membership.Member

        Write-Host "$($Membership.Member) -> $($Membership.Group)" -ForegroundColor Green
    }

    Write-Host "`nALPHA6 MIGRATION COMPLETE" -ForegroundColor Green
    Write-Host "9 users created."
    Write-Host "7 custom security groups created."
    Write-Host "10 group memberships restored."
    Write-Host "All imported users are disabled pending passwords."
    Write-Host "No custom GPOs imported."
}
```

</details>

## Phase 5 - Migration Results

| Active Directory Object | Result |
|---|---|
| User accounts | 9 migrated |
| Custom security groups | 7 migrated |
| Direct group memberships | 10 restored |
| Organizational units | Recreated |
| Group Policy Objects | Reserved for manual configuration |

### Organizational Unit Structure

```text
CMDCenter.Alpha6.net
├── Company Users
│   ├── IT
│   ├── HR
│   └── Test Users
├── Security Groups
├── Workstations
└── Domain Controllers
```

<p align="center">
<img width="1522" height="535" alt="image" src="https://github.com/user-attachments/assets/f9ce6452-2bdd-4ddb-887f-6950f492f9c9" />
</p>
<p align="center">Active Directory Users & Groups and Group Policy Management Screenshots</p>

## Phase 6 - Active Directory Verification

I verified that the imported objects were available in the Alpha6 domain.

### User Account Verification

```powershell
Get-ADUser -Filter * |
    Format-Table Name,SamAccountName,Enabled
```

### Organizational Unit Verification

```powershell
Get-ADOrganizationalUnit -Filter * |
    Format-Table Name,DistinguishedName -AutoSize
```

### Security Group Verification

```powershell
Get-ADGroup -Filter * |
    Format-Table Name,GroupScope
```

### Group Membership Verification

```powershell
Get-ADGroupMember "IT Users"

Get-ADGroupMember "HR Users"

Get-ADGroupMember "Test Users"

Get-ADGroupMember "Zoom Install"
```

### Group Policy Verification

```powershell
Get-GPO -All |
    Format-Table DisplayName,GpoStatus
```

<p align="center">
<img width="1118" height="665" alt="image" src="https://github.com/user-attachments/assets/c414e5b8-38ac-4108-abbf-3a5399d25b3d" />
</p>
<p align="center">Windows 2025 Server Powershell Active Directory Users and Group Policies Output</p>

## Phase 7 - Post-Migration Snapshot

After completing the migration, I created a Proxmox snapshot named:

`CMDCenter_Post_AD_Migration`

This established a recovery checkpoint before implementing custom Group Policies.

```bash
qm listsnapshot 101
```

Snapshots provide recovery checkpoints but are not substitutes for independent backups.

## Phase 8 - Domain Authentication Validation

Following the migration, I joined Windows 11 workstations to the Alpha6 domain and successfully validated domain user authentication.

```powershell
whoami

nltest /dsgetdc:CMDCenter.Alpha6.net

Test-ComputerSecureChannel -Verbose

gpresult /r
```
<p align="center">
<img width="1327" height="835" alt="image" src="https://github.com/user-attachments/assets/26cd0200-13c9-4ebd-8054-2a489a0b141c" />
</p>
<p align="center">WIN11-ALPHA6-01</p>

## Skills Demonstrated

- Active Directory migration
- Windows Server 2025 administration
- PowerShell automation
- CSV data export and import
- Organizational unit administration
- User account provisioning
- Security group management
- Identity and access management
- Domain authentication
- Virtualization and snapshot management
- Infrastructure change management
- Technical documentation

## Future Improvements

- Implement custom Group Policy Objects
- Configure delegated administrative permissions
- Deploy RSAT administration tools
- Configure Active Directory Certificate Services
- Test independent backup and recovery procedures

---

[Return to Alpha6 Help Desk Lab](../../README.md)
