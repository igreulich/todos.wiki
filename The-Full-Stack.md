# The Full Stack
This is the full stack that the front-end of The Ian Greulich Todo App for Developers Who Can't React Good and Want to Do Other Stuff Good Too uses. I am going to take you through all of the libraries that we will use and what they do (some in more detail than others). 

I have grouped the libraries together based on when they are being used.

- **Building** - the libraries used to build our app
- **Writing** - the libraries used to develop our app
- **Testing** - the libraries used to test our app

## [Building](Building)
Most of the libraries here are set-and-forget. Meaning that once they are set up and running like you want, you will likely not have to touch them again. Examples are [Webpack](https://webpack.js.org/) or [Babel](https://babeljs.io/). Typically you don't want any of these libraries to end up in your final build/bundle. You may hear to them refered to as 'dev depandencies', meaning dependencies you only need during the devlopment phase.

## [Writing](Writing)
Most of the libraries here you are using during the creation, or running of your app. Examples might be [React](https://reactjs.org/) or [Redux](https://redux.js.org/), or a helper library like [Reselect](https://github.com/reduxjs/reselect). Typically you want all of these libraries in your final build/bundle. You may hear to them refered to as 'dependencies', meaning dependencies you need to run your app in production.

## [Testing](Testing)
Most of the libraries here you are using either to facilitate the testing, or to outright test your app. Examples are [Jest](https://jestjs.io/) or [Enzyme](https://airbnb.io/enzyme/). The libraries here are a combination of set-once, and ones you will use during the testing of your app. These libraries will likely be a mix of ones in your 'dev dependencies', and your regular 'dependencies'.
