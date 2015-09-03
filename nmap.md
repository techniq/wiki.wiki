### Scan a network and find out which servers and devices are up and running
```
nmap -sP 192.168.1.0/24
```

### Scan a Single Host
```
nmap 192.168.1.2
```

### Scan multiple IP address or subnet
```
nmap 192.168.1.1 192.168.1.2 192.168.1.3
```

### Scan by Excluding a Host
```
nmap 192.168.1.0/24 --exclude 192.168.1.10
```
This will Exclude the Host while Scanning

### Fast Nmap Scanning for a Network range
```
nmap -F 192.168.1.10/24
```

### To See Packets send and receiving using Nmap
```
nmap --packet-trace 192.168.1.10
```

### Scan for a port
```
nmap -p 22 192.168.1.10
```

### scan for multiple ports
```
nmap -p 80,22,21,111
```

### Scan all ports
```
nmap -p "*" 192.168.1.10
```

### List only IPs for machine with ssh open
```
nmap -PN -p 22 --open -oG - 192.168.*.* | awk '$NF~/ssh/{print $2}'
```

- http://stackoverflow.com/questions/18130022/output-ip-only-from-an-nmap-scan-on-open-port