### setState
```
void setState(
    Object state
)
```
Sets the current state and schedules updating (except cases of calling it inside `onInit` and `onChange` lifecycle methods) of a component. The given state will be merged with the current state.

### isMounted
```
Boolean isMounted()
```
Returns whether a component is mounted to the DOM.

### update
```
void update()
```
Schedules update of a component.