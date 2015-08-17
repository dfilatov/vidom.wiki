### createNode
```
VNode createNode(
    String tag | Component component
)
```

Creates a virtual node with the given `tag` or with a custom `component`.

### createComponent
```
Component createComponent(
    Object props,
    Object staticProps
)
```

Creates a component class.

### Component
The base class for vidom components if they're defined via ES2015 classes.

### mountToDom
```
void mountToDom(
    Node domNode,
    VNode node,
    [Function cb],
    [Function cbCtx]
)
```

Mounts a virtual `node` to a `domNode`. A callback `cb` will be invoked with a `cbCtx` context after a virtual tree has been mounted to the DOM. If the `domNode` isn't empty, vidom will try to adopt the existing DOM tree to the mounted virtual one. In such cases you have to ensure that the virtual tree fully matches existing DOM.

### unmountFromDom
```
void mountToDom(
    Node domNode,
    [Function cb],
    [Function cbCtx]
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