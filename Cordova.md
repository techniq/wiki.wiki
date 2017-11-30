## Docs
- [config.xml](https://cordova.apache.org/docs/en/latest/config_ref/)
- [Customize Icons](https://cordova.apache.org/docs/en/latest/config_ref/images.html)
  - [iOS](https://developer.apple.com/library/content/qa/qa1686/_index.html)
  - [Android](https://material.io/guidelines/style/icons.html)
  - [cordova-icon](https://github.com/AlexDisler/cordova-icon) - Automatic icon resizing for Cordova
- [Customize Splashscreen](https://cordova.apache.org/docs/en/latest/reference/cordova-plugin-splashscreen/)

## Articles
- [Create a hosted web app using Apache Cordova](http://taco.visualstudio.com/en-us/docs/create-a-hosted-app/)
  - https://github.com/Mikejo5000/CdvaHWA-starter

## Tips

### Emulate
``` bash
cordova run --emulate
# or using alias
cordova emulate
```
#### Specific target
```bash
cordova emulate ios --target "iPad-Pro--12-9-inch---2nd-generation-, 11.1"
```

### Simulate in the browser
- [cordova-simulate](https://github.com/Microsoft/cordova-simulate)

### Run on device
```bash
cordova run ios
```

### React
#### create-react-app support
Set `"homepage": "."` in `package.json`
- See: https://github.com/facebookincubator/create-react-app/issues/104)

#### Deploy `build` to `www` directory
Change `build` script:
```json
"scripts": {
  "build": "react-scripts build && cp -r ./build/* ./www",
}
```
- See: https://github.com/facebookincubator/create-react-app/issues/786#issuecomment-249990862

#### Other tips
- https://stackoverflow.com/questions/43336924/cordova-with-create-react-app
- http://harrymoreno.com/2015/07/14/Deploying-a-React-App-to-Cordova.html

### Whitelist
- https://stackoverflow.com/questions/36318185/how-can-i-allow-a-cordova-6-1-app-to-embed-an-iframe-in-ios-from-a-website
- https://github.com/jessemonroy650/top-phonegap-mistakes/blob/master/the-whitelist-system.md
- http://docs.telerik.com/platform/knowledge-base/troubleshooting/troubleshooting-ios-cannot-load-iframe

### iPad Pro
- http://www.cordovacircus.com/articles/ipad-pro-and-cordova
- https://stackoverflow.com/questions/35607620/ipad-pro-cordova-app-scaling

## Plugins
### Open URLs / Apps
- [cordova-plugin-customurlscheme](https://github.com/EddyVerbruggen/Custom-URL-scheme)
  - Launch your Cordova/PhoneGap app by a Custom URL scheme like mycoolapp://
- [cordova-plugin-inappbrowser](http://cordova.apache.org/docs/en/7.x/reference/cordova-plugin-inappbrowser/index.html)
- [cordova-universal-links-plugin](https://github.com/nordnet/cordova-universal-links-plugin)
- [com.lampa.startapp](https://github.com/lampaa/com.lampa.startapp)

### Push Notifications
- [phonegap-plugin-push](https://github.com/phonegap/phonegap-plugin-push)

### Authentication
- https://github.com/IdentityModel/oidc-client-js
  - [Cordova / Ionic demo](https://github.com/markphillips100/oidc-cordova-demo)

### Android
#### Errors
How to fix
```sh
Subproject Path: CordovaLib
Error: spawn EACCES
```sh
- `chmod +x platforms/android/gradlew`
or
- `chmod +x /Applications/Android\ Studio.app/Contents/gradle/gradle-4.1/bin/gradle`

### iOS
#### Add space to app name
`config.xml`
```xml
<config-file parent="CFBundleDisplayName" platform="ios" target="*-Info.plist">
    <string>My App</string>
</config-file>
```

#### Use WKWebView instead of UIWebView
- [cordova-plugin-wkwebview-engine](https://github.com/apache/cordova-plugin-wkwebview-engine)
  - Use the WKWebView instead of the default UIWebView, requires iOS 9.0+
  - Fixes 300ms click delay
  - See also: [cordova-plugin-ionic-webview](https://github.com/ionic-team/cordova-plugin-ionic-webview)
    - https://ionicframework.com/docs/wkwebview/

### Hosted Web App
- [cordova-plugin-hostedwebapp](https://github.com/pwa-builder/ManifoldCordova)
  - https://github.com/mahoo66/ManifoldCordova/tree/v0.3.2-development
  - https://github.com/danzel/ManifoldCordova

### Network
- [cordova-plugin-httpd](https://github.com/floatinghotpot/cordova-httpd)
- [cordova-plugin-websocket-server](https://github.com/becvert/cordova-plugin-websocket-server)
- [cordova-plugin-bluetooth-serial](https://github.com/don/BluetoothSerial)

### Other
- [cordova-plugin-statusbar](https://github.com/apache/cordova-plugin-statusbar)
- [cordova-plugin-splashscreen](https://github.com/apache/cordova-plugin-splashscreen)
- [cordova-plugin-dialogs](https://github.com/apache/cordova-plugin-dialogs)
- [current-device](https://github.com/matthewhudson/current-device)
  - Makes it easy to write conditional CSS and/or JavaScript based on device operating system
- [cordova-plugin-native-keyboard](https://github.com/EddyVerbruggen/cordova-plugin-native-keyboard)
- [cordova-plugin-x-toast](https://github.com/EddyVerbruggen/Toast-PhoneGap-Plugin)
- [cordova-plugin-actionsheet](https://github.com/EddyVerbruggen/cordova-plugin-actionsheet)
- [cordova-plugin-3dtouch](https://github.com/EddyVerbruggen/cordova-plugin-3dtouch)
- [nl.x-services.plugins.backgroundaudio](https://github.com/EddyVerbruggen/cordova-plugin-backgroundaudio)
- [cordova-plugin-local-notification](https://github.com/katzer/cordova-plugin-local-notifications)
- [cordova-plugin-screen-orientation](https://github.com/apache/cordova-plugin-screen-orientation)
- [cordova-androidwear](https://github.com/tgardner/cordova-androidwear)
- [cordova-plugin-geofence](https://github.com/EddyVerbruggen/cordova-plugin-geofence)