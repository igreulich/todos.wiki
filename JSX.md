# JSX
```js
const element = <h1>Hello, world!</h1>;
```

Meet [JSX](https://reactjs.org/docs/introducing-jsx.html)! It is neither a string, nor HTML.

JSX is a syntax extension to JavaScript. It produces [elements](Elements), which we will cover more in depth later.

React uses JSX describe the UI, while embedding regular JavaScript expressions into that description.

## Embedding Expressions
In this following example, we decalre a variable, and then use that variable inside JSX by enclosing it in curly braces.

```js
const name = 'world';
const greet = <h1>Hello, {name}!</h1>; // <h1>Hello, world!</h1>
```

You can put any valid JavaScript expression inside the curly braces in JSX.

```js
function formatName(name) {
  return `${name.substring(0,1).toUpperCase()}${${name.substring(1)}`;
}

const name = 'world';
const greet = <h1>Hello, {formatName(name)}!</h1>;// <h1>Hello, World!</h1>
```
## JSX is an Expression
Once compiled, JSX expression become regular JavaScript functions, and evaluate to plain objects. This means you can also use JSX inside your normal JavaScript control structures.

```js
function buildGreeting(profile) {
  if (profile.name) {
    return <h1>Hello {formatName(profile.name)}!</h1>;
  }
  
  return <h1>Hey, you!</h1>;
}
```

## Attributes

You can assign either a string literal or an expression to define an attribute.

```js
const element = <div tabIndex="0"></div>; // <div tabindex="0"></div>
const element = <img src={user.avatarUrl}></img>; // <img src="/location/url/of/image.png">
```
> Since JSX is closer to JavaScript than to HTML, React DOM uses camelCase property naming convention instead of HTML attribute names.
>
> For example, class becomes className in JSX, and tabindex becomes tabIndex.

## Children
If a tag is emtpy you may close it with `/>`, as in XML. Otherwise JSX tags may contain children.

```js
const element = <img src={user.avatarUrl} />;
const element = (
  <div>
    <h1>Hello!</h1>
    <h2>Good to see you here.</h2>
  </div>
);
```

There is more to [JSX](https://reactjs.org/docs/introducing-jsx.html#jsx-is-an-expression-too), so I urge you to keep reading, but I have covered the basics here.
