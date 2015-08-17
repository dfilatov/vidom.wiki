  * [How to deal with the component state?](#how-to-deal-with-the-component-state)
  * [How to set the value of `<textarea>`?](#how-to-set-the-value-of-textarea)
  * [How to set the value of `<select>`?](#how-to-set-the-value-of-select)
  * [How to deal with the multiple `<select>`?](#how-to-deal-with-the-multiple-select)
  * [How to set arbitrary html coming from another system?](#how-to-set-arbitrary-html-coming-from-another-system)

### How to deal with the component state?
To put in a nutshell, vidom has no such stuff like "state" by default. But you can easily implement a helper which enables you to deal with the state:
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
After that all you need to do is inherit your stateful components from `StatefulComponent` instead of `Component`.

### How to set the value of `<textarea>`?
Vidom supports the only way to set the value of `<textarea>` — via `value` attribute. Don't try to set the value using children.
```js
vidom.createNode('select').attrs({ value : 'content of textarea' });
```
### How to set the value of `<select>`?
Vidom supports the only way to set the value of `<select>` — via `value` attribute. Don't try to use `selectedIndex` attribute or set `selected` attribute of `<option>`.
```js
vidom.createNode('select').attrs({ value : 2 }).children([
    vidom.createNode('option').attrs({ value : 1 }),
    vidom.createNode('option').attrs({ value : 2 }) // this option will be selected
]);
```
### How to deal with the multiple `<select>`?
Just set `multiple` attribute to `true` and use an array in `value` attribute.

```js
vidom.createNode('select').attrs({ multiple : true, value : [2, 3] }).children([
    vidom.createNode('option').attrs({ value : 1 }),
    vidom.createNode('option').attrs({ value : 2 }), // this option will be selected
    vidom.createNode('option').attrs({ value : 3 }) // this option will be selected
]);
```

### How to set arbitrary html coming from another system?
Use `html` method of `TagNode`.

```js
vidom.createNode('div').html('<p class="para">some text<br/>another text</p>');
```