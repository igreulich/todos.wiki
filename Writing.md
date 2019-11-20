# Writing
## React
[React](React) is our ui library.

## Redux
[Redux](Redux) is our state managemnt library.

> **NOTE**: The rest of the sections and sub-sections are written assuming you have looked at the React and Redux sections already.

### Redux-starter-kit
[Redux-starter-kit](https://redux-starter-kit.js.org/) is a collection of helper functions and libraries aimed at reducing the redux boilerplate you have to write. I have left examples among the source, in the [`pure-redux`](https://github.com/igreulich/todos/tree/pure-redux) branch. It is easist to the difference in the [filters reducer](https://github.com/igreulich/todos/blob/pure-redux/src/features/filters/filtersReducer.js), but the more actions (and action types, if you break them out into a seperate file) you have, the bigger the savings will be.

#### Redux-thunk
Becuase Redux reducer functions are pure (no side-effects), we need a way to make asyncronous function calls, like xhr (ajax) requests. [Redux-thunk](https://github.com/reduxjs/redux-thunk) is a Redux [middleware](https://redux.js.org/advanced/middleware)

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

#### Reselect
[Reselect](https://github.com/reduxjs/reselect) is for computing derived state ([selectors](https://github.com/igreulich/todos/blob/master/src/features/todos/todosSelectors.js)), and memoizing it, so that Redux has less state to [manage](https://github.com/igreulich/todos/blob/master/src/features/todos/TodoList.jsx#L11). Selectors are very efficient, in that they are not recomputed unless one of its arguments changes. This can help reduce unneeded rerenders of your ui.

### React-redux
[React-redux](https://react-redux.js.org/) is the connector library for React and Redux. It enables the flow of state from Redux to props of a React [component](https://github.com/igreulich/todos/blob/master/src/features/todos/TodoList.jsx#L59), as well as facilitationg the passing of actions that React can use to update state in Redux.

## React-router
[React-router](https://reacttraining.com/react-router/web/guides/quick-start) is a collection of composable navagational components that you can use to compose your app structure. We use React-router through its DOM binding library, [react-router-dom](https://github.com/ReactTraining/react-router/tree/master/packages/react-router-dom).

We are using `<Router />`, `<Route />`, `<Link />`, and `<Switch />` components to enable/control navagation throughout the application.

### `<Router />`
A [`<Router />`](https://reacttraining.com/react-router/web/api/BrowserRouter) uses the HTML5 history to keep the UI in sync with the URL. It is also the [base](https://github.com/igreulich/todos/blob/master/src/sections/App.jsx#L16) of your navagation system. Meaning that it must wrap, be a parent component to, the `<Route />`, `<Link />`, and `<Switch />` components.

### `<Route />`
A [`<Route />`](https://reacttraining.com/react-router/web/api/Route) is the component [in charge](https://github.com/igreulich/todos/blob/master/src/sections/Body.jsx#L14) of rendering something when its `path` matches the current url.

### `<Link />`
A [`<Link />`](https://reacttraining.com/react-router/web/api/Link) provides the [triggers](https://github.com/igreulich/todos/blob/master/src/sections/header/Header.jsx#L22) for navagation.

### `<Switch />`
A [`<Switch />`](https://reacttraining.com/react-router/web/api/Switch) renders the first child `<Route />` that matches the location from the url.
