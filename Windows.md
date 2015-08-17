## Set DNS server
```
@ECHO OFF
set DNS_IP=
set /P DNS_IP=DNS server ip address: %=%
echo Setting DNS server...
netsh interface ip set dns "Local Area Connection 9" static %DNS_IP%
```