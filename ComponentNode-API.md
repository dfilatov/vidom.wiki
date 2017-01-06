### attrs
```
ComponentNode attrs(
    Object attributes
)
```

Sets `attributes` to a node. When this node is mounted to the DOM, attributes will be passed to the corresponding component.

```js
import { node } from 'vidom';

node(MyComponent).attrs({
    title : 'myComponent',
    size : 10,
    onSizeChange : function() { ... }
});
```

jsx equivalent:
```jsx
<MyComponent
    title="myComponent"
    size="10"
    onSizeChange={ function() { ... } }
/>
```

### key
```
ComponentNode key(
    String key
)
```

Sets a `key` to a node.

```js
import { node } from 'vidom';

node(List).children([
    node(ListItem).key('id1'),
    node(ListItem).key('id2'),
    node(ListItem).key('id3')
]);
```

jsx equivalent:
```jsx
<List>
    <ListItem key="id1"/>
    <ListItem key="id2"/>
    <ListItem key="id3"/>
</List>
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
```jsx
<Popup>
    <Input/>
    <Button/>
</Popup>
```

### ref
```
ComponentNode ref(
    Function callback
)
```

Sets a reference callback to a node. Callback is called two times: with the component's instance after the component has been mounted and with `null` after it has been unmounted.

```js
import { node } from 'vidom';

node(MyComponent).ref(instance => {
   ...
});
```

jsx equivalent:
```jsx
<MyComponent ref={ instance => { ... } }/>
```