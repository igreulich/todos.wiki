## The Full Stack
This is the full stack that the front-end of The Ian Greulich Todo App for Developers Who Can't React Good and Want to Do Other Stuff Good Too uses. The aim for this app was to make use of as many of the libraries you are likely to encounter during the course of developing a typical front-end app that uses [React](https://reactjs.org/) and [Redux](https://redux.js.org/).

### Building
#### [Webpack](https://webpack.js.org/)
[Webpack](https://webpack.js.org/) is a tool that allows for the processing and bundling JavaScript files.

[relevant config](https://github.com/igreulich/todos/blob/master/webpack.config.js)

> **NOTE**: I used [Lodash.flow](https://lodash.com/docs/4.17.15#flow) so that I could build each section of the configuration seperatly form the others, giving me control in an organized and predictable way.

##### [Loaders](https://webpack.js.org/loaders/)
By default Webpack only knows how to load JavaScript files. If you want to use Babel to transpile your code, or if you want to include non-JavaScript files you will need a loader to tell Webpack how to handle those situations.

Each loader runs on build and rebuild.

###### [Babel-loader](https://github.com/babel/babel-loader)
Handles the integration with Babel for transforming our JavaScript. More [here](#babel).

###### [Eslint-loader](https://github.com/webpack-contrib/eslint-loader)
Handles the integration with Eslint to enable lint checks. More [here](#eslint).

###### [Style-loader](https://github.com/webpack-contrib/style-loader)
Enables the importing of Css into our React (JavaScript) source.

###### [Css-loader](https://github.com/webpack-contrib/css-loader)
Tells Webpack how to handle `@import` and `url()` statements in our Less/Css files like we do with `import` in our JavaScript files.

In this [example](https://github.com/igreulich/todos/blob/master/src/styles/app.less) Webpack will resolve the `@import` statement using its own path resolver to find the file (it will look in `node_modules/`), rather than using relative paths (the default).

###### [Less-loader](https://github.com/webpack-contrib/less-loader)
Handles the intigration of Less for the compilation of Less files to Css.

###### [File-loader](https://github.com/webpack-contrib/file-loader)
Allows for the including of fonts, images and many other file types.

##### Plugins
Plugins give us the ability to extend Webpack's capabilities, allowing us to use it as a complete build tool.

###### [Terser-webpack-plugin](https://webpack.js.org/plugins/terser-webpack-plugin/)
Used for uglifying, and minifying the application.

###### [Html-webpack-plugin](https://webpack.js.org/plugins/html-webpack-plugin/)
Makes the `index.html` file that is used to serve the application/bundles. In dev  (on your local machines) the file is served from memory, in prod it is served from disk.

###### [Mini-css-extract-plugin](https://webpack.js.org/plugins/mini-css-extract-plugin/)
Extracts any Css (Less) file that is imported into our JavaScript code to be pulled out into a seperate file. When combined with Html-webpack-plugin, all of the individual Css/Less files are concatenated into one.

###### [Optimize-css-assets-webpack-plugin](https://github.com/NMFR/optimize-css-assets-webpack-plugin)
Used for uglifying and minimizing our Css.

##### [Webpack-dev-server](https://webpack.js.org/configuration/dev-server/)
The tool that orchastrates Webpack to build and rebuild, our modules, and serves (and with Hot Module Reloading (HMR) enabled, reloads) them during development.

###### [Hot Module Replacement HMR](https://webpack.js.org/concepts/hot-module-replacement/)
Exchanges, adds, or removes modules while an application is running.

Because HMR is changing code in place (in memory), Webpack, Webpack-dev-server, Babel, and [React](https://github.com/gaearon/react-hot-loader) all need to be configured so that you can take full advantage.

- [Webpack entry](https://github.com/igreulich/todos/blob/master/webpack.config.js#L30)
- [Webpack-dev-server](https://github.com/igreulich/todos/blob/master/webpack.config.js#L140)
- [Babel](https://github.com/igreulich/todos/blob/master/babel.config.js#L26)
- [React-dom](https://github.com/igreulich/todos/blob/master/webpack.config.js#L46)
- [React](https://github.com/igreulich/todos/blob/master/src/sections/App.jsx#L28)
- [Redux](https://github.com/igreulich/todos/blob/master/src/store/index.js#L10)

#### [Babel](https://babeljs.io/)
A JavaScript compiler. It lets us write cutting edge JavaScript to run on most modern browsers. It also pollyfills to our bundle to make sure older browsers can handle our EcmaScript 5 (ES5), and beyond (ES+).

We will add some features that are all Stage 3 proposals. ([Stage 3](https://tc39.es/process-document/) prosals have been through review, and assumed to bea ready for final inclusion in the language.)

- [class](https://github.com/tc39/proposal-class-fields) [properties](https://github.com/tc39/proposal-static-class-features) via [its plugin](https://babeljs.io/docs/en/babel-plugin-proposal-class-properties)
- [optional chaining](https://github.com/tc39/proposal-optional-chaining) via [its plugin](https://babeljs.io/docs/en/babel-plugin-proposal-optional-chaining)
- [nullish coalescing](https://github.com/tc39/proposal-nullish-coalescing) via [its plugin](https://babeljs.io/docs/en/babel-plugin-proposal-nullish-coalescing-operator)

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

#### [Eslint](https://eslint.org/)
The library we use to enforce code style standards.

I have set what I believe to be reasonable rules; based on [Airbnb's](https://github.com/airbnb/JavaScript) [linting](https://github.com/airbnb/JavaScript/tree/master/react) rules.

[relevant config](https://github.com/igreulich/todos/blob/master/.eslintrc.json)

#### [Browserslist](https://github.com/browserslist/browserslist)
A library that enables other tools like Babel and Css-module pre-prossesors (i.e. Autoprefixer) to know what browser features to pollyfill.

[relevant config](https://github.com/igreulich/todos/blob/master/.browserslist)

### Writing
#### [React](https://reactjs.org/)
React is our ui library. More [here](React).

#### [Redux](https://redux.js.org/)
Redux is our state managemnt library. More [here](Redux).

##### [Redux-starter-kit](https://redux-starter-kit.js.org/)
Reduces redux boilerplate. I have left examples among the source, in the [`pure-redux`](https://github.com/igreulich/todos/tree/pure-redux) branch. The [filters reducer](https://github.com/igreulich/todos/blob/pure-redux/src/features/filters/filtersReducer.js) is the best example of the difference.

###### [Redux-thunk](https://github.com/reduxjs/redux-thunk)
Becuase Redux reducer functions are pure (no side-effects), we need a way to make asyncronous function calls, like xhr (ajax) requests.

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

###### [Reselect](https://github.com/reduxjs/reselect)
For computing derived state ([selectors](https://github.com/igreulich/todos/blob/master/src/features/todos/todosSelectors.js)), and memoizing it, so that Redux has less state to [manage](https://github.com/igreulich/todos/blob/master/src/features/todos/TodoList.jsx#L11). Selectors are very efficient, in that they are not recomputed unless one of its arguments chnages.

##### [React-redux](https://react-redux.js.org/)
This is the connector library for React and Redux. It enables the flow of state from Redux to props of a React [component](https://github.com/igreulich/todos/blob/master/src/features/todos/TodoList.jsx#L59), as well as facilitationg the passing of actions that React can use to update state in Redux.

#### [React-router](https://reacttraining.com/react-router/web/guides/quick-start)
A collection of composable navagational components that you can use to compose your app structure. We use React-router through its DOM binding library, [react-router-dom](https://github.com/ReactTraining/react-router/tree/master/packages/react-router-dom)

We are using `<Router />`, `<Route />`, `<Link />`, and `<Switch />` components to enable/control navagation throughout the application.

##### [`<Router />`](https://reacttraining.com/react-router/web/api/BrowserRouter)
A `<Router />` uses the HTML5 history to keep the UI in sync with the URL. It is also the [base](https://github.com/igreulich/todos/blob/master/src/sections/App.jsx#L16) of your navagation system. Meaning that it must wrap, be a parent component to, the `<Route />`, `<Link />`, `<Switch />` components.

##### [`<Route />`](https://reacttraining.com/react-router/web/api/Route)
A `<Route />` is the component in [charge](https://github.com/igreulich/todos/blob/master/src/sections/Body.jsx#L14) of rendering something when its `path` matches the current url.

##### [`<Link />`](https://reacttraining.com/react-router/web/api/Link)
A `<Link />` provides the [triggers](https://github.com/igreulich/todos/blob/master/src/sections/header/Header.jsx#L22) for navagation.

##### [`<Switch />`](https://reacttraining.com/react-router/web/api/Switch)
Renders the first child `<Route />` that matches the location from the url.

### Testing
#### [Jest](https://jestjs.io/) and [Enzyme](https://airbnb.io/enzyme/)
A JavaScript testing framework focused on simplicity. Our unit tests will be powered by Jest and snapshot testing, but we will need the tools Enzyme brings to test React code specifically.

Underneath it all Jest is Jasmine. It has a very familiar syntax.

```js
import { selectVisibleTodos } from './todosSelectors';

describe('todosSelectors', () => {
  describe('selectVisibleTodos', () => {
    test('should return only the uncompleted todos', () => {
      const state = {
        todos: {
          todos: [
            { title: 'flerm' },
            { title: 'yeet', done: true },
          ],
        },
        filters: {
          showCompleted: false,
          labels: '',
        },
      };
      const expectedTodos = [
        { title: 'flerm' },
      ];

      expect(selectVisibleTodos(state)).toEqual(expectedTodos);
    });
  });
});
```
Enzyme provides helpers for testing React components. In this example we are also making use of a Jest feature called snapshot testing.

```js
import React from 'react';
import { shallow } from 'enzyme';
import toJson from 'enzyme-to-json';
import configureStore from 'redux-mock-store';

import TodoList from './TodoList';

const mockStore = configureStore();
const initialState = { todos: { todos: [] }, filters: '' };
const store = mockStore(initialState);

describe('<TodosList />', () => {
  describe('render()', () => {
    test('renders the compnent', () => {
      const wrapper = shallow(<TodoList store={store} />);

      expect(toJson(wrapper)).toMatchSnapshot();
    });
  });
});
```
Snapshot testing allows us to keep a [snapshot](https://github.com/igreulich/todos/blob/master/src/features/todos/__snapshots__/TodoList.spec.js.snap), or a string representation of the DOM that a component renders, and compare a new render to what we expect.

With snapshot testing, if a test fails, that means there is a difference between the render and the snapshot. If you made a change, and this is expected, you simply update your snapshots. If you made a change, and this ISN'T expected, you know you found a bug.
