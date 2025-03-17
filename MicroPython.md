## Reference
- Docs: https://docs.micropython.org/en/latest/
- Firmwares: https://micropython.org/download/

## MIP

> "mip installs packages", similar to `pip`

- https://github.com/micropython/micropython-lib
  - https://github.com/micropython/micropython-lib/tree/master/micropython
- https://docs.micropython.org/en/latest/reference/packages.html
- https://micropython.org/pi/v2/index.json
- https://docs.micropython.org/en/latest/library/index.html
- https://github.com/orgs/micropython/discussions/12185
- https://mim.oliverrobson.tech/

## `mpremote`
- https://docs.micropython.org/en/latest/reference/mpremote.html
- https://pipx.pypa.io/stable/

```sh
mpremote connect /dev/tty.usbmodem* mip install package-name
```

## REPL
```sh
screen /dev/tty.usbmodem* 115200
```
exit using: `ctrl+a, ctrl+\`

## Build firmware
- https://github.com/mattytrentini/mpbuild

## Raspberry Pico
- [Product Page](https://www.raspberrypi.com/products/raspberry-pi-pico/)
- [Datasheet](https://datasheets.raspberrypi.com/pico/pico-datasheet.pdf)
- https://github.com/raspberrypi/picotool
- [External power discussion](https://www.reddit.com/r/raspberrypipico/comments/op74gm/question_about_powering_pi_pico/)
- MicroPython
  - [Quick reference](https://docs.micropython.org/en/latest/rp2/quickref.html)
  - [Firmware](https://micropython.org/download/RPI_PICO/)
- Videos
  - https://www.youtube.com/watch?v=O6lkYTfcMEg

## Devices

### SSD1306
- https://github.com/peterhinch/micropython-font-to-py
- https://github.com/easytarget/microPyEZfonts
- https://cdn-shop.adafruit.com/datasheets/SSD1306.pdf
- https://github.com/peterhinch/micropython-nano-gui
- https://www.amazon.com/dp/B00O2LLT30

### SSD1351
- https://www.amazon.com/dp/B07DB5YFGW

### SSD1327
- https://www.waveshare.com/wiki/1.5inch_OLED_Module
- https://github.com/jmcclin2/upssd1327
- https://github.com/mcauser/micropython-ssd1327