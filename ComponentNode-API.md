### attrs
```
TagNode attrs(
    Object attributes
)
```

Sets `attributes` to a node. When this node is mounted to the DOM, attributes will be passed to the corresponding component.

```js
vidom.createNode(MyComponent).attrs({
    title : 'MyComponent',
    size : 10,
    onSizeChange : function() { ... }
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
vidom.createNode(App).children([
    vidom.createNode(Header).key('header'),
    vidom.createNode(Footer).key('footer')
]);
```

### children
```
TagNode children(
    TagNode child | Array<TagNode> children | String text
)
```

Sets `children` to a node.