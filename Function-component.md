Function component is another way to represent your component without using classes. You can define your component as a stateless function (without internal state and lifecycle methods). It can be useful when your component is a pure function of its attributes.

```js
function Hello({ name }) {
    return <div>{ name }</div>;
}
```
is an equivalent of:
```js
import { Component } from 'vidom';

class Hello extends Component() {
    onRender({ name }) {
        return <div>{ name }</div>;
    }
}
```