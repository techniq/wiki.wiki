# Docker

- [Cheatsheet](https://github.com/wsargent/docker-cheat-sheet)
- Docs
  - [docker run](https://docs.docker.com/engine/reference/run/)
  - [docker-compose.yml](https://docs.docker.com/compose/compose-file/)
- `^P`, `^Q` - detach from process.  [ref](http://stackoverflow.com/questions/19688314/how-do-you-attach-and-detach-from-dockers-process)
- [Docker Version Manager](https://github.com/getcarina/dvm)

## Run app with cwd and port mapping
```
docker run -it --rm -v `pwd`:/app -w /app -p 3000:3000 node:6.2.0 npm start
```

## Shell helpers

### Get the last container ID
```
alias docker-last="docker ps -l
```

### Get a container's IP
```
alias docker-get-ip="docker inspect --format '{{ .NetworkSettings.IPAddress }}'"
```

### Get a container's image
```
alias docker-get-image="docker inspect --format '{{ .Image }}'"
```

### Remove all exited docker containers
```
alias docker-rm-exited="docker ps -aqf status=exited | xargs docker rm"
```

### Remove all untagged docker images
```
alias docker-rmi-untagged="docker rmi $(docker images -f "dangling=true" -q | xargs)"
```

### Shorthand for docker build
```
db() { docker build -t="$1" .; }
```

- http://layer0.authentise.com/docker-4-useful-tips-you-may-not-know-about.html

### Change port mapping of an existing container
stop running container
```
docker stop test01
```

commit the container
```
docker commit test01 test02
```

re-run from the commited image
```
docker run -p 8080:8080 -td test02
```
Where the first 8080 is the local port and the second 8080 is the container port.

- [Reference](http://stackoverflow.com/questions/19335444/how-to-assign-a-port-mapping-to-an-existing-docker-container)

### Transfer a Docker image to another machine without using a registry

```sh
docker save <image> | bzip2 | \
     ssh user@host 'bunzip2 | docker load'
```

It's also a good idea to put pv in the middle of the pipe to see how the transfer is going:

```sh
docker save <image> | bzip2 | pv | \
     ssh user@host 'bunzip2 | docker load'
```
- http://stackoverflow.com/questions/23935141/how-to-copy-docker-images-from-one-host-to-another-without-via-repository
- https://blog.giantswarm.io/moving-docker-container-images-around/

---

## Docker registry
- https://github.com/docker-oxford/local-registry
- https://github.com/docker-oxford/registry-pi

---

## docker-machine / boot2docker / VirtualBox

### Development environment
- [dinghy](https://github.com/codekitchen/dinghy) - OSX-only wrapper around docker-machine that provides faster volume sharing (using NFS), filesystem events (for live reload), and built-in DNS and HTTP proxy.
- [docker-machine-nfs](https://github.com/adlogix/docker-machine-nfs) - Activates NFS for an existing boot2docker box created through Docker Machine
- [docker-osx-dev](https://github.com/brikis98/docker-osx-dev) - Uses rsync to share files (faster than vboxsf and NFS)
- [Other alternatives](https://github.com/brikis98/docker-osx-dev#alternatives)

### Enable insecure local repository
- `docker-machine ssh`
- open `/var/lib/boot2docker/profile`, append ` --insecure-registry docker.local.sbcs.com:5000`` to EXTRA_ARGS
- `/etc/init.d/docker restart`

### Adjust CPU and Memory
```
VBoxManage modifyvm himg-ncs --cpus=2 --memory=4096
```

### Add bridged interface
```
VBoxManage modifyvm himg-ncs --nic3 bridged --bridgeadapter3 eth0 # or en1 on Mac, for example
```

### Update bridged interface
```
VBoxManage controlvm himg-ncs nic3 bridged eth0 # or en1 on Mac, for example
```

### Run single command
```
docker-machine env
ssh docker@$(docker-machine ip) -i $DOCKER_CERT_PATH/id_rsa
```
    
### Mount home directory (linux)
```
VBoxManage sharedfolder add himg-ncs --name ncs_home --hostpath /home/ncs --automount
sudo mount -t vboxsf ncs_home /home/ncs
```
    
remove share
```
VBoxManage sharedfolder remove himg-ncs --name ncs_home
```

### Volumes
- http://stackoverflow.com/questions/18496940/how-to-deal-with-persistent-storage-e-g-databases-in-docker/
- https://medium.com/@ramangupta/why-docker-data-containers-are-good-589b3c6c749e#.dpo1ohh4g
- http://crosbymichael.com/advanced-docker-volumes.html

### Change `docker0` interface IP
- Edit `/etc/default/docker` and change `DOCKER_OPTS=` to include `--bip=10.1.1.1/24` (or any other subnet)
- Stop the docker servicer `service docker stop`
- Install bridge-utils `sudo apt-get install bridge-utils`
- Shutdown the bridge `ip link set dev docker0 down`
- Delete the bridge `brctl delbr docker0`
- Start docker `service docker start`


- http://khornberg.github.io/articles/change-docker-ip/
- http://sexysexypenguins.com/2014/05/07/changing-the-ip-range-for-docker0/
- https://support.zenoss.com/hc/en-us/articles/203582809-How-to-Change-the-Default-Docker-Subnet
- https://docs.docker.com/articles/networking/#docker0

## Docker for Mac

### Resize disk
- `brew install qemu`
- Check space: `docker run --rm alpine df -h`
- `qemu-img info Docker.qcow2` (maybe `/Applications/Docker.app/Contents/Resources/moby/data.qcow2`)
- `qemu-img resize Docker.qcow2 +5g`
- `qemu-img info Docker.qcow2`
- Download gpartd iso from http://gparted.org/download.php
- `qemu-system-x86_64 -drive file=Docker.qcow2  -m 512 -cdrom ~/Downloads/gparted-live-0.25.0-3-i686.iso -boot d -device usb-mouse -usb`

- See:
  - https://forums.docker.com/t/consistently-out-of-disk-space-in-docker-beta/9438/9
  - https://forums.docker.com/t/no-space-left-on-device-error/10894/26

## See also
- [[Docker (ARM)|Docker-(ARM)]]