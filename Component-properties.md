## Instance properties
### attrs
```
Object attrs
```
Represents the current attrs of the component's instance.

### children
```
Any children
```
Represents the current children of the component's instance.

### state
```
Object state
```
Represents the current state of the component's instance.

### context
```
Object context
```
Represents the current context of the component's instance.

## Static properties
### defaultAttrs
```
Object defaultAttrs
```
Represents the default attrs of the component. They should be specified during component's class declaration.
```js
class Button extends Component {
    ...
}

Button.defaultAttrs = {
    text : 'click me'
};
```