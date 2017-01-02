### attrs
```
FunctionComponentNode attrs(
    Object attributes
)
```

Sets `attributes` to a node. When this node is mounted to the DOM, attributes will be passed to the corresponding [Function component](./Function-component).

```js
import { node } from 'vidom';

node(MyFunctionComponent).attrs({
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

### key
```
FunctionComponentNode key(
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

### children
```
FunctionComponentNode children(
    VNode child | Array<VNode> children | String text
)
```

Sets `children` to a node.

```js
import { node } from 'vidom';

node(PopupFunction).children([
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