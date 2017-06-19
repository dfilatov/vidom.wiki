### node
```
VNode node(
    String tag | Component component | Function functionComponent
)
```

Creates a virtual node with the given `tag`, the custom `component` or the custom lightweight `functionComponent`.
`tag` can also take two special values: `'fragment'` and `'plaintext'` to create `FragmentNode` and `TextNode` respectively.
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

// FragmentNode
const fragmentNode = node('fragment');

// TextNode
const textNode = node('text');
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
        return node('div').setAttrs({
            className : 'my-component',
            onClick : attrs.onClick
        });
    }
});
```

### Component
The base class for vidom components. Required to declare components using ES2015 classes.
```js
import { Component, node } from 'vidom';

class MyComponent extends Component {
    onRender(attrs) {
        return node('div').setAttrs({
            className : 'my-component',
            onClick : attrs.onClick
        });
    }
}
```

### mount
```
void mount(
    Node domNode,
    VNode node,
    [Object context],
    [Function cb]
)
```

Mounts the virtual `node` to the `domNode`. The `cb` callback will be invoked once the resulting virtual tree has been mounted to the DOM. There are three possible cases for Vidom:
  * If there is no mounted virtual tree and `domNode` is empty: Vidom will render a new DOM tree.
  * If there is another mounted virtual tree already. Vidom will apply corresponding patch to the DOM.
  * If there is no mounted virtual tree and `domNode` isn't empty. Vidom will try to adopt the existing DOM tree to the mounted virtual one. In those cases you need to make sure that your virtual tree fully matches the existing DOM structure.

Also you may specify `context` which will we available in all inner components.
```js
import { node, mount } from 'vidom';

mount(
    document.getElementById('app-root'),
    node('div').setAttrs({ a : 2 }).setChildren('Hello world!'));
```

### unmount
```
void unmount(
    Node domNode,
    [Function cb]
)
```

Unmounts a virtual tree from the specified `domNode`. The `cb` callback will be invoked once the virtual tree has been unmounted from the DOM. If there's no any virtual tree on the `domNode` then nothing will happen.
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

Renders the specified virtual `node` into a plain string. It can be useful in isomorphic applications in order to render markup on the server and then use it on the client to adopt HTML to the virtual tree.
```js
import { node, renderToString } from 'vidom';

const str = renderToString(node('div'));
```