The app uses  **Ruby 2.6.0** and **Rails 5.2.4**. Please stick to these versions.

* [Developer Tools](https://github.com/ifmeorg/ifme/wiki/Developer-Tools)
* [Git Workflow](https://github.com/ifmeorg/ifme/wiki/Git-Workflow)
* [Common Dev Environment Errors](https://github.com/ifmeorg/ifme/wiki/Common-Dev-Environment-Errors)

# Dev Environment

<details>
  <summary>Docker [Fastest, especially recommended for Windows users] (click to expand)</summary>

## Docker

Assuming [Docker](https://www.docker.com) is setup, you can start the server
using

```
docker-compose up
```

or open a shell using

```
docker-compose -f docker-compose.yml -f docker-compose.test.yml run --rm app
bash
```

Running docker-compose for the first time will take more than a few minutes. Get yourself some coffee or tea and wait for the application to start.

Once the application and database are running, there are a few housekeeping commands that must be run before the application can be accessed from the browser on the host machine. While the server is running, run the following in a new shell.

This command creates the database and the tables:
```
docker-compose exec app bundle exec rake db:create db:migrate
```

This command creates the webpack_bundle.css file. Even though the command is run in the Dockerfile, it has to be run after the app has started in order to generate the assets. There is probably a different way to do this, but for now, this will get you up and running on Docker!
```
docker-compose exec app bundle exec rails assets:precompile
```

</details>

<details>
  <summary>Vagrant [If you don't want to install locally, especially recommended for Windows users] (click to expand)</summary>

## Vagrant

Assuming [Vagrant](https://www.vagrantup.com/docs/installation/) is setup (make sure you install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) as well), run `vagrant init hashicorp/precise32` in the `ifme` directory.

Then add the following in the auto-generated Vagrantfile:

```
config.vm.network :forwarded_port, guest: 3000, host: 3000
```

After that, run `vagrant up`. Then you're ready to run `vagrant ssh`!

Within the Vagrant box, you must do `cd /vagrant` to access our codebase. Next, run `sudo apt-get update`. Now, you will want to follow-up the steps under the next "Locally" section inside of your box! Refer to installation steps for Linux, specifically Ubuntu.

</details>

<details>
  <summary>Locally [Recomended if you want to run the environment on your machine, works best for macOS and Linux users] (click to expand)</summary>

## A note Windows Subsystem for Linux (WSL) users

Setting the project up on the Linux installation within WSL is certainly possible. Please proceed by following all Linux instructions within your Linux environment on Windows. Because Windows and the Linux subsystem share ports, it's important that you don't have things like Postgres running on both environments concurrently, as that may prevent Linux from running the application properly.

## PostgreSQL

If you are asked to create a new user, please follow these [instructions](https://github.com/ifmeorg/ifme/wiki/Common-Dev-Environment-Errors#postgresql-bad-connection).

<details>
  <summary>macOS (click to expand)</summary>

### macOS

Install via [Homebrew](http://brew.sh/)

`brew install postgresql`

then start the postgres server:

`postgres -D /usr/local/var/postgres`

For more information, follow this [guide](http://exponential.io/blog/2015/02/21/install-postgresql-on-mac-os-x-via-brew/)
for a more detailed setup
</details>

<details>
  <summary>Linux (click to expand)</summary>

### Linux

Install using your package management software (e.g. apt, yum, etc.).

It may also be necessary to install a separate development files package or the
Ruby gem may not compile. On Ubuntu/Debian, this package is called
postgresql-server-dev-X.Y (e.g. postgresql-server-dev-9.4). If you are unsure of
what the package is for your distribution, continue following the instructions;
usually, bundler will let you know what you need to install.

Most likely, PostgreSQL will be running under a new user called "postgresql" and
your user will not have permission to connect to the database. You can add
yourself as a user by running:

```
sudo -u postgres createuser -s $(whoami)
createdb $(whoami)
```

#### Ubuntu

1. Install the latest package for PostgreSQL via `sudo apt-get install postgresql postgresql-contrib`.
2. Run `ps -Af | grep postgres` to check whether the server was started during installation.
3. If not, refer to the PostgreSQL documentation for [Starting the Database Server][https://www.postgresql.org/docs/9.6/static/server-start.html] (you may need to select your version at the top of the page).

#### Debian

1. Install the following packages: `postgresql`, `postgresql-server-dev`, and `libpg-dev`.
2. Run `ps -Af | grep postgres` to check whether the server was started during installation.
3. If not, refer to the PostgreSQL documentation for [Starting the Database Server][https://www.postgresql.org/docs/9.6/static/server-start.html] (you may need to select your version at the top of the page).

</details>

<details>
  <summary>Windows (click to expand)</summary>

### Windows

Install via [graphical installer](http://www.postgresql.org/download/windows/).
</details>

## Ruby on Rails


Check out these recommended installation guides:
* [macOS](http://installrails.com)
* [Debian](https://www.digitalocean.com/community/tutorials/how-to-install-ruby-on-rails-with-rvm-on-debian-8)
* [Ubuntu and Fedora](http://guides.railsgirls.com/install#setup-for-linux)
* [Windows](https://www.digitalocean.com/community/tutorials/how-to-install-ruby-and-set-up-a-local-programming-environment-on-windows-10)

If you're updating an existing installation through RVM **OR** rbenv. We recommend using RVM!

<details>
  <summary>RVM (click to expand)</summary>

### RVM

Assuming you have [RVM](https://rvm.io/rvm/install) installed, update to the
latest version

```
rvm get stable --autolibs=enable
```

**Close and re-open the terminal window**

```
rvm install ruby-2.6.0
```

Check that Ruby has been updated by running `ruby -v`.
</details>

<details>
  <summary>rbenv (click to expand)</summary>

### rbenv

Follow instructions for updating rbenv at the project's [GitHub](https://github.com/rbenv/rbenv).
Make sure you also upgrade `ruby-build` if you used Homebrew to install rbenv.

Run the following to install Ruby 2.6.0:

```
rbenv install 2.6.0
```
</details>

## Gems

Update the gem manager by running `gem update --system`.

Update your gems by running `gem update`.

If you are missing `bundler`, please install it

```
gem install bundler
```

Make a gemset for the specific Ruby on Rails version through RVM **OR** rbenv.

<details>
  <summary>RVM (click to expand)</summary>

### RVM

```
rvm use ruby-2.6.0@rails5.2.4 --create
```
</details>

<details>
  <summary>rbenv (click to expand)</summary>

### rbenv

 [rbenv-gemset](https://github.com/jf/rbenv-gemset)
</details>

## Yarn

Follow steps [here](https://yarnpkg.com/en/docs/install) for all of the major operating systems.
</details>

## Configuration Files

<details>
  <summary>Mandatory (click to expand)</summary>

### Mandatory

There are two config files: `config/env/test.env` and
`config/env/development.env`. To run the app locally, you should modify
`test.env` and `development.env`. They are ignored in git to prevent
accidentally committing sensitive information.

#### Automatic setup

For your development and test environments, you can automatically generate the
env files by running `bin/rake setup_workspace`.

#### Manual setup

Copy the sample files to create your own configuration files:

`cp config/env/test.example.env config/env/test.env`
`cp config/env/development.example.env config/env/development.env`

Run `rake secret` twice to generate values for `SECRET_KEY_BASE` and
`DEVISE_SECRET_KEY`. The values in `test.env` and `development.env` can be the
same.

BE CAREFUL: The secret should be in the test.env and development.env NOT the
config/env/test.example.env or config/env/development.example.env files.
The example files are not ignored by git.
</details>

<details>
  <summary>Optional (click to expand)</summary>

### Optional
The following are not mandatory but are required if you would like to test/use
these features.

#### Pusher

[Pusher](http://pusher.com) is used in-app notifications. If you would like to
use this feature in your local environment, please create your own account,
generate keys, and update `PUSHER_APP_ID`, `PUSHER_KEY`, `PUSHER_SECRET` in
`config/env/test.env` and `config/env/development.env`.

#### Google OAuth 2.0 IDs

[Google OAuth 2.0 IDs](https://console.developers.google.com) is used for
OAuth (Sign in with Google) and Calendars (refill dates for Medications).
If you would like to use this feature in your local environment, please create
your own account, generate keys and update `GOOGLE_CLIENT_ID` and
`GOOGLE_CLIENT_SECRET` in `config/env/test.env` and `config/env/development.env`.
You'll need to activate both the Google+ API and the Contacts API for OAuth, and
the Calendar API for Calendars. Under the credentials tab, make sure to add the
Authorized redirect URI as `http://localhost:3000/users/auth/google_oauth2/callback`.
Note, you may have to hit the Save button twice for this to take effect.

We have a [wiki](https://github.com/ifmeorg/ifme/wiki/Setup-Google-Auth-for-Testing)
with step by step instructions if you get lost in the process.

#### Google API

[Google API](https://console.developers.google.com) is used for location
autocomplete, specifically the Maps JavaScript API (which needs to be activated).
If you would like to use this feature in your local environment, please create]
your own account, generate keys and update `GOOGLE_API_KEY` in
`config/env/test.env` and `config/env/development.env`.

We have a [wiki](https://github.com/ifmeorg/ifme/wiki/Setup-Google-Auth-for-Testing)
with step by step instructions if you get lost in the process.

#### Cloudinary

[Cloudinary](https://cloudinary.com) is used to store profile pictures. If you
would like to use this feature in your local environment, please create your own
]account, generate keys, and update `CLOUDINARY_CLOUD_NAME`,
`CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET` in `config/env/test.env` and
`config/env/development.env`.

If you want to generate
[static images](http://cloudinary.com/blog/how_to_deliver_your_static_images_through_a_cdn_in_ruby_on_rails)
through the Cloudinary CDN, run `heroku run rake cloudinary:sync_static`.

#### Email Notifications

To get email notifications working, you must configure SMTP settings in
`config/env/test.env` and `config/env/development.env`.

The following [guide](https://launchschool.com/blog/handling-emails-in-rails)
from Launch School is helpful.

Please do not test these with the [Testing Accounts](#testing-accounts). Create
new accounts with valid email addresses!

If you want to test out scheduled emails, run the following commands:

`bundle exec rake scheduler:send_take_medication_reminders`

`bundle exec rake scheduler:send_refill_reminders`

`bundle exec rake scheduler:send_perform_strategy_reminders`

`bundle exec rake scheduler:send_meeting_reminders`

#### Letter Opener

The gem `letter_opener` enables test e-mails to be sent without actually sending
an e-mail accidentally to someone through SMTP.

You can disable this gem when you deploy the app by commenting it out.

```
# gem "letter_opener", :group => :development
```

You can read more about this gem [here](https://github.com/ryanb/letter_opener).
</details>

# Running the App

Create the development and test databases:

```bash
bin/rake db:setup db:test:prepare
```

Run `rake slugs:slugify` to update existing entries in the database with slugs
(e.g. `moments/fun-slug`)

Start the local server:
```
bin/start_app
```

To view the app, go to `http://localhost:3000`.

To debug on an Android device, please follow these [steps](https://developers.google.com/web/tools/chrome-devtools/remote-debugging/).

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

# Accessing the Database

```
rails db
```

Note that `ifme_test` is used when running unit tests.

# Best Practices

Yay, things are up and running! Please review our [Best Practices](https://github.com/ifmeorg/ifme/wiki/Developers#best-practices) next. 