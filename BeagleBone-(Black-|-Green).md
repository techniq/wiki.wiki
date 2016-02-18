## Setup Device Tree Overlay
- Debian no longer includes the overlays by default under `/lib/firmware`.  To install:
  - `apt-get install -y git`
  - `git clone https://github.com/beagleboard/bb.org-overlays` 
  - `cd bb.org-overlays/`
  - `./dtc-overlay.sh`
  - `./install.sh`
- Expose `/dev/ttyO1` on startup by loading `BB-UART1` device tree overlay on startup
  - `vi /boot/uEnv.txt`
  - `cape_enable=bone_capemgr.enable_partno=BB-UART1`
- Export variables for slots / pins in `~/.profile` to easy referencing:

  ```
  export SLOTS=/sys/devices/platform/bone_capemgr/slots
  export PINS=/sys/kernel/debug/pinctrl/44e10800.pinmux/pins
  ```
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