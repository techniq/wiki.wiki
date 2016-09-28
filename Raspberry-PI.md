## Pinouts
- [Interactive pinouts](http://pinout.xyz/)

## Onboard LEDs
- `/sys/class/leds/led0` - yellow, indicated `mmc0` activity by default
- `/sys/class/leds/led1` - red, indicates power and is on by default

## Change LED mode
```
echo MODE > /sys/class/leds/led#/trigger
```
- Set `led#` to either `led0` or `led1`
- Set `MODE` to one of the following (see: `cat /sys/class/leds/led#/trigger`):
  - `mmc0` - flash with SD card activity
  - `timer`
  - `oneshot`
  - `heartbeat` - flash at a set interval
  - `backlight`
  - `gpio` - allow turning on/off using `echo 1 > /sys/class/leds/led#/brightness`
  - `cpu0` - `cpu3`
  - `default-on`
  - `input`
  - `rfkill0`

- http://raspberrypi.stackexchange.com/questions/697/how-do-i-control-the-system-leds-using-my-software
- http://www.raspberrypi.org/forums/viewtopic.php?f=28&t=99445
- https://gist.github.com/taktran/1b691c08216dd30b70bf
- [rpi-leds](https://github.com/taktran/rpi-leds) - node module to control leds

## Serial / UART
- `/dev/ttyAMA0`
- Remove `console=ttyAMA0,115200 kgdboc=ttyAMA0,115200` from `/boot/cmdline.txt`
- http://elinux.org/RPi_Serial_Connection

## Operating Systems
### Raspbian
- https://www.raspberrypi.org/downloads/raspbian/
- https://www.raspberrypi.org/documentation/
- `ssh pi@raspberrypi.local`, password: `raspberry`
- Install Docker - `curl -sSL https://get.docker.com | sh`
  - https://www.raspberrypi.org/blog/docker-comes-to-raspberry-pi/

### Hypriot
- http://blog.hypriot.com/downloads/

### Resin
- https://resin.io/

### Ubuntu Mate
- https://ubuntu-mate.org/raspberry-pi/

## Libraries
### Node
Upgrade to latest version
- `curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -`

- https://github.com/fivdi/onoff
- https://github.com/nebrius/raspi
  - https://github.com/nebrius/raspi-io
- https://github.com/fivdi/pigpio
- https://github.com/EnotionZ/GpiO
- https://github.com/eugeneware/wiring-pi
- https://github.com/tralves/raspi-soft-pwm

#### Stepper
- https://github.com/nkolban/node-stepper-wiringpi

#### Rotary Encoder
- https://github.com/andrewn/raspi-rotary-encoder
- https://github.com/pichfl/onoff-rotary

### Johnny-Five
- https://github.com/nebrius/raspi
- [Serial comms over hardware UART for Johnny-Five between Arduino and a Raspberry Pi](https://gist.github.com/ajfisher/8880882)
- [Configuring the Johnny-Five robotics library to work in Node-Red](https://timchooblog.wordpress.com/2016/06/14/configuring-the-johnny-five-robotics-library-to-work-in-node-red/)
- https://github.com/ajfisher/node-pixel
- https://github.com/rwaldron/j5-ds-touch

#### Testing / mock
- [Unit test in Johnny-Five nodebot apps](http://willmendesneto.github.io/2016/06/27/unit-test-in-johnny-five-nodebot-apps)
- https://github.com/rwaldron/mock-firmata
- https://github.com/achingbrain/board-io