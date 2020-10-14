## Set DNS server
```
@ECHO OFF
set DNS_IP=
set /P DNS_IP=DNS server ip address: %=%
echo Setting DNS server...
netsh interface ip set dns "Local Area Connection 9" static %DNS_IP%
```

## Port forward
```
netsh interface portproxy show all
netsh interface portproxy add v4tov4 listenport=[local-port] listenaddress=0.0.0.0 connectport=[remote-port] connectaddress=[remote-ip]
netsh interface portproxy delete v4tov4 listenport=[local-port] listenaddress=0.0.0.0
netsh interface portproxy reset
```
- https://docs.microsoft.com/en-us/windows-server/networking/technologies/netsh/netsh-interface-portproxy
- http://woshub.com/port-forwarding-in-windows/

## PowerShell remoting
```
Enable-PSRemoting

$creds = Get-Credential

Enter-PSSession -ComputerName [NAME] -Credentials $creds
Invoke-Command -ComputerName [NAME] -Credentials $creds { get-UICulture }
```

http://www.thecodeking.co.uk/2011/02/winrm-with-mixed-domain-environments.html

http://technet.microsoft.com/en-us/library/hh849707.aspx
http://technet.microsoft.com/en-us/library/hh849719.aspx
http://technet.microsoft.com/en-us/library/dd819505.aspx
http://msdn.microsoft.com/en-us/library/windows/desktop/ee706585(v=vs.85).aspx
http://technet.microsoft.com/en-us/magazine/ff700227.aspx