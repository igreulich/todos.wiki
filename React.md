## [React](https://reactjs.org/)
A JavaScript library for building user interfaces.

React is ui library that has you build components that you compose together to build a responsive ui that is robust, testable and stable.

```js
import React from 'react';
import PropTypes from 'prop-types';
import { Form } from 'semantic-ui-react';

const AddTodoForm = props => {
  const { due, handleChange, labels, note, title } = props;

  return (
    <Form>
      <Form.Group widths="equal">
        <Form.Input label="Todo" name="title" onChange={handleChange} value={title} />
      </Form.Group>
      <Form.Group widths="equal">
        <Form.TextArea label="Note" name="note" onChange={handleChange} value={note} />
      </Form.Group>
      <Form.Group widths="equal">
        <Form.Input label="Labels" name="labels" onChange={handleChange} value={labels} />
        <Form.Input label="Due" name="due" onChange={handleChange} type="date" value={due} />
      </Form.Group>
    </Form>
  );
};

AddTodoForm.propTypes = {
  due: PropTypes.string.isRequired,
  handleChange: PropTypes.func.isRequired,
  labels: PropTypes.string.isRequired,
  note: PropTypes.string.isRequired,
  title: PropTypes.string.isRequired,
};

export default AddTodoForm;
```

### [Components](https://reactjs.org/docs/components-and-props.html)
Components make it possible to compose your ui.

The easiest way to creat a component is to write function:

```js
function Button(props) {
  return <button>{props.label}</button>;
}
```
The simplest component is a function that accepts a single props object, and returns a React [element](https://reactjs.org/docs/rendering-elements.html) (most often written in written in [jsx](https://reactjs.org/docs/introducing-jsx.html)).

Classical components have state and lifecycle methods in addition to props. Any component will be rerendered if either state or props change. The various lifecycle methods run at specific events in the life of the component.

#### Elements
See [Elements](#elements) for more.

##### JSX
See [JSX](#jsx) for more.

#### State
State is data that is internal to the component. It is a JavaScript `object` that you can read from using `this.state`. The state onject is immutable. That means in order to change it you have to use the `this.setState` function, rather than direct asssignment (`this.setState(state => ({ ...state, counter++})) vs state.counter += 1`);.

```js
// Counter.jsx
class Counter extends React.Component {
  state = {
    count: 0,
  };

  handleDecrement = () => {
    const { count } = this.state;

    this.setState(state => ({ count: state.count-- }));
  };

  handleIncrement = () => {
    const { count } = this.state;

    this.setState(state => ({ count: state.count++ }));
};

  render() {
    const { count } = this.state;

    return (
      <div>
        <p>Count: {count}</p>
        <button onClick={this.handleIncrement}>+1</button>
        <button onClick={this.handleDecrement}>-1</button>
      </div>
    );
  }
}
```

Here you see that the `state` is created, rendered, and changed in the same component. There is no way for anything outside of the component to change, edit, or mutate state at all. But you will notice the `<button>` elements. They have functions that know how to affect change to state, `this.handleDecrement()` and `this.handleIncrement()`, bound to them. Every time on of the buttons is clicked the bound function is called, which updates state, and triggers a rerender, allowing you to see the new value of `this.state.count` in the browser.

Every time you render a `<Counter />` in your page it will always start with 0. But what if you wanted to let different `<Counter />`'s start with different numbers? That's where `props` comes in.

#### Props
In order to provide data from outside the component, there has to be some sort of pass-through into it. `props` are that pass-through. By defining a property on the component, at some other components render time, you will create a property on your components `prop` object.

```js
// NotCounter.jsx
const Container = () => ({
  <div>
    <Counter start=10 />
    <Counter start=5 />
  </div>
});
```
You now hava access to `this.props.start` in `<Counter />`.

```js
// Counter.jsx
class Counter extends React.Component {
  getDerivedStateFromProps(props, state) {
    return { ...state, counter: props.start };
  }

  handleDecrement = () => {
    const { count } = this.state;

    this.setState(state => ({ count: state.count-- }));
  };

  handleIncrement = () => {
    const { count } = this.state;

    this.setState(state => ({ count: state.count++ }));
};

  render() {
    const { count } = this.state;

    return (
      <div>
        <p>Count: {count}</p>
        <button onClick={this.handleIncrement}>+1</button>
        <button onClick={this.handleDecrement}>-1</button>
      </div>
    );
  }
}
// Here we set a default for any prop that we might need to exist in the component.
Counter.defaultProps = {
  start: 0,
};
```
Now each `<Counter />` can start at whatever number you would like it too.

Up to now we have mentioned that components CAN be functions like our `<Button />` example at the top, but we have only talked about you how class based, or classical componets work. That is because they dont have access to state, or the lifecycle methods.

#### Class vs Function
So the basic difference between the two types of components is one is a class, the other a function.

```js
// class
class Button extends React.Component {
  render() {
    return <button>{this.props.label}</button>;
  }
}

// function
function Button(props) {
  return <button>{props.label}</button>;
}
```
Under the covers, React evaluates the function, while the class gets instantiated, and goes through the lifecycle. Functional components also do not have internal state to monitor, and becuase they don't run through the lifecycle, there is no way to update that state anyway. (With the addition of [React Hooks](https://reactjs.org/docs/hooks-intro.html) in React v16.8 you now have accese to state albeit slightly differently.).

> **NOTE**: We my use hooks where it make sense, like it would in our first `<Counter />` component, but we will not be fousing on them too much.
>
> ```js
> // Counter.jsx but with hooks
> function Counter() {
>   /* useState() is a built in React Hook that accepts a value and
>    * returns an array.
>    *
>    *   value ~> [reference, function]
>    *
>    * The value passed to useState() is the initial value of that
>    * piece of state.
>    * The returned array is made of 2 elements.
>    *   - a reference to that piece of state
>    *   - a function to update that state.
>    *
>    * Using array destructuring you can capture them both at once.
>   */
>   const [count, setCount] = useState(0);
>
>   return (<div>
>     <p>Count: {count}</p>
>     <button onClick={() => setCount(count++)}>+1</button>
>     <button onClick={() => setCount(count--)}>-1</button>
>   </div>);
> }
> ```

#### [Lifecycle](https://reactjs.org/docs/state-and-lifecycle.html)
A classical React component, has several methods that run at certain points in its life. Collectively known as lifecycle methods, they are functions that happen at specific times.

More info can be found in [the docs](https://reactjs.org/docs/react-component.html). A neat diagram is [over here](http://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/).

##### [Mounting](https://reactjs.org/docs/react-component.html#mounting)
Each of the following methods run from when the component is instantiated until just after it is mounted. They run in the listed order.

###### [constructor()](https://reactjs.org/docs/react-component.html#constructor)
The constructor for a React component is called before it is mounted. This is the place you initialize state, and/or bind `this` to any methods that need it. You should avoid introducing subscriptions or side-effects in the constructor. For those instances, use `componentDidMount`.
> **NOTE** Don't call `this.setState()` in your constructor, just set state `this.state = { counter: 0 }`.

###### [getDerivedStateFromProps()](https://reactjs.org/docs/react-component.html#static-getderivedstatefromprops)
This is invoked right before calling the `render` method, both on the initial mount and on subsequent updates. This methods is for the rare cases that state depends on prop changes across time. In short, this method allows you to create state for the component based on its props, and will update state every time props change, unlike in the constructor.

###### [render()](https://reactjs.org/docs/react-component.html#render)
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

###### [componentDidMount()](https://reactjs.org/docs/react-component.html#componentdidmount)
- good place for subscription (web soockets, observables, etc)
- you **may** call `this.setState()` immediately, that will trigger an immediate rendering, but it will happen before the browser updates the screen (be careful!)

<hr />

##### [Updating](https://reactjs.org/docs/react-component.html#updating)
Each of the following methods will be run 0 to n times.

###### [getDerivedStateFromProps()](https://reactjs.org/docs/react-component.html#static-getderivedstatefromprops)
- allows you to set (update) state from newly recieved props

###### [shouldComponentUpdate()](https://reactjs.org/docs/react-component.html#shouldcomponentupdate)
- conditionally allow this component to update at all
- has access to old state/props, and next state/props

###### render()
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

###### [getSnapshotBeforeUpdate()](https://reactjs.org/docs/react-component.html#getsnapshotbeforeupdate)
- allows you to capture some info from the DOM before it changes (like scroll position)

###### [componentDidUpdate()](https://reactjs.org/docs/react-component.html#componentdidupdate)
- allows you access to the DOM after it has been changed
- good place for network requests

<hr />

##### [Unmounting](https://reactjs.org/docs/react-component.html#unmounting)
Each of the following methods will be run 0 or 1 time(s).

###### [componentWillUnmount()](https://reactjs.org/docs/react-component.html#componentwillunmount)
- unsubscribe to your subscriptions

<hr />

##### [Errror Handling](https://reactjs.org/docs/react-component.html#error-handling)
Each of the following will be run 0 to n times.

###### [getDerivedStateFromError()](https://reactjs.org/docs/react-component.html#static-getderivedstatefromerror)

###### [componentDidCatch()](https://reactjs.org/docs/react-component.html#componentdidcatch)

<hr />

#### [Builtin Functions](https://reactjs.org/docs/react-component.html#other-apis)
These are functions that are avaliable INSIDE every component.

###### [setState()](https://reactjs.org/docs/react-component.html#setstate)
- Queues changes to the component state
- `this.setState(updater[, callback])`
    - `updater` is either a `function` or an `object`
        - `(state, props) => stateChange`
        - `{quantity: 2}`
    - `callback` has access to new state

###### [forceUpdate()](https://reactjs.org/docs/react-component.html#forceupdate)
- force trigger an update for your component
- should almost never need to do this

#### [Class Properties](https://reactjs.org/docs/react-component.html#class-properties)
###### [defaultProps](https://reactjs.org/docs/react-component.html#defaultprops)
- used to set default props for a component

```js
// Button.jsx
class Button extends React.Component {
  // code
}

Button.defaultProps = {
  color: 'blue',
};

// OtherComponent.jsx
render() {
  return <Button /> // props.color is 'blue'
}
```

###### [displayName](https://reactjs.org/docs/react-component.html#displayname)
- set a name for the componen
- only used in debugging

#### [Instance Properties](https://reactjs.org/docs/react-component.html#instance-properties)
###### [state](https://reactjs.org/docs/react-component.html#state)
- data specific to this component that may change over time
- should be a JavaScript `object`
- never mutate `this.state` directly, allways call `this.setState()`

###### [props](https://reactjs.org/docs/react-component.html#props)
- contains the props that were defined by the caller of this component
