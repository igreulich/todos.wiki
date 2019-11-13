## [Redux](https://redux.js.org/)
Application state manager. It is made up of a reducer function and a store. The reducer function returns state and the store, allows you to subscribe to changes to that state.

### [State](https://redux.js.org/introduction/core-concepts#core-concepts)
State is an JavaScript `object` describing your application state. It is read only, and can only be 'changed' by dispatching actions.

```js
// Example state from the Over-Engineered Todo List App for People That Don't Know React and Want to Learn Other Things Good Too.
{
  filters: {
    labels: '',
    showCompleted: true
  },
  todos: {
    todos: [
      {
        labels: [
          'todos'
        ],
        due: '2019-10-11',
        note: '',
        title: 'send out word the app is done',
        id: '392d9d0c-0c0e-4555-b2ac-5b6417fc70b0',
        done: true
      },
      {
        labels: [
          'heroku',
          'javascript',
          'task'
        ],
        due: '2019-11-06',
        note: 'please fill it in',
        title: 'Test the app',
        id: '0155915a-b9c3-476b-83dd-82c92444ea2b'
      }
    ]
  }
}
```

### [Reducer](https://redux.js.org/basics/reducers)
A reducer is a (pure) function, with `(state, action) => state` signature, that returns the current state. A pure function is a function that has no side effects. This makes the reducer very predictable, and makes testing very straight-forward.

```js
// filterReducer.js
const initialState = { labels: '', showCompleted: false };

function filtersReducer(state = initialState, action) {
  switch (action.type) {
    case actionTypes.SET_LABELS: {
      return { ...state, labels: action.payload };
    }
    case actionTypes.SET_SHOW_COMPLETED: {
      return { ...state, showCompleted: action.payload };
    }
    default: {
      return state;
    }
  }
}

// filterReducer.spec.js
import reducer from './filtersReducer';

describe('Filters Reducer', () => {
  describe('initialState', () => {
    test('should return the correct, default, state', () => {
      const action = { type: 'test/action' };

      expect(reducer(undefined, action)).toMatchSnapshot();
    });
  });

  describe('filters/setLabels', () => {
    test('should return the correct state', () => {
      const action = {
        payload: 'these are labels',
        type: 'filters/setLabels',
      };

      expect(reducer(undefined, action)).toMatchSnapshot();
    });
  });

  describe('filters/setShowCompleted', () => {
    test('should return the correct state', () => {
      const action = {
        payload: true,
        type: 'filters/setShowCompleted',
      };

      expect(reducer(undefined, action)).toMatchSnapshot();
    });
  });
});
```
> **NOTE**: Redux allows you to [compose](https://github.com/igreulich/todos/blob/master/src/reducers/index.js) your reducers, making it easier to organize your code.

### [Actions](https://redux.js.org/basics/actions)
An action is a JavaScript `object` that is emitted from a function (called an action creator) triggered elsewhere (React). Actions can be serialized logged or stored and replayed later.

The only requirement for an action is to be an `object` with a property `type`.

```js
{
	type: 'ACTION_NAME',
}
```
Though often there is some data to derive new state with.

```js
{
	type: 'ACTION_NAME',
	payload: data,
}
```
> **NOTE**: The property name `payload` is a convention, but not a requirement, as you can see in the official Redux [docs](https://redux.js.org/introduction/core-concepts).

#### [Action Creators](https://redux.js.org/basics/actions#action-creators)
An action creator is function that returns an action. Like the reducer, action creators are pure functions. [These](https://github.com/igreulich/todos/blob/pure-redux/src/features/filters/Filters.jsx#L11) [functions](https://github.com/igreulich/todos/blob/pure-redux/src/features/filters/Filters.jsx#L15) are [passed](https://github.com/igreulich/todos/blob/pure-redux/src/features/filters/Filters.jsx#L100) via a connector library like [React-redux](https://react-redux.js.org/) to your ui to be [triggered](https://github.com/igreulich/todos/blob/pure-redux/src/features/filters/Filters.jsx#L37) by an [event](https://github.com/igreulich/todos/blob/pure-redux/src/features/filters/Filters.jsx#L29) [handler](https://github.com/igreulich/todos/blob/pure-redux/src/features/filters/Filters.jsx#L76).

```js
function setLabels(payload) {
  return { 
    type: actionTypes.SET_LABELS,
    payload,
  };
}
```

### [Store](https://redux.js.org/basics/store)
A store holds the application state, allows access to that state via `getState()`, allows state to be updated via [`dispatch()`](https://redux.js.org/basics/store#dispatching-actions) and it also [registers/unregisters](https://redux.js.org/basics/store#dispatching-actions) listeners via `subscribe()`.

```js
let store = createStore(counter);
```

You *can* do all of this manually in your ui, but typically you will use a view library adapter like React-redux as prevously mentioned.
