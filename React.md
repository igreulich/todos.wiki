# React
[React](https://reactjs.org/) is a JavaScript library for building user interfaces. It has you build components that you compose together to build a responsive ui that is robust, testable and stable.

```js
import React from 'react';
import PropTypes from 'prop-types';
import { Form } from 'semantic-ui-react'; // This module is a react component.

const AddTodoForm = props => { // We are just making a functional component here.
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

## Components
[Components](https://reactjs.org/docs/components-and-props.html) make it possible to compose your ui.

The easiest way to creat a component is to write function:

```js
function Button(props) {
  return <button>{props.label}</button>;
}
```
The simplest component is a function that accepts a single props object, and returns a React [element](#elements) (most often written in written in [jsx](#jsx)).

Classical components have state and [lifecycle](#lifecycle) methods in addition to props. Any component will be rerendered if either state or props change. The various lifecycle methods run at specific events in the life of the component.

### JSX
See [JSX](JSX) for more.

### Elements
React [Elements](https://reactjs.org/docs/rendering-elements.html) are the smalest blocks of React apps.

An element describes what you want to see on the screen. Unlike DOM elements, React elements are plain objects. 

```js
const element = <h1>Hello, world</h1>
```
Assume you are building a LEGO model of a house. That model has several smaller components, such as window (comprised of a pane of 'glass' and the frame),  that need to be assembled before they can be used in the house. That pane of glass and frame are elements. In React, components can be made of either components, or elements.

### State
[State](https://reactjs.org/docs/react-component.html#state) is data that is internal to the component. It is a JavaScript `object` that you can read from using `this.state`. The state onject is immutable. That means in order to change it you have to use the `this.setState` function (`this.setState(state => ({ ...state, state.counter++}))`), rather than direct assignment (`state.counter += `);.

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

Here you see that the `state` is created, rendered, and changed in the same component. There is no way for anything outside of the component to change, edit, or mutate state at all. Take a look at the `<button>` elements. They have functions that are bound to their `onClick()` events that know how to affect change to state, `this.handleDecrement()` and `this.handleIncrement()`. So every time one of the buttons is clicked, the bound function is called, which updates state, which triggers a rerender, allowing you to see the new value of `this.state.count` in the browser.

Every time you render a `<Counter />` in your page it will always start with 0. But what if you wanted to let different `<Counter />`'s start with different numbers? That's where `props` comes in.

### Props
In order to provide data from outside the component, there has to be some sort of pass-through into it. [props](https://reactjs.org/docs/react-component.html#props) are that pass-through. By defining a property on the component, at it's parent component's render time, you will create a property on your components `props` object.

```js
// NotCounter.jsx
const Container = () => ({
  <div>
    <Counter start=10 /> // The value of `start` is avaliable
    <Counter start=5 />  // in <Counter /> at `[this.]props.start`.
  </div>
});
```
You now hava access to `props.start` in `<Counter />`.

```js
// Counter.jsx
class Counter extends React.Component {
  getDerivedStateFromProps(props, state) {
    return { ...state, counter: props.start }; // Right here.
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

Up to now we have mentioned that components CAN be functions like our `<Button />` example at the top, but we have only talked about you how class based, or classical componets work. That is because functional compnents dont have access to state, or the lifecycle methods.

### Class vs Function
So the basic difference between classical components and functional components is one is a class, the other a function.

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
Under the covers, React just evaluates the function, while the class gets instantiated, and goes through the lifecycle. Because of that functional components don't run through the lifecycle methods, there is no way to update that state. So that while there is technically state in functional components, you can't really use it. (With the addition of [React Hooks](https://reactjs.org/docs/hooks-intro.html) in React v16.8 you now have accese to state albeit slightly differently.)

> **NOTE**: We my use hooks where it make sense, like it would in our first `<Counter />` component, but we will not be fousing on them too much.
>
> ```js
> // Counter.jsx but with hooks
> function Counter() {
>   /* useState() is a built in React Hook that accepts a value and
>    * returns an array.
>    *
>    *   (value) ~> [reference, function]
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

### Lifecycle
See [Lifecycle](Lifecycle) for more.

### Builtin Functions
These are functions that are avaliable [INSIDE](https://reactjs.org/docs/react-component.html#other-apis) every component. You use them in some of the lifecycle methods in reaction to some event or interaction with your component.

##### `setState(updater[, callback])`
`setState()` queues changes to the component state. It is not an instruction so much as a request. `this.setState()` takes 2 arguments, the first is `updater` which can be an `object` that describes the piece of state you are changing, or a `function` that tells react how to derive the new state you want to set.

```js
// As an object
this.setState({ quantity: 2 });

// As a function
this.setState(state => { ...state, state.counter++ });
```
The second is `updater` which is optional, but if included is a `function` that has access to the newly set state.

```js
state = {
    quantity: 0,
    counter: 0,
};

// In an onClick event handler function with an object
this.setState(
    { quantity: 2 },
    state => { console.log(state.quantity) }, // 2
);

// or a function
this.setState(
    state => { ...state, state.counter++ },
    state => { console.log(state.counter) }, // 1
);
```

##### `forceUpdate()`
[`forceUpdate()`](https://reactjs.org/docs/react-component.html#forceupdate) force-triggers a rerender of your component, triggering the normal lifecycle methods for your component.

#### Class Properties
##### `defaultProps`
[`defaultProps`](https://reactjs.org/docs/react-component.html#defaultprops) are used to set default props for a component.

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
  return <Button />; // The <Button />'s props.color is 'blue'
}
```

##### `displayName`
[`displayName`](https://reactjs.org/docs/react-component.html#displayname) sets a name for the component. It is only used in debugging and is only displayed in React Devtools.

```js
// Button.jsx
class Button extends React.Component {
  // code
}

Button.displayName = 'Primary Button';
```

### Instance Properties
##### `state`
[`state`](#State) is data specific to this component that may change over time. It is a JavaScript `object`, accessable insde your component as `this.state`' You should never mutate `this.state` directly, allways call `this.setState()`.

##### `props`
[`props`](#Props) contains the props that were defined by the caller/renderer of this component.
