# Terminal

## QuickLook preview from command line
```
qlmanage -p <file>
```

## Why is my Mac slow?
```
top -o vsize
```

## Stop your Mac from sleeping for an hour
```
caffeinate -u -t 3600
```

## Execute command at given time
```
echo "ls -l" | at midnight
```

## Restart apps
The Finder crashed:
```
killall -KILL Finder
```
(you can also restart the Finder by option (=alt) + rightclicking the Finder icon in the Dock and selecting Relaunch. It doesn't always work though.)

The Dock crashed:
```
killall -KILL Dock
```

Spaces crashed:
```
killall -KILL Dock
```

The Menubar crashed/refuses to be clickable:
```
killall -KILL SystemUIServer
```

- http://www.mitchchn.me/2014/os-x-terminal/

## Create `.img` from `.dmg` image
```
hdiutil convert disk.dmg -format RdWr -o disk.img
```

## Setup Dnsmasq
- [Dnsmasq - network services for small networks](http://www.thekelleys.org.uk/dnsmasq/doc.html)
- [Never touch your local /etc/hosts file in OS X again](https://gist.github.com/ogrrd/5831371)
- [Using Dnsmasq for local development on OS X](https://passingcuriosity.com/2013/dnsmasq-dev-osx/)
- [Setting up a local DNS server on OSX](http://davebaker.me/articles/setting-up-a-local-dns-server-on-osx)

## Watch network packets
Watch interface `en4` for DNS packets
```
sudo tcpdump -A -s0 -nni en4 port 53
```

## Mount ssh partitions
### Install osxfuse and sshfs
```
brew install Caskroom/cask/osxfuse
brew install homebrew/fuse/sshfs\
```
### Mount ssh directory
```
sshfs pi@raspberrypi.local:/home/pi some_directory
```
### Unmount
umount some_directory