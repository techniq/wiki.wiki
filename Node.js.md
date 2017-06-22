## NPM
### Check for outdated dependencies
```
npm outdated
```

### Update outdated dependences / package.json
```
npm install -g npm-check-updates
ncu -u
```
- https://github.com/tjunnone/npm-check-updates

### Update all globally installed packages
```
npm outdated -g | grep -v '^Package' | awk '{print $1}' | xargs npm update -g $1
```

### Visualize dependencies
- http://exploringdata.github.io/vis/npm-packages-dependencies/
- http://npm.anvaka.com/#/view/2d/requests

### Size of NPM
- http://www.modulecounts.com/

### How to use NPM as a build tool
- http://blog.keithcirkel.co.uk/how-to-use-npm-as-a-build-tool/

## Possible Unhandled Rejection NodeJS Promise Hook
```js
process.on('unhandledRejection', function(reason, p){
    console.log("Possible Unhandled Rejection at: Promise ", p, " reason: ", reason);
    // application specific logging here
});
```
- https://gist.github.com/benjamingr/0237932cee84712951a2

## Streams

### Convert string to stream
```js
const buffer = new Buffer('some stream');
var bufferStream = new stream.PassThrough();
bufferStream.end(buffer);
bufferStream.pipe(otherStream);
```

### Reference
- https://github.com/substack/stream-handbook
- https://github.com/sindresorhus/awesome-nodejs#streams
- https://github.com/stephenplusplus/stream-faqs
- http://bl.ocks.org/joyrexus/10026630
- [A sketch-note guide to node.js streams; part 1](https://medium.com/@_lrlna/a-sketch-note-guide-to-node-js-streams-part-1-6db88e32623a#.50evvdpkh)

### Packages
- [through2](https://github.com/rvagg/through2) - A tiny wrapper around Node streams.Transform (Streams2) to avoid explicit subclassing noise
- [through2-concurrent](https://github.com/almost/through2-concurrent) - Simple Node.JS stream (streams2) Transform that runs the transform functions concurrently (with a set max concurrency)
- [promise-streams](https://github.com/spion/promise-streams) - A collection of node.js streams that work well with promises (through, map, reduce, etc...)
- [mississippi](https://github.com/maxogden/mississippi) - A collection of useful stream utility modules
- [duplexify](https://github.com/mafintosh/duplexify) - Turn a writeable and readable stream into a streams2 duplex stream with support for async initialization and streams1/streams2 input
- [pump](https://github.com/mafintosh/pump) - pipe streams together and close all of them if one of them closes
- [pumpify](https://github.com/mafintosh/pumpify) - Combine an array of streams into a single duplex stream using pump and duplexify
- [split](https://github.com/dominictarr/split) - Break up a stream and reassemble it so that each line is a chunk. matcher may be a String, or a RegExp
- [binary-split](https://github.com/maxogden/binary-split) - a fast newline (or any delimiter) splitter stream - like require('split') but faster
- [jsonl](https://github.com/stephenplusplus/jsonl) - Transform a stream of JSON into a stream of Line Delimited JSON
- [ndjson](https://github.com/maxogden/ndjson) - streaming newline delimited json parser + serializer
- https://github.com/CrowdProcess/newline-json - New line separated JSON streaming parser and stringifier
- [get-stream](https://github.com/sindresorhus/get-stream) - Get a stream as a string or buffer
- [get-stdin](https://github.com/sindresorhus/get-stdin) - Get stdin as a string or buffer
- [highland](http://highlandjs.org/) - The high-level streams library for Node.js and the browser.
- [into-stream](https://github.com/sindresorhus/into-stream) - Convert a buffer/string/array/object into a stream

## Buffer
### Videos
- [Changes to Buffers in Node.js6](https://egghead.io/lessons/node-js-changes-to-buffers-in-node-js6?utm_content=buffer63dda&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer)

## Run program on startup
### Using cron
- `npm install -g forever`
- `crontab -u testuser -e`
- Add `@reboot /usr/bin/forever start /your/path/to/your/app.js`
- http://stackoverflow.com/a/13388741/191902

### Using systemd
- Create `/etc/systemd/system/myapp.service`
```
[Unit]
Description=My Application
#Requires=mysql.service  # Requires the mysql service to run first

[Service]
ExecStart=/usr/local/bin/node /home/app/myapp/server.js
Restart=always
RestartSec=10                       # Restart service after 10 seconds if node service crashes
StandardOutput=syslog               # Output to syslog
StandardError=syslog                # Output to syslog
SyslogIdentifier=nodejs-example
#User=<alternate user>
#Group=<alternate group>
Environment=NODE_ENV=production PORT=9000
#EnvironmentFile=/etc/myapp-service.conf  # Or place in config file

[Install]
WantedBy=multi-user.target
```

- Enable the service (at startup)
```
systemctl enable myapp.service
```

- Start the service
```
systemctl start myapp.service
```

- Verify it is running
```
systemctl status myapp.service
```

- https://www.axllent.org/docs/view/nodejs-service-with-systemd/
- https://www.digitalocean.com/community/tutorials/how-to-deploy-node-js-applications-using-systemd-and-nginx

### See also
- Add script to bottom of `/etc/rc.local`
- `https://www.digitalocean.com/community/tutorials/how-to-use-pm2-to-setup-a-node-js-production-environment-on-an-ubuntu-vps`