## Install i2c tools (`i2cdetect`, `i2cdump`, `i2cget`, `i2set`)
`apt-get install i2c-tools`

## List buses
`i2cdetect -l`

## Probe bus
- `i2cdetect -y -r 0` probes `/dev/i2c-0`
- `i2cdetect -y -r 1` probes `/dev/i2c-1`

```
root@ubuntu-armhf:~# i2cdetect -y -r 1
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- -- 
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
20: -- -- -- -- 24 -- -- -- -- -- -- -- -- -- -- -- 
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
50: -- -- -- -- UU UU UU UU -- -- -- -- -- -- -- -- 
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
70: -- -- -- -- -- -- -- --                         
```

## Dump data

`i2cdump -y 1 0x24 c`

### Pins
Bus   |  SCL pin (mode)       | SDA pin (mode)        | Memory      | /dev
----- | --------------------- | --------------------- | ----------- | ----------
i2c0  | _not exposed_         | _not exposed_         | 0x44E0_B000 | /dev/i2c-0
i2c1  | **P9_17 (2)**, P9_24 (3)  | **P9_18 (2)**, P9_26 (3)  | 0x4802_A000 | /dev/i2c-2
i2c2  | P9_19 (3), P9_21 (2)  | P9_20 (3), P9_22 (2)  | 0x4819_C000 | /dev/i2c-1

## Enable third bus (i2c1 or `/dev/i2c-2`)
`echo BB-I2C1 > $SLOTS`

## Node libraries
- https://github.com/kelly/node-i2c
- https://github.com/fivdi/i2c-bus


## Links
- [Sparkfun I2C tutorial](https://learn.sparkfun.com/tutorials/i2c/introduction)
- [BeagleBone Black I2C References](http://datko.net/2013/11/03/bbb_i2c/)
- [Beaglebone: An I2C Tutorial – Interfacing to a BMA180 Accelerometer](http://derekmolloy.ie/beaglebone/beaglebone-an-i2c-tutorial-interfacing-to-a-bma180-accelerometer/)
- [Using i2c-tools with Angstrom Linux on the BeagleBone Black](http://minix-i2c.blogspot.com/2013/07/using-i2c-tools-with-angstrom-linux-on.html)
- [Effects of Varying I2C Pull-Up Resistors](http://www.dsscircuits.com/index.php/articles/47-effects-of-varying-i2c-pull-up-resistors)
- [kernel.org instantiating devices](https://www.kernel.org/doc/Documentation/i2c/instantiating-devices)
- [8x8 Bi-Color LED Matrix with I2C Example](http://elinux.org/Beagleboard:8x8_Bi-Color_LED_Matrix#Alternate_Images)