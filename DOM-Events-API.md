You can subscribe to the DOM events just passing corresponding attributes to a virtual node. 

```js
node('div').attrs({
    onClick : function() { ... }
});
```
in JSX:
```xml
<div onClick={ function() { ... } }>
```

Supported DOM events:
  * onMouseOver
  * onMouseMove
  * onMouseOut
  * onMouseEnter
  * onMouseLeave
  * onMouseDown
  * onMouseUp
  * onClick
  * onDblClick
  * onTouchStart
  * onTouchMove
  * onTouchEnd
  * onTouchCancel
  * onKeyDown
  * onKeyPress
  * onKeyUp
  * onChange
  * onInput
  * onSubmit
  * onFocus
  * onBlur
  * onDragStart
  * onDrag
  * onDragEnter
  * onDragOver
  * onDragLeave
  * onDragEnd
  * onDrop
  * onScroll
  * onWheel
  * onLoad
  * onError
  * onContextMenu
  * onCopy
  * onCut
  * onPaste 

The event handlers will get instances of `SyntheticEvent` with the following properties and methods:
* `String` type
* `EventTarget` target
* `Event` nativeEvent
* `void` stopPropagation()
* `Boolean` isPropagationStopped()
* `void` preventDefault()
* `Boolean` isDefaultPrevented()
* `void` persist()