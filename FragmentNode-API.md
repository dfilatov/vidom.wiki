Fragment node is intented to be used in case you need to render or manipulate multiple nodes without unwanted DOM wrappers.

### setKey
```
FragmentNode setKey(
    String key
)
```

Sets a `key` to a node. It can be used to help Vidom to reconcile child nodes after inserts, updates, or removes.

```js
import { node } from 'vidom';

node('table').setChildren([
    node('fragment').setKey('header'),
    node('fragment').setKey('footer')
]);
```

jsx equivalent:
```html
<table>
    <fragment key="header"/>
    <fragment key="footer"/>
</table>
```

### setChildren
```
FragmentNode setChildren(
    VNode child | Array<VNode> children
)
```

Sets `children` to a node.

```js
import { node } from 'vidom';

node('fragment').setChildren([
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

### clone
```
FragmentNode clone()
```

Clones a node.