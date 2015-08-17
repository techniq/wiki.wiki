BIOS information
================
    dmidecode -t bios
 

Manufactor, Model and Serial Number
===================================
    dmidecode -t system

just serial number (Dell Service Tag)

    dmidecode -s system-serial-number
 

Memory Information
==================
Max memory support 

    dmidecode -t 16
    
Memory in each slot 

    dmidecode -t 17

More information 

    dmesg | grep Memory
    grep -i memtotal /proc/meminfo
    free

Find Distribution type and version
==================================
    lsb_release -a

example 

    No LSB modules are available.
    Distributor ID: Ubuntu
    Description:    Ubuntu 7.04
    Release:        7.04
    Codename:       feisty

Another way

    cat /etc/issue


Processor Information
=====================
    uname -a

example 

    Linux VM1 2.6.16.21-0.8-smp #1 SMP Mon Jul 3 18:25:39 UTC 2006 x86_64 x86_64 x86_64 GNU/Linux

    cat /proc/cpuinfo

    dmesg | grep CPU

32-bit or 64-bit?
-----------------
    lshw -class processor 

look at width, should be "width: 64 bits" 

    uname -m
  
i386 or i686 is 32 bit, x86_64 is 64bit


Another way 

    file /sbin/init

example 

    /sbin/init: ELF 64-bit LSB executable, AMD x86-64, version 1 (SYSV), for GNU/Linux 2.6.4, statically linked, for GNU/Linux 2.6.4, stripped
 
 
Get UUID of hard drives
=======================
    ls -l /dev/disk/by_uuid 

Find who is logged into a Windows machine remotely 
==================================================
    wmic -U DOMAIN/USER //IP_ADDRESS_OR_HOSTNAME "select UserName from Win32_ComputerSystem"
 

DMI Types
=========
    dmidecode -t #

Following are the different DMI types available.

       Type   Information

       ----------------------------------------

          0   BIOS

          1   System

          2   Base Board

          3   Chassis

          4   Processor

          5   Memory Controller

          6   Memory Module

          7   Cache

          8   Port Connector

          9   System Slots

         10   On Board Devices

         11   OEM Strings

         12   System Configuration Options

         13   BIOS Language

         14   Group Associations

         15   System Event Log

         16   Physical Memory Array

         17   Memory Device

         18   32-bit Memory Error

         19   Memory Array Mapped Address

         20   Memory Device Mapped Address

         21   Built-in Pointing Device

         22   Portable Battery

         23   System Reset

         24   Hardware Security

         25   System Power Controls

         26   Voltage Probe

         27   Cooling Device

         28   Temperature Probe

         29   Electrical Current Probe

         30   Out-of-band Remote Access

         31   Boot Integrity Services

         32   System Boot

         33   64-bit Memory Error

         34   Management Device

         35   Management Device Component

         36   Management Device Threshold Data

         37   Memory Channel

         38   IPMI Device

         39   Power Supply

Instead of type_id, you can also pass the keyword to the -t option of the dmidecode command. Following are the available keywords.



       Keyword     Types

       ------------------------------

       bios        0, 13

       system      1, 12, 15, 23, 32

       baseboard   2, 10

       chassis     3

       processor   4

       memory      5, 6, 16, 17

       cache       7

       connector   8

       slot        9

CPU Temperature
===============
Option 1
--------
Requires kernel modules support, and enable this in kernel option. 

    cat /proc/acpi/thermal_zone/THRM/temperature

Option 2
--------
Install lm-sensors

    sudo apt-get install lm-sensors

Then run:

    sensors-detect

there will be some questions and you can answer them all YES.

Now,use this command and you will get cpu temperature:

    sensors