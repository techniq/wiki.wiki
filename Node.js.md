### Possibly Unhandled Rejection NodeJS Promise Hook
```js
process.on('unhandledRejection', function(reason, p){
    console.log("Possibly Unhandled Rejection at: Promise ", p, " reason: ", reason);
    // application specific logging here
});
```
- https://gist.github.com/benjamingr/0237932cee84712951a2

### Streams

Reference:
- https://github.com/substack/stream-handbook
- https://github.com/sindresorhus/awesome-nodejs#streams
- https://github.com/stephenplusplus/stream-faqs
- http://bl.ocks.org/joyrexus/10026630

Packages:
- https://github.com/stephenplusplus/jsonl - Transform a stream of JSON into a stream of Line Delimited JSON
- https://github.com/maxogden/ndjson - streaming newline delimited json parser + serializer
- https://github.com/CrowdProcess/newline-json - New line separated JSON streaming parser and stringifier
- https://github.com/spion/promise-streams - A collection of node.js streams that work well with promises (through, map, reduce, etc...)
- https://github.com/maxogden/mississippi - A collection of useful stream utility modules