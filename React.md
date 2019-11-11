## React
A JavaScript library for building user interfaces.

### Components
Components make it possible to compose your ui.

The most basic component is a function that returns some jsx to render

```js
const Button = () => <button>Click Me!</button>;
```
Components can have their own state and props, and will be rerendered if either changes.

#### Component Lifecycle
Any React component, be it classical or functional, has several methods that run at certain points in its life. Collectively known as lifecycle methods, they are functions that happen at predictable intervals.

More info can be found in [the docs](https://reactjs.org/docs/react-component.html). A neat diagram is [over here](http://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/).

##### Mounting
Each of the following methods run 1 time.

###### constructor()
- set initial state in a classical component
- bind `this` to any functions that need it in a classical component

###### getDerivedStateFromProps()
- allows you to set state of the component based on its props

###### render()
- attaches action handlers (functions) to triggers
- passes props to children components

```js
render() {
    return (<button
        onClick={this.clickHandler}
        label="Click Me!"
    />);
}
```
**NOTE**: Don't call `this.setState` in a render function, you will trigger an infinte loop.

###### componentDidMount()
- good place for subscription (web soockets, observables, etc)
- you **may** call `this.setState()` immediately, that will trigger an immediate rendering, but it will happen before the browser updates the screen (be careful!)

<hr />
##### Updating
Each of the following methods will be run 0 to n times.

###### getDerivedStateFromProps()
- allows you to set (update) state from newly recieved props

###### shouldComponentUpdate()
- conditionally allow this component to update at all
- has access to old state/props, and next state/props

###### render()
- passes new props to childern components

```js
calculateThing() {
  // do stuff
  return value;
}

render() {
    return (<button
        onClick={this.clickHandler}
        label="Click Me!"
        someProp={this.calculateThing}
    />);
}
```

###### getSnapshotBeforeUpdate()
- allows you to capture some info from the DOM before it changes (like scroll position)

###### componentDidUpdate()
- allows you access to the DOM after it has been changed
- good place for network requests

<hr />
##### Unmounting
Each of the following methods will be run 0 or 1 time(s).

###### componentWillUnmount()
- unsubscribe to your subscriptions

<hr />
##### Errror Handling
Each of the following will be run 0 to n times.

###### getDerivedStateFromError()

###### componentDidCatch()

<hr />
#### Component Builtin Functions
These are functions that are avaliable INSIDE every component.

###### setState()
- enques changes to the component state
- `this.setState(updater[, callback])`
    - `updater` is either a `function` or an `object`
        - `(state, props) => stateChange`
        - `{quantity: 2}`
    - `callback` has access to new state
        - generally this logic should be triggered from `componentDidUpdate()` 

###### forceUpdate()
- force trigger an update for your component
- should almost never need to do this

#### Component Class Properties
###### defaultProps
- used to set default props for a component

```js
// Button.js
class Button extends React.Component {
  // code
}

Button.defaultProps = {
  color: 'blue',
};

// OtherComponent.js
render() {
  return <Button /> // props.color is 'blue'
}
```

###### displayName
- set a name for the component
- only used in debugging

#### Component Instance Properties
###### state
- data specific to this component that may change over time
- should be a JavaScript `object`
- never mutate `this.state` directly, allways call `this.setState()`

###### props
- contains the props that were defined by the caller of this component
	
