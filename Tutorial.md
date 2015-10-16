Let's create a simple application which represents a sorted list of users with ability to add and remove users from it.

First of all we need to figure out how to decompose our application to the components. We'll use the following structure:
```
App
|-- UserList
|   `-- UserListItem
`-- NewUser
```

Then let's import required methods from vidom module.
```js
import { node, Component, mountToDom } from 'vidom';
```

### App
Our top component `App` is a stateful component which will be responsible for the maintenance of the state of our application: a list of users represented by a regular array. In turn each user is a plain object with `id` and `login` fields.
We'll support two operations: adding a new user and removing existing one.

```js
class App extends Component {
    // onInit() hook is the best place to store initial state. Let's use `this._users` for the list of users.
    onInit() {
        this._users = [];
    }

    // onRender() hook is called when the component needs to be rendered. 
    onRender() {
        return node('div')
            .attrs({ className : 'app' })
            .children([
                node(NewUser)
                    .key('new-user')
                    .attrs({ onAdd : login => this.onAddUser(login) }),
                node(UserList)
                    .key('user-list')
                    .attrs({ list : this._users, onRemove : id => this.onRemoveUser(id) })
            ]);
    }

    onAddUser(login) {
        // Just adding a new user to the array and resorting it.
        this._users.push({ id : generateId(), login });
        this._users.sort((a, b) => a.login > b.login);

        // We should call update to reflect state changes to the rendering
        this.update();
    }

    onRemoveUser(id) {
        // Just removing a user from the array using "id".
        this._users = this._users.filter(item => item.id !== id);

        // And reflecting changes
        this.update();
    }
}
```
In `onAddUser` we're using `generateId()` function so let's define it:
```js
let counter = 0;
function generateId() {
    return counter++;
}
```

### UserList
The next component `UserList` is very simple, it just renders wrapping `<ul>` and creates corresponding nodes for each user.
```js
class UserList extends Component {
    onRender({ list, onRemove }) {
        return node('ul').children(list.map(user => {
            return node(UserListItem)
                .key(user.id)
                .attrs({ user, onRemove });
        }));
    }
}
```

### UserListItem
`UserListItem` renders user's login and button to remove user from the list by click.
```js
class UserListItem extends Component {
    onRender({ user : { id, login }, onRemove }) {
        return node('li').children([
            node('span')
                .key('login')
                .children(login),
            node('button')
                .key('remove')
                .attrs({ onClick : e => onRemove(id) })
                .children('remove')
        ]);
    }
}
```

### NewUser
```js
class NewUser extends Component {
    onInit() {
        this._login = '';
    }

    onRender() {
        return node('input').attrs({
            type : 'login',
            placeholder : 'enter new login',
            value : this._login,
            onChange : e => this.onChange(e),
            onKeyUp : e => this.onKeyUp(e)
        });
    }

    onChange(e) {
        this._login = e.target.value;
        this.update();
    }

    onKeyUp(e) {
        if(e.nativeEvent.keyCode === 13) {
            const value = e.target.value.trim();
            if(value) {
                this._login = '';
                this.getAttrs().onAdd(value);
            }
        }

        this.update();
    }
}
```

And the final touch — mounting our application to the DOM:
```js
mountToDom(document.getElementById('app-root'), node(App));
```

## Further improvements
The state management in such stateful components as `App` and `NewUser` can be improved using approach described in [[FAQ#how-to-deal-with-the-component-state]]. Here is refactored code:
```js
class App extends StatefulComponent {
    getInitialState() {
        return { users : [] };
    }

    onRender() {
        return node('div')
            .attrs({ className : 'app' })
            .children([
                node(NewUser)
                    .key('new-user')
                    .attrs({ onAdd : login => this.onAddUser(login) }),
                node(UserList)
                    .key('user-list')
                    .attrs({ list : this.getState().users, onRemove : id => this.onRemoveUser(id) })
            ]);
    }

    onAddUser(login) {
        this.setState({
            users : this.getState().users
                .concat({ id : generateId(), login })
                .sort((a, b) => a.login > b.login)
        });
    }

    onRemoveUser(id) {
        this.setState({
            users : this.getState().users.filter(item => item.id !== id)
        });
    }
}
```

```js
class NewUser extends StatefulComponent {
    getInitialState() {
        return { login : '' };
    }

    onRender() {
        return node('input').attrs({
            type : 'login',
            placeholder : 'enter new login',
            value : this.getState().login,
            onChange : e => this.onChange(e),
            onKeyUp : e => this.onKeyUp(e)
        });
    }

    onChange(e) {
        this.setState({ login : value });
    }

    onKeyUp(e) {
        if(e.nativeEvent.keyCode === 13) {
            const value = e.target.value.trim();
            if(value) {
                this.setState({ login : '' });
                this.getAttrs().onAdd(value);
            }
        }
    }
}
```