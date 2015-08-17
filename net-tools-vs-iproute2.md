| Description        | net-tools          | iproute2            |
| ------------------ | ------------------ | ------------------- |
| ARP Table          | `arp -na`          | `ip neighbor`        |
| Show interfaces    | `ifconfig`         | `ip link`             |
| Show interfaces    | `ifconfig -a`      | `ip addr show`        |
| Bring up interface | `ifconfig eth0 up` | `ip link set eth0 up` |
| Show Routing Table | `netstat -r`       | `ip route`            |
| Show Routing Table | `route -n`         | `ip route show`       |
| Add Route          | `route add`        | `ip route add`        |
| Delete Route       | `route del`        | `ip route del`        |

http://linoxide.com/linux-command/use-ip-command-linux/