## Configuration
### Client-side routing
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>
    <rewrite>
      <rules>
        <rule name="React Routes" stopProcessing="true">
          <match url=".*" />
          <conditions logicalGrouping="MatchAll">
            <add input="{REQUEST_FILENAME}" matchType="IsFile" negate="true" />
            <add input="{REQUEST_FILENAME}" matchType="IsDirectory" negate="true" />
            <add input="{REQUEST_URI}" pattern="^/(api)" negate="true" />
          </conditions>
          <action type="Rewrite" url="/" />
        </rule>
      </rules>
    </rewrite>
  </system.webServer>
</configuration>
```
- See: [Deploying create-react-app on Microsoft Azure](https://medium.com/@to_pe/deploying-create-react-app-on-microsoft-azure-c0f6686a4321)

## IIS Express

### Expose server outside of localhost
- [iisexpress-proxy](https://github.com/icflorescu/iisexpress-proxy)
- [Conveyor by Keyoti](https://marketplace.visualstudio.com/items?itemName=vs-publisher-1448185.ConveyorbyKeyoti) Visual Studio extension is the easiest way.
- Hard way that still caused me problems
  - ```<bindings>
  <binding protocol="http" bindingInformation="*:8080:*" />
</bindings>```
  - `netsh http add urlacl url=http://*:8080/ user=DOMAIN\user`
  - http://stackoverflow.com/questions/5433786/configure-iis-express-for-external-access-to-vs2010-project
  - Errors
    - Fixing the error “Unable to launch the IIS Express Web server. Failed to register URL. Access is denied.”
    - To list all bindings: `netsh http show urlacl`
    - To delete: `netsh http delet urlacl http://*:8080/`
    - https://saintgimp.org/page/2/?app-download=android

### Directories
- Configuration file: `%USERPROFILE%\Documents\IIS Express\config\applicationHost.config`
- IIS Express (where `appcmd.exe` resides): `C:\Program Files (x86)\IIS Express`

### Commands
- `appcmd list site`
- `appcmd list vdir`
- `appcmd set site WebSite1(1) -name:Master`
- `appcmd delete site WebSite2`
- `for /F %i in (‘appcmd list sites /text:NAME’) DO @appcmd delete site %i`
  - Delete all sites
https://gyorgybalassy.wordpress.com/2013/12/02/cleaning-up-iis-express-configuration/

### 401 response for CORS request in IIS with Windows Auth enabled
https://stackoverflow.com/questions/10723088/401-response-for-cors-request-in-iis-with-windows-auth-enabled