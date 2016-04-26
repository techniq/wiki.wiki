# IIS Express

## Directories
- Configuration file: `%USERPROFILE%\Documents\IIS Express\config\applicationHost.config`
- IIS Express (where `appcmd.exe` resides): `C:\Program Files (x86)\IIS Express`

## Commands
- `appcmd list site`
- `appcmd list vdir`
- `appcmd set site WebSite1(1) -name:Master`
- `appcmd delete site WebSite2`
- `for /F %i in (‘appcmd list sites /text:NAME’) DO @appcmd delete site %i`
  - Delete all sites
https://gyorgybalassy.wordpress.com/2013/12/02/cleaning-up-iis-express-configuration/

## 401 response for CORS request in IIS with Windows Auth enabled
https://stackoverflow.com/questions/10723088/401-response-for-cors-request-in-iis-with-windows-auth-enabled