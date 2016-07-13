## Template Directives
###`ng-repeat`
```js
<ul>
  <li ng-repeat="word in words">{{ word }}</li>
</ul>
```

```jsx
<ul>
  { words.map(word => <li>{ word }</li> )}
</ul>
```

### `ng-class`
```js
<form ng-class="{ active: active, error: error }">
</form>
```

https://github.com/JedWatson/classnames
```jsx
<form className={ classNames({active: active, error: error}) }>
</form>
```
The way to think about these attributes in JSX is as if you’re setting properties on those nodes directly. That’s why it’s className rather than the class attribute name

### `ng-if`
```js
<div>
  <p ng-if="enabled">Yep</p>
</div>
```

`if-else` statements don’t work inside JSX because JSX is just syntactic sugar for function calls and object construction. It’s typical to use ternary operators for this or to move conditional logic to the top of the render method, outside of the JSX.

ternary operator
```jsx
<div>
  { enabled ? <p>Enabled</p> : null }
</div>
```

or using a [logical operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Logical_Operators)
```jsx
<div>
  { enabled && <p>Enabled</p> }
</div>
```

or if/else outside of JSX
```jsx
let node = null;
if (enabled) {
  node = <p>Enabled</p>;
}
<div>{ node }</div>
```

### `ng-show` / `ng-hide`
```js
<p ng-show="alive">Living</p>
<p ng-hide="alive">Ghost</p>
```

In React you can set style properties directly or add a utility class such as .hidden { display: none } to your CSS for the purpose of hiding your elements (which is how Angular handles it).
```jsx
<p style={ display: alive ? 'block' : 'none' }>Living</p>
<p style={ display: alive ? 'none' : 'block' }>Ghost</p>
```
```jsx
<p className={ classNames({ hidden: !alive }) }>Living</p>
<p className={ classNames({ hidden: alive }) }>Ghost</p>
```

### `ng-model`
Angular (two-way binding)
```js
app.controller("TwoWayController", function($scope) {
  $scope.person = {
    name: 'Bruce'
  };
});
```
```html
<div ng-controller="TwoWayController">
  <input ng-model="person.name" />
  <p>Hello {{ person.name }}!</p>
</div>
```

React (one-way binding) - [reference]9https://facebook.github.io/react/docs/forms.html#controlled-components)
```jsx
class OneWayComponent extends React.Component {
  constructor() {
    super()
    this.state = { name: 'Bruce' }
  }

  render() {
    return (
      <div>
        <input value={ this.state.name }
               onChange={ e => this.setState({ name: event.target.value }) } />
        <p>Hello { this.state.name }!</p>
      </div>
    );
  }
}
```

## Reference
- http://www.sitepoint.com/react-for-angular-developers/
- http://blog.stridenyc.com/blog/coming-to-react-from-angular/
- http://jeffcarp.github.io/frontend-hyperpolyglot/

## Angular 2
- https://medium.freecodecamp.com/angular-2-versus-react-there-will-be-blood-66595faafd51#.e0r2nxriq