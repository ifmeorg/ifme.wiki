* We use **2 space** indentation.
* We use **snakecase** for Ruby files and id/class names in HTML.
* We use **single quotes** for Ruby files.
* We use **camelcase** for JS files.
* We use **double quotes** for JS files.
* We follow Airbnb's [Ruby](https://github.com/airbnb/ruby) and [JavaScript](https://github.com/airbnb/javascript) style guides.

# Tooling

There are tools which can help us to find bugs and ensure quality without having to execute code.

## JSHint for _Origin_

```
bundle exec rake jshint
```

Note that there are currently a lot of JSHint errors, so do not expect to run JSHint and have it pass without errors. However, it may prove useful for highlighting errors in the file you are working on. You can read about JSHint [here](http://jshint.com/docs/).

## ESLint for _Kujali_

```
cd client
yarn lint:eslint
```

You can read about ESLint [here](https://eslint.org/).

## Flow for _Kujali_

We use Flow to be able to annotate types in JavaScript (since JavaScript is inherently an untyped language). You can read about Flow [here](https://flow.org).

To run flow checks:

```
cd client
yarn lint:flow
```

### Types

Some NPM packages have Flow type enabled but fail the Flow checks (e.g. radium) because it relies on an older Flow version compared to the main project. You'll want to put the package path under the `[ignore]` section of `client/.flowconfig`, for example:

```
[ignore]
.*/node_modules/radium/.*
```

If you're wondering why we don't just ignore the entire `node_modules` folder, it's because some NPM Packages _do_ have correct type definitions, and we don't want to ignore those.
