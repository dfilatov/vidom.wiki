### setAttrs
```
TagNode setAttrs(
    Object attrs
)
```

Sets `attrs` to a node. When this node is mounted to the DOM, `attrs` will be translated to the corresponding DOM attributes, properties or event handlers.

```js
import { node } from 'vidom';

node('input').setAttrs({
    className : 'input',
    type : 'text',
    value : 'bla',
    disabled : true,
    onChange : function() { ... },
    onFocus : function() { ... }
});
```

jsx equivalent:
```jsx
<input
    class="input"
    type="text"
    value="bla"
    onChange={ function() { ... } }
    onFocus={ function() { ... } }
/>
```

### setKey
```
TagNode setKey(
    String key
)
```

Sets a `key` to a node. It can be used to help Vidom to reconcile child nodes after inserts, updates, or removes.

```js
import { node } from 'vidom';

node('div').setChildren([
    node('div').setKey('id1'),
    node('div').setKey('id2'),
    node('div').setKey('id3')
]);
```

jsx equivalent:
```jsx
<div>
    <div key="id1"/>
    <div key="id2"/>
    <div key="id3"/>
</div>
```

### setNs
```
TagNode setNs(
    String ns
)
```
Sets a `ns` namespace to a node.

```js
import { node } from 'vidom';

node('svg').ns('http://www.w3.org/2000/svg');
```

jsx equivalent:
```jsx
<svg ns="http://www.w3.org/2000/svg"/>
```

### setChildren
```
TagNode setChildren(
    VNode child | Array<VNode> children | String text
)
```

Sets `children` to a node.

```js
import { node } from 'vidom';

// multiple children
node('dl').setChildren([
    node('dt'),
    node('dd')
]);

// single child
node('div').setChildren(node('span'));

// text child
node('div').setChildren('some text');
```

jsx equivalent:
```jsx
// multiple children
<dl>
    <dt/>
    <dd/>
</dl>

// single child
<div>
    <span/>
</div>

// text child
<div>some text</div>

```

### setHtml
```
TagNode setHtml(
    String html
)
```

Sets arbitratry `html` as an inner html of a node. It can be useful if you need to insert html coming from another system.

```js
import { node } from 'vidom';

node('div').setHtml('<div class="btn">button</div>');
```

jsx equivalent:
```jsx
<div html={ '<div class="btn">button</div>' }/>
```

### setRef
```
TagNode setRef(
    Function callback
)
```

Sets a reference callback to a node. Callback is called two times: with a dom node after it has been rendered to DOM and with `null` after it has been removed from DOM.

```js
import { node } from 'vidom';

node('div').setRef(domNode => {
   ...
});
```

jsx equivalent:
```jsx
<div ref={ domNode => { ... } }/>
```

### clone
```
TagNode clone()
```

Clones a node.