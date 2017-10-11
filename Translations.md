# Translating

All of our translation files can be found in [/config/locales](https://github.com/julianguyen/ifme/tree/master/config/locales). Assuming that you'll be translating from English to a new language, you'll want to duplicate all of the files containing `en.yml`. We recommend copying and pasting the contents the English files into your new language files and then doing translations line by line.

For example:

`back_to_top: Back to Top` copied and pasted from en.yml would become `back_to_top: Regresar al Inicio` in Spanish in es.yml

It is **highly** recommended that you work on translations with another fluent individual. They don't have to be a developer. Having a second pair of eyes will help catch translation errors!

In every existing main translation file e.g. ptbr.yml, a key/value for the new language

```
  languages:
     en: English
     es: Español
     ptbr: Português
     sv: Svenska
```

# Adding New Locale to i18n

Add locale initials to:
* `set_locale` method in `app/controllers/application_controller.rb`
* `validates :locale` inclusion array in `app/models/user.rb`
* `config.i18n.available_locales` array in `config/application.rb`

Add language to announcement banner that shows up on our English pages by updating the `translationsAnnouncement` method in `app/assets/javascripts/announcement.js`.

# Testing

Please do manual testing. View the app on your local development environment and ensure everything is a-ok.

We have automated tests for i18n to make sure things don't go wrong.

Please add your new translation files to the `LOCALES_FILES` object in `spec/support/compare_locales_support.rb` and add tests to `spec/compare_locales_support_spec.rb`.


