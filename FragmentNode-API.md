Fragment node is intented to be used in case you need to render or manipulate multiple nodes without unwanted DOM wrappers.

### key
```
FragmentNode key(
    String key
)
```

Sets a `key` to a node. It can be used to help Vidom to reconcile child nodes after inserts, updates, or removes.

```js
import { node } from 'vidom';

node('table').children([
    node('fragment').key('header'),
    node('fragment').key('footer')
]);
```

jsx equivalent:
```html
<table>
    <fragment key="header"/>
    <fragment key="footer"/>
</table>
```

### children
```
FragmentNode children(
    VNode child | Array<VNode> children
)
```

Sets `children` to a node.

```js
import { node } from 'vidom';

node('fragment').children([
    node('tr'),
    node('tr')
]);
```

jsx equivalent:
```html
<fragment>
    <tr/>
    <tr/>
</fragment>
```