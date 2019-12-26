## Installation
The easiest way to get Vidom is to include pre-built bundle from CDN:
```html
<script src="https://unpkg.com/vidom@0.11.3/dist/vidom.js"></script>
```
It injects `vidom` global into your environment.

### npm
If you're using npm, you can install Vidom via:
```
npm install vidom
```

It's highly recommended to [install corresponding babel plugin](./jsx) to use jsx instead of raw api.

## Usage
### Pre-built bundle
Just use global `vidom`.

### In CommonJs
```js
var vidom = require('vidom');
```
### In ES2015
```js
import { Component, mount } from 'vidom';
```

## Production mode
Please pay attention [how to switch Vidom to production mode](./FAQ/#how-to-switch-vidom-to-production-mode).