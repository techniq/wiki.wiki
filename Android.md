### Flash factory image
- Enable Developer options
- Enable `OEM unlocking` in Developer options
- `adb reboot bootloader`
- `fastboot oem unlock`
- Download [factory image](https://developers.google.com/android/nexus/images) and extract
- Run `./flash-all.sh`
- To re-lock the bootloader
  - After device boots up, skip the questions prompts
  - Enable Developer options
  - Enable `OEM unlocking` in Deveoper options
  - `adb reboot bootloader`
  - `fastboot oem lock`


### Update SDK
```
android update sdk
```
http://tools.android.com/recent/updatingsdkfromcommand-line