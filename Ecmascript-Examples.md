## Object
### Convert object to an array
```js
const arr = Object.keys(obj).map(key => obj[key])
```

### Convert object to query string
```js
var o = {a:1, b:2, c:3};
var s = Object.keys(o).map(key => `${key}=${o[key]}`).join('&') // 'a=1&b=2&c=3'
```

### Convert query string to object
```js
var s = 'a=1&b=2&c=3';
var o = s.split('&').reduce((results, i) => {
  var parts = i.split('=');
  results[parts[0]] = parts[1];
  return results
}, {});
```

### Destructuring
```js
var {one, two} = {one: 1, two: 2}
```

### Shallow copy/clone
```js
var original = new SomeClass(/*...*/);
var clone = Object.assign(Object.create(original), original);
```
- http://codepen.io/techniq/pen/qdZeZm


### Get object properties
```js
for (var property in object) {
  if (object.hasOwnProperty(property)) {
    ...
  }
}
```
or
```js
Object.keys(obj).forEach((key,index) => ...)
```
- http://stackoverflow.com/questions/8312459/iterate-through-object-properties
- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...in

### Retrieve submit of an object's properties
```js
function filterProps(obj, filter) {
  const props = Object.keys(obj)
                      .filter(filter)
                      .map(key => ({ [key]: obj[key] }));
  return Object.assign({}, ...props);
}

const propNames = ['foo', 'bar'];
const pluckProps = filterProps(obj, prop => propNames.includes(prop));
const omitProps =  filterProps(obj, prop => !propNames.includes(prop));
```

### Access object value by nested path
```js
function get(obj, path) {
  return path.split('.').reduce((a, b) => a?.[b], obj);
}

// get({ a: 1, b: { b1: 11, b2: 99 }}, 'b.b2') => 99
```
- See also: https://lodash.com/docs#get
- https://stackoverflow.com/questions/6491463/accessing-nested-javascript-objects-and-arrays-by-string-path
- https://stackoverflow.com/questions/8051975/access-object-child-properties-using-a-dot-notation-string

## Arrays
### First or undefined
```js
var array = ['one item array'];
var foo = array && array[0];
```
or using ES6 array destructuring
```js
let [foo] = ['one item array'];
// foo === 'one item array'
```

### Destructuring
```js
let [first_name, last_name] = 'Sean Lynch'.split(' ')
```

### Group by
```js
function groupBy(arr, propName) {
  return arr.reduce((results, i) => {
    if (i[propName] in results) {
      results[i[propName]].push(i);
    } else {
      results[i[propName]] = [i];
    }
    return results;
  }, {});
}
```

### Group by multiple properties
```js
var list = [
  { user_id: 301, alert_id: 199, deal_id: 32243 },
  { user_id: 301, alert_id: 200, deal_id: 32243 },
  { user_id: 301, alert_id: 200, deal_id: 107293 },
  { user_id: 301, alert_id: 200, deal_id: 277470 }
];

var groups = _.groupBy(list, value => `${value.user_id}#${value.alert_id}`);

var data = Object.keys(groups).map(key => ({
  user_id: groups[key][0].user_id,
  alert_id: groups[key][0].alert_id,
  deals: groups[key].map(g => g.deal_id)
}));
```
- https://stackoverflow.com/questions/25550624/group-by-multiple-values-underscore-js-but-keep-the-keys-and-values

### Nested Groups
```js
function nest(values, ...keys) {
  return (function regroup(values, i) {
    if (i >= keys.length) return values;
    const map = group(values, keys[i]);
    return new Map(Array.from(map, ([k, v]) => [k, regroup(v, i + 1)]));
  })(values, 0);
}

nest(data, d => d.name, d => d.date)
```

```js
function rollup(values, reduce, ...keys) {
  return (function regroup(values, i) {
    if (i >= keys.length) return reduce(values);
    const map = group(values, keys[i]);
    return new Map(Array.from(map, ([k, v]) => [k, regroup(v, i + 1)]));
  })(values, 0);
}

rollup(data, v => v.length, d => d.name, d => d.date)
```
- [Nested Groups](https://beta.observablehq.com/@mbostock/nested-groups)

### Group
```js
group = {
  const reduce = (p, v) => (p.push(v), p);
  const init = () => [];
  return function group(values, keyof) {
    return groupReduce(values, keyof, reduce, init);
  };
}
```

```js
groupMap = {
  const reduce = valueof => (p, ...args) => (p.push(valueof(...args)), p);
  const reduceIdentity = (p, v) => (p.push(v), p);
  const init = () => [];
  return function groupMap(values, keyof, valueof) {
    return groupReduce(
      values, 
      keyof, 
      valueof === undefined ? reduceIdentity : reduce(valueof), 
      init
    );
  };
}
```

```js
function groupReduce(values, keyof = identity, reduce, init = noop) {
  const map = new Map();
  let index = -1;
  for (const value of values) {
    const key = keyof(value, ++index, values);
    map.set(key, reduce(map.has(key) ? map.get(key) : init(key), value, index, values));
  }
  return map;
}
```

```js
groupSum = {
  const reduce = valueof => (p, ...args) => p + valueof(...args);
  const reduceIdentity = (p, v) => p + v;
  const init = () => 0;
  return function groupSum(values, keyof, valueof) {
    return groupReduce(
      values,
      keyof,
      valueof === undefined ? reduceIdentity : reduce(valueof),
      init
    );
  };
}
```

```js
groupCount = {
  const reduce = p => p + 1;
  const init = () => 0;
  return function groupCount(values, keyof) {
    return groupReduce(values, keyof, reduce, init);
  };
}
```
- [Group](https://beta.observablehq.com/@mbostock/group)
- [Multimap](https://beta.observablehq.com/@mbostock/multimap) (superseded by group)
- [d3-array 2.0: Here’s what’s new in d3-array](https://beta.observablehq.com/@d3/d3-array-2-0)


### Sort array of objects by property
```js
arr.sort((a,b) => (a.prop > b.prop) ? 1 : (a.prop < b.prop ) ? -1 : 0); 
```
- http://stackoverflow.com/questions/1129216/sort-array-of-objects-by-string-property-value-in-javascript


### Remove object from array based on property value
```js
var removeIndex = arr.map(i => i.someProp).indexOf(valueOfPropToRemove);
if (removeIndex > -1) {
  let objectRemoved = arr.splice(removeIndex, 1);
}
```
- http://stackoverflow.com/a/26327271/191902

### Range
```js
[...Array(5).keys()]
// or
Array.from(new Array(20), (x,i) => i + LOWER_BOUND)
```
- [Reference](http://stackoverflow.com/questions/3895478/does-javascript-have-a-method-like-range-to-generate-an-array-based-on-suppl)

### Unique values
```
const uniq = [...new Set(arr)]
```

### Chunk / bucket items
```js
arr.reduce((result, item, index) => {
  const bucket = Math.floor(index/16);

  if(!result[bucket]) {
    result[bucket] = [];
  }
  result[bucket].push(item);
  
  return result;
},[])
```
- See: https://stackoverflow.com/questions/8495687/split-array-into-chunks
- See: [Lodash#chunk](https://lodash.com/docs/4.17.4#chunk)

```js
function chunkify(arr, chunkSize = 10) {
  return Array.from({ length: Math.ceil(arr.length / chunkSize) }, (_, i) => {
    const start = chunkSize * i;
    return arr.slice(start, start + chunkSize);
  });
}
```

### Moving Average
```typescript
/**
 * Moving average.
 *   @see https://observablehq.com/@d3/moving-average
 *   @see https://mathworld.wolfram.com/MovingAverage.html
 */
export function movingAverage(values: number[], windowSize: number) {
  let i = 0;
  let sum = 0;
  const means = new Float64Array(values.length).fill(NaN);

  // Total the first window size
  for (let n = Math.min(windowSize - 1, values.length); i < n; ++i) {
    sum += values[i];
  }

  for (let n = values.length; i < n; ++i) {
    sum += values[i];
    means[i] = sum / windowSize;
    sum -= values[i - windowSize + 1];
  }
  return means;
}

export function movingAverage(values: number[], windowSize: number) {
  let i = 0;
  let sum = 0;
  const means = new Float64Array(values.length).fill(NaN);

  const windowMax = Math.min(windowSize - 1, values.length);

  // Prime sum up to last item in window
  while (i < windowMax) {
    sum += values[i];
    i++;
  }

  while (i < values.length) {
    sum += values[i];
    means[i] = sum / windowSize;
    sum -= values[i - windowSize + 1];
    i++;
  }

  return means;
}

// Use a single map (no priming of sum in separate loop)
export function movingAverage(values: number[], windowSize: number) {
  let sum = 0;

  const means = values.map((value, i) => {
    sum += value;

    if (i >= windowSize - 1) {
      const mean = sum / windowSize;
      sum -= values[i - windowSize + 1]; // Remove oldest item in window for next iteration
      return mean;
    } else {
      // Not enough values available in window yet
      return null;
    }
  });

  return means;
}

// Use slicing (less performant but might be easier to read
export function movingAverage(
  items: (object | null)[],
  prop: PropAccessorArg,
  windowSize: number
) {
  const means = items.map((item, i) => {
    const start = i - windowSize;
    const end = start + windowSize;

    // Array.slice returns empty array if `start` is negative and `end` is defined, but if check added for safety
    if (start >= 0 && end < items.length) {
      return average(items.slice(start, end), prop);
    } else {
      return null;
    }
  });

  return means;
}
```


## Unflatten
```js
export default function unflatten(
  arr,
  {
    idProp = 'name',
    parentProp = 'parent',
    childrenProp = 'children',
    removeParent = true,
    maxDepth = -1
  } = {}
) {
  let root = null;
  const childrenByParent = arr.reduce((result, item) => {
    if (parentProp in item && item[parentProp]) {
      if (!(item[parentProp] in result)) {
        result[item[parentProp]] = [];
      }
      result[item[parentProp]].push(item);
    } else {
      // TODO: Handle more than 1 root (null parent)?
      root = item;
    }

    return result;
  }, {});

  function processNode(node, depth = 0) {
    const id = node[idProp];
    node[childrenProp] = childrenByParent[id];

    if (node[childrenProp] && (maxDepth < 0 || depth + 1 < maxDepth)) {
      node[childrenProp].map(c => processNode(c, depth + 1));
    }

    if (removeParent) {
      delete node[parentProp];
    }

    return node;
  }
  processNode(root);

  return root;
}
```

## Boolean
### Convert JSON boolean strings ("true"/"false") to boolean values

#### Convert `undefined` to `false`
```js
JSON.parse(someVariable || false)
```

Returns
  - `"true"` => `true`
  - `"false"` => `false`
  - `undefined` => `false`

---

#### Retain `undefined` as `undefined`
```js
someVariable && JSON.parse(someVariable)
```

Returns
  - `"true"` => `true`
  - `"false"` => `false`
  - `undefined` => `undefined`

## Number
### Convert string to number
```js
Number(x);
parseInt(x, 10);
parseFloat(x);
+x;
```
- http://stackoverflow.com/questions/12862624/whats-the-fastest-way-to-convert-string-to-number-in-javascript

### Convert integer to hex
```js
(212).toString(16)
=> d4
```

### Convert hex to integer
```js
parseInt(`d4', 16)
=> 212
```

### Convert integer to binary
```js
(212).toString(2)
=> 11010100
```

### Binary literal
```js
0b11010100
=> 212
```

### Octal literal
```js
0o324
=> 324
```


## Browser
### Get query string parameter
```js
function getParameterByName(name, url) {
    if (!url) url = window.location.href;
    name = name.replace(/[\[\]]/g, "\\$&");
    var regex = new RegExp("[?&]" + name + "(=([^&#]*)|&|#|$)"),
        results = regex.exec(url);
    if (!results) return null;
    if (!results[2]) return '';
    return decodeURIComponent(results[2].replace(/\+/g, " "));
}
```
- http://stackoverflow.com/questions/901115/how-can-i-get-query-string-values-in-javascript


### Get current url unescaped and copy to copy buffer (Chrome)
```js
copy(unescape(window.location.href))
```

### Tiny URL parser using the DOM:
```js
const parser = document.createElement('a');

const url = {
	parse(url) {
  	parser.href = url;
    let out = {};
    let props = 'username password host hostname port protocol origin pathname search hash'.split(' ');
    for (let i=props.length; i--; ) out[props[i]] = parser[props[i]];
    return out;
  },
  stringify(obj) {
  	parser.href = '';
  	for (let i in obj) parser[i] = obj;
    return parser.href;
  }
};
```
- See: https://jsfiddle.net/developit/5uajz1hw/

## Easing functions
- http://codepen.io/techniq/pen/ZGBNqB

### Generate unique Id
```
function uuid() {

  function randomHex() {
    return (Math.floor(Math.random() * 16)).toString(16);
  }

  var uuidTemplate = 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx';

  return uuidTemplate.replace(/x/g, function(match) {
    return randomHex();
  });
}

console.log(uuid());
```

## Memoizing
- https://planttheidea.github.io/moize/index.html

## Debouncing
- https://lodash.com/docs/4.17.4#debounce


## See also
- https://github.com/you-dont-need/You-Dont-Need-Lodash-Underscore
- https://www.reindex.io/blog/you-might-not-need-underscore/
- https://surma.github.io/underdash/
- https://github.com/denysdovhan/wtfjs

## Snippets
```js
/**
 * Outline all focusable elements
 *  see: https://stackoverflow.com/questions/1599660/which-html-elements-can-receive-focus
 */
// TODO: Do not highlight if parent is non-focusable

for (var el of document.querySelectorAll(`
    a[href]:not([tabindex='-1']),
    area[href]:not([tabindex='-1']),
    input:not([disabled]):not([tabindex='-1']),
    select:not([disabled]):not([tabindex='-1']),
    textarea:not([disabled]):not([tabindex='-1']),
    button:not([disabled]):not([tabindex='-1']),
    iframe:not([tabindex='-1']),
    [tabindex]:not([tabindex='-1']),
    [contentEditable=true]:not([tabindex='-1'])
`)) {
  el.style.outline = '1px solid hsl(0 100% 50% / 50%)'
}
```

```js
JSON.parse(atob(localStorage['access_token'].split('.')[1]))
```