### onInit()
The callback which will be invoked after a component is created. It's a good place to create initial state for stateful components.

### onRender(`attrs`, `children`)
The callback which will be invoked when a component should be rendered.
* @param {Object} `attrs` the attributes passed to the corresponding virtual node
* @param {Array} `children` the children passed to the corresponding virtual node 

### onMount(`attrs`)
The callback which will be invoked when a component is mounted to the DOM.
* @param {Object} `attrs` the attributes passed to the corresponding virtual node

### onAttrsReceive(`newAttrs`, `prevAttrs`)
The callback which will be invoked when a component is received new attributes.
* @param {Object} `newAttrs`
* @param {Object} `prevAttrs`

### onUpdate()
The callback which will be invoked after a component has updated its DOM.

### onUnmount()
The callback which will be invoked before a component is unmounted from the DOM.
