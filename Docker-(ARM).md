# Docker

- [Get Started with Docker 1.12 on Raspberry Pi](http://blog.alexellis.io/getting-started-with-docker-on-raspberry-pi/)
- [Docker for Your Pocket - Streamlined](http://www.rampmeupscotty.com/blog/2015/12/05/docker-for-your-pocket-streamlined/)
- [Let's get physical with Docker on the Raspberry Pi](http://blog.hypriot.com/post/lets-get-physical/)
- https://github.com/hypriot/rpi-node
- https://github.com/twissmueller/docker-pi
- http://vielmetti.typepad.com/vacuum/2015/05/running-node-red-on-a-raspberry-pi-with-docker-and-hypriot.html

### Run ARM images on X86 machines
- Run `docker run --rm --privileged vicamo/binfmt-qemu:latest` to enable qemu binfmt support for VM 
- or [setup containers](https://resin.io/blog/building-arm-containers-on-any-x86-machine-even-dockerhub/) to cross-compile themselves
- see also: https://github.com/justincormack/cross-docker
- [How to Use Docker to Cross Compile for Raspberry Pi (and More)](http://hackaday.com/2016/09/01/how-to-use-docker-to-cross-compile-for-raspberry-pi-and-more/)

See also:
- http://neophob.com/2014/10/run-arm-binaries-in-your-docker-container-using-boot2docker/
- https://hub.docker.com/r/mazzolino/qemu-arm-static/
- https://github.com/arm-dockerfiles/boot2docker-arm

## Images
- https://hub.docker.com/u/hypriot/
  - https://hub.docker.com/r/hypriot/rpi-node/
- https://hub.docker.com/u/resin/
  - https://hub.docker.com/r/resin/raspberrypi2-node/
  - https://hub.docker.com/r/resin/armv7hf-debian-qemu/
    - https://github.com/resin-io-projects/armv7hf-debian-qemu

## GPIO
List all GPIO ports
```
docker run --rm --cap-add SYS_RAWIO --device /dev/mem hypriot/rpi-gpio readall
```

Set mode to output
```
docker run --rm --cap-add SYS_RAWIO --device /dev/mem hypriot/rpi-gpio mode 0 out
```

Turn LED on/off
```
docker run --rm --cap-add SYS_RAWIO --device /dev/mem hypriot/rpi-gpio write 0 on
docker run --rm --cap-add SYS_RAWIO --device /dev/mem hypriot/rpi-gpio write 0 off
```

Read button state
```
docker run --rm --cap-add SYS_RAWIO --device /dev/mem hypriot/rpi-gpio read 1
```

## Docker image with wiringPi
```Dockerfile
FROM hypriot/rpi-node:5.6.0
MAINTAINER Sean Lynch <techniq35@gmail.com>

RUN git clone git://git.drogon.net/wiringPi
RUN cd wiringPi && ./build

RUN mkdir -p /usr/src/app
WORKDIR /usr/src/app

ONBUILD COPY package.json /usr/src/app/
ONBUILD RUN npm install
ONBUILD COPY . /usr/src/app

CMD [ "npm", "start" ]
```

## Registry
- https://hub.docker.com/r/dixonwille/rpi-registry/
- https://hub.docker.com/r/nimblestratus/rpi-docker-registry/
- http://matthewkwilliams.com/index.php/2015/03/29/swarming-raspberry-pi-part-2-registry-mirror/
- https://github.com/docker-oxford/registry-pi
- https://docs.docker.com/registry/deploying/

## See also
- [[Docker]]