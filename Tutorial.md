Let's create a simple application which represents a sorted list of users with ability to add and remove users from it.

First of all, we need to import required methods from vidom module.
```js
import { createNode, createComponent, mountToDom } from 'vidom';
```
Then figure out how to decompose our application to components:
  * App
  * NewItem
  * UserList
  * UserListItem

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