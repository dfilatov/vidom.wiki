  * [How to deal with the component state?](#how-to-deal-with-the-component-state)
  * [How to set the value of `<textarea>`?](#how-to-set-the-value-of-textarea)
  * [How to set the value of `<select>`?](#how-to-set-the-value-of-select)
  * [How to deal with the multiple `<select>`?](#how-to-deal-with-the-multiple-select)
  * [How to set arbitrary html coming from another system?](#how-to-set-arbitrary-html-coming-from-another-system)
  * [How to use SVG, MathML?](#how-to-use-svg-mathml)
  * [How to set dom reference in JSX?](#how-to-set-dom-reference-in-jsx)
  * [How to use Vidom in production mode?](#how-to-use-vidom-in-production-mode)

### How to deal with the component state?
To put in a nutshell, Vidom has no such stuff like "state" by default. But you can easily implement a helper which enables you to deal with the state:
```js
import { Component } from 'vidom';

class StatefulComponent extends Component {
    onInit() {
        this._state = this.getInitialState(this.getAttrs());
    }

    getInitialState() {
        return {};
    }

    setState(state) {
        this._state = { ...this._state, ...state };
        this.update();
    }

    getState() {
        return this._state;
    }
}
```
After that all you need to do is to inherit your stateful components from `StatefulComponent` instead of `Component`.

### How to set the value of `<textarea>`?
Vidom supports the only way to set the value of `<textarea>` — via `value` attribute. Don't try to set the value using children.
```js
node('textarea').attrs({ value : 'content of textarea' });
```
### How to set the value of `<select>`?
Vidom supports the only way to set the value of `<select>` — via `value` attribute. Don't try to use `selectedIndex` attribute or set `selected` attribute of `<option>`.
```js
node('select').attrs({ value : 2 }).children([
    node('option').attrs({ value : 1 }),
    node('option').attrs({ value : 2 }) // this option will be selected
]);
```
### How to deal with the multiple `<select>`?
Just set `multiple` attribute to `true` and use an array in `value` attribute.

```js
node('select').attrs({ multiple : true, value : [2, 3] }).children([
    node('option').attrs({ value : 1 }),
    node('option').attrs({ value : 2 }), // this option will be selected
    node('option').attrs({ value : 3 }) // this option will be selected
]);
```

### How to set arbitrary html coming from another system?
Use `html` method of `TagNode`.

```js
node('div').html('<p class="para">some text<br/>another text</p>');
```

### How to use SVG, MathML?
Just specify corresponding namespace in `<svg>`/`<math>` element.

```js
node('svg')
    .ns('http://www.w3.org/2000/svg')
    .children([
        node('path').attrs({ fill : '#fc0', d : 'M3 19h14v19h-14z' }),
        node('path').attrs({ fill : '#e4b702', d : 'M17 19h18v19h-18z' }),
        node('path').attrs({ fill : '#333', d : 'M13 7v12h25l-12-12h-13z' }),
        node('path').attrs({ fill : '#666', d : 'M12 7l-12 12h14l12-12h-14z' })
    ]);
```
in JSX:
```html
<svg xmlns="http://www.w3.org/2000/svg">
    <path fill="#fc0" d="M3 19h14v19h-14z"/>
    <path fill="#e4b702" d="M17 19h18v19h-18z"/>
    <path fill="#333" d="M13 7v12h25l-12-12h-13z"/>
    <path fill="#666" d="M12 7l-12 12h14l12-12h-14z"/>
</svg>
```

### How to set dom reference in JSX?
Use `dom-ref` attribute.
```html
<div class="input">
    <input dom-ref="control" class="input__control"/>
</div>
```

### How to use Vidom in production mode?
By default Vidom works in dev mode. To use Vidom in production mode, set the environment variable `NODE_ENV` to `production`. It's also recommended to use such tools as [envify](https://github.com/hughsk/envify) and [UglifyJS](https://github.com/mishoo/UglifyJS2) to completely eliminate the extra code presented in dev mode.

If you're using standalone version just switch source to the minified version:
```html
<script src="node_modules/vidom/dist/vidom.min.js"></script>
```