# Lifecycle
A classical React component has several methods that run at certain points in its life. Collectively known as [lifecycle](https://reactjs.org/docs/state-and-lifecycle.html) methods, they are functions that happen at specific times.

More info can be found in the [docs](https://reactjs.org/docs/react-component.html). A neat diagram is [over here](http://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/).

## Mounting
Each of the following methods run during the [mounting](https://reactjs.org/docs/react-component.html#mounting) phase, from when the component is instantiated until just after it is mounted to the DOM. They run in the listed order.

### `constructor(props)`
The [`constructor()`](https://reactjs.org/docs/react-component.html#constructor) for a React component is called before it is mounted. This is the place you initialize state, and/or bind `this` to any methods that need it. You should avoid introducing subscriptions or side-effects in the constructor. For those instances, use `componentDidMount`.

```js
constructor(props) {
    super(props);

    this.state = { counter: 0 };
    this.handleClick = this.handleClick.bind(this);
}
```
> **NOTE** Don't call `this.setState()` in your constructor, just set state `this.state = { counter: 0 }`.

### `getDerivedStateFromProps(props, state)`
[`getDerivedStateFromProps()`](https://reactjs.org/docs/react-component.html#static-getderivedstatefromprops) is invoked right before calling the `render` method, both on the initial mount and on subsequent updates.

This method is for the rare cases that state depends on prop changes across time. In short, this method allows you to create state for the component based on its props, and will update state every time props change, unlike in the constructor.

```js
getDerivedStateFromProps(props, state) {
    return { ...state, counter: props.start };
}
```

### `render()`
[`render`](https://reactjs.org/docs/react-component.html#render) is the only method required in a classical component. (The return value of a functional component servers the same purpose.)

It is a function that examines `this.state` and `this.props`, and returns one of a few things.

- [React Elements](Elements)
- [Arrays and Fragments](https://reactjs.org/docs/fragments.html)
- [Portals](https://reactjs.org/docs/portals.html)
- String and numbers
- Boolean or null

Because the return of the `render` function is [JSX](JSX), You are also attaching action handlers (functions) to triggers, and passing props to children components.

```js
render() {
  return (<button
    onClick={this.clickHandler}
    label="Click Me!"
  />);
}
```
> **NOTE**: `render` is run during mounting, and updating as well. Also don't call `this.setState` in a render function, you will trigger an infinte loop.

### `componentDidMount()`
[`componentDidMount()`](https://reactjs.org/docs/react-component.html#componentdidmount) runs right after the component is mounted. It is a good place for any subscriptions (web soockets, observables, etc) you need to make.

> You **may** call `this.setState()` immediately, that will trigger an immediate rendering, but it will happen before the browser updates the screen (be careful!).

## Updating
Each of the following methods run during the [updating](https://reactjs.org/docs/react-component.html#updating) phase, after a compnent recieve new props, or something has triggered a state change. They run in the listed order.

### `getDerivedStateFromProps(props, state)`
[`getDerivedStateFromProps()`](https://reactjs.org/docs/react-component.html#static-getderivedstatefromprops) is invoked right before calling the `render` method, both on the initial mount and on subsequent updates.

This method is for the rare cases that state depends on prop changes across time. In short, this method allows you to create state for the component based on its props, and will update state every time props change, unlike in the constructor.

```js
getDerivedStateFromProps(props, state) {
    return { ...state, counter: props.start };
}
```

### `shouldComponentUpdate(nextProps, nextState)`
[`shouldComponentUpdate()`](https://reactjs.org/docs/react-component.html#shouldcomponentupdate) is invoked before rendering when new props or state are being received. This method is not called for the initial render or when forceUpdate() is used.

It returns a boolean which React uses to determine if the component should rerender. Defaults to true.

### render()
[`render`](https://reactjs.org/docs/react-component.html#render) is the only method required in a classical component. (The return value of a functional component servers the same purpose.)

It is a function that examines `this.state` and `this.props`, and returns one of a few things.

- [React Elements](Elements)
- [Arrays and Fragments](https://reactjs.org/docs/fragments.html)
- [Portals](https://reactjs.org/docs/portals.html)
- String and numbers
- Boolean or null

Because the return of the `render` function is [JSX](JSX), You are also attaching action handlers (functions) to triggers, and passing props to children components.

```js
render() {
  return (<button
    onClick={this.clickHandler}
    label="Click Me!"
  />);
}
```

### `getSnapshotBeforeUpdate()`
[`getSnapshotBeforeUpdate()`](https://reactjs.org/docs/react-component.html#getsnapshotbeforeupdate) allows you to capture some info from the DOM before it changes (like scroll position).

### `componentDidUpdate(prevProps, prevState, snapshot)`
[`componentDidUpdate()`](https://reactjs.org/docs/react-component.html#componentdidupdate) is called immediately after updating occurs, It is not called for the initial render.

This method allows you the opportunity to operate on the DOM when the component has been updated. This is also a good place for network requests, assuming you compare old porps to new, since a call might not be needed/

```js
componentDidUpdate(prevProps) {
  // Only make the call for new userID's.
  if (this.props.userID !== prevProps.userID) {
    this.fetchData(this.props.userID);
  }
}
```

## Unmounting
The following method is called when the component is [unmounted](https://reactjs.org/docs/react-component.html#unmounting), or being removed from the DOM.

### `componentWillUnmount()`
[`componentWillUnmount()`](https://reactjs.org/docs/react-component.html#componentwillunmount) is invoked immediately before a component is unmounted and destroyed.

You should unsubscribe to your subscriptions, and/or perform any other necessary cleanup.

> **NOTE**: You should not call `this.setState()` in this method, because the component will never be rerendered. Once an *instance* of a component is unmounted, it is never mounted again.

## Error Handling
[Error Handling](https://reactjs.org/docs/react-component.html#error-handling)
Each of the following will be run 0 to n times.

### `getDerivedStateFromError(error)`
[`getDerivedStateFromError()`](https://reactjs.org/docs/react-component.html#static-getderivedstatefromerror) is invoked after an error has been thrown by a descendant component. It receives the error that was thrown as a parameter and should return a value to update state.

In short, it lets you update the UI in response to an error.

```js
class ErrorBoundary extends React.Component {
  state = { hasError: false };

  static getDerivedStateFromError(error) {
    // Update state so the next render will show the fallback UI.
    return { hasError: true };
  }

  render() {
    if (this.state.hasError) {
      return <h1>Something went wrong.</h1>;
    }

    return this.props.children; 
  }
}
```

### `componentDidCatch(error, info)`
[`componentDidCatch()`](https://reactjs.org/docs/react-component.html#componentdidcatch) is invoked after an error has been thrown by a descendant component. It receives two parameters:

- `error` - The error that was thrown
- `info` - An object with a `componentStack` property conatining info about the component that threw the error.

`componentDidCatch()` is called during the commit phase, so side effects are allowed. This is useful for things like logging errors.

```js
componentDidCatch(error, info) {
  // Example "componentStack":
  //   in ComponentThatThrows (created by App)
  //   in ErrorBoundary (created by App)
  //   in div (created by App)
  //   in App
  logComponentStackToMyService(info.componentStack);
}
```
