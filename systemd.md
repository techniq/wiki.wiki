## systemctl

### List services
```
systemctl list-units
systemctl list-units ava*
systemctl list-units type=target
```

### List failed services
Any of these will work
```
systemctl list-units --failed
systemctl --failed
systemctl --state=failed
```

### Enable / disable service at startup
```
systemctl enable example.service
systemctl disable example.service
```

### Start / stop a service
```
systemctl start example.service
systemctl stop example.service
```

### Location of service files
- `/lib/systemd/system/` - System services
- `/etc/systemd/system/` - Custom services

Need to run `systemctl daemon-reload` after making any changes

## journalctl

### Show logs for `example.service` unit
```
journalctl -u example.service
```

### Logs since last boot
```
journalctl -b
```

### Follow logs
```
journalctl -f
```

### Scroll to the end of the logs
```
journalctl -e
```

### Shows logs for process id
```
journalctl _PID=123
```

### Filter logs by priority
```
journalctl -p err
```

id  | name
--- | -----
0   | emerg
1   | alert
2   | crit
3   | err
4   | warning
5   | notice
6   | info
7   | debug

### Persistent logs
```
mkdir /var/log/journal
systemctl restart systemd-journald
```
- http://unix.stackexchange.com/questions/159221/how-display-log-messages-from-previous-boots-under-centos-7

### Reference
- https://www.digitalocean.com/community/tutorials/how-to-use-journalctl-to-view-and-manipulate-systemd-logs
- https://wiki.archlinux.org/index.php/systemd
- http://www.freedesktop.org/wiki/Software/systemd/
- http://www.freedesktop.org/software/systemd/man/
- http://www.freedesktop.org/software/systemd/man/systemd.unit.html
- http://www.freedesktop.org/software/systemd/man/systemd.service.html
- https://fedoraproject.org/wiki/How_to_debug_Systemd_problems
- http://dynacont.net/documentation/linux/Useful_SystemD_commands/
- http://0pointer.de/blog/projects/journalctl.html
- http://www.freedesktop.org/software/systemd/man/journalctl.html
- http://www.freedesktop.org/software/systemd/man/journald.conf.html