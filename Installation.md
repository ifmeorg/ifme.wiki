The app uses  **Ruby 3.1.4** and **Rails 7.0.8.1**. Please stick to these versions.

* [Developer Tools](https://github.com/ifmeorg/ifme/wiki/Developer-Tools)
* [Git Workflow](https://github.com/ifmeorg/ifme/wiki/Git-Workflow)
* [Common Dev Environment Errors](https://github.com/ifmeorg/ifme/wiki/Common-Dev-Environment-Errors)

# Dev Environment

<details>
  <summary>Docker [Works best for macOS (Apple Chip) and Windows users] (click to expand)</summary>

## Docker

### 🚀 Setting Up IfMe Locally with Docker

Hey there! 👋 I'll walk you through the step-by-step process of setting up IfMe locally in your development environment. All you need to do is to follow the process carefully, and you’ll have the app running in no time!

Before You Start, make sure you have:

* ✅ [Docker](https://www.docker.com) installed on your computer.
* ✅ [Docker Compose](https://docs.docker.com/get-started/get-docker/)  installed as well.

Once you’ve got that sorted, let’s get started! 🚀

***

### Step 1: Build the App (This Might Take a Bit)

First, open your terminal and run the following one-time command that builds the necessary images:
```
docker compose build
```
This step downloads all the necessary dependencies and sets up the environment. While it might take a few minutes, you can grab a coffee while it works. 

***

### Step 2: Setup the Database 

Now that the images for running the app are created, you will need to create the databases, run migrations, and seed test data:
```
docker compose run app bundle exec rake db:create
docker compose run app bundle exec rake db:migrate 
docker compose run app bundle exec rake db:seed
```
What these do?

* `db:create `→ Creates a fresh database.
* `db:migrate `→ Sets up all the necessary tables.
* `db:seed` → Fills your database with some test data.
*** 

### Step 3: Start the App 🎉

Now for the fun part—starting the application! Run:
```
docker compose up
```
This will launch IfMe on your local machine. 🚀 The first time might take a while, but after that, it’ll be much faster.

*** 
### (Optional) Step 4: Open a Shell Inside Docker
If you ever need to run additional commands inside the running app, you can open a shell by running:
```
docker compose -f docker-compose.yml -f docker-compose.test.yml run --rm app
```
This lets you interact with the app as if you were inside the container.

*** 

### Step 5: Fix Missing Styles (If Needed)

If your app is running but styles look broken or missing, don’t worry! You just need to generate the frontend assets. Run:
```
docker compose exec app bundle exec rails assets:precompile
```
This command creates the webpack_bundle.css file. Even though it’s already included in the Dockerfile, it needs to be rerun after the app starts to generate the assets properly. There might be a better way to automate this, but for now, this will get you up and running! 
*** 

### Troubleshooting: If Something Breaks 🛠️
If you get errors about gems being outdated, you can try rebuilding everything with:

```
docker compose build
```
This will refresh the setup and fix most issues.

*** 
### What’s Next?
If everything works, congratulations! Your local version of IfMe should now be up and running. Next, you might want to:

* Check the logs: Run `docker compose` logs -f to see what’s happening in real-time.
* Start contributing! Look for issues to work on and help improve IfMe.
</details>

<details>
 
   <summary>Locally [Works best for macOS (Intel) and Linux users] (click to expand)</summary>

## For Windows Subsystem for Linux (WSL) users

Setting the project up on the Linux installation within WSL is certainly possible. Please proceed by following all Linux instructions within your Linux environment on Windows. Because Windows and the Linux subsystem share ports, it's important that you don't have things like Postgres running on both environments concurrently, as that may prevent Linux from running the application properly.

Installation guidelines for WSL can be found [here](https://learn.microsoft.com/en-us/windows/wsl/install).


## For macOS users

Thank you @discombobulateme for putting together this summary of what the macOS installation looks like!

<details>
  <summary>Summary of macOS installation (click to expand)</summary>

<img src="https://github.com/ifmeorg/ifme/blob/main/public/wiki_images/macos-installation-map.png" usemap="#image-map" alt="Visual map of the macOS installation guide">

<map name="image-map">
    <area target="" alt="Setting up your developer environment" title="Setting up your developer environment" href="https://github.com/ifmeorg/ifme/wiki/Installation#dev-environment" coords="8,437,323,641" shape="rect">
    <area target="" alt="Install XCode direct from your Apple Store" title="Install XCode direct from your Apple Store" href="" coords="323,785,117,670" shape="rect">
    <area target="" alt="Click to install Ruby on Rail direct from their website" title="Click to install Ruby on Rail direct from their website" href="http://installrails.com/" coords="122,808,678,878" shape="rect">
    <area target="" alt="Install Ruby from terminal using the command: rvm install ruby-3.1.4" title="Install Ruby from terminal using the command: rvm install ruby-3.1.4" href="" coords="130,890,752,975" shape="rect">
    <area target="" alt="Make sure that you have a code editor, such as Atom or VCS installed" title="Make sure that you have a code editor, such as Atom or VCS installed" href="" coords="124,989,678,1053" shape="rect">
    <area target="" alt="Github project page" title="Github project page" href="https://github.com/julianguyen/ifme" coords="264,352,41,177" shape="rect">
    <area target="" alt="Fork the project repository" title="Fork the project repository" href="" coords="288,181,756,348" shape="rect">
    <area target="" alt="Clone the forked project into your computer, this will be your project folder" title="Clone the forked project into your computer, this will be your project folder" href="" coords="764,183,1166,346" shape="rect">
    <area target="" alt="Is highly recommended that you have Homebrew package manager installed" title="Is highly recommended that you have Homebrew package manager installed" href="http://brew.sh/" coords="336,606,1197,538" shape="rect">
    <area target="" alt="Install Git. If you have Homebrew you can install with the following command line: brew install git" title="Install Git. If you have Homebrew you can install with the following command line: brew install git" href="" coords="690,493,461,418" shape="rect">
    <area target="" alt="Install Yarn. If you have Homebrew you can install with the following command line: brew install yarn" title="Install Yarn. If you have Homebrew you can install with the following command line: brew install yarn" href="" coords="715,641,993,734" shape="rect">
    <area target="" alt="Install PostgreSQL. If you have Homebrew you can install with the following command line: brew install postgresql" title="Install PostgreSQL. If you have Homebrew you can install with the following command line: brew install postgresql" href="" coords="773,816,1034,995" shape="rect">
    <area target="" alt="To start PostgreSQL you can use the following command line: postgres -D /usr/local/var/postgres" title="To start PostgreSQL you can use the following command line: postgres -D /usr/local/var/postgres" href="" coords="1053,899,1386,993" shape="rect">
    <area target="" alt="Steps to follow to set up your project environment" title="Steps to follow to set up your project environment" href="" coords="1193,171,1463,515" shape="rect">
    <area target="" alt="Gems" title="Gems" href="" coords="1479,293,1683,338" shape="rect">
    <area target="" alt="1 Create a gem set. Use the command line: rvm gemset create chooseTheNameYouWant" title="1 Create a gem set. Use the command line: rvm gemset create chooseTheNameYouWant" href="" coords="1537,355,1873,412" shape="rect">
    <area target="" alt="2 Use gem set. Use the command line: rvm use 3.1.4@TheNameYouChoosed" title="2 Use gem set. Use the command line: rvm use 3.1.4@TheNameYouChoosed" href="" coords="1537,431,1873,482" shape="rect">
    <area target="" alt="3 Install bundler. Use the command line: gem install bundler:1.17.3" title="3 Install bundler. Use the command line: gem install bundler:1.17.3" href="" coords="1539,495,1866,554" shape="rect">
    <area target="" alt="4 Bundle install. Use the command line: bundle install" title="4 Bundle install. Use the command line: bundle install" href="" coords="1543,567,1862,627" shape="rect">
    <area target="" alt="Configure files instructions link" title="Configure files instructions link" href="https://github.com/ifmeorg/ifme/wiki/Installation#configuration-files" coords="1218,649,1904,748" shape="rect">
    <area target="" alt="Link with instructions on how to run the app" title="Link with instructions on how to run the app" href="https://github.com/ifmeorg/ifme/wiki/Installation#running-the-app" coords="1218,761,1531,814" shape="rect">
    <area target="" alt="To start the app, use the command line: bin/start_app" title="To start the app, use the command line: bin/start_app" href="" coords="1215,839,1358,886" shape="rect">
    <area target="" alt="To exit the app you can type: control + c keys" title="To exit the app you can type: control + c keys" href="" coords="1263,1002,1584,1068" shape="rect">
    <area target="" alt="To check the app running go to your browser and go to http://localhost:3000" title="To check the app running go to your browser and go to http://localhost:3000" href="" coords="1617,787,1873,1031" shape="rect">
</map>

Before following the next steps please install: 

### Install Xcode

Get it on your App Store, this should also install git for you.

### Install Homebrew

Install through the [Homebrew](http://brew.sh/) site or through the terminal: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/main/install.sh)"`.

### Install Yarn

`brew install yarn`

### Install Code Editor

This is up to your personal preference, though we highly recommend [Visual Code Studio](https://code.visualstudio.com/).

</details>

## PostgreSQL

If you are asked to create a new user, please follow these [instructions](https://github.com/ifmeorg/ifme/wiki/Common-Dev-Environment-Errors#postgresql-bad-connection).

<details>
  <summary>macOS (click to expand)</summary>

### macOS

Install via [Homebrew](http://brew.sh/)

`brew install postgresql`

then start the postgres server:

`postgres -D /usr/local/var/postgres`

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
  <summary>RVM [Intel] (click to expand)</summary>

### RVM

Assuming you have [RVM](https://rvm.io/rvm/install) installed, update to the
latest version

```
rvm get stable --autolibs=enable
```

**Close and re-open the terminal window**

```
rvm install ruby-3.1.4
```

Check that Ruby has been updated by running `ruby -v`.
</details>

<details>
  <summary>rbenv [Intel] (click to expand)</summary>

### rbenv [Intel]

Follow instructions for updating rbenv at the project's [GitHub](https://github.com/rbenv/rbenv).
Make sure you also upgrade `ruby-build` if you used Homebrew to install rbenv.

Run the following to install Ruby 3.1.4:

```
rbenv install 3.1.4
```
</details>

<details>
  <summary>rbenv [M1] (click to expand)</summary>
  
### rbenv [M1]
  
Install using rbenv. You can find the installation guide [here](https://github.com/rbenv/rbenv).

If you get an implicit function declaration error, run the command:

```
RUBY_CFLAGS="-Wno-error=implicit-function-declaration" rbenv install 3.1.4
```

Note: if you previously installed Ruby 3.1.4 with RVM, you must add this at the beginning of your $PATH in .zshrc:

```
/Users/username/.rbenv/shims:
```

Run `bundle update ffi sassc`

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
rvm use ruby-3.1.4@rails6.0.3.3 --create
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
use this feature in your local environment, please create your own account (create a Channels project),
generate keys, and update `PUSHER_APP_ID`, `PUSHER_KEY`, `PUSHER_SECRET`, and `PUSHER_CLUSTER` in
`config/env/test.env` and `config/env/development.env`.

#### Google OAuth 2.0 IDs

[Google OAuth 2.0 IDs](https://console.developers.google.com) is used for
OAuth (Sign in with Google) and Calendars (refill dates for Medications and meetings for Groups).

If you would like to use this feature in your local environment, please create
your own account, generate keys and update `GOOGLE_CLIENT_ID` and
`GOOGLE_CLIENT_SECRET` in `config/env/test.env` and `config/env/development.env`.

You'll need to activate both the Google+ API and the Contacts API for OAuth, and
the Calendar API for Calendars. Under the credentials tab, make sure to add the
Authorized redirect URI as `http://localhost:3000/users/auth/google_oauth2/callback`.
Note, you may have to hit the Save button twice for this to take effect.

We have a [wiki](https://github.com/ifmeorg/ifme/wiki/Setup-Google-Auth-for-Testing)
with step by step instructions if you get lost in the process.

#### Facebook OAuth 2.0 IDs

[Facebook OAuth 2.0 IDs](https://developers.facebook.com/) is used for
OAuth (Sign in with Facebook).

If you would like to use this feature in your local environment, please create
your own account, generate keys and update `FACEBOOK_APP_ID` and
`FACEBOOK_APP_SECRET` in `config/env/test.env` and `config/env/development.env`.

You'll need to activate the Facebook Login product. Under the settings button for Facebook Login, make sure to add the
Authorized redirect URI as `http://localhost:3000/users/auth/facebook/callback`.

#### Google API

[Google API](https://console.developers.google.com) is used for a location in the account profile and for saving Medication refill reminders to your calendar.

To get the location working, in the Maps API, enable the following:

* Directions API
* Distance Matrix API
* Geocoding API
* Maps Elevation API
* Maps JavaScript API
* Places API

To get the calendar working, enable the Google Calendar API.

If you would like to use these features in your local environment, please create]
your own account, generate keys and update `GOOGLE_API_KEY` in
`config/env/test.env` and `config/env/development.env`.

We have a [wiki](https://github.com/ifmeorg/ifme/wiki/Setup-Google-Auth-for-Testing)
with step by step instructions if you get lost in the process.

#### Cloudinary

[Cloudinary](https://cloudinary.com) is used to store profile pictures. If you
would like to use this feature in your local environment, please create your own account, generate keys, and update `CLOUDINARY_CLOUD_NAME`,
`CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`,  and `CLOUDINARY_SECURE_URL` in `config/env/test.env` and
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

If you have installed the app locally or through Vagrant, start the local server:
```
bin/start_app
```

If you have installed the app through Docker, start the local server:
```
docker compose up
```

To view the app, go to `http://localhost:3000`.

To debug on an Android device, please follow these [steps](https://developers.google.com/web/tools/chrome-devtools/remote-debugging/).

When trying to use [pry](https://github.com/pry/pry) debugger, you might notice that the server stops at the line where you added `binding.pry`, but you cannot see the rails console to actually interact with the debugger, as per [this issue](https://github.com/pry/pry/issues/1290). To go around this, you could:
1. Build assets:
```
bin/client.sh
```
2. In a separate terminal window, run the rails server:
```
bundle exec rails s -p 3000 -b '0.0.0.0'
```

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