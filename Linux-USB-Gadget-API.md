Linux USB Gadget API provides Network, Serial, and Mass Storage over USB

## Mass storage (`g_mass_storage`)

- `modprobe g_mass_storage file=/dev/mmcblk0p1 stall=0`
  - `/dev/mmcblk0p1` is the FAT32 partition, you can change it to other partition.
  - [`stall=0` is only needed to be detected by Windows]((http://linlog.blogspot.com/2011/02/usb-file-storage-gadget.html)))

## Network (`g_ether`)

- Install module
  - **Manually** (after each restart): `modprobe g_ether`
  - **Debian/Ubuntu**: `echo "g_ether" >> /etc/modules`
  - **ArchLinux**: `echo "g_multi" > /etc/modules-load.d/usbgadget.conf`
- Exposes `usb0` network interface
- Configure interface
  - **Manually**:

    ```
    ifconfig usb0 192.168.7.2 netmask 255.255.255.252
    route add default gw 192.168.7.1
    echo "nameserver 192.168.1.1" >> /etc/resolv.conf
    ```

  - **Debian/Ubuntu**: append to `/etc/network/interfaces`

      ```
      # usb network interface
      auto usb0
      iface usb0 inet static
        address 192.168.7.2
        network 192.168.7.0
        netmask 255.255.255.0
        broadcast 192.168.7.255
      ```
  - **ArchLinux**: using [`netctl`](https://wiki.archlinux.org/index.php/netctl)
     - `cd /etc/netctl`
     - `cp examples/ethernet-static usb_network`
     - `vi usb_network` and set the following:
         
        ```
        Description='A basic static ethernet connection'
        Interface=usb0
        Connection=ethernet
        IP=static
        Address=('192.168.7.2/24')
        #Routes=('192.168.0.0/24 via 192.168.1.2')
        #Gateway='192.168.7.1'
        #DNS=('8.8.8.8')
        ```
     - `netctl enable usb_network`
     - `reboot` or `netctl start usb_network`
  - For more network configuration (setting up `udhcp`, etc), [see here](https://github.com/StrictlyBusiness/himg-ncs-rincs/wiki/Network)

## Serial (`g_serial`)

- `modprobe g_serial`

## Multi module (`g_multi`)
Combines `g_ether`, `g_serial`, `g_mass_storage` into a single module
- `modprobe g_multi file=/dev/mmcblk0p1`
- See configuration for individual modules

## Load modules on startup

- Install, either:
  - Add a line `g_multi` to `/etc/modules` (Debian, Ubuntu, ...)
  - Create `/etc/modules-load.d/usbgadget.conf` and add `g_multi` ([ArchLinux](https://wiki.archlinux.org/index.php/kernel_modules))
- Configure:
  - Create `/etc/modprobe.d/usbgadget.conf` and add `options g_multi file=/dev/mmcblk0p1 stall=0`

## Links
- [HoRNDIS: USB tethering driver for Mac OS X](http://joshuawise.com/horndis)
- [Linux-USB Gadget API Framework](http://www.linux-usb.org/gadget/)
- [USB File Storage Gadget](http://linlog.blogspot.com/2011/02/usb-file-storage-gadget.html)
- [BeagleBone Black Notes, Part 1](http://github.jfet.org/BBKNotes1.html)
- [Borrowed from this comment](http://www.armhf.com/boards/beaglebone-black/#comment-1248935733)
- [Serial over USB on BeagleBone](http://hipstercircuits.com/serial-over-usb-on-beaglebone/)
- [Linux Gadget Serial Driver](https://www.kernel.org/doc/Documentation/usb/gadget_serial.txt)