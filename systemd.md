## systemctl
```
systemctl list-units
systemctl list-units ava*
systemctl list-units type=target
systemctl list-units --failed OR systemctl --failed OR systemctl --state=failed

systemctl enable rinc.service
systemctl start rinc.service
systemctl status rinc.service
```

- `/lib/systemd/system/` - System services
- `/etc/systemd/system/` - Custom services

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
journalctl -u rinc.service -b # Since last boot
journalctl -u rinc.service -f # Follow
journalctl -u rinc.service -e # Scroll to end
journalctl _PID=177           # 
```

`docker logs rinc -f`

- https://wiki.archlinux.org/index.php/systemd
- http://www.freedesktop.org/wiki/Software/systemd/
- http://www.freedesktop.org/software/systemd/man/
- http://www.freedesktop.org/software/systemd/man/systemd.unit.html
- http://www.freedesktop.org/software/systemd/man/systemd.service.html
- https://fedoraproject.org/wiki/How_to_debug_Systemd_problems
- http://dynacont.net/documentation/linux/Useful_SystemD_commands/