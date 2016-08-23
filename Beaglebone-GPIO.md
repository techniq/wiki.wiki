## Change pin
```
echo 32 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio32/direction
echo 1 > /sys/class/gpio/gpio32/value
```

## Check pin status
`cat /sys/kernel/debug/gpio`
```
root@beaglebone:~# cat /sys/kernel/debug/gpio
GPIOs 0-31, gpio:

GPIOs 32-63, gpio:
 gpio-52  (eMMC_RSTn           ) out lo
 gpio-53  (beaglebone:green:usr) out lo
 gpio-54  (beaglebone:green:usr) out lo
 gpio-55  (beaglebone:green:usr) out hi
 gpio-56  (beaglebone:green:usr) out lo
 gpio-59  (McASP Clock Enable P) out hi

GPIOs 64-95, gpio:

GPIOs 96-127, gpio:
```

## Pingroups
`cat /sys/kernel/debug/pinctrl/44e10800.pinmux/pingroups`
```
root@beaglebone:~# cat /sys/kernel/debug/pinctrl/44e10800.pinmux/pingroups
registered pin groups:
group: pinmux_userled_pins
pin 21 (44e10854)
pin 22 (44e10858)
pin 23 (44e1085c)
pin 24 (44e10860)

group: pinmux_rstctl_pins
pin 20 (44e10850)

group: pinmux_i2c0_pins
pin 98 (44e10988)
pin 99 (44e1098c)

group: pinmux_i2c2_pins
pin 94 (44e10978)
pin 95 (44e1097c)
```

## Debouncing

1. Add `debounce_interval = <50>;` as part of the device tree overlay [example](http://hipstercircuits.com/capture-input-events-via-gpio-on-beaglebone-black/)
2. Debounce in sofware (use a library: [lodash/underscore](http://lodash.com/docs#debounce))

```
Maximum Voltage: 3.3V
Maximum Current: 4mA - 6mA
```

### Libraries
- [bonescript](https://github.com/jadonk/bonescript/)
- [onoff](https://www.npmjs.org/package/onoff) - GPIO access and interrupt detection on the BeagleBone or Raspberry Pi
- [GpiO](https://github.com/EnotionZ/GpiO)
- [native-gpio](https://www.npmjs.org/package/native-gpio) - sysfs GPIO wrapper for node.js
- [bot-io](https://github.com/fivdi/bot-io)

### Links
- [GPIOs on the Beaglebone Black using the Device Tree Overlays](http://derekmolloy.ie/gpios-on-the-beaglebone-black-using-device-tree-overlays/)
- [Pinout Tables](http://robotic-controls.com/node/68)
- [Using BeagleBone Black GPIOs](http://www.armhf.com/index.php/using-beaglebone-black-gpios/)
- [Cameon - Using the GPIO ports](http://beaglebone.cameon.net/home/using-the-gpios)
- [How to use GPIO signals](https://developer.ridgerun.com/wiki/index.php/How_to_use_GPIO_signals)
- [GPIOs already in use](http://beaglebone.cameon.net/home/using-the-gpios/gpios-already-in-use)
- [Derek Molloy - Useful header table PDFs](https://github.com/derekmolloy/boneDeviceTree/tree/master/docs)
- [bonescript pinIndex](https://github.com/jadonk/bonescript/blob/master/src/bone.js)
