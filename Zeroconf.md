## Install Avahi
- Install
  - Debian: `sudo apt-get install avahi-daemon`
  - ArchLinux: `sudo pacman -S avahi`
    - Edit `/etc/avahi/avahi-daemon.conf` change `#disallow-other-stacks=no` to `disallow-other-stacks=yes`
      - https://github.com/archlinuxarm/PKGBUILDs/issues/606
- Enable service at startup (systemd): `systemctl enable avahi-daemon`

### Browse services
- `avahi-browse` (Linux) - [docs](http://manpages.ubuntu.com/manpages/hardy/man1/avahi-browse.1.html)
- `dns-sd -B` (Mac, built in)
- Node package `bonjour` ([npm install -g bonjour-browser](https://github.com/watson/bonjour-browser))

Browse all services
- `avahi-browse -a`
- `dns-sd -B`
- `bonjour`

Browse ssh services
- `avahi-browse _ssh._tcp`
- `dns-sd -B _ssh._tcp`
- `bonjour ssh`

## Reference
- [Zeroconf](https://en.wikipedia.org/wiki/Zero-configuration_networking)
  - [Avahi](http://en.wikipedia.org/wiki/Avahi_(software)) (Linux)
  - Bonjour (Mac)
- DNS Service discovery (dns-sd)
- [Multicast DNS](http://en.wikipedia.org/wiki/Multicast_DNS) / mdns
- http://ozancaglayan.com/2013/11/14/ubuntu-13-10-for-beaglebone-black-setting-up-zeroconf-part-ii/
- https://help.ubuntu.com/community/HowToZeroconf
- https://wiki.ubuntu.com/ZeroConfNetworking

Node libraries
- https://github.com/watson/bonjour
- https://github.com/watson/bonjour-browser
- https://github.com/watson/airplay-server
- https://github.com/watson/ipp-printer
- https://github.com/watson/mdns-txt
- https://github.com/mafintosh/multicast-dns
- https://github.com/mafintosh/chromecasts
- https://github.com/mafintosh/dns-discovery
