### getState
```
Object getState()
```
Returns the current state.

### setState
```
void setState(
    Object state
)
```
Updates the current state and schedules rerender (except case of call it inside `onInit` lifecycle method) of a component. The given state will be merged with the current state.

### getPrevState
```
Object getPrevState()
```
Returns the previous state. It may be used within `shouldUpdate` lifecycle method to calculate difference with the current state.

### getAttrs
```
Object getAttrs()
```
Returns the current attributes.

### getChildren
```
Any getChildren()
```
Returns the current children.

### getContext
```
Object getContext()
```
Returns the current context.

### isMounted
```
Boolean isMounted()
```
Returns whether a component is mounted to the DOM.

### update
```
void update(
    [Function cb]
)
```
Schedules rerender of a component.