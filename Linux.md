Find out what shell you are currently running
=============================================
    echo $0

Pass output of command to another as argument
=============================================
using backtick (`)

    somecommand `anothercommand`

or using $()

    somecommand $(anothercommand)

or using xargs

    anothercommand | xargs somecommand 


'Tree' replacement using find/sed
=================================
    find . -print | sed -e 's;[^/]*/;|____;g;s;____|; |;g'
 
 or

    find . -type d | sed -e "s/[^-][^\/]*\//  |/g" -e "s/|\([^ ]\)/|-\1/"


Count files by type
===================
    find ${*-.} -type f | xargs file | awk -F, '\''{print $1}'\'' | awk '\''{$1=NULL;print $0}'\'' | sort | uniq -c | sort -nr


Get an ordered list of subdirectory sizes 
=========================================
    alias dux='du -sk ./* | sort -n | awk '\''BEGIN{ pref[1]="K"; pref[2]="M"; pref[3]="G";} { total = total + $1; x = $1; y = 1; while( x > 1024 ) { x = (x + 1023)/1024; y++; } printf("%g%s\t%s\n",int(x*10)/10,pref[y],$2); } END { y = 1; while( total > 1024 ) { total = (total + 1023)/1024; y++; } printf("Total: %g%s\n",int(total*10)/10,pref[y]); }'\'''  


Preserve file timestamps, ownership, and links on copy (is recursive)
=====================================================================
    cp -a 

-a : archive 

Change Timezone 
===============
bash
----
    export TZ=America/New_York

csh
---
    setenv TZ 'America/New_York'

To find timezone
----------------
    tzselect

Magic SysRq commands
====================
Reboot machine if not responsive 

    Press and hold 'Alt-PrintScreen' and type in the following letters: r-s-e-i-u-b

A good way to remember it is by the phrase: "Reboot System Even If Utterly Borked"

Command keys
------------
  - r - Turns off keyboard raw mode and sets it to XLATE.
  - k - Secure Access Key (SAK) Kills all programs on the current virtual console. NOTE: See important comments below in SAK section.
  - b - Will immediately reboot the system without syncing or unmounting your disks.
  - c - Will perform a kexec reboot in order to take a crashdump.
  - o - Will shut your system off (if configured and supported).
  - s - Will attempt to sync all mounted filesystems.
  - u - Will attempt to remount all mounted filesystems read-only.
  - p - Will dump the current registers and flags to your console.
  - t - Will dump a list of current tasks and their information to your console.
  - m - Will dump current memory info to your console.
  - v - Dumps Voyager SMP processor info to your console.
  - 0-9 - Sets the console log level, controlling which kernel messages will be printed to your console. ('0', for example would make it so that only emergency messages like PANICs or OOPSes would make it to your console.)
  - f  - Will call oom_kill to kill a memory hog process
  - e - Send a SIGTERM to all processes, except for init.
  - i - Send a SIGKILL to all processes, except for init.
  - l - Send a SIGKILL to all processes, INCLUDING init. (Your system will be non-functional after this.)
  - h - Will display help ( actually any other key than those listed above will display help. but 'h' is easy to remember

http://www.debian-administration.org/articles/457
http://www.makeuseof.com/tag/fix-unr...ard-shortcuts/

Find and remove all symlinks in directory (not including subdirectories)
========================================================================
    find . -maxdepth 1 -type l -exec rm -f {} \;

might be worth running without exec to see what will be removed

    find . -maxdepth 1 -type l 
 

Rsync
=====
    rsync -avzn user@server:remoteDirectory localDirectory

example: `rsync -avzn foo@bar:~/directory .`

- a:
- v:
- z:
- n: dry run


Grep/Awk Process Id
===================
    ps aux | grep Something | awk {'print $1 '}  
 

Find all process ids of program
===============================
Program name must be as it is in ps aux (full path more than likely - ex. /usr/sbin/apache2) 

    pidof <program_name>  
 

Killall replacement
===================
    kill -9 $(pidof <program_name>) 

Kill based on grep criteria
===========================
    kill -9 $(ps aux | grep apache | awk {'print $2'}) 

Kill processes using a file/socket
==================================
    sudo fuser -km /media/cdrom0

Kill processes on multiple servers based on a search
====================================================
    for s in server1 server2 server3; do echo === $s ===; ssh $s "ps aux | grep MY_SEARCH | grep -v grep | cut -c 9-14 | xargs kill"; done; 

awk {"print $2"} should work in place of cut -c #-#, but seemed to have difficulties on some machines.  Try awk, but if not, update the endpoints of cut to work (cutting out the pids after the username)

Find current working directory (cwd) of a process
=================================================
    ls -l /proc/<PID>/cwd
    sudo lsof -p <PID>
    pwdx <PID>
    readlink /proc/<PID>/cwd
    readlink /proc/$(pidof <program_name>)/cwd

List the network open ports on your server and the process that owns them
=========================================================================
    sudo lsof -i

or 

    sudo netstat -lptu
 

Search and replace across multiple files
========================================
    grep -r SOMESTRING * | sed -i s/STRING_TO_FIND/STRING_TO_REPLACE/g

- -i : change in place (overwrite the file)
- /g : make the replacement globally in the file
Note: Symlinks will not work


Console files differences better than standard diff
===================================================
    sdiff file1 file2 | less

Helpful flags:

- -l : print only the left column of identical lines
- -s : supress identical lines
- -w ## : set output width

vimdiff is also nice

    vimdiff file1 file2 
 

Howto Re-install Grub after windows wipes it out
=======================================================
swik.net/Ubuntu/Only+Ubuntu/Howto+Re-install+Gr...10/29/08

 
1. Boot off the LiveCD
  
2. Open a Terminal (Applications ->Accessories -> Terminal) and type in the following commands, noting that the first command will put you into the grub "prompt", and the next 3 commands will be executed there. Also note that hd0,0 implies the first hard drive and the first partition on that drive (where Linux is installed), which is where you probably installed grub to during installation. If not, then adjust accordingly. 

    sudo grub
    > root (hd0,0)
    > setup (hd0)
    > exit

3. Reboot (removing the livecd), and your boot menu should be back.Open the grub file

    sudo gedit /boot/grub/menu.lst
  
4. Scroll to the bottom and add the following:

    title Windows XP
    root (hd0,0)
    makeactive
    chainloader +1
 
Note that you should also verify that hd0,0 is the correct location for Windows. If you had installed Windows on the 4th partition on the drive, then you should change it to (hd0,3).

Less follow mode (instead of tail -f)  
=====================================
To automatically show changes as they occur in the file, open the file in follow mode using +F

    less +F <filename> 
  
If less is already open, you can press Shift+F to enter follow mode.  To exit follow mode, press Control + C.

I/O redirection 
===============
Redirect cmd output (stdout) to log.txt 

    cmd > log.txt

Append stdout to log.txt

    cmd >> log.txt

Send stdout to out_log.txt and stderr to err_log.txt 

    cmd 1> out_log.txt 2> err_log.txt

Redirect stdout and stderr to log.txt. Note: use >& for C shell. 

    cmd &> log.txt

Running processes 
=================
Run process in the background 

    ./cmd &

Run process in the background, and don't terminate when shell is terminated

    nohup ./cmd &

Grep 'or' operator
==================
Use '\|' to search for multiple items

    grep 'this\|that' * 

Refresh DHCP address
====================
    dhclient <INTERFACE_NAME> 

Connect to remote Linux X server (XDCMP) using Windows Cygwin
=============================================================
    XWin -screen 0 -clipboard -nodecoration -kb -nowinkill -unixkill -query <ipaddress>

http://www.dailygyan.com/2009/03/how-to-remotely-access-linux-gui-from.html

Open last command's result (file list) in vim
=============================================
Helpful with 'find' results

    vim `!!` 

Use vim as a pager (in place of less/more)
==========================================
    somecommand | vim -R - 

List file system lock files
===========================
Use `lslk` to list all file system locks

  lslk
  
  SRC        PID DEV     INUM SZ TY M ST WH END LEN NAME
  (unknown) 1536 8,1   927544     w 0  0  0   0   0 / (rootfs)
  atd       1785 8,1   927573  5  w 0  0  0   0   0 /var/run/atd.pid
  (unknown) 2034 8,1 14963655     w 0  0  0   0   0 / (rootfs)

Using the inode number (4th column), you can find the lock file
    find . -inum 14963655
    ./lock
    
To find the process name, check with lsof

    lsof | awk '$9 ~ /lock/ {print}'
    
    test      2033      root  200w      REG                8,1        0   14963655 /tmp/lock
    sleep     2035      root  200w      REG                8,1        0   14963655 /tmp/lock
 

Mount --bind as a substitute for symlink
========================================
    mkdir new_dir_to_mount_to
    mount --bind /volume1/orig_dir new_dir_to_mount_to

to bind on startup, put the following in /etc/fstab

    /volume1/orig_dir/ /volume1/video/new_dir_to_mount_to/ none bind 0 2 

http://lwn.net/Articles/159077/
http://serverfault.com/questions/98487/ln-s-vs-mount-bind
http://aplawrence.com/Linux/mount_bind.html
http://www.volkomenjuist.nl/blog/2009/03/07/symbolic-links-on-synology-ds209/

Find largest folder/file in directory 
=====================================
    du -xak .|sort -n|tail -50 
 
Check runlevel (current and previous)
=====================================
    who -r
    runlevel
    echo $RUNLEVEL
    echo $PREVLEVEL 