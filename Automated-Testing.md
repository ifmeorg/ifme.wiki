Apart from [syncing the codebase](https://github.com/ifmeorg/ifme/wiki/Git-Workflow), you must periodically update and migrate the database before running the app locally. Please run the following commands before reporting any problems encountered while starting the app:

1. `gem update`
2. `bundle install`
3. `bin/rails db:migrate RAILS_ENV=development`

# Debugging With Foreman

In one terminal tab, run `bin/start_app` which runs `bundle exec foreman start client -f Procfile.dev`.

In a second terminal tab, run `bundle exec rails s`.

This will allow you to place `debugger` in Ruby files and successfully debug.

# Testing Accounts

They have been created in `db/seeds.rb`. Feel free to modify seeds.rb to help to
your development needs! You can also test with Google accounts.

```
Email: test1@example.com
Password: passworD@99
```

```
Email: test2@example.com
Password: passworD@99
```

```
Email: test3@example.com
Password: passworD@99
```

Admin accounts have access to the admin dashboard where reported users can be seen and users can be banned.
```
Email: admin@example.com
Password: passworD@99
```

# Testing Guidelines

We are using Selenium with Chrome for web browser automation. Always write tests
for the changes you've made! If you see any missing tests, write them!

* [Frontend Automated Testing](https://github.com/ifmeorg/ifme/wiki/Frontend-Automated-Testing)
* [Backend Automated Testing](https://github.com/ifmeorg/ifme/wiki/Backend-Automated-Testing)
