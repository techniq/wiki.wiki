The user LEDs are accessible from user land on the file system at this location:
`/sys/devices/platform/leds-gpio/leds/`

There is one directly per user led, named:
```
/sys/devices/platform/leds-gpio/leds/beaglebone::usr0/
/sys/devices/platform/leds-gpio/leds/beaglebone::usr1/
/sys/devices/platform/leds-gpio/leds/beaglebone::usr2/
/sys/devices/platform/leds-gpio/leds/beaglebone::usr3/
```
or in later kernels
```
/sys/devices/platform/leds/leds/beaglebone\:green\:usr0/
/sys/devices/platform/leds/leds/beaglebone\:green\:usr1/
/sys/devices/platform/leds/leds/beaglebone\:green\:usr2/
/sys/devices/platform/leds/leds/beaglebone\:green\:usr3/
```
or
```
/sys/devices/ocp.3/gpio-leds.8/leds/beaglebone:green:usr0
/sys/devices/ocp.3/gpio-leds.8/leds/beaglebone:green:usr1
/sys/devices/ocp.3/gpio-leds.8/leds/beaglebone:green:usr2
/sys/devices/ocp.3/gpio-leds.8/leds/beaglebone:green:usr3
```
or
```
/sys/class/leds/beaglebone\:green\:usr0/
/sys/class/leds/beaglebone\:green\:usr1/
/sys/class/leds/beaglebone\:green\:usr2/
/sys/class/leds/beaglebone\:green\:usr3/
```

Inside each directory, there is a file names "brightness". If you write a "0" or a "1" to this file, then you can control the status of that led.

Here is a sample command to turn on user led 1:
`echo 1 > /sys/devices/platform/leds-gpio/leds/beaglebone\:\:usr1/brightness`

Turn off onboard flashing LEDs
```
for x in {0,1,2,3}; do echo 0 > /sys/class/leds/beaglebone\:green\:usr$x/brightness; done
```
- http://beaglebone.cameon.net/home/using-the-user-leds

Note that user led 0 is already in use to indicate Ethernet activity, so you should use the user leds 1,2 and 3 for you projects.

## GPIO pins
For reference, this is the mapping to GPIO pins the user leds are mapped to:

USER LED    | GPIO PIN 
----------- | --------
User led 0  | GPIO1_21
User led 1  | GPIO1_22   
User led 2  | GPIO1_23 
User led 3  | GPIO1_24

