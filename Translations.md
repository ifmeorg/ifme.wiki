Doing translations require collaboration between translators and developers! Sometimes the translator is also a developer which is cool, but not required. If you're interested in proposing a new language for our app to be in, please file ([example](https://github.com/ifmeorg/ifme/issues/830)] an issue and tag it under the label "translations". You don't have to be the person working on the translations either, but it would be helpful to suggest translators and developers who could help.

# Translating

All of our translation files can be found in [/config/locales](https://github.com/julianguyen/ifme/tree/master/config/locales). Assuming that you'll be translating from English to a new language, you'll want to duplicate all of the files containing `en.yml`. We recommend copying and pasting the contents the English files into your new language files and then doing translations line by line.

For example:

`back_to_top: Back to Top` copied and pasted from en.yml would become `back_to_top: Regresar al Inicio` in Spanish in es.yml

It is **highly** recommended that you work on translations with another fluent individual. They don't have to be a developer. Having a second pair of eyes will help catch translation errors!

In every existing main translation file e.g. ptbr.yml, add an entry for the new language

```
  languages:
     en: English
     es: Español
     ptbr: Português
     sv: Svenska
```

# Developer Specific

## Adding New Locale to i18n

### Rails
Add locale initials to:
* `set_locale` method in `app/controllers/application_controller.rb`
* `validates :locale` inclusion array in `app/models/user.rb`
* `config.i18n.available_locales` array in `config/application.rb`

### React
We'll want to add the locale initials to `client/app/libs/i18n/I18nSetup.js`
* e.g. `import xx from 'react-intl/locale-data/xx';`
* Add the locale before ptbr in the following: `addLocaleData([...en, ...es, ...it, ...nb, ...sv, ...nl, ...xx, ptbr]);`

## Testing

Please do manual testing. View the app on your local development environment and ensure everything is a-ok.

We have automated tests for i18n to make sure things don't go wrong.

Please add your new translation files to the `LOCALES_FILES` object in `spec/support/compare_locales_support.rb` and add tests to `spec/compare_locales_support_spec.rb`.

## Dotting your i's and crossing your t's

Your branch will be out of sync over time, and keys may be changed or added to the master branch. After syncing your branch to master you can run some tools to check against these changes to help identify them. The repository [sexybiggetje/ifme-languagetools](https://github.com/sexybiggetje/ifme-languagetools) contains scripts for comparing locales and offers writing style suggestions using a LanguageTool.org instance.

Huge thanks to @sexybiggetje, who translated our site to Dutch, for working on this tool!