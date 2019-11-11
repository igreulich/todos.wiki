## The Full Stack
### Build and dev
#### [Webpack](https://webpack.js.org/)
[Webpack](https://webpack.js.org/) is a tool that allows for the processing and bundling JavaScript files.

- [relevant config](https://github.com/igreulich/todos/blob/master/webpack.config.js)

> **NOTE**: I used [Lodash.flow](https://lodash.com/docs/4.17.15#flow) so that I could build each section of the configuration seperatly form the others, giving me control in an organized and predictable way.

##### Loaders
By default Webpack only knows how to load JavaScript files. If you want to use Babel to transpile your code, or if you want to include non-JavaScript files you will need a [loader](https://webpack.js.org/loaders/) to tell Webpack how to handle those situations.

Each loader runs on build and rebuild.

###### [Babel-loader](https://github.com/babel/babel-loader)
[Babel-loader](https://github.com/babel/babel-loader) handles the integration with Babel for transforming our JavaScript. More [here](#babel).

###### Eslint-loader
[Eslint-loader](https://github.com/webpack-contrib/eslint-loader) handles the integration with Eslint to enable lint checks. More [here](#eslint).

###### Style-loader
[Style-loader](https://github.com/webpack-contrib/style-loader) enables the importing of Css into our React (JavaScript) source.

###### Css-loader
[Css-loader](https://github.com/webpack-contrib/css-loader) tells Webpack how to handle `@import` and `url()` statements in our Less/Css files like we do with `import` in our JavaScript files.

In this [example](https://github.com/igreulich/todos/blob/master/src/styles/app.less) Webpack will resolve the `@import` statement using its own path resolver to find the file (it will look in `node_modules/`), rather than using relative paths (the default).

###### Less-loader
[Less-loader](https://github.com/webpack-contrib/less-loader) handles the intigration of Less for the compilation of Less files to Css.

###### File-loader
[File-loader](https://github.com/webpack-contrib/file-loader) allows for the including of fonts, images and many other file types.

##### Plugins
Plugins give us the ability to extend Webpack's capabilities, allowing us to use it as a complete build tool.

###### Terser-webpack-plugin
[Terser-webpack-plugin](https://webpack.js.org/plugins/terser-webpack-plugin/) is used for uglifying, and minifying the application.

###### Html-webpack-plugin
[Html-webpack-plugin](https://webpack.js.org/plugins/html-webpack-plugin/) is used to make the `index.html` file that is used to server the application/bundles. In dev  (on your local machines) the file is served from memory, in prod it is served from disk.

###### Mini-css-extract-plugin
[Mini-css-extract-plugin](https://webpack.js.org/plugins/mini-css-extract-plugin/) extracts any Css (Less) file that is imported into our JavaScript code to be pulled out into a seperate file. When combined with Html-webpack-plugin, all of the individual Css/Less files are concatenated into one.

###### Optimize-css-assets-webpack-plugin
[Optimize-css-assets-webpack-plugin](https://github.com/NMFR/optimize-css-assets-webpack-plugin) is used for uglifying and minimizing our Css.*

##### Webpack-dev-server
[Webpack-dev-server](https://webpack.js.org/configuration/dev-server/) is a tool that orchastrates Webpack to build and rebuild, our modules, and serves (and with Hot Module Reloading (HMR) enabled, reloads) them during development.

###### Hot Module Replacement (HMR)
[HMR](https://webpack.js.org/concepts/hot-module-replacement/) exchanges, adds, or removes modules while an application is running.

Because HMR is changing code in place (in memory), Webpack, Webpack-dev-server, Babel, and React all need to be configured so that you can take full advantage.

- [Webpack entry](https://github.com/igreulich/todos/blob/master/webpack.config.js#L29)
- [Webpack-dev-server](https://github.com/igreulich/todos/blob/master/webpack.config.js#L128)
- [Babel](https://github.com/igreulich/todos/blob/master/babel.config.js#L26)
- [React-dom](https://github.com/igreulich/todos/blob/master/webpack.config.js#L45)
- React
    - [here](https://github.com/igreulich/todos/blob/master/src/index.js#L18)
    - [here](https://github.com/igreulich/todos/blob/master/src/index.js#L29)
    - [here](https://github.com/igreulich/todos/blob/master/src/sections/App.jsx#L28)
- [Redux]()

#### Babel
[Babel](https://babeljs.io/) is a JavaScript compiler. It lets us add pollyfills to our bundle to make sure  the browser can handle EcmaScript 5 (ES5), or beyond.

We will add some features that are all Stage 3 proposals. ([Stage 3](https://tc39.es/process-document/) prosals have been through review, and assumed to bea ready for final inclusion in the language.)

- [class](https://github.com/tc39/proposal-class-fields) [properties](https://github.com/tc39/proposal-static-class-features) via [its plugin](https://babeljs.io/docs/en/babel-plugin-proposal-class-properties)
- [optional chaining](https://github.com/tc39/proposal-optional-chaining) via [its plugin](https://babeljs.io/docs/en/babel-plugin-proposal-optional-chaining)*
- [nullish coalescing](https://github.com/tc39/proposal-nullish-coalescing) via [its plugin](https://babeljs.io/docs/en/babel-plugin-proposal-nullish-coalescing-operator)*

[relevant config](https://github.com/igreulich/todos/blob/master/babel.config.js)

`class-properties` will have the biggest impact on the way we write code:

```js
// myComponent.jsx

// without class-properties
class MyComponent extends React.Component {
  constructor(props) {
    super(props);
    
    this.state = { counter: 0 };

    this.onIncrementClick = this.onIncrementClick.bind(this);
  }

  onIncrementClick() {
    this.setState(this.increment);
  }

  increment(state) {
    return { ...state, counter: state.counter + 1 };
  }

  render() {
    return <button onClick={this.onIncrementClick}>{this.state.counter}</button>;
  }
}

// with class-properties
class MyComponent extends React.Component {
  // you still have access to props, if needed: `state = { counter: this.props.counter };`
  state = { counter: 0 };
  
  onIncrementClick = () => {
    this.setState(this.increment);
  };

  // because you are not using `this.[anything]` this could also be
  // increment(state) {
  increment = (state) => {
    return { ...state, counter: state.counter + 1 };
  }

  render() {
    return <button onClick={this.onIncrementClick}>{this.state.counter}</button>;
  }
}
```
For more on `nullish-coalescing` and `optional-chaining` see the specs and Babel-plugins above.

#### Eslint
[Eslint](https://eslint.org/) is the library we use to enforce code style standards. I have set what I believe to be reasonable rules; based on [Airbnb's](https://github.com/airbnb/JavaScript) [linting](https://github.com/airbnb/JavaScript/tree/master/react) rules.

[relevant config](https://github.com/igreulich/todos/blob/master/.eslintrc.json)

#### Browserslist
[Browserslist]() is a library that enables other tools like Babel and Css-module pre-prossesors (i.e. Autoprefixer) to know what browser features to pollyfill.

[relevant config](https://github.com/igreulich/todos/blob/master/.browserslist)

### Prod
#### React
React is our ui library. More [here](React).

#### Redux
Redux is our state managemnt library. More [here](Redux).

##### Redux-starter-kit
Reduces redux boilerplate. I have left examples among the source, in the [`pure-redux`](https://github.com/igreulich/todos/tree/pure-redux) branch. The [filters reducer](https://github.com/igreulich/todos/blob/pure-redux/src/features/filters/filtersReducer.js) is the best example of the difference.

###### Redux-thunk
Becuase redux reducer functions are pure, we need a way to make asyncronous functions, like xhr (ajax) requests.

```js
// normal reducer function
toggleTodo(state, action) {
  return {
    ...state,
    todos: state.todos.map(t => (t.id === action.payload ? { ...t, done: !t.done } : t)),
  };
}

// a thunk, or asyncronous reducer function
const createTodo = payload => dispatch => {
  const req = { type: 'POST', body: payload };

  // This fakeFetch call returns a promise, but there are numerous libraries
  // that will make a network call and return a promise, fetch (web api spec
  // built into most modern browsers) http (built into node), and axios (installed
  // via npm) to name a few.
  fakeFetch(req).then(res => {
    // You still end up dispatching a pure function.
    dispatch(addTodo(res));
  });
};
```

###### Reselect
For computing derived state, meaning `redux` has less state to deal with. Selectors are also very efficient, in that they are not recomputed unless one of its arguments chnages.

##### React-redux
This is the connector library for `react` and `redux`. It enables the flow of state from `redux` to props of a react component, as well as facilitationg the passing of actions that `react` can use to update state in `redux`.

#### [React-router](https://reacttraining.com/react-router/web/guides/quick-start)
A collection of composable navagational components that you can use to compose your app structure.

```js
```

### Test

#### Jest

#### Enzyme

> \* **NOTE**: At the time of writing these libraries have not been included in the todo app configuration.
