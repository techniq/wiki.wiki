## Setup usb0 interface ([Linux-USB Gadget API](http://www.linux-usb.org/gadget/) ethernet)
See [here](https://github.com/StrictlyBusiness/himg-ncs-rincs/wiki/Linux-USB-Gadget-API-(Network,-Serial,-and-Mass-Storage-over-USB)#network-g_ether)

## Setup wlan0 interface
    iface wlan0 inet dhcp
        wpa-ssid "..."
        wpa-psk  "..."

### Setup wlan0 on Arch Linux
- `pacman -Syy`
- `pacman -S wcid`
- `wcid`
- `wcid-curses`
- ...

[wpa_cli](http://sirlagz.net/2012/08/27/how-to-use-wpa_cli-to-connect-to-a-wireless-network/)

## Setup port forwarding on host machine
On Mac (where `en1` is the interface to share (ex. `en1` is my wireless adapter))
```
sudo sysctl -w net.inet.ip.fw.enable=1
sudo sysctl -w net.inet.ip.forwarding=1
sudo natd -interface en1
sudo ipfw add divert natd ip from any to any via en1
```

On Linux
```
sudo su
#eth0 is my internet facing interface, eth3 is the BeagleBone USB connection
ifconfig eth3 192.168.7.1
iptables --table nat --append POSTROUTING --out-interface eth0 -j MASQUERADE
iptables --append FORWARD --in-interface eth3 -j ACCEPT
echo 1 > /proc/sys/net/ipv4/ip_forward
```

On the BBB, you might also need to add a default route
```
route add default gw 192.168.7.1
```
 
## Setup as an Access Point
- https://frillip.com/using-your-raspberry-pi-3-as-a-wifi-access-point-with-hostapd/
- https://seravo.fi/2014/create-wireless-access-point-hostapd

```
sudo apt-get install hostapd
```

Edit wireless interface `sudo vi /etc/network/interfaces`
```
# WiFi
auto wlan1
iface wlan1 inet static
   address 192.168.4.1
   network 192.168.4.0
   netmask 255.255.255.0
   broadcast 192.168.4.255
#  hostapd /etc/hostapd/hostapd.conf
```

Edit hostapd config `vi /etc/default/hostapd`
```
ssid=<YOUR_SSID>
wpa_passphrase=<PASSPHRASE>
interface=wlan0
#bridge=br0
auth_algs=3
channel=7
driver=nl80211
hw_mode=g
logger_stdout=-1
logger_stdout_level=2
max_num_sta=5
rsn_pairwise=CCMP
wpa=2
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP CCMP
#ctrl_interface=/var/run/hostapd
```

Set hostapd config `vi /etc/default/hostapd`

    DAEMON_CONF="/etc/hostapd/hostapd.conf"
    
## Setup as a DHCP server
### Using `udhcp` (Debian, Ubuntu)

    sudo apt-get install udhcpd

Edit `/etc/default/udhcpd`

Edit `/etc/udhcpd.conf`

    interface       wlan0
    max_leases      1
     
    start           192.168.10.2
    end             192.168.10.2
     
    opt     dns     8.8.4.4
    option  subnet  255.255.255.252
    opt     router  192.168.10.1

Start/stop udhcp on network up/down

    # The omap usb network interface
    allow-hotplug usb0
    iface usb0 inet static
            address 192.168.99.1
            netmask 255.255.255.0
     
            up /sbin/iptables -A POSTROUTING -t nat -j MASQUERADE -s 192.168.99.0/24
            up /sbin/sysctl -w net.ipv4.ip_forward=1
            up /usr/sbin/udhcpd -S
            down /sbin/iptables -F -t nat
            down killall udhcpd

### Using `dhcp` ([ArchLinux](https://wiki.archlinux.org/index.php/Dhcpd))

- `pacman -S dhcp`
- Move existing configuration `mv /etc/dhcpd.conf /etc/dhcpd.conf.orig`
- Create basic configuration `vi /etc/dhcpd.conf`

  ```
  option domain-name-servers 8.8.8.8, 8.8.4.4;
  option subnet-mask 255.255.255.0;
  option routers 192.168.7.2;
  subnet 192.168.7.0 netmask 255.255.255.0 {
    range 192.168.7.1 192.168.7.1;
    default-lease-time 600; # 10 minutes
    max-lease-time 600;     # 10 minutes
  }
  ```
- Create systemd service file to only listen on one interface `vi /etc/systemd/system/dhcpd4@.service`

  ```
  [Unit]
  Description=IPv4 DHCP server on %I
  Wants=network.target
  After=network.target

  [Service]
  Type=forking
  PIDFile=/run/dhcpd4.pid
  ExecStart=/usr/bin/dhcpd -4 -q -pf /run/dhcpd4.pid %I
  KillSignal=SIGINT

  [Install]
  WantedBy=multi-user.target
  ```
- Enable service on startup for only the `usb0` interface `systemctl enable dhcpd4@usb0.service`
- `reboot` or start service `systemctl start dhcpd4@usb0.service`

To manually clear dhcp leases
- `systemctl stop dhcpd4@.service`
- `sudo echo "" > /var/lib/dhcp/dhcpd.leases`
- `sudo rm /var/lib/dhcpd/dhcpd.leases~`
- `systemctl stop dhcpd4@.service`

## Zero-configuration networking (zeroconf / avahi / mdns)
- http://ozancaglayan.com/2013/11/14/ubuntu-13-10-for-beaglebone-black-setting-up-zeroconf-part-ii/
- https://help.ubuntu.com/community/HowToZeroconf
- https://wiki.ubuntu.com/ZeroConfNetworking
- http://en.wikipedia.org/wiki/Zero-configuration_networking
- http://en.wikipedia.org/wiki/Avahi_(software)
- http://en.wikipedia.org/wiki/Multicast_DNS

### ArchLinux
- Install `pacman -S avahi`
- Edit `/etc/avahi/avahi-daemon.conf` change `#disallow-other-stacks=no` to `disallow-other-stacks=yes`
  - https://github.com/archlinuxarm/PKGBUILDs/issues/606
- Enable service at startup: `systemctl enable avahi-daemon`

### Browse SSH services (Mac OSX)
- `dns-sd -B _ssh._tcp .`
  
## Resources
- http://adis.ca/post/beaglebone-first-impressions/
- [BeagleBone Internet over USB only](http://robotic-controls.com/learn/beaglebone/beaglebone-internet-over-usb-only)
- [Getting Started – USB Network Adapter on the Beaglebone](http://derekmolloy.ie/beaglebone/getting-started-usb-network-adapter-on-the-beaglebone/)