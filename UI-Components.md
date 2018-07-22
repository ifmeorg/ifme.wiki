# Folder Structure

The UI is served up by the Rails application using eRuby HTML templates (in the `app/views` folder), which in turn contains `<script>` tags that load up JavaScript bundles. There are two main JavaScript codebases:

1. **Origin** in `app/assets/javascripts`, which the app is mostly written in, uses jQuery, and is no longer considered the latest best practice for web applications. We plan to move away from this codebase in favor of a React single-page application.
2. **Kujali** in `client/app/bundles` is written in React and Flow, is currently a work in progress. Part of this new codebase is also revamping the UI/UX design of the application.

# Development Environment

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

# Technical Design Considerations

## Internationalization and Localization (i18n and l10n)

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

## Cross Browser and Platform Support

As you are developing your components, it would be a good idea to manually and visually test it in different browsers and devices. An example of a free tool is [Browserling](https://www.browserling.com). Please refer to [UI Design](https://github.com/ifmeorg/ifme/wiki/UI-Design) for a list of browsers/platforms we should strive to support.

## Flow Types

Some NPM packages have flow type enabled but fail the flow checks (e.g. radium) because it relies on an older Flow version compared to the main project. You'll want to put the package path under the `[ignore]` section of `client/.flowconfig`, for example:

```
[ignore]
.*/node_modules/radium/.*
```

If you're wondering why we don't just ignore the entire `node_modules` folder, it's because some NPM Packages _do_ have correct type definitions, and we don't want to ignore those.
