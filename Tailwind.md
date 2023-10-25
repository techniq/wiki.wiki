## Center children on top of each other

```html
<div class="grid place-items-center [&>*]:col-span-full [&>*]:row-span-full">
  <div />
  <div />
  <div />
</div>
```

`scrollbar-none` util

```js
module.exports = plugin(function ({ addUtilities }) {
  // Hide scrollbar
  addUtilities({
    '.scrollbar-none': {
      '-ms-overflow-style': 'none',
      'scrollbar-width': 'none',
      '&::-webkit-scrollbar': {
        display: 'none',
      },
    },
  });
});
```