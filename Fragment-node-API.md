Fragment node is intented to be used in case of you need to render or manipulate multiple nodes without unwanted DOM wrappers.

### key
```
FragmentNode key(
    String key
)
```

Sets a `key` to a node. It should be used when this node is specified as a child of another one.

```js
import { node } from 'vidom';

node('table').children([
    node('fragment').key('header'),
    node('fragment').key('footer')
]);
```

### children
```
TagNode children(
    VNode child | Array<VNode> children | String text
)
```

Sets `children` to a node.

```js
import { node } from 'vidom';

// multiple children
node('fragment').children([
    node('div').key('header'),
    node('div').key('footer')
]);

// single child
node('fragment').children(vidom.createNode('span'));

```