With vidom you can build isomorphic applications. You're able to render HTML markup on server and then reuse it on client using the same code.

### On server
```js
import { node, renderToString } from 'vidom';

const html = renderToString(node(MyApp));

// insert given html into <div id="my-app-root"></div>
```

### In browser
```js
import { node, mountToDom } from 'vidom';

mountToDom(document.getElementById('my-app-root'), node(MyApp));
```

#### Note
Be careful, Vidom uses naive approach that a passed virtual tree corresponds existing DOM tree.