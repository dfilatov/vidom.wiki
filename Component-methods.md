### setState
```
void setState(
    Object state
)
```
Updates the current state and schedules rerender (except case of call it inside `onInit` lifecycle method) of a component. The given state will be merged with the current state.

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