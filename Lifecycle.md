# Lifecycle
A classical React component has several methods that run at certain points in its life. Collectively known as [lifecycle](https://reactjs.org/docs/state-and-lifecycle.html) methods, they are functions that happen at specific times.

More info can be found in the [docs](https://reactjs.org/docs/react-component.html). A neat diagram is [over here](http://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/).

## [Mounting](https://reactjs.org/docs/react-component.html#mounting)
Each of the following methods run from when the component is instantiated until just after it is mounted. They run in the listed order.

### `constructor()`
The [`constructor()`](https://reactjs.org/docs/react-component.html#constructor) for a React component is called before it is mounted. This is the place you initialize state, and/or bind `this` to any methods that need it. You should avoid introducing subscriptions or side-effects in the constructor. For those instances, use `componentDidMount`.
> **NOTE** Don't call `this.setState()` in your constructor, just set state `this.state = { counter: 0 }`.

### [getDerivedStateFromProps()](https://reactjs.org/docs/react-component.html#static-getderivedstatefromprops)
This is invoked right before calling the `render` method, both on the initial mount and on subsequent updates. This methods is for the rare cases that state depends on prop changes across time. In short, this method allows you to create state for the component based on its props, and will update state every time props change, unlike in the constructor.

### [render()](https://reactjs.org/docs/react-component.html#render)
`render` is the only method required in a classical component. The return value of a functional component servers the same purpose.

Generally speaking is a function that examines `this.state` and `this.props`, and returns one a few things.

- [React Elements](#elements)
- [Arrays and Fragments](https://reactjs.org/docs/fragments.html)
- [Portals](https://reactjs.org/docs/portals.html)
- String and numbers
- Boolean or null

Because the return of the `render` function is [JSX](#jsx), it looks like you are attaching action handlers (functions) to triggers, and passing props to children components. In reality those things are happening because of how [JSX](#jsx) works, not how rendering works.

```js
render() {
  return (<button
    onClick={this.clickHandler}
    label="Click Me!"
  />);
}
```
**NOTE**: `render` is run during mounting, and updateding as well. Also don't call `this.setState` in a render function, you will trigger an infinte loop.

### [componentDidMount()](https://reactjs.org/docs/react-component.html#componentdidmount)
- good place for subscription (web soockets, observables, etc)
- you **may** call `this.setState()` immediately, that will trigger an immediate rendering, but it will happen before the browser updates the screen (be careful!)

<hr />

## [Updating](https://reactjs.org/docs/react-component.html#updating)
Each of the following methods will be run 0 to n times.

### [getDerivedStateFromProps()](https://reactjs.org/docs/react-component.html#static-getderivedstatefromprops)
- allows you to set (update) state from newly recieved props

### [shouldComponentUpdate()](https://reactjs.org/docs/react-component.html#shouldcomponentupdate)
- conditionally allow this component to update at all
- has access to old state/props, and next state/props

### render()
- passes new props to children components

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

### [getSnapshotBeforeUpdate()](https://reactjs.org/docs/react-component.html#getsnapshotbeforeupdate)
- allows you to capture some info from the DOM before it changes (like scroll position)

### [componentDidUpdate()](https://reactjs.org/docs/react-component.html#componentdidupdate)
- allows you access to the DOM after it has been changed
- good place for network requests

<hr />

## [Unmounting](https://reactjs.org/docs/react-component.html#unmounting)
Each of the following methods will be run 0 or 1 time(s).

### [componentWillUnmount()](https://reactjs.org/docs/react-component.html#componentwillunmount)
- unsubscribe to your subscriptions

<hr />

## [Errror Handling](https://reactjs.org/docs/react-component.html#error-handling)
Each of the following will be run 0 to n times.

### [getDerivedStateFromError()](https://reactjs.org/docs/react-component.html#static-getderivedstatefromerror)

### [componentDidCatch()](https://reactjs.org/docs/react-component.html#componentdidcatch)
