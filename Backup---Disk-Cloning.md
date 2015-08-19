### Backup / Disk cloning

Backup
- Entire disk (partition table and boot/root partitions)
  - `sudo dd if=/dev/<disk> bs=1m | gzip -c > disk_$(date +%F).img.gz`
- Per partition (must recreate partition table first)
  - `sudo dd if=/dev/<boot partition> bs=1m | gzip -c  > boot_$(date +%F).img.gz`
  - `sudo dd if=/dev/<root partition> bs=1m | gzip -c  > root_$(date +%F).img.gz`

Restore
- Entire disk (partition table and boot/root partitions)
  - `gunzip -c disk_<date>.img.gz | sudo dd of=<disk_dev> bs=1m`
- Per partition (must recreate partition table first)
  - `gunzip -c boot_<date>.img.gz | sudo dd of=<boot_dev> bs=1m`
  - `gunzip -c root_<date>.img.gz | sudo dd of=<root_dev> bs=1m`

- `sudo dd if=boot_20141210.img of=<boot_dev> bs=1m`
- `sudo dd if=root_20141210.img of=<root_dev> bs=1m`

Software to write images with Windows (untested)
- http://sourceforge.net/projects/win32diskimager/
- http://sourceforge.net/projects/usbwriter/
- http://uranus.chrysocome.net/linux/rawwrite/

Further reading
- https://wiki.archlinux.org/index.php/Disk_Cloning
- https://wiki.archlinux.org/index.php/USB_flash_installation_media
- http://elinux.org/RPi_Easy_SD_Card_Setup
- http://www.raspberrypi.org/documentation/installation/installing-images/mac.md


- Backup SD card
  - `sudo dd if=/dev/rdisk# conv=sync,noerror bs=4096 | pv | dd of=disk_2015-08-11.img`
    - Note: While `bs=1m` will allow creating the image much faster (~24MB/s instead of 2MB/s), it appears to cause corruption of some files after writing back.  For example, `/boot/dtbs/4.1.2-bone12/` was a file instead of a directory (with 22 files within in).
- Create SD card
  - Put in new SD card
  - `diskutil unmount /dev/disk#s1`
    - Only if mounted
  - `dd if=disk_2015-08-11.img | pv | sudo dd of=/dev/rdisk# bs=1m`