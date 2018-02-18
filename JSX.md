Vidom supports JSX via [vidom-jsx](https://github.com/dfilatov/babel-plugin-vidom-jsx) babel plugin. Just install it and enable to your build process.

## Installation
```
npm i --save-dev babel-plugin-vidom-jsx
```
## Usage
### Babel
```
babel --plugins vidom-jsx script.js
```

### Browserify + babelify
```
browserify -t [ babelify --plugins vidom-jsx ] script.js
```

### Webpack + babel-loader
webpack.config.js:
```js
loaders: [
    { test : /\.jsx$/, loaders : ['babel?plugins=vidom-jsx'] }
]
```