### attrs
```
TagNode attrs(
    Object attributes
)
```

Sets `attributes` to a node. When this node is mounted to the DOM, attributes will be passed to the corresponding component.

```js
import { node } from 'vidom';

node(MyFunctionComponent).attrs({
    title : 'MyFunctionComponent',
    size : 10,
    onSizeChange : function() { ... }
});
```

### key
```
TagNode key(
    String key
)
```

Sets a `key` to a node. It should be used when this node is specified as a child of another one.

```js
import { node } from 'vidom';

node(App).children([
    node(HeaderFunction).key('header'),
    node(FooterFunction).key('footer')
]);
```

### children
```
TagNode children(
    VNode child | Array<VNode> children | String text
)
```

Sets `children` to a node.