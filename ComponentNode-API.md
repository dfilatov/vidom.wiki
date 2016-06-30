### attrs
```
TagNode attrs(
    Object attributes
)
```

Sets `attributes` to a node. When this node is mounted to the DOM, attributes will be passed to the corresponding [component](./ComponentNode-API).

```js
import { node } from 'vidom';

node(MyComponent).attrs({
    title : 'myComponent',
    size : 10,
    onSizeChange : function() { ... }
});
```

jsx equivalent:
```html
<MyComponent
    title="myComponent"
    size="10"
    onSizeChange={ function() { ... } }
/>
```

### key
```
TagNode key(
    String key
)
```

Sets a `key` to a node.

```js
import { node } from 'vidom';

node('div').children([
    node(ListItem).key('id1'),
    node(ListItem).key('id2'),
    node(ListItem).key('id3')
]);
```

jsx equivalent:
```html
<div>
    <ListItem key="id1"/>
    <ListItem key="id2"/>
    <ListItem key="id3"/>
</div>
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

node(Popup).children([
    node(Input),
    node(Button)
]);
```

jsx equivalent:
```html
<Popup>
    <Input/>
    <Button/>
</Popup>
```