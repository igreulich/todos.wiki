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

> **NOTE**: I used [Lodash.flow](https://lodash.com/docs/4.17.15#flow) so that I could build each section of the configuration seperatly form the others, giving me control in an organized and predictable way. It is not a requirement to use Webpack.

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
To [optimize](https://webpack.js.org/configuration/optimization/) your bundle means concatinate, minify, uglify, and compress it, as applicable, and configured. (Webpack will not uglify your image files, for example. Nor will it uglify unless you tell it to.) Since Webpack is coordinating the creation of the bundles that are your application, it can also optimize them; or coordinate the optimization of them.

##### `minimize`
The [`minimize`](https://webpack.js.org/configuration/optimization/#optimizationminimize) optimization option tells Webpack, to minimize the bundle, via the [Terser](#terser-webpack-plugin) plugin. This is `true` by default in production [mode](#mode).

##### `minimizer`
The [`minimizer`](https://webpack.js.org/configuration/optimization/#optimizationminimizer) optimization option facilitates specifying, and passing configuration options to a minimizer. In this case, since we want source maps in productions, we need to configure [Terser](#terser-webpack-plugin) to appropriately.

```js
module.exports = {
  optimization: {
    minimizer: [
      new TerserPlugin({
        sourceMap: true,
        parallel: true,
      }),
    ],
  },
};
```

##### `splitChunks`
The [`splitChunks`](https://webpack.js.org/plugins/split-chunks-plugin/#optimizationsplitchunks) optimization option tells Webpack how you would like to split your code up. In many cases you probably want to split the vendor code from the app specific code, so that your users only have to download new app code if you release a new feature, as opposed to downloading that and all of the apps dependencies.

###### `cacheGroups`
[`cachesGroups`](https://webpack.js.org/plugins/split-chunks-plugin/#splitchunkscachegroups) is the optimization option that lets us define the rules for each output bundle. In this example we are puting  all of our app dependencies into a seperate bundle called `vendor`.

```js
module.exports = {
  optimization: {
    splitChunks: {
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          chunks: 'initial',
          enforce: true,
        },
      },
    },
  },
};
```

##### `runtimeChunk`
The [`runtimeChunk`](https://webpack.js.org/configuration/optimization/#optimizationruntimechunk) optimization option lets us split the code that Webpack needs to facilitate operation of our app, away from the app itself. This comes in handy for 2 reasons, if you are loading multiple bundles on one (HTML) page, and it lets the users cache that code like app dependency code.

```js
module.exports = {
  optimization: {
    runtimeChunk: 'single',
  },
};
```

#### `plugins`
Through [plugins](https://webpack.js.org/configuration/plugins/) we can customize the Webpack build process.

We make use of several to include images, include and process less, extract all the css out into a seperate file, and make the HTML file that Node uses to serve our app.

Checkout out our [plugins](#plugins).

#### `devServer`
The [`webpack-dev-server`](https://webpack.js.org/configuration/dev-server/) is a tool that helps you quickly build an application. We use it to automaticaly rebuild the JavaScript bundle(s) when there are changes to the source files, enable hot reloading for [HMR](#hot-module-replacement), even open a webpage when we start the dev-server. For more see Webpak's [development guide](https://webpack.js.org/guides/development/#using-webpack-dev-server).

##### `historyApiFallback`
The [`historyApiFallback`](https://webpack.js.org/configuration/dev-server/#devserverhistoryapifallback) `devServer` option you are enabling the HTML5 History API. When using that API, the index.html page will be served in place of any 404 responses. We do this so that our JS routing ([React-router](https://github.com/igreulich/todos/wiki/Writing#react-router)) will work in development.

##### `hot`
The [`hot`](https://webpack.js.org/configuration/dev-server/#devserverhot) `devServer` option enables hot reloading for [HMR](#hot-module-replacement).

##### `open`
The [`open`](https://webpack.js.org/configuration/dev-server/#devserveropen) `devServer` option opens a web browser to the specified url, once the server is started.

##### `overlay`
The [`overlay`](https://webpack.js.org/configuration/dev-server/#devserveroverlay) `devServer` option enables a full screen overlay in the browser when there are compiler errors or warnings.

##### `port`
The [`port`](https://webpack.js.org/configuration/dev-server/#devserverport) `devServer` option specifies what port `webpack-dev-server` should listen for requests on.

```js
module.exports = {
  devServer: {
    port: 3000,
    historyApiFallback: true,
    hot: true,
    open: true,
    overlay: true,
  },
};
```

#### `devtool`
The [`devtool`](https://webpack.js.org/configuration/devtool/) option tells Webpack what type of source maps you would like. Essentially we are controlling the fidelity of the source-maps. i.e. Do they point to the original source code files, or the Webpack generated files?

In our config, we use different source-maps in development that we do in production, so we can get the best option for each situation.

```js
module.exports = {
  devtool: process.env.NODE_ENV === 'production' ? 'source-map' : 'cheap-eval-source-map',
};
```

#### `externals`
The [`externals`](https://webpack.js.org/configuration/externals/) configuration option provides a way of excluding dependencies from the output bundles. This is most useful for library developers.

A React component library would use `externals` to keep React out of the final bundle. Since the consumer of the bundle would need to be using React already to use the library, the library will use the app's React. 

```js
module.exports = {
  externals: [
    'react',
    'prop-types',
  ],
};
```

### Loaders
By default Webpack only knows how to load JavaScript files. If you want to transpile your code before bundeling it, or if you want to include non-JavaScript files in your output you will need a [loader](https://webpack.js.org/loaders/) to tell Webpack how and what to do.

Since the entire config is applied everytime a Webpack build is run, no matter if triggered manually from the cli, or automatically becasue you told Webpack to watch your files, Webpack is your build tool, and loaders are add-ons that let tool tool 'get smarter'.

[Todos](https://github.com/igreulich/todos/blob/pure-redux/webpack.config.js#L53) makes used of these loaders, but this is not an exhaustive list.

#### Babel-loader
[Babel-loader](https://github.com/babel/babel-loader) handles the integration with Babel for transforming our JavaScript. More [here](#babel).

#### Eslint-loader
[Eslint-loader](https://github.com/webpack-contrib/eslint-loader) handles the integration with Eslint to enable lint checks. More [here](#eslint).

#### Style-loader
[Style-loader](https://github.com/webpack-contrib/style-loader) tells Webpack how to `import` Css into our JavaScript (React) source.

#### Css-loader
[Css-loader](https://github.com/webpack-contrib/css-loader) tells Webpack how to handle `@import` and `url()` statements in our Less/Css files like we do with `import` in our JavaScript files.

In this [example](https://github.com/igreulich/todos/blob/master/src/styles/app.less) Webpack will resolve the `@import` statement using its own path resolver to find the file (it will look in `node_modules/`), rather than using relative paths (the Css default).

#### Less-loader
[Less-loader](https://github.com/webpack-contrib/less-loader) handles the intigration of the Less compiler for the compilation of Less files to Css.

#### File-loader
[File-loader](https://github.com/webpack-contrib/file-loader) tells Webpack how to `import` fonts, images and many other file types into your source code.

### Plugins
Like Loaders, [plugins](https://webpack.js.org/configuration/plugins/) give us the ability to extend Webpack's capabilities even further. The difference between loaders and plugins, is loaders are used during the creation of your bundle, and plugins are (typically) used after the budle is created, but before it wrtten to disk.

#### Terser-webpack-plugin
[Terser-webpack-plugin](https://webpack.js.org/plugins/terser-webpack-plugin/) is used for uglifying, and minifying your bundle.

#### Html-webpack-plugin
[Html-webpack-plugin](https://webpack.js.org/plugins/html-webpack-plugin/) makes the `index.html` file that is used to serve your application/bundles. In dev (on your local machines) the file is served from memory, in prod it is served from disk.

#### Mini-css-extract-plugin
[Mini-css-extract-plugin](https://webpack.js.org/plugins/mini-css-extract-plugin/)
extracts any Css (Less) file that you `import` into your JavaScript code into a seperate file. When combined with Html-webpack-plugin, all of the individual Css/Less files are concatenated into one.

#### Optimize-css-assets-webpack-plugin
[Optimize-css-assets-webpack-plugin](https://github.com/NMFR/optimize-css-assets-webpack-plugin) isuUsed for uglifying and minimizing our Css.

### Webpack-dev-server
[Webpack-dev-server](https://webpack.js.org/configuration/dev-server/) orchastrates and facilitates Webpack to build, and rebuild, our modules during the development phase. It also serves (and with Hot Module Reloading (HMR) enabled, reloads) our bundles.

#### Hot Module Replacement (HMR)
[Hot Module Replacement (HMR)](https://webpack.js.org/concepts/hot-module-replacement/) exchanges, adds, or removed modules from your application while it is running.

Basically while `webpack-dev-server` is serving your application bundles, you have th epower to change the code in memory. After every rebuild of you bundles that Webpack runs, `Webpack-dev-server` will replace the parts of the app that changed.

Because HMR is changing code in place (in memory), Webpack, Webpack-dev-server, Babel, and [React](https://github.com/gaearon/react-hot-loader) all need to be configured so that you can take full advantage.

- [Webpack entry](https://github.com/igreulich/todos/blob/master/webpack.config.js#L30)
- [Webpack-dev-server](https://github.com/igreulich/todos/blob/master/webpack.config.js#L140)
- [Babel](https://github.com/igreulich/todos/blob/master/babel.config.js#L26)
- [React-dom](https://github.com/igreulich/todos/blob/master/webpack.config.js#L46)
- [React](https://github.com/igreulich/todos/blob/master/src/sections/App.jsx#L28)
- [Redux](https://github.com/igreulich/todos/blob/master/src/store/index.js#L10)

## Babel
[Babel](https://babeljs.io/) is a JavaScript compiler. It transforms our cutting edge code into EcmaScript 5. It also pollyfills to our bundle to make sure older browsers can handle our ES5 and beyond (ES+).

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

## Eslint
[Eslint](https://eslint.org/) is the tool we use to enforce code style standards.

I have set what I believe to be reasonable rules; based on [Airbnb's](https://github.com/airbnb/JavaScript) [linting](https://github.com/airbnb/JavaScript/tree/master/react) rules.

Here is our [config](https://github.com/igreulich/todos/blob/master/.eslintrc.json).

## Browserslist
[Browserslist](https://github.com/browserslist/browserslist) is a tool that enables other tools like Babel and Css-module pre-prossesors (i.e. Autoprefixer) to know what browser features to pollyfill.

Here is our [config](https://github.com/igreulich/todos/blob/master/.browserslist).
