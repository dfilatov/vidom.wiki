### attrs
```
TagNode attrs(
    Object attributes
)
```

Sets `attributes` to a node. When this node is mounted to the DOM, attributes will be translated to the corresponding DOM attributes, properties or event handlers.

```js
import { node } from 'vidom';

node('input').attrs({
    className : 'input',
    type : 'text',
    value : 'bla',
    disabled : true,
    onChange : function() { ... },
    onFocus : function() { ... }
});
```

jsx equivalent:
```html
<input
    class="input"
    type="text"
    value="bla"
    onChange={ function() { ... } }
    onFocus={ function() { ... } }
/>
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

node('div').children([
    node('div').key('header'),
    node('div').key('content'),
    node('div').key('footer')
]);
```

jsx equivalent:
```html
<div>
    <div key="header"/>
    <div key="content"/>
    <div key="footer"/>
</div>
```

### ns
```
TagNode ns(
    String ns
)
```
Sets a `ns` namespace to a node.

```js
import { node } from 'vidom';

node('svg').ns('http://www.w3.org/2000/svg');
```

jsx equivalent:
```html
<svg ns="http://www.w3.org/2000/svg"/>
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
node('dl').children([
    node('dt'),
    node('dd')
]);

// single child
node('div').children(node('span'));

// text child
node('div').children('some text');
```

jsx equivalent:
```html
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

### html
```
TagNode html(
    String html
)
```

Sets arbitratry `html` as an inner html of a node. It can be useful if you need to insert html comes from another system.

```js
import { node } from 'vidom';

node('div').html('<div class="btn">button</div>');
```

jsx equivalent:
```html
<div html={ '<div class="btn">button</div>' }/>
```