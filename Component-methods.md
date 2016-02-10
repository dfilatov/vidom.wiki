### update
```
void update(
    [Function cb],
    [Object cbCtx]
)
```
Schedules rerender of a component.

### isMounted
```
Boolean isMounted()
```
Returns whether a component is mounted to the DOM.

### setDomRef
```
VNode setDomRef(
    String ref,
    VNode node
)
```
Sets a named reference to the given DOM element.

### getDomRef
```
Node getDomRef(
    String ref
)
```
Returns the DOM element by the given reference.

### getAttrs
```
Object getAttrs()
```
Returns the current attributes.

### getContext
```
Object getContext()
```
Returns the current context.