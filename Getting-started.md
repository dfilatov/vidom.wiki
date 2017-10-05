## Installation
The easiest way to get Vidom is to include pre-built bundle from CDN:
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/vidom/0.9.23/vidom.js"></script>
```
or
```html
<script src="https://unpkg.com/vidom@0.9.23/dist/vidom.js"></script>
```
It injects `vidom` global into your environment.

### npm
If you're using npm, you can install Vidom via:
```
npm install vidom
```
## Usage
### Pre-built bundle
Just use global `vidom`.

### In CommonJs
```js
var vidom = require('vidom');
```
### In ES2015
```js
import { node, Component, mount } from 'vidom';
```

## Production mode
Please pay attention [how to switch Vidom to production mode](./FAQ/#how-to-switch-vidom-to-production-mode).