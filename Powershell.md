## Convert to CSV
```powershell
$result | ConvertTo-Csv -NoTypeInformation
```

## Export to CSV file
```powershell
$result | Export-Csv filename.csv -NoTypeInformation
```
- [Export-Csv](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/export-csv?view=powershell-7.1)

## Format as Table
```powershell
$result | Format-Table
```

## Extract all .zip files
```powershell
Get-ChildItem './' -Filter *.zip | Expand-Archive -DestinationPath './' -Force 
```

## Active Directory

```powershell
 Import-Module ActiveDirectory 
```

### All users
```powershell
Get-ADUser -filter *
```

### Enabled-Only
```powershell
Get-ADUser -filter { Enabled -eq $true }
```

### All properties
```powershell
Get-ADUser -filter * -properties *
```

### Common properties
```powershell
Get-ADUser -filter * -properties Name, GivenName, SurName, ObjectGUID, SID, UserPrincipalName, EmployeeNumber, Mail, Title, Enabled
```

### Filter by Object Id
```powershell
Get-ADUser -filter { ObjectGUID -eq "..." }
```

### Filter by SID
```powershell
Get-ADUser -filter { SID -eq "S-..." }
```

### Filter by UserPrincipalName (username)
```powershell
Get-ADUser -filter { UserPrincipalName -eq "S-..." }
```

### Filter by First and Last name
```powershell
Get-ADUser -filter { GivenName -eq "Sean" -and SurName -eq "Lynch" } 
```

### Filter by Employee Id
```powershell
Get-ADUser -filter { EmployeeID -eq 1234 } -properties * 
```

### Or clause
```powershell
Get-ADUser -filter { EmployeeID -eq 1234 -or EmployeeID -eq 5678 } -properties * 
```

### Has value (not null)
Server side
```powershell
Get-ADUser -filter { EmployeeID -like "*" -and EmailAddress -like "*"  } 
```

Client side
```powershell
Get-ADUser -filter * -properties  * | Where { $_.EmployeeId -ne $null } 
```

### Alias properties
```powershell
 Get-ADUser -filter { EmployeeID -eq 1234 } -properties * |
  Select `
    @{name='FirstName'; expression={$_.GivenName}},
    @{name='MiddleName'; expression={$_.Initials}},
    @{name='LastName'; expression={$_.SurName}},
    @{name='DateOfBirth'; expression={null}},
    @{name='Username'; expression={$_.UserPrincipalName}}
```

## Azure Active Directory

### Connect / Login
```powershell
Connect-AzureAD 
```

### Get all users
```powershell
Get-AzureAdUser -all $true
```

### Filter by SID
```powershell
Get-AzureAdUser -filter "OnPremisesSecurityIdentifier eq 'S-...'" 
```

### Filter by last name
```powershell
Get-AzureAdUser -filter "SurName eq 'Lynch'" |  select DisplayName, ObjectId, @{N="EmployeeId";E={$_.ExtensionProperty["employeeId"]}}, OnPremisesSecurityIdentifier, UserPrincipalName, GivenName, SurName, Mail, JobTitle
```

### Join On-Prem AD users to Azure AD users based on SID/OnPremisesSecurityIdentifier
```powershell
 $OnPremUsers = Get-ADUser -filter * -properties EmployeeId `
  | Select Name, ObjectGUID, SID, UserPrincipalName, EmployeeId

$AzureUsers = Get-AzureAdUser -all $true `
  | Select DisplayName, ObjectId, OnPremisesSecurityIdentifier, UserPrincipalName, @{N="EmployeeId";E={$_.ExtensionProperty["employeeId"]}} `
  | Where { $_.OnPremisesSecurityIdentifier -ne $null } 

$JoinParams = @{
    Left              = $OnPremUsers
    Right             = $AzureUsers
    LeftJoinProperty  = 'SID'
    RightJoinProperty = 'OnPremisesSecurityIdentifier'
    Type              = 'AllInBoth'
    Prefix            = 'Azure_'
}
Join-Object @JoinParams | Export-Csv AdUserMapping.csv -NoTypeInformation 
```

## Joins
- [Join-Object](https://github.com/ili101/Join-Object)
  - https://www.powershellgallery.com/packages/Join-Object
  - https://nocolumnname.blog/2018/03/22/wait-there-are-joins-in-powershell/
  - Derived from https://github.com/RamblingCookieMonster/PowerShell/blob/master/Join-Object.ps1

## Excel
- https://github.com/dfinke/ImportExcel

## Windows Scheduled Tasks
### List all scheduled tasks
```powershell
Get-ScheduledTask -TaskPath "\Foo\*"
```
- Note: Permissions might require running as administrator to see all tasks

### Show last run details about each task
```powershell
Get-ScheduledTask -TaskPath "\Foo\*" | Get-ScheduledTaskInfo | Select TaskName, LastTaskResult, LastRunTime, NextRunTime
```

## Remote Control
- [PowerShell Microsoft docs](https://docs.microsoft.com/en-us/powershell/scripting/powershell-scripting?view=powershell-6)

```powershell
Enable-PSRemoting
$creds = Get-Credential
Enter-PSSession -ComputerName [NAME] -Credentials $creds
Invoke-Command -ComputerName [NAME] -Credentials $creds { get-UICulture }
```

- http://www.thecodeking.co.uk/2011/02/winrm-with-mixed-domain-environments.html
- http://technet.microsoft.com/en-us/library/hh849707.aspx
- http://technet.microsoft.com/en-us/library/hh849719.aspx
- http://technet.microsoft.com/en-us/library/dd819505.aspx
- http://msdn.microsoft.com/en-us/library/windows/desktop/ee706585(v=vs.85).aspx
- http://technet.microsoft.com/en-us/magazine/ff700227.aspx

## Fix install from PowerShell Gallery
```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
Register-PSRepository -Name PSGallery -SourceLocation https://www.powershellgallery.com/api/v2/
```
- https://www.powershellcenter.com/2020/08/27/powershell-fix-warning-unable-to-resolve-package-source-https-www-powershellgallery-com-api-v2/
- https://techcommunity.microsoft.com/t5/windows-powershell/trying-to-install-module-azuread-but-get-psrepository-quot/m-p/202819
- https://stackoverflow.com/questions/43323123/warning-unable-to-find-module-repositories/48657959
