## Device tree overlay
### Install device tree overlays
- Debian no longer includes the overlays by default under `/lib/firmware`.  To install:
  - `apt-get install -y git`
  - `git clone https://github.com/beagleboard/bb.org-overlays` 
  - `cd bb.org-overlays/`
  - `./dtc-overlay.sh`
  - `./install.sh`

### Append variables to `/root/.profile` to easy referencing
```
export SLOTS=/sys/devices/bone_capemgr.9/slots
export PINS=/sys/kernel/debug/pinctrl/44e10800.pinmux/pins
```

`sudo su -` to switch to root user and load `/root/.profile`

### Information
Compiled device tree overlays `*.dtbo` files reside under `/lib/firmware`

**List current capes/slots**
`cat $SLOTS`
```
 0: 54:PF--- 
 1: 55:PF--- 
 2: 56:PF--- 
 3: 57:PF--- 
 4: ff:P-O-L Bone-LT-eMMC-2G,00A0,Texas Instrument,BB-BONE-EMMC-2G
 5: ff:P-O-L Bone-Black-HDMI,00A0,Texas Instrument,BB-BONELT-HDMI
```

**List current pins**
`cat $PINS`
```
registered pins: 142
pin 0 (44e10800) 00000031 pinctrl-single 
pin 1 (44e10804) 00000031 pinctrl-single 
pin 2 (44e10808) 00000031 pinctrl-single 
pin 3 (44e1080c) 00000031 pinctrl-single
...
pin 137 (44e10a24) 00000028 pinctrl-single 
pin 138 (44e10a28) 00000028 pinctrl-single 
pin 139 (44e10a2c) 00000028 pinctrl-single 
pin 140 (44e10a30) 00000028 pinctrl-single 
pin 141 (44e10a34) 00000020 pinctrl-single 
```

### Export / install cape/slot
`echo BB-UART1 > $SLOTS`

### Unexport / uninstall cape/slot
`echo -6 > $SLOTS`

### Pin modes (pinmux)
| Bit       | 5      | 4         | 3             | 2 1 0
| --------- | ------ | --------- |-------------- | --------
| Set (1)   | Input  | Pull Up   | Pull Enabled	 | Mode 0-7
| Clear (0) | Output | Pull Down | Pull disabled | 

### Enable overlay on startup
- `mkdir /mnt/boot`
- `mount /dev/mmcblk0p1 /mnt/boot`
- `vi /mnt/boot/uEnv.txt`
  - Expose `/dev/ttyO1` on startup by loading `BB-UART1` device tree overlay on startup
  - `cape_enable=bone_capemgr.enable_partno=BB-UART1`
  - (OLD?) `capemgr.enable_partno=BB-UART1`
  - (OLD?) `capemgr.disable_partno=BB-BONELT-HDMI,BB-BONELT-HDMIN,BB-BONE-EMMC-2G`
  - (OLD?) It is currently [not possible](http://elinux.org/Beagleboard:BeagleBoneBlack_Debian#Loading_custom_capes) to add custom capes/overlays at startup using `capemgr.enable_partno=...`.  Instead you must add `CAPE=BB-SPI1-01` to `/etc/default/capemgr`

### Upgrade device tree compiler with symbol (-@ flag) support

Some distros (ArchLinux, at least the `dtc-overlay` package) already have this patch applied
```
wget -c https://raw.github.com/RobertCNelson/tools/master/pkgs/dtc.sh
chmod +x dtc.sh
./dtc.sh
```

- https://github.com/beagleboard/bb.org-overlays
- https://eewiki.net/display/linuxonarm/BeagleBone+Black#BeagleBoneBlack-capemgr:v4.1.x+
[Reference](https://github.com/jadonk/bonescript#installation) [2](http://eewiki.net/display/linuxonarm/BeagleBone#BeagleBone-Upgradedistro%22device-tree-compiler%22package) [3](http://learn.adafruit.com/introduction-to-the-beaglebone-black-device-tree/compiling-an-overlay)
- [Introduction to the BeagleBone Black Device Tree](http://learn.adafruit.com/introduction-to-the-beaglebone-black-device-tree/overview)
- [test-capemgr](https://github.com/jadonk/validation-scripts/tree/master/test-capemgr)
- [Beagle Bone Black Device-Tree Overlay Generator](http://kilobaser.com/blog/2014-07-28-beaglebone-black-devicetreeoverlay-generator)
- http://www.devicetree.org/Device_Tree_Usage
- https://github.com/beagleboard/bb.org-overlays
- https://eewiki.net/display/linuxonarm/BeagleBone+Black#BeagleBoneBlack-capemgr:v4.1.x+


## User LEDs
- `/sys/devices/ocp.3/gpio-leds.8/leds/beaglebone:green:usr0`
- `/sys/devices/ocp.3/gpio-leds.8/leds/beaglebone:green:usr1`
- `/sys/devices/ocp.3/gpio-leds.8/leds/beaglebone:green:usr2`
- `/sys/devices/ocp.3/gpio-leds.8/leds/beaglebone:green:usr3`

```
echo 1 > /sys/devices/ocp.3/gpio-leds.8/leds/beaglebone:green:usr0/brightness
``` 

## Turn off onboard flashing LEDs
```
for x in {0,1,2,3}; do echo 0 > /sys/class/leds/beaglebone\:green\:usr$x/brightness; done
```
- http://beaglebone.cameon.net/home/using-the-user-leds

## GPIOs
### Change pin
```
echo 32 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio32/direction
echo 1 > /sys/class/gpio/gpio32/value
```

### Check pin status
`cat /sys/kernel/debug/gpio`
```
root@beaglebone:~# cat /sys/kernel/debug/gpio
GPIOs 0-31, gpio:

GPIOs 32-63, gpio:
 gpio-52  (eMMC_RSTn           ) out lo
 gpio-53  (beaglebone:green:usr) out lo
 gpio-54  (beaglebone:green:usr) out lo
 gpio-55  (beaglebone:green:usr) out hi
 gpio-56  (beaglebone:green:usr) out lo
 gpio-59  (McASP Clock Enable P) out hi

GPIOs 64-95, gpio:

GPIOs 96-127, gpio:
```

### Pingroups
`cat /sys/kernel/debug/pinctrl/44e10800.pinmux/pingroups`
```
root@beaglebone:~# cat /sys/kernel/debug/pinctrl/44e10800.pinmux/pingroups
registered pin groups:
group: pinmux_userled_pins
pin 21 (44e10854)
pin 22 (44e10858)
pin 23 (44e1085c)
pin 24 (44e10860)

group: pinmux_rstctl_pins
pin 20 (44e10850)

group: pinmux_i2c0_pins
pin 98 (44e10988)
pin 99 (44e1098c)

group: pinmux_i2c2_pins
pin 94 (44e10978)
pin 95 (44e1097c)
```

### Debouncing

1. Add `debounce_interval = <50>;` as part of the device tree overlay [example](http://hipstercircuits.com/capture-input-events-via-gpio-on-beaglebone-black/)
2. Debounce in sofware (use a library: [lodash/underscore](http://lodash.com/docs#debounce))

```
Maximum Voltage: 3.3V
Maximum Current: 4mA - 6mA
```

### Libraries
- [bonescript](https://github.com/jadonk/bonescript/)
- [onoff](https://www.npmjs.org/package/onoff) - GPIO access and interrupt detection on the BeagleBone or Raspberry Pi
- [GpiO](https://github.com/EnotionZ/GpiO)
- [native-gpio](https://www.npmjs.org/package/native-gpio) - sysfs GPIO wrapper for node.js

### Links
- [GPIOs on the Beaglebone Black using the Device Tree Overlays](http://derekmolloy.ie/gpios-on-the-beaglebone-black-using-device-tree-overlays/)
- [Pinout Tables](http://robotic-controls.com/node/68)
- [Using BeagleBone Black GPIOs](http://www.armhf.com/index.php/using-beaglebone-black-gpios/)
- [Cameon - Using the GPIO ports](http://beaglebone.cameon.net/home/using-the-gpios)
- [How to use GPIO signals](https://developer.ridgerun.com/wiki/index.php/How_to_use_GPIO_signals)
- [GPIOs already in use](http://beaglebone.cameon.net/home/using-the-gpios/gpios-already-in-use)
- [Derek Molloy - Useful header table PDFs](https://github.com/derekmolloy/boneDeviceTree/tree/master/docs)
- [bonescript pinIndex](https://github.com/jadonk/bonescript/blob/master/src/bone.js)


## Resize partition to expand 2GB image to full SD card size
  - Run `/opt/scripts/tools/grow_partition.sh` or
  - Manually repartition and resize filesystem
    - By default, most disk images are made to fit on the internal 2GB eMMC (pre-revision C, which bumped to 4GB).  To resize the partition and filesystem to the full size of the card (ex. 8GB card), follow these [instructions](http://www.armhf.com/expanding-linux-partitions-part-2-of-2/) [[2](http://blogspot.tenettech.com/?p=2932)] [[3](http://dotnetdavid.wordpress.com/2013/09/28/beaglebone-black-get-more-space-from-your-sd-card/)]
    - Delete second partition and recreate with all remaining space
        ```
        $ fdisk /dev/mmcblk0
        d
        2

        n
        p
        2
        <enter>
        <enter>

        w
        $ reboot

        (after rebooting)
        $ resize2fs /dev/mmcblk0p2
        ```

***

## Manually partition SD card (partition, format, and extract separate boot and root images)

  - Partition SD card with boot and root partitions
    ```
    # fdisk /dev/mmcblk0
    o
    p

    n
    p
    1
    +64M
    t
    e
    a

    n
    p
    2
    <enter>
    <enter>

    w
    ```
  - Format filesystems
    - Using `mkfs.vfat` and `mkfs.ext4` requires Linux.  Setup a Virtualbox/Vagrant box and configure a USB filter to pass the SD card to the VM

      - `vagrant init ubuntu/trusty64`
      - Plug in the card reader.
      - Run `VBoxManage list usbhost` and note the card reader's `VendorId` and `ProductId`.
      - Unplug the card reader.
      - Edit the `Vagrantfile` and add the following (being sure to update the vendorid and productid accordingly).  Also be sure to add a synced folder so the filesystem images can be accessed later (unless you download the images inside the VM)
      ```
      config.vm.synced_folder "/Users/smlynch", "/home/smlynch"
      config.vm.provider "virtualbox" do |vb|
          vb.customize ['modifyvm', :id, '--usb', 'on']
          vb.customize ['usbfilter', 'add', '0', '--target', :id, '--name', 'Card Reader', '--vendorid', '0x0bda', '--productid', '0x0307']
      end
      ```
      - Turn on the VM: `vagrant up`
      - Plug in card reader
      - Run `dmesg` and look for the card readers device (ex. `/dev/sdb`)
      - Create the boot partition's fat16 filesystem: `mkfs.vfat -F 16 /dev/sdb1`
      - Create the root partition's ext4 filesystem: `mkfs.ext4 /dev/sdb2`

    - To unmount the card reader and expose on the host instead of the VM guest
      - `VBoxManage list runningvms` - Find the VMs UUID
      - `VBoxManage list usbhost` - Find the card reader's UUID
      - `VBoxManage controlvm <vm_uuid> usbdetach <usb_uuid>`

  - Extract filesystem images
    Download the BeagleBone bootloader tarball and extract the files onto the first partition of the SD card. These files contain the bootloaders needed to load the kernel. The file MLO needs to be the first file put onto the FAT partition, and extracting the tarball as-is should do this for you. If you have problems getting to U-Boot, re-format and place the files manually.

    ``` 
    wget http://archlinuxarm.org/os/omap/BeagleBone-bootloader.tar.gz
    mkdir boot
    mount /dev/sdb1 boot
    tar -xvf BeagleBone-bootloader.tar.gz -C boot
    umount boot
    ```

    Download the root filesystem tarball and extract it (as root, not via sudo) to the ext3 partition on either the SD card or the USB drive. It is important to do this as root, as special files need to be created as part of the filesystem that can only be created by root.
    ```
    wget http://archlinuxarm.org/os/ArchLinuxARM-am33x-latest.tar.gz
    mkdir root
    mount /dev/sdb2 root
    tar -xf ArchLinuxARM-am33x-latest.tar.gz -C root
    umount root
    ```

  - Boot
    Insert the card into the system and apply power while holding down the boot selection switch located on the top of the board near where the micro SD card plugged in. This will tell the board to boot from SD instead of eMMC. After the system is booted, you can SSH to the IP that gets assigned and login with the user/pass: root/root.

  - Shutdown the VM: `vagrant suspend`

References
- http://www.armhf.com/boards/beaglebone-black/bbb-sd-install/
- http://archlinuxarm.org/platforms/armv7/ti/beaglebone-black
- http://spin.atomicobject.com/2014/03/21/smartcard-virtualbox-vm/