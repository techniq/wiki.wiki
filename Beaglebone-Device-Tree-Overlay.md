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
