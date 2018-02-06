
## PowerShell
Needs `ActiveDirectory` module installed, which is part of Remote Server Administration Tools (RSAT).  It varies by Windows OS on how best to install, on newer OS's you can find it under:
- Turn Windows features on and off
  - Features
    - Remove Server Administration Tools
      - Role Administration Tools
        - AD DS and AD LDS Tools
          - Active Directory module for Windows PowerShell

You can also download and install RSAT for Windows 10 [here](https://www.microsoft.com/en-us/download/details.aspx?id=45520)

### get-aduser
#### Get all properties for a specific user
```
get-aduser [username] -properties * | select *
```

#### Get specific properties for only enabled users
```
get-aduser -filter {enabled -eq $true} -properties givenname,surname,employeeid,sid,objectsid,objectguid
```

- [Docs](https://docs.microsoft.com/en-us/powershell/module/addsadministration/get-aduser?view=win10-ps)