- http://gort.io/
- https://github.com/noopkat/avrgirl-arduino
- http://meow.noopkat.com/the-avrgirl-project-an-introduction/
- http://www.nongnu.org/avrdude/
- https://github.com/marcoschwartz/aREST
- https://github.com/johnny-five-io/nodebots-interchange

## Hardware
- https://www.arduino.cc/en/Products/Compare
- https://learn.sparkfun.com/tutorials/arduino-comparison-guide
- http://arduino.stackexchange.com/questions/4480/are-there-any-reasons-to-pick-nano-over-micro
- https://docs.google.com/spreadsheets/d/1DlmQOXew7QF1d0t542l7rvMFr3hID7xMk7nIHq7nk3Y/edit#gid=0

## Firmata
- See [[Firmata]] and [[Johnny-Five]]

## Nano
- [Powering Arduino Nano 12volts](http://electronics.stackexchange.com/questions/60199/powering-arduino-nano-12volts)
- Pinout
![](http://www.pighixxx.com/test/wp-content/uploads/2014/11/nano.png)

## Teensy
### Articles
- [Using External Power and Battery](https://www.pjrc.com/teensy/external_power.html)

### Reference
- [Pinout](http://pjrc.com/teensy/pinout.html)

![](http://pjrc.com/teensy/card7a_rev1.png)

### Firmata
- http://www.pjrc.com/teensy/td_libs_Firmata.html

## ESP8266
### Firmware
- [USB to UART Bridge driver](https://www.silabs.com/products/mcu/Pages/USBtoUARTBridgeVCPDrivers.aspx)
- https://github.com/esp8266/Arduino
  - Firmata
    - https://github.com/firmata/arduino/issues/257
    - https://github.com/firmata/arduino/wiki/WiFi-compatible-boards-and-shields
    - http://www.instructables.com/id/ESP8266-Firmata-J5-NodeBot/?ALLSTEPS
- https://github.com/nodemcu/nodemcu-firmware
  - https://hub.docker.com/r/marcelstoer/nodemcu-build/
  - https://nodemcu.readthedocs.io/en/master/en/flash/
  - https://github.com/themadinventor/esptool
  - `esptool.py --port <USB-port-with-ESP8266> write_flash 0x00000 <NodeMCU-firmware-directory>/bin/nodemcu_[integer|float]_<Git-branch>.bin`
  - `esptool.py --port=/dev/tty.SLAB_USBtoUART write_flash -fm=dio -fs=32m 0x00000 nodemcu_integer_master_20161018-0345.bin`
    - `mode` is `qio` for 512 kByte modules and `dio` for 4 MByte modules (`qio` might work as well, YMMV).
    - `size` is given in bits. Specify `4m` for `512 kByte and `32m` for 4 MByte.
  - https://github.com/esp8266/at-command-set/blob/master/commands.txt
- https://github.com/espruino/Espruino
  - https://github.com/thingsSDK/flasher.js

### Hardware
- http://www.esp8266.com/wiki/doku.php?id=esp8266-module-family
- https://en.wikipedia.org/wiki/ESP8266
- https://openhomeautomation.net/choose-esp8266-module/
- [Sparkfun Thing](https://www.sparkfun.com/products/13231)
- [Adafruit HUZZAH](https://www.adafruit.com/product/2471)
- [Adafruit Feather HUZZAH](https://www.adafruit.com/product/2821)

### NodeMCU v2
- Onboard LEDs:
  - Blue: `pin 2`
  - Red: `pin 16`
- High (1) turns pin off, Low (0) turns pin on

### Articles
- https://github.com/rwaldron/esp-io/blob/master/journal.md#io
- http://randomnerdtutorials.com/esp8266-troubleshooting-guide/
- https://hackaday.io/project/6049-esp8266-firmware-flashing-with-a-bus-pirate
- http://blog.squix.org/2015/03/esp8266-module-comparison-esp-01-esp-05.html
- [ESP8266 Guesswork](http://tech.scargill.net/esp8266-guesswork/)
- [ESP8266 Troubleshooting Guide](http://randomnerdtutorials.com/esp8266-troubleshooting-guide/)
- [ESP8266 ESP-201 module - first impressions](http://smarpl.com/content/esp8266-esp-201-module-first-impressions)
- [Programming ESP8266- ESP-201 stand alone with Arduino IDE](http://www.instructables.com/id/Programming-ESP8266-ESP-201-stand-alone-with-Ardui/)
- [Running NodeMCU on a battery: ESP8266 low power consumption revisited](https://tinker.yeoman.com.au/2016/05/29/running-nodemcu-on-a-battery-esp8266-low-power-consumption-revisited/)
- [Getting started with the esp8266 (ESP-12e)](http://www.kloppenborg.net/blog/microcontrollers/2016/08/02/getting-started-with-the-esp8266)
- [ESP8266 Thing Hookup Guide](https://learn.sparkfun.com/tutorials/esp8266-thing-hookup-guide)
  - [Web Server](https://learn.sparkfun.com/tutorials/esp8266-thing-hookup-guide/example-sketch-ap-web-server)

### Videos
- [Programming an ESP-201 WiFi Module Using the Arduino IDE](https://www.youtube.com/watch?v=fsPZPv76gvw)
- [5$ Arduino WiFi Module!? ESP8266 mini Tutorial/Review](https://www.youtube.com/watch?v=9QZkCQSHnko&index=8&list=WL)
- [JavaScript on the ESP8266 (ESP-12E) using Espruino](https://www.youtube.com/watch?v=gFi_qdRK6Og)

### Reference
#### Pinout
![](http://www.kloppenborg.net/images/blog/esp8266/esp8266-node-mcu-pinout.png)

## ESP32
- [First Impressions of the ESP32](https://www.sparkfun.com/news/2017)

## Battery
- [Arduino Low Power - How To Run ATmega328P For a Year On Coin Cell Battery](http://www.home-automation-community.com/arduino-low-power-how-to-run-atmega328p-for-a-year-on-coin-cell-battery/)
- [How can I get my atmega328 to run for a year on batteries?](http://electronics.stackexchange.com/questions/49182/how-can-i-get-my-atmega328-to-run-for-a-year-on-batteries)

## PWM
- [Secrets of Arduino PWM](http://www.righto.com/2009/07/secrets-of-arduino-pwm.html)
- [Why do some pins have a different PWM frequency?](http://arduino.stackexchange.com/questions/210/why-do-some-pins-have-a-different-pwm-frequency)

## LEDs
### Articles
- [Arduino and WS2812 LED](http://www.tweaking4all.com/hardware/arduino/arduino-ws2812-led/)
- [FastLED series: getting started](http://jwhendy.blogspot.com/2015/10/fastled-series-getting-started.html)

### Libraries
- https://github.com/FastLED/FastLED

### Image to C source
  - http://www.piskelapp.com/ (see other export)
  - Mac
    - https://github.com/hoiberg/bitmapToC
      - http://www.hangar42.nl/bitmap-to-array-mac
      - http://forum.allaboutcircuits.com/threads/lcd-creator-for-mac-osx.98440/
  - Windows
    - http://en.radzio.dxp.pl/bitmap_converter/
    - http://www.riuson.com/lcd-image-converter
    - http://www.solderlab.de/index.php/software/glediator
    - [LED Matrix Control Software](https://www.youtube.com/watch?v=et7stJhh-Qk&t=235s)
  - https://github.com/ehubin/Adafruit-GFX-Library/tree/master/Img2Code
  - http://www.tweaking4all.com/hardware/arduino/the-last-boblight-config-maker/
  - http://www.tweaking4all.com/hardware/arduino/adruino-led-strip-effects/

### Make
- [Make your own 10x10 LED Matrix](Make your own 10x10 LED Matrix)

### Products
  - [ebay - WS2812B 5050 RGB LED Strip 5M 150 300 Leds 144 60LED/M Individual Addressable 5V](http://www.ebay.com/itm/371432213255?rmvSB=true)
  - [amazon - ALITOVE 16.4FT 300 Pixels WS2812B Programmable Addressable LED Strip Light Black PCB 5050 RGB dream color flex LED Rope Light DC5V Not Waterproof](https://www.amazon.com/gp/product/B018XAELE4/ref=ox_sc_act_title_2?ie=UTF8&psc=1&smid=AA0YO4F2UD50F)

## USB to Serial
- [How to Install FTDI Drivers](https://learn.sparkfun.com/tutorials/how-to-install-ftdi-drivers/mac)
- [CH340](https://github.com/adrianmihalko/ch340g-ch34g-ch34x-mac-os-x-driver) - used in Arduino Nano knockoffs and MakeBlock Orion
  - http://www.mblock.cc/posts/run-makeblock-ch340-ch341-on-mac-os-sierra
  - [How To Use Cheap Chinese Arduinos That Come With With CH340G / CH341G Serial/USB Chip (Windows & Mac OS-X)](https://kig.re/2014/12/31/how-to-use-arduino-nano-mini-pro-with-CH340G-on-mac-osx-yosemite.html)
  - https://forum.makeblock.com/t/getting-started-with-mbot-and-a-mac/2804/60
  - https://mac-usb-serial.com/
- [CP210x](https://www.silabs.com/products/mcu/Pages/USBtoUARTBridgeVCPDrivers.aspx) - used in NodeMCU ESP8266
- [FTDI Friend](https://learn.adafruit.com/ftdi-friend/overview)

## Bluetooth LE
- [Introduction to Bluetooth Low Energy](https://learn.adafruit.com/introduction-to-bluetooth-low-energy)
- [Introducing the Adafruit Bluefruit LE UART Friend](https://learn.adafruit.com/introducing-the-adafruit-bluefruit-le-uart-friend)
  - [Modified Firmata code to work with Adafruit's Bluefruit LE Modules](https://github.com/adafruit/Adafruit_BLE_PinIO)
  - [Bluefruit LE Connect for iOS](https://learn.adafruit.com/bluefruit-le-connect-for-ios/library-and-config)
- BluefruitLE_nrf51822
  - `BluefruitConfig.h`
    - Changed `#ifdef Serial1` to `#ifdef Serial` and `BLUEFRUIT_HWSERIAL_NAME` from `Serial1` to `Serial`
    - Changed `BLUEFRUIT_UART_MODE_PIN` from `12` to `2`
  - `BluefruitLE_nrf51822`
    - Uncommented `Adafruit_BluefruitLE_UART bluefruit(BLUEFRUIT_HWSERIAL_NAME, BLUEFRUIT_UART_MODE_PIN);`
    - Commented `Adafruit_BluefruitLE_SPI bluefruit(BLUEFRUIT_SPI_CS, BLUEFRUIT_SPI_IRQ, BLUEFRUIT_SPI_RST);`
    - Added `7,8` back to `boards_digitaliopins` since using hardware UART TX/RX pins and not SPI on 7/8
- https://developer.mbed.org/users/4180_1/notebook/adafruit-bluefruit-le-uart-friend---bluetooth-low-/
- [How to use the HM10: Connect your Arduino to an iPhone with Bluetooth](http://www.hangar42.nl/hm10)

## AVR programmers
- [AVR Tutorial](http://www.ladyada.net/learn/avr/programmers.html) 

## C language
- [Arduino.h](https://github.com/arduino/Arduino/blob/master/hardware/arduino/avr/cores/arduino/Arduino.h)
- https://oscarliang.com/arduino-difference-byte-uint8-t-unsigned-cha/
- http://forum.arduino.cc/index.php?topic=206959.0

|                |           |                 |                                   |
| -------------- | --------- | --------------- | --------------------------------- |
| `byte`         | `uint8_t` | 8-bit unsigned  | 0 to 255                          |
| `int`          | `int16_t` | 16-bit signed   | -32,768 to 32,767 .               |
| `short`        | `int16_t` | 16-bit signed   | -32,768 to 32,767 (Same as int)   |
| `unsigned int` | `uint16_t`| 16-bit unsigned | 0 to 65,535                       |
| `word`         | `uint16_t`| 16-bit unsigned | 0 to 65,535 (Same as unsigned int)|
| `long`         | `int32_t` | 32-bit signed   | -2,147,483,648 to 2,147,483,647   |
| `unsigned long`| `uint32_t`| 32 bit unsigned | 0 to 4,294,967,295                |

## Project Ideas
- [Using IFTTT with Adafruit IO to Make an IoT Door Detector](https://learn.adafruit.com/using-ifttt-with-adafruit-io/overview)