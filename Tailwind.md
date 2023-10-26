## Center children on top of each other

```html
<div class="grid place-items-center [&>*]:col-span-full [&>*]:row-span-full">
  <div />
  <div />
  <div />
</div>
```
or
```html
<div class="grid place-items-center [&>*]:[grid-area:1/1]">
  <div />
  <div />
  <div />
</div>
```
See also: `grid-stack` in [Svelte UX](https://github.com/techniq/svelte-ux/blob/master/src/lib/plugins/tailwind.cjs)

## Convenient grid using [RAM](https://web.dev/patterns/layout/repeat-auto-minmax) (repeat, auto, minmax)

```js
plugin(function ({ addComponents }) {
  addComponents({
    '.grid-cols-xs': {
      '@apply grid-cols-[repeat(auto-fill,minmax(200px,1fr))]': {},
    },
    '.grid-cols-sm': {
      '@apply grid-cols-1 sm:grid-cols-[repeat(auto-fill,minmax(300px,1fr))]': {},
    },
    '.grid-cols-md': {
      '@apply grid-cols-1 sm:grid-cols-[repeat(auto-fill,minmax(400px,1fr))]': {},
    },
    '.grid-cols-lg': {
      '@apply grid-cols-1 md:grid-cols-[repeat(auto-fill,minmax(600px,1fr))]': {},
    },
  });
});
```

## Reference theme color as css variable

```html
<div class="[--color:theme(colors.red.500)]" />
```

## Expose theme color palette as CSS variables (--color-{HUE}-{SHADE})

```js
plugin(function ({ addBase, theme }) {
  function extractColorVars(colorObj, colorGroup = '') {
    return Object.keys(colorObj).reduce((vars, colorKey) => {
      const value = colorObj[colorKey];

      const newVars =
        typeof value === 'string'
          ? { [`--color${colorGroup}-${colorKey}`]: value }
          : extractColorVars(value, `-${colorKey}`);

      return { ...vars, ...newVars };
    }, {});
  }

  addBase({
    ':root': extractColorVars(theme('colors')),
  });
})
```

## `scrollbar-none` util

```js
const plugin = require('tailwindcss/plugin');

plugin(function ({ addUtilities }) {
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