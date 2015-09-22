### Possibly Unhandled Rejection NodeJS Promise Hook
```js
process.on('unhandledRejection', function(reason, p){
    console.log("Possibly Unhandled Rejection at: Promise ", p, " reason: ", reason);
    // application specific logging here
});
```
- https://gist.github.com/benjamingr/0237932cee84712951a2

### Streams

- https://github.com/sindresorhus/awesome-nodejs#streams