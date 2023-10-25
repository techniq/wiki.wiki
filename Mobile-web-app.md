## Web app manifest
  - articles
    - https://developer.mozilla.org/en-US/docs/Web/Manifest
    - https://web.dev/add-manifest/
    - [Safari Web Content Guide - Configuring Web Applications](https://developer.apple.com/library/archive/documentation/AppleApplications/Reference/SafariWebContent/ConfiguringWebApplications/ConfiguringWebApplications.html)
  - [theme_color](https://developer.mozilla.org/en-US/docs/Web/Manifest/theme_color)
    - `Safari on iOS` supports as of `15`, but [using](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta/name/theme-color) the `<meta name="theme-color" content="#4285f4" />` seems to work better in practice
  - [icons](https://developer.mozilla.org/en-US/docs/Web/Manifest/icons)
    - `Safari on iOS` supports as of [15.4](https://webkit.org/blog/12445/new-webkit-features-in-safari-15-4/#web-apps) as long as you omit `purpose` or set `"purpose": "any"`.  Will still prefer `<link rel="apple-touch-icon" href="/custom_icon.png">` if set
      - Recommended as `180x180` or `192x192`
    - Chrome [recommends](https://web.dev/add-manifest/#icons) `192x192` and `512x512`, as well as an SVG
    - https://www.pwabuilder.com/imageGenerator
    - [How to Favicon in 2021](https://www.leereamsnyder.com/blog/favicons-in-2021)

## Disable zooming when focusing inputs
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0" />
```
- If the font-size of the input is 16px+, Safari will also not zoom
- https://techstacker.com/html-disable-auto-zoom-input-element-ios/

## Safe area
```html
<meta name="viewport" content="viewport-fit=cover" />
```
```css
div {
  padding-bottom: env(safe-area-inset-bottom);
}
```
- https://github.com/mvllow/tailwindcss-safe-area

## Fix "Untitled" in iOS back button
(untested)
```html
<meta name="apple-mobile-web-app-title" content="This Is My Web App">
```

## Disable touch zooming
```css
body {
  touch-action: pan-x pan-y;
}
```

## Remove flash of gray on tap
```css
body {
  -webkit-tap-highlight-color: transparent;
}
```

## Detect if app is running standalone
### Javascript
```js
isInWebAppiOS = (window.navigator.standalone === true);
isInWebAppChrome = (window.matchMedia('(display-mode: standalone)').matches);
```

### CSS
```css
@media all and (display-mode: standalone) {
  body {
    border: 5px solid black;
  }
}
```


### Tailwind

```html
<div class="[@media(display-mode:standalone)]:block" />
```

- https://stackoverflow.com/questions/21125337/how-to-detect-if-web-app-running-standalone-on-chrome-mobile
- https://developer.mozilla.org/en-US/docs/Web/CSS/@media/display-mode
- https://developer.mozilla.org/en-US/docs/Web/API/Navigator

## Remove hover on mobile

Instead of
```css
button:hover {
  background-color: red;
}
```

Use
```css
@media (hover: hover) and (pointer: fine) {
  button:hover {
    background-color: red;
  }
}
```

or using tailwind

`tailwind.config.cjs`
```js
{
  future: {
    hoverOnlyWhenSupported: true
  }
}
```
- https://css-tricks.com/solving-sticky-hover-states-with-media-hover-hover/
- https://github.com/tailwindlabs/tailwindcss/pull/8394


## Additional head properties
```html
<!-- Allow web app to be run in full-screen mode - iOS. -->
<meta name="apple-mobile-web-app-capable" content="yes">

<!-- Allow web app to be run in full-screen mode - Android. -->
<meta name="mobile-web-app-capable" content="yes">

<!-- Make the app title different than the page title - iOS. -->
<meta name="apple-mobile-web-app-title" content="Mobile web app title">

<!-- Configure the status bar - iOS. -->
<meta name="apple-mobile-web-app-status-bar-style" content="black">

<!-- Disable automatic phone number detection. -->
<meta name="format-detection" content="telephone=no">

<!-- Android dock color -->
<meta name="theme-color" content="#fff">

<!-- Windows dock color -->
<meta name="msapplication-TileColor" content="#fff">
```

- https://gist.github.com/hal0gen/5852bd9db240c477f20c

## Resources
- https://www.pwabuilder.com
- https://tomitm.github.io/appmanifest/
- [How To Prevent Scrolling The Page On iOS Safari 15](https://pqina.nl/blog/how-to-prevent-scrolling-the-page-on-ios-safari/)