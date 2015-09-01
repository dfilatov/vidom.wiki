Vidom supports JSX via [babel-plugin-vidom-jsx](https://github.com/dfilatov/babel-plugin-vidom-jsx). Just install it and enable to your build process.

## Installation
```
npm i --save-dev babel-plugin-vidom-jsx
```
## Usage
### Babel
```
babel --plugins babel-plugin-vidom-jsx script.js
```

### Browserify + babelify
```
browserify -t [ babelify --plugins babel-plugin-vidom-jsx ] script.js
```

### Webpack + babel-loader
webpack.config.js:
```js
loaders: [
    { test : /\.js$/, loaders : ['babel?plugins=babel-plugin-vidom-jsx'] }
]
```