Let's create a simple application which represents a sorted list of users with ability to add and remove users from it.

First of all, we need to import required methods from vidom module.
```js
import { createNode, Component, mountToDom } from 'vidom';
```
Then figure out how to decompose our application to the components. We will use following structure:
```
App
|-- UserList
|   `-- User
`-- NewUser
```

Our top component `App` will be responsible for keeping state of our application: a list of users represented by a regular array. In turn each user is a plain object with `id` and `login` fields.

```js
class App extends Component {
    // onInit() hook is a best place to store initial state. Let's use `this._users` for the list of users.
    onInit() {
        this._users = [];
    }

    // onRender() hook is called when the component needs to be rendered. 
    onRender() {
        return createNode('div')
            .attrs({ className : 'app' })
            .children([
                createNode(NewUser)
                    .key('new-user')
                    .attrs({ onAdd : login => this.onAddUser(login) }),
                createNode(UserList)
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
In `onAddUser` we are using `generateId()` function so let's define it:
```js
let counter = 0;
function generateId() {
    return counter++;
}
```

Full source of example:
```js
import { createNode, createComponent, mountToDom } from 'vidom';

let counter = 0;
function generateId() {
    return counter++;
}

const App = createComponent({
    onInit() {
        this._users = [];
    },

    onRender() {
        return createNode('div')
            .attrs({ className : 'app' })
            .children([
                createNode(NewItem)
                    .key('new-user')
                    .attrs({ onAdd : login => this.onAddUser(login) }),
                createNode(UserList)
                    .key('user-list')
                    .attrs({ list : this._users, onRemove : id => this.onRemoveUser(id) })
            ]);
    },

    onAddUser(login) {
        this._users.push({ id : generateId(), login });
        this._users.sort((a, b) => a.login > b.login);

        this.update();
    },

    onRemoveUser(id) {
        this._users = this._users.filter(item => item.id !== id);
        this.update();
    }
});

const UserList = createComponent({
    onRender({ list, onRemove }) {
        return createNode('ul').children(list.map(user => {
            return createNode(UserListItem)
                .key(user.id)
                .attrs({ user, onRemove })
        }));
    }
});

const UserListItem = createComponent({
    onRender({ user : { id, login }, onRemove }) {
        return createNode('li').children([
            createNode('span')
                .key('login')
                .children(login),
            createNode('button')
                .key('remove')
                .attrs({ onClick : e => onRemove(id) })
                .children('remove')
        ]);
    }
});

const NewItem = createComponent({
    onInit() {
        this._login = '';
    },

    onRender() {
        return createNode('input').attrs({
            type : 'login',
            placeholder : 'enter new user',
            value : this._login,
            onKeyUp : e => this.onKeyUp(e)
        });
    },

    onKeyUp(e) {
        let value = e.target.value;

        if(e.nativeEvent.keyCode === 13) {
            value = value.trim();
            if(value) {
                this._login = '';
                this.getAttrs().onAdd(value);
            }
        }
        else {
            this._login = value;
        }

        this.update();
    }
});

mountToDom(document.getElementById('app-root'), createNode(App));
```