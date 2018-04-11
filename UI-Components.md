Table of Contents
=================

   * [Folder structure](#folder-structure)
   * [Development environment](#development-environment)
   * [Technical design considerations](#technical-design-considerations)
      * [Internationalization/Localization (i18n/l10n)](#internationalizationlocalization-i18nl10n)
      * [Browser/platform support](#browserplatform-support)
   * [Code quality](#code-quality)
      * [JSHint for <em>Origin</em>](#jshint-for-origin)
      * [ESLint for <em>Kujali</em>](#eslint-for-kujali)
      * [Flow for <em>Kujali</em>](#flow-for-kujali)
   * [Unit test automation](#unit-test-automation)
      * [<em>Origin</em>](#origin)
      * [<em>Kujali</em>](#kujali)
   * [NPM package dependency](#npm-package-dependency)
      * [Flow types](#flow-types)

# Folder structure

The UI is served up by the Rails application using eRuby HTML templates (in the `app/views` folder), which in turn contains `<script>` tags that load up JavaScript bundles. There are two main JavaScript codebases:

1. **Origin** in `app/assets/javascripts`, which the app is mostly written in, uses jQuery, and is no longer considered the latest best practice for web applications. We plan to move away from this codebase in favor of a React single-page application.
2. **Kujali** in `client/app/bundles` is written in React and Flow, is currently a work in progress. Part of this new codebase is also revamping the UI/UX design of the application.

# Development environment

## Initialization

You will need to generate the localization bundles from the Rails side so that the JavaScript side can properly use them. From the project directory:

```
rake react_on_rails:locale
```

You should then see `/client/app/lib/i18n/default.js` and `/client/app/lib/i18n/translations.js` files.

## Storybook

For the _Kujali_ codebase, we use [Storybook](https://storybook.js.org) for interactive development and testing of the React UI components. To start this environment:

```
cd client
yarn && yarn storybook
```

Once you start it, type the localhost address in your browser indicated by the terminal. You can develop your React components in here by creating a `*.stories.jsx` file inside the `client/app/stories` folder. Look at the other existing stories as inspiration.

# Technical design considerations

## Internationalization/Localization (i18n/l10n)

In order for UI components to be reusable across multiple languages and locales, you will want to be able to pass-in text that could be written in any language. For example, creating an OK button:

**Not i18n-friendly**
```
export default class OkButton extends React.Component<any> {
  render() {
    return <button {...this.props}>OK</button>;
  }
}

// The JSX would be used like this
<OkButton />
```

**i18n-friendly**
```
export default class OkButton extends React.Component<any> {
  render() {
    const { text, ...props } = this.props;
    return <button {...props}>{text}</button>;
  }
}

// The JSX would be used like this
<OkButton text={localeBundle.OK} />
```

## Browser/platform support

As you are developing your components, it would be a good idea to manually and visually test it in different browsers and devices. An example of a free tool is [Browserling](https://www.browserling.com). Please refer to [UI Design](https://github.com/ifmeorg/ifme/wiki/UI-Design) for a list of browsers/platforms we should strive to support.

# Code quality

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

# Unit test automation

This section is primarily concerned with unit tests. For integration tests, we use Selenium running in Chrome, written in RSpec. See [Code Testing](https://github.com/ifmeorg/ifme/wiki/Code-Testing).

## _Origin_

We use [Jasmine](https://jasmine.github.io/) to write the tests, which are located in `spec/javascripts`. Make sure PhantomJS is installed locally, either through their [website](http://phantomjs.org) or by running `brew install phantomjs`.

To run the tests in GUI mode, in a new terminal window, run `rake jasmine`, then view the test results by navigating to `http://localhost:8888`.

To run the tests in CLI mode, run `rake jasmine:ci`.

## _Kujali_

We use [Karma](https://karma-runner.github.io) to run unit tests written in [Jasmine](https://jasmine.github.io/), and [Enzyme](http://airbnb.io/enzyme/) to assist with writing tests for React components.

Generally you create tests within a `__tests__` folder as the React component you created. So for example, if you created a React component as

`client/app/bundles/shared/components/Logo.jsx`

then you can write your test for this component within 

`client/app/bundles/shared/components/__tests__/Logo.spec.jsx`

Note that test files should always be in a `__tests__` folder, and end in a `*.spec.jsx` file extension.

To run the tests:

```
cd client
yarn test
```

You can also run the tests in watch mode while developing the tests:

```
cd client
yarn test:watch
```

# NPM package dependency

## Flow types

Some NPM packages have flow type enabled but fail the flow checks (e.g. radium) because it relies on an older Flow version compared to the main project. You'll want to put the package path under the `[ignore]` section of `client/.flowconfig`, for example:

```
[ignore]
.*/node_modules/radium/.*
```

If you're wondering why we don't just ignore the entire `node_modules` folder, it's because some NPM Packages _do_ have correct type definitions, and we don't want to ignore those.
