### attrs
```
TagNode attrs(
    Object attributes
)
```

Sets `attributes` to a node. When this node is mounted to the DOM, attributes will be translated to the corresponding DOM attributes, properties or event handlers.

```js
vidom.createNode('input').attrs({
    className : 'input',
    type : 'text',
    value : 'bla',
    disabled : true,
    onChange : function() { ... },
    onFocus : function() { ... }
});
```

### key
```
TagNode key(
    String key
)
```

Sets a `key` to a node. It should be used when this node is specified as a child of another one.

```js
vidom.createNode('div').children([
    vidom.createNode('div').key('header'),
    vidom.createNode('div').key('footer')
]);
```

### ns
```
TagNode ns(
    String ns
)
```
Sets a `ns` namespace to a node.

```js
vidom.createNode('svg').ns('http://www.w3.org/2000/svg');
```

### children
```
TagNode children(
    TagNode child | Array<TagNode> children | String text
)
```

Sets `children` to a node.

```js
// multiple children
vidom.createNode('div').children([
    vidom.createNode('div').key('header'),
    vidom.createNode('div').key('footer')
]);

// single child
vidom.createNode('div').children(vidom.createNode('span'));

// text child
vidom.createNode('div').children('some text');
```

### html
```
TagNode html(
    String html
)
```

Sets arbitratry `html` as an inner html of a node. It can be useful if you need to insert html comes from another system.

```js
vidom.createNode('div').html('<div class="btn">button</div>');
```