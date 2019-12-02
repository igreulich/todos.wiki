# Building
Most of the heavy lifting of our build process is handled by:

- [Webpack](#webpack)
- [Babel](#babel)

But we also use:

- [Eslint](#eslint)
- [Browserslist](#browserslist)

This is in addition to the need to have [Node](https://nodejs.org/en/) and [Yarn](https://yarnpkg.com/lang/en/) (or [NPM](https://www.npmjs.com/get-npm)) installed. 

## Webpack
[Webpack](https://webpack.js.org/) is a tool that allows for bundling JavaScript files. And through [loaders](#loaders) you can transforn your code, via something like [Babel](https://babeljs.io/), as well as include, via `import`, non-JavaScript files in to your bundle as well.

### Configuration
Webpack knows how to do a lot on its own. It even has sane defaults! But it is advisable, and in most cases, even required, that you use a config file, as you will likely need things like [loaders](#loaders) or [plugins](#plugins).

Here are the [options](https://webpack.js.org/configuration/) I set in the Todo App's [config](https://github.com/igreulich/todos/blob/master/webpack.config.js).

#### `entry`
The [`entry`](https://webpack.js.org/configuration/entry-context/#entry) object contains options on where webpack is to start when making your bundle(s).

```js
module.exports = {
  entry: {
    myApp: "./path/to/index.js",
  },
};
```

#### `context`
The [`context`](https://webpack.js.org/configuration/entry-context/#context) option sets the base directory, an absolute path, that Webpack will use when resolving entry points and loaders.

```js
module.exports = {
  context: path.resolve(__dirname),
};
```

#### `mode`
The [mode](https://webpack.js.org/configuration/mode/) option tells webpack to use its built in optimizations accordingly.

```js
module.exports = {
  mode: "[production|development|none]",
};
```

#### `output`
The [`output`](https://webpack.js.org/configuration/output/) object contains options instructing webpack on how and where it should output your bundles, assets and anything else you bundle or load with webpack.

We primarily use [`path`](#path), [`filename`](#filename), and [`publicPath`](#publicPath).

##### `path`
The [`path`](https://webpack.js.org/configuration/output/#outputpath) is the location webpack will put all of the files it generates.

##### `filename`
The [`filename`](https://webpack.js.org/configuration/output/#outputfilename) option controls what the bundle is named. `[name]` in the example below will use the key `myApp` from the `entry` object as name for the bundle.

##### `publicPath`
The [`publicPath`](https://webpack.js.org/configuration/output/#outputpublicpath) option tells webpack where you will be loading asstes from relative to HTML file that loads the bundle.

```js
module.exports = {
  output: {
    path: "./dist",
    filename: "[name].js",
    publicPath: "/",
  },
};
```

#### `module`
The [`module`](https://webpack.js.org/configuration/module/) object contains options instructing webpack how to treat different modules in your project.

##### `rules`
The [`rules`](https://webpack.js.org/configuration/module/#modulerules) array is a list of rules to apply to modules as webpack creates them. Typicaly this is used simply to apply loaders to modules (files).

Rules have 3 parts, [Conditions](https://webpack.js.org/configuration/module/#rule-conditions), [Results](https://webpack.js.org/configuration/module/#rule-results), and [Nested Rules](https://webpack.js.org/configuration/module/#nested-rules).

Basically Webpack uses the conditions to determine what loaders to apply to what files.

###### `test`
The [`test`] option is the [Condition](https://webpack.js.org/configuration/module/#condition) that Webpack will use to determine what happens to the given file.

###### `exclude`
The [`exclude`](https://webpack.js.org/configuration/module/#ruleexclude) option is the Condition that Webpack will use to remove files that otherwise match the test from the Results.

###### `use`
The [`use`](https://webpack.js.org/configuration/module/#ruleuse) array is the list of loaders to apply to the Results of the `test`. Each entry is called a [`UseEntry`](https://webpack.js.org/configuration/module/#useentry).

```js
module.exports = {
  module: {
    rules: [{
      test: /\.(js|jsx)$/,
      exclude: /node_modules/,
      use: ['babel-loader', 'eslint-loader'],
    }, {
      test: /\.less$/,
      use: [styleLoader, 'css-loader', 'less-loader'],
    }, {
      test: /\.(woff(2)?|ttf|eot|svg|png|jpg)(\?v=\d+\.\d+\.\d+)?$/,
      use: [{
        loader: 'file-loader',
        options: {
          name: '[name].[ext]',
        },
      }],
    }],
  },
}
```

#### `resolve`
The [`resolve`](https://webpack.js.org/configuration/resolve/) options change how Webpack's module resolver works. Basically this is engine that follows/finds/reports paths for Webpack.

##### `extensions`
The [`extensions`](https://webpack.js.org/configuration/resolve/#resolveextensions) array tells Webpack what file extensions to look for, and in what order. It is this mechanism that allows you leave off the extension when importing.

```js
module.exports = {
  resolve: {
    extensions: ['.js', '.jsx'],
  },
};

// Elsewhere
import aModule from '../path/to/file';
```

##### `alias`
The [`alias`](https://webpack.js.org/configuration/resolve/#resolvealias) options is to `import` or `require` certain modules more easily.

```js
module.exports = {
  resolve: {
    alias: {
      Utilities: path.resolve(__dirname, 'src/utilities/'),
    },
  },
};

// With that in place your import goes from:
import Utility from '../../utilities/utility';

// To:
import Utility from 'Utilities/utility';
```

#### `optimization`
To optimize your bundle means concatinate, minify, uglify, and compress it, as applicable. (Webpack will not uglify your image files, for example.) Since Webpack is coordinating the creation of the bundles that are your application, it can also optimize them; or coordinate the optimization of them.

##### `minimize`
This tells Webpack, to minimize the bundle, via the [Terser](#terser-webpack-pligin) plugin.
##### `runtimeChunk`
##### `splitChunks`
###### `cacheGroups`
##### `minimizer`

#### `plugins`

#### `devServer`
##### `port`
##### `historyApiFallback`
##### `hot`
##### `open`
##### `overlay`

#### `devtool`

#### `externals`
 

> **NOTE**: I used [Lodash.flow](https://lodash.com/docs/4.17.15#flow) so that I could build each section of the configuration seperatly form the others, giving me control in an organized and predictable way. It is not a requirement to use Webpack.

### Loaders
By default Webpack only knows how to load JavaScript files. If you want to transpile your code, or if you want to include non-JavaScript files you will need a [loader](https://webpack.js.org/loaders/) to tell Webpack how to handle those situations.

The entire config is applied everytime a Webpack build is run, no matter if triggered manually from the cli, or automatically becasue you told Webpack to watch your files.

Put simply Webpack is your build tool, and loaders are add-ons that let' your tool 'get smarter'.

#### [Babel-loader](https://github.com/babel/babel-loader)
Handles the integration with Babel for transforming our JavaScript. More [here](#babel).

#### [Eslint-loader](https://github.com/webpack-contrib/eslint-loader)
Handles the integration with Eslint to enable lint checks. More [here](#eslint).

#### [Style-loader](https://github.com/webpack-contrib/style-loader)
Enables the importing of Css into our React (JavaScript) source.

#### [Css-loader](https://github.com/webpack-contrib/css-loader)
Tells Webpack how to handle `@import` and `url()` statements in our Less/Css files like we do with `import` in our JavaScript files.

In this [example](https://github.com/igreulich/todos/blob/master/src/styles/app.less) Webpack will resolve the `@import` statement using its own path resolver to find the file (it will look in `node_modules/`), rather than using relative paths (the Css default).

#### [Less-loader](https://github.com/webpack-contrib/less-loader)
Handles the intigration of Less for the compilation of Less files to Css.

#### [File-loader](https://github.com/webpack-contrib/file-loader)
Allows for the including of fonts, images and many other file types.

### Plugins
Plugins give us the ability to extend Webpack's capabilities even further. THe basic difference, is that loaders are used during the creation of your bundle, and plugins are (typically) used after the budle is created, but before it wrtten to disk.

#### [Terser-webpack-plugin](https://webpack.js.org/plugins/terser-webpack-plugin/)
Used for uglifying, and minifying the application.

#### [Html-webpack-plugin](https://webpack.js.org/plugins/html-webpack-plugin/)
Makes the `index.html` file that is used to serve the application/bundles. In dev (on your local machines) the file is served from memory, in prod it is served from disk.

#### [Mini-css-extract-plugin](https://webpack.js.org/plugins/mini-css-extract-plugin/)
Extracts any Css (Less) file that is imported into our JavaScript code to be pulled out into a seperate file. When combined with Html-webpack-plugin, all of the individual Css/Less files are concatenated into one.

#### [Optimize-css-assets-webpack-plugin](https://github.com/NMFR/optimize-css-assets-webpack-plugin)
Used for uglifying and minimizing our Css.

### [Webpack-dev-server](https://webpack.js.org/configuration/dev-server/)
The tool that orchastrates Webpack to build and rebuild, our modules, and serves (and with Hot Module Reloading (HMR) enabled, reloads) them during development.

#### [Hot Module Replacement HMR](https://webpack.js.org/concepts/hot-module-replacement/)
Exchanges, adds, or removes modules while an application is running.

Because HMR is changing code in place (in memory), Webpack, Webpack-dev-server, Babel, and [React](https://github.com/gaearon/react-hot-loader) all need to be configured so that you can take full advantage.

- [Webpack entry](https://github.com/igreulich/todos/blob/master/webpack.config.js#L30)
- [Webpack-dev-server](https://github.com/igreulich/todos/blob/master/webpack.config.js#L140)
- [Babel](https://github.com/igreulich/todos/blob/master/babel.config.js#L26)
- [React-dom](https://github.com/igreulich/todos/blob/master/webpack.config.js#L46)
- [React](https://github.com/igreulich/todos/blob/master/src/sections/App.jsx#L28)
- [Redux](https://github.com/igreulich/todos/blob/master/src/store/index.js#L10)

## [Babel](https://babeljs.io/)
A JavaScript compiler. It lets us write cutting edge JavaScript to run on most modern browsers. It also pollyfills to our bundle to make sure older browsers can handle our EcmaScript 5 (ES5), and beyond (ES+).

We will add some features that are all Stage 3 proposals. ([Stage 3](https://tc39.es/process-document/) prosals have been through review, and assumed to bea ready for final inclusion in the language.)

- [class](https://github.com/tc39/proposal-class-fields) [properties](https://github.com/tc39/proposal-static-class-features) via [its plugin](https://babeljs.io/docs/en/babel-plugin-proposal-class-properties)
- [optional chaining](https://github.com/tc39/proposal-optional-chaining) via [its plugin](https://babeljs.io/docs/en/babel-plugin-proposal-optional-chaining)
- [nullish coalescing](https://github.com/tc39/proposal-nullish-coalescing) via [its plugin](https://babeljs.io/docs/en/babel-plugin-proposal-nullish-coalescing-operator)

[relevant config](https://github.com/igreulich/todos/blob/master/babel.config.js)

`class-properties` will have the biggest impact on the way we write code:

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
For more on `nullish-coalescing` and `optional-chaining` see the specs and Babel-plugins above.

## [Eslint](https://eslint.org/)
The library we use to enforce code style standards.

I have set what I believe to be reasonable rules; based on [Airbnb's](https://github.com/airbnb/JavaScript) [linting](https://github.com/airbnb/JavaScript/tree/master/react) rules.

[relevant config](https://github.com/igreulich/todos/blob/master/.eslintrc.json)

## [Browserslist](https://github.com/browserslist/browserslist)
A library that enables other tools like Babel and Css-module pre-prossesors (i.e. Autoprefixer) to know what browser features to pollyfill.

[relevant config](https://github.com/igreulich/todos/blob/master/.browserslist)
