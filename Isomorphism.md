With vidom you can build isomorphic applications. You're able to render HTML markup on server and then reuse it on client using the same code.

### On server
```js
import { renderToString } from 'vidom';

const html = renderToString(<MyApp/>);

// insert given html into <div id="my-app-root"></div>
```

### In browser
```js
import { mount } from 'vidom';

mount(document.getElementById('my-app-root'), <MyApp/>);
```

#### Note
Be careful, Vidom uses naive approach that a passed virtual tree corresponds to existing DOM tree.