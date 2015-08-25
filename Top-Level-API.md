### node
```
VNode node(
    String tag | Component component
)
```

Creates a virtual node with the given `tag` or with a custom `component`.
```js
import { node } from 'vidom';

// TagNode
const tagNode = node('div');

// ComponentNode
const componentNode = node(MyComponent);
```

### createComponent
```
Component createComponent(
    Object props,
    Object staticProps
)
```

Creates a component class.
```js
import { createComponent, node } from 'vidom';

const MyComponent = vidom.createComponent({
    onRender(attrs) {
        return node('div').attrs({
            className : 'my-component',
            onClick : attrs.onClick
        });
    }
});
```
### Component
The base class for vidom components if they're defined via ES2015 classes.
```js
import { Component, node } from 'vidom';

class MyComponent extends Component {
    onRender(attrs) {
        return node('div').attrs({
            className : 'my-component',
            onClick : attrs.onClick
        });
    }
}
```
### mountToDom
```
void mountToDom(
    Node domNode,
    VNode node,
    [Function cb],
    [Object cbCtx]
)
```

Mounts a virtual `node` to a `domNode`. A callback `cb` will be invoked with a `cbCtx` context after a virtual tree has been mounted to the DOM. If the `domNode` isn't empty, vidom will try to adopt the existing DOM tree to the mounted virtual one. In such cases you have to ensure that the virtual tree fully matches existing DOM.

### unmountFromDom
```
void mountToDom(
    Node domNode,
    [Function cb],
    [Object cbCtx]
)
```

Unmounts a virtual tree from a `domNode`. A callback `cb` will be invoked with a `cbCtx` context after a virtual tree has been unmounted from the DOM. If there's no mounted virtual tree nothing will happen.

### renderToString
```
String renderToString(
    VNode node
)
```

Renders a virtual `node` to the plain string. It can be used in isomorphic applications to render markup on server and then use it on client to adopt to a virtual tree.