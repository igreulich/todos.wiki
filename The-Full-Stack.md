## The Full Stack
### Build and dev
#### Webpack
Webpack is a tool that allows for the processing and bundling javascript files. It does this through a series of loaders. Each loader can transform new javascript into old, or allow us to add support for non-javascript files, such as images, or less files.

###### Lodash.flow
I used `lowdash.flow` to allow me to build a webpack config piece by piece, allowing me to configure different sections in different ways at different times with, via environment variables

##### Loaders
###### Babel
- browser support
    - add any needed shims for EcmaScript 5 (ES5)
- language support
    - add any needed transforms for ES+ feature we will use
        - [class properties](https://babeljs.io/docs/en/babel-plugin-proposal-class-properties)
        - [optional chaining](https://babeljs.io/docs/en/babel-plugin-proposal-optional-chaining)
        - [nullish coalescing](https://babeljs.io/docs/en/babel-plugin-proposal-nullish-coalescing-operator)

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


###### Eslint
Eslint is the library we use to enforce code style standards. I have set what I believe to be reasonable rules. I have based our rules on [airbnb](https://github.com/airbnb/javascript) [linting](https://github.com/airbnb/javascript/tree/master/react) rules.

##### Plugins

###### Terser

###### HTML

###### Css-extract

##### Webpack-dev-server

### Prod

###### Hot Module Replacement (HMR)

#### React

#### Redux

##### React-redux

#### React-router

#### Reselect

### Test

#### Jest

#### Enzyme
