### Turn off onboard flashing LEDs
```
for x in {0,1,2,3}; do echo 0 > /sys/class/leds/beaglebone\:green\:usr$x/brightness; done
```