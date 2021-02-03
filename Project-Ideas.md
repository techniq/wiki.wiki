## React/Recharts timeline component
- https://github.com/recharts/recharts/issues/63
  - http://jsfiddle.net/ntmm30gk/
- https://github.com/recharts/recharts/issues/252
  - http://jsfiddle.net/1vzc18qt/
- https://github.com/emeeks/d3.layout.timeline
- http://bl.ocks.org/rengel-de/5603464
- http://recharts.org/#/en-US/api/BarChart
- http://bl.ocks.org/bunkat/2338034
- https://github.com/d-band/gantt
- http://madscript.com/react-timesheet/


## React Flexbox using styled-components
Not limited to a grid (support row and column layouts)
Inspiration / Reference:
- https://philipwalton.github.io/solved-by-flexbox/demos/grids/
- https://github.com/jxnblk/grid-styled/blob/master/src/Grid.js
- https://github.com/jxnblk/reflexbox
- https://github.com/byronmwong/react-flexbox-layout
- https://github.com/nachoaIvarez/flexbox-react
- https://css-tricks.com/snippets/css/a-guide-to-flexbox/

## Security system
- https://azure.microsoft.com/en-us/services/cognitive-services/computer-vision/
- http://www.imagemagick.org/Usage/compare/
- http://docs.opencv.org/2.4/modules/video/doc/motion_analysis_and_object_tracking.html#backgroundsubtractor
- http://www.modernworkplacesolutions.rocks/raspberry-pi-cognitive-services-microsoft-teams-how-a-pi-informs-us-about-lunch/

## Easy upload to Azure blob storage
Support HTTP posting (sendgrid, etc) and FTP uploading

### Express middleware
- https://github.com/mckalexee/multer-azure
- https://github.com/MantaCodeDevs/multer-azure-storage

### Node ftp server
- https://github.com/nodeftpd/nodeftpd
- https://github.com/trs/ftp-srv

### Consider Azure AD integration
Would work for HTTP posting, not sure about FTP uploading
- [passport-azure-ad](https://github.com/AzureAD/passport-azure-ad)
- [Integrating Azure AD into a NodeJS web application](https://github.com/Azure-Samples/active-directory-node-webapp-openidconnect)
- [What is the difference between passport-azure-ad vs passport-azure-ad-oauth2](https://stackoverflow.com/questions/36631122/what-is-the-difference-between-passport-azure-ad-vs-passport-azure-ad-oauth2)
- [passport-azure-ad: which strategy to use](https://stackoverflow.com/questions/36653812/passport-azure-ad-which-strategy-to-use)
- [Get started with web APIs for Node.js](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-devquickstarts-webapi-nodejs)
- [Node.js web app sign-in and sign-out with Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-devquickstarts-openidconnect-nodejs)

## react-websocket-component
```js
import React, { PropTypes } from 'react';

class Websocket extends React.Component {
  static defaultProps = {
    debug: false,
    reconnect: true,
    json: true
  }

  static propTypes = {
    url: PropTypes.string.isRequired,
    onMessage: PropTypes.func.isRequired,
    debug: PropTypes.bool,
    reconnect: PropTypes.bool,
    protocol: PropTypes.string,
    json: PropTypes.bool
  }

  constructor(props) {
    super(props);
    this.ws = new WebSocket(this.props.url, this.props.protocol);
    this.attempts = 1;
  }

  logging(logline) {
    if (this.props.debug === true) {
      console.log(logline);
    }
  }

  generateInterval(k) {
    return Math.min(30, (Math.pow(2, k) - 1)) * 1000;
  }

  send(data) {
    this.ws.send(this.props.json ? JSON.stringify(data) : data);
  }

  setupWebsocket() {
    this.ws.onopen = () => {
      this.logging('Websocket connected');
    };

    this.ws.onmessage = (evt) => {
      this.props.onMessage(this.props.json ? JSON.parse(evt.data) : evt.data);
    };

    this.ws.onclose = () => {
      this.logging('Websocket disconnected');

      if (this.props.reconnect) {
        let time = this.generateInterval(this.attempts);
        setTimeout(() => {
          this.attempt++;
          this.setupWebsocket();
        }, time);
      }
    }
  }

  componentDidMount() {
    this.setupWebsocket();
  }

  componentWillUnmount() {
    this.ws.close();
  }

  render() {
    return null;
  }
}

export default Websocket;
```

```js
<Websocket url='ws://localhost:8888/live/product/12345/' onMessage={data => this.setState({data})} />
```
or
```js
<Websocket url='ws://localhost:8888/live/product/12345/' onMessage={data => this.setState({data})} />
{({send, connect, status}) => (
  <button onClick={send} />
)}
```
- See https://github.com/mehmetkose/react-websocket
- https://www.npmjs.com/package/mock-socket
- Use lowercase `socket` since `WebSocket` is global (and used within `Websocket`)

## Maker competition
### Pixel array
- 16x16 WS2812/NeoPixel pixel array/grid
- Features
  - Upload image (game art: mario, link, metroid, memes, ...)
  - Live draw using editor
    - Upload and start with existing image
  - Use alpha of pixel to control brightness
    - Support changing global brightness as well
    - Transparent pixels should keep LED off
  - Create animations using editor
    - Upload gif
  - Take picture from camera and show in 256 pixels
  - Take picture, upload to vision api, show emoji based on expression (happy, sad, angry, ...)
    - Consider using OpenCV
      - http://www.paulvangent.com/2016/04/01/emotion-recognition-with-python-opencv-and-a-face-dataset/
      - https://github.com/peterbraden/node-opencv
        - https://github.com/ugiacoman/react-native-opencv
        - Might be best to run this on a server (Raspberry PI, etc) exposed as an API (upload image, get back info)
  - Take picture, upload to vision api, show image based on identified content
    - See sword, show link holding sword, see red hat, show mario, ...
  - Show live video from camera
  - Integrate with IFTTT (twitter, google home, ...)
  - Add sounds
  - Replaceable led dividers (squares, [triangles](https://codepen.io/pixelass/pen/aNezjP?editors=0010) [[1](https://github.com/JamesParkNINJA/triangle-grid)], [hexagons](http://www.redblobgames.com/grids/hexagons/) [[1](https://codepen.io/elbarto84/pen/wrcob?editors=1100)] [[2](https://github.com/web-tiki/responsive-grid-of-hexagons/blob/master/hexagons.css)] [[3](http://talldan.github.io/hex-demo/)])
    - leds would need to be offset for other grid types...
      - support sliding each row?
- Build frame/chasis from foam core, balsa wood, ...
- https://ledseq.com/product/game-frame/
- Libraries
  - PNG
    - https://github.com/IjzerenHein/pnglib-es6
    - https://github.com/lukeapage/pngjs
    - https://github.com/yahoo/pngjs-image
  - JPG
    - https://github.com/eugeneware/jpeg-js
  - React drawing
    - https://github.com/jvalen/pixel-art-react
  - Other
    - https://github.com/oliver-moran/jimp

## React Pixel Editor
- Tools
  - Fill
  - Change brush size
  - Eye dropper
  - palette / switch between fg/bg colors
  - frames / animations
  - layers
- Similar editors
  - https://github.com/piskelapp/piskel
  - https://pixieengine.com/pixel-editor
  - https://www.pixelartcss.com/
  - http://www.drawbang.com/
  - https://boxy-svg.com/main.html
  - https://github.com/marian42/pixelpi
  - https://codepen.io/jcoulterdesign/pen/oqPNXL
- Artwork
  - https://madgharr.deviantart.com/art/Office-guy-running-animation-16x16-366369927
  - https://madgharr.deviantart.com/art/8bit-Commando-424874219
  
## pH and chlorine monitor
- [Arduino pH and ORP/chlorine data logger](https://medium.com/@maxhofer/arduino-ph-orp-data-logger-a9902df127f0)
- [HydroPI](https://myhydropi.com/overview)
- [What is ORP?](http://www.ozoneapplications.com/info/orp.htm)
- http://www.instructables.com/id/Build-Your-Own-Spa-or-Pool-Monitor/
- https://www.amazon.com/Extech-601500-Standard-pH-Electrode/dp/B004WN5XRG/ref=sr_1_9?ie=UTF8&qid=1531228433&sr=8-9&keywords=BNC+pH+Lab+Electrode%3A
- https://www.robotshop.com/en/bnc-ph-lab-electrode.html
- https://www.phidgets.com/?tier=3&catid=11&pcid=9&prodid=412
- https://www.phidgets.com/?tier=3&catid=11&pcid=9&prodid=414
- https://www.phin.co/?gclid=CjwKCAjwj4zaBRABEiwA0xwsP5bXyI2VOVc9G_ZWTkNzHaczv7RokSt26XM5LxQqjitZoIA9NTPaaBoCgL0QAvD_BwE
- pool activity
- https://www.amazon.com/dp/B01AEQ9X9I/ref=sspa_dk_detail_3?psc=1&pd_rd_i=B01AEQ9X9I&pf_rd_m=ATVPDKIKX0DER&pf_rd_p=1713835751726239774&pf_rd_r=XJZPZJRYB9VQ4TQJ09DM&pd_rd_wg=5GJuh&pf_rd_s=desktop-dp-sims&pf_rd_t=40701&pd_rd_w=KIn0u&pf_rd_i=desktop-dp-sims&pd_rd_r=3bb22e4f-83a7-11e8-906c-89fc5d574e42
  - https://www.youtube.com/watch?v=T99LlVC9oYs

## Bicycle trainer / game
- https://github.com/techniq/wiki/wiki/Project---Bicycle-trainer---controller

## Github Actions monitor
- https://docs.github.com/en/rest/reference/actions
- https://tabris.com/observing-workflow-run-status-on-github/
- https://meercode.io/