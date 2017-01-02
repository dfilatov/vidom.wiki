### node
```
VNode node(
    String tag | Component component | Function functionComponent
)
```

Creates a virtual node with the given `tag`, the custom `component` or the custom lightweight `functionComponent`.
```js
import { node } from 'vidom';
import MyComponent from './MyComponent';
import MyFunctionComponent from './MyFunctionComponent';

// TagNode
const tagNode = node('div');

// ComponentNode
const componentNode = node(MyComponent);

// FunctionComponentNode
const functionComponentNode = node(MyFunctionComponent);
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

### createRef
```
Ref createRef()
```

Creates a reference. Referencies can be used to get access to DOM nodes and component instances.

```js
import { Component, createRef, node } from 'vidom';

class MyComponent extends Component {
    onInit() {
        this.inputRef = createRef();
    }

    onRender(attrs) {
        return node('input').ref(inputRef);
    }

    onMount() {
        const domNode = this.inputRef.resolve(); // domNode points to real DOM node
        domNode.focus();
    }
}
```

### mount
```
void mount(
    Node domNode,
    VNode node,
    [Object ctx],
    [Function cb]
)
```

Mounts a virtual `node` to a `domNode`. A callback `cb` will be invoked after a virtual tree has been mounted to the DOM. There're three possible variants what Vidom will do:
  * If there's no any mounted virtual tree and `domNode` is empty. Vidom will just render a new DOM tree.
  * If there's another mounted virtual tree already. Vidom will apply corresponding patch to the DOM.
  * If there's no any mounted virtual tree and `domNode` isn't empty. Vidom will try to adopt the existing DOM tree to the mounted virtual one. In such cases you have to ensure that the virtual tree fully matches existing DOM.
```js
import { node, mount } from 'vidom';

mount(
    document.getElementById('app-root'),
    node('div').children('Hello world!'));
```
### unmount
```
void unmount(
    Node domNode,
    [Function cb]
)
```

Unmounts a virtual tree from a `domNode`. A callback `cb` will be invoked after a virtual tree has been unmounted from the DOM. If there's no mounted virtual tree nothing will happen.
```js
import { unmount } from 'vidom';

unmount(document.getElementById('app-root'));
```
### renderToString
```
String renderToString(
    VNode node
)
```

Renders a virtual `node` to the plain string. It can be used in isomorphic applications to render markup on server and then use it on client to adopt to a virtual tree.
```js
import { node, renderToString } from 'vidom';

const str = renderToString(node('div'));
```