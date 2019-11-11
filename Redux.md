## Redux
Application state manager made up of a reducer function and a store. The reducer function returns state and the store, stores it.

### Reducer
A reducer is pure function with `(state, action) => state` signature.

```js
// counterReducer.js
export default function counter(state = 0,  action) {
	switch (action.type) {
		case 'INCREMENT' : {
			return state + 1;
		}
		case 'DECREMENT': {
			return state - 1;
		}
		default: {
			return state;
		}
	}
}
```
**NOTE**: Redux allows you to compose your reducers, making it easier to organize your code.

#### State
State is read only. The only way to 'change' it is through actions.

#### Actions
An action is a JavaScript `object` that is emitted from a function triggered elsewhere (React). Actions can be serialized logged or stored and replayed later.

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

### Store
A variable that resolves the reducer function, and holds the state `object`.

```js
let store = createStore(counter)
```

You can `subscribe()` to update the ui to state changes, but typically you will use a view library adapter, (React-Redux)