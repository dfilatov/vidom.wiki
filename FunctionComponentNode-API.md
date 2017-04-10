### setAttrs
```
FunctionComponentNode setAttrs(
    Object attrs
)
```

Sets `attrs` to a node. When this node is mounted to the DOM, `attrs` will be passed to the corresponding [Function component](./Function-component).

```js
import { node } from 'vidom';

node(MyFunctionComponent).setAttrs({
    title : 'myFunctionComponent',
    size : 10,
    onSizeChange : function() { ... }
});
```

jsx equivalent:
```html
<MyComponent
    title="myFunctionComponent"
    size="10"
    onSizeChange={ function() { ... } }
/>
```

### setKey
```
FunctionComponentNode setKey(
    String key
)
```

Sets a `key` to a node.

```js
import { node } from 'vidom';

node('div').setChildren([
    node(ListItem).setKey('id1'),
    node(ListItem).setKey('id2'),
    node(ListItem).setKey('id3')
]);
```

### setChildren
```
FunctionComponentNode setChildren(
    Any children
)
```

Sets `children` to a node.

```js
import { node } from 'vidom';

node(PopupFunction).setChildren([
    node(InputFunction),
    node(ButtonFunction)
]);
```

jsx equivalent:

```html
<PopupFunction>
    <InputFunction/>
    <ButtonFunction/>
</Popup>
```

### clone
```
FunctionComponentNode clone()
```

Clones a node.