You can subscribe to the DOM events just passing corresponding attributes to a virtual node. 

```jsx
<div onClick={ function() { ... } }>
```

Supported DOM events:
  * onAnimationEnd
  * onAnimationIteration
  * onAnimationStart
  * onBlur
  * onCanPlay
  * onCanPlayThrough
  * onChange
  * onClick
  * onComplete
  * onContextMenu
  * onCopy
  * onCut
  * onDblClick
  * onDrag
  * onDragEnd
  * onDragEnter
  * onDragLeave
  * onDragOver
  * onDragStart
  * onDrop
  * onDurationChange
  * onEmptied
  * onEnded
  * onError
  * onFocus
  * onGotPointerCapture
  * onInput
  * onKeyDown
  * onKeyPress
  * onKeyUp
  * onLoad
  * onLoadedData
  * onLoadedMetadata
  * onLoadStart
  * onLostPointerCapture
  * onMouseDown
  * onMouseEnter
  * onMouseLeave
  * onMouseMove
  * onMouseOut
  * onMouseOver
  * onMouseUp
  * onPaste
  * onPause
  * onPlay
  * onPlaying
  * onPointerCancel
  * onPointerDown
  * onPointerEnter
  * onPointerLeave
  * onPointerMove
  * onPointerOut
  * onPointerOver
  * onPointerUp
  * onProgress
  * onRateChange
  * onScroll
  * onSeeked
  * onSeeking
  * onStalled
  * onSubmit
  * onSuspend
  * onTimeUpdate
  * onTouchCancel
  * onTouchEnd
  * onTouchMove
  * onTouchStart
  * onTransitionEnd
  * onVolumeChange
  * onWaiting
  * onWheel

The event handlers will get instances of `SyntheticEvent` with the following properties and methods:
* `String` type
* `EventTarget` target
* `Event` nativeEvent
* `void` stopPropagation()
* `Boolean` isPropagationStopped()
* `void` preventDefault()
* `Boolean` isDefaultPrevented()
* `void` persist()