### Resize partition to expand 2GB image to full SD card size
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

### Manually partition SD card (partition, format, and extract separate boot and root images)

#### Partition SD card with boot and root partitions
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


### Export variables for slots / pins
Add the following to `~/.profile`
- `export SLOTS=/sys/devices/platform/bone_capemgr/slots`
- `export PINS=/sys/kernel/debug/pinctrl/44e10800.pinmux/pins`