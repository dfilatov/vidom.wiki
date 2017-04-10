### setAttrs
```
ComponentNode setAttrs(
    Object attrs
)
```

Sets `attrs` to a node. When this node is mounted to the DOM, `attrs` will be passed to the corresponding component instance.

```js
import { node } from 'vidom';

node(MyComponent).setAttrs({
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

### setKey
```
ComponentNode setKey(
    String key
)
```

Sets a `key` to a node.

```js
import { node } from 'vidom';

node(List).setChildren([
    node(ListItem).setKey('id1'),
    node(ListItem).setKey('id2'),
    node(ListItem).setKey('id3')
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

### setChildren
```
ComponentNode setChildren(
    Any children
)
```

Sets `children` to a node.

```js
import { node } from 'vidom';

node(Popup).setChildren([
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

### setRef
```
ComponentNode setRef(
    Function callback
)
```

Sets a reference callback to a node. Callback is called two times: with the component's instance after the component has been mounted and with `null` after it has been unmounted.

```js
import { node } from 'vidom';

node(MyComponent).setRef(instance => {
   ...
});
```

jsx equivalent:
```jsx
<MyComponent ref={ instance => { ... } }/>
```

### clone
```
ComponentNode clone()
```

Clones a node.