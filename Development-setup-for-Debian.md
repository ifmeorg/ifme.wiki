## Assumptions
* You have **admin privileges** (i.e., sudo as root) for your Debian installation (or you can get assistance from someone who does)
* Your Debian installation can run servers/daemons via **systemd**.
* You use **bash**.
* You have **GitHub** account.

## Before you begin
* If you haven't already, install **git** using your preferred package management tool.
* If using a GUI terminal (e.g., Gnome Terminal, Guake), set the default shell command to `/bin/bash`.

## Get the code
1. Get your own **fork** the main GitHub repo for _if me_.
2. **Clone** your fork to your system.
3. [Set the upstream remote][upstream] to the main repo (so you can pull recent changes).

## Get PostgreSQL
1. Install the latest Debian package for PostgreSQL.
2. Also install the **posgresql-server-dev** package for that version and **libpq-dev**; you'll need these later to build database-related gems.
3. Run `ps -Af | grep postgres` to check whether the server was started during installation.
4. If not, refer to the PostgreSQL documentation for [Starting the Database Server][pg-start] (you may need to select your version at the top of the page).

## Get Ruby & Rails
Follow Digital Ocean's [tutorial to install RVM, Ruby, and Rails][rvm] with the versions indicated in [`README.md`](https://github.com/julianguyen/ifme/blob/master/README.md#installation).

## Get the required gems
Follow instructions in the following [`README.md`](https://github.com/julianguyen/ifme/blob/master/README.md#installation) sections as written (hint:expand the sub-heading `Install Ruby on Rails`:
* Gems: After updating or installing Ruby
* Updating An Existing Rails Installation
* Install Gems

Errors may occur while building/installing gems because additional software is needed (e.g., g++). Read any error messages carefully, install the necessary Debian package(s), and try again. Also pay close attention to any post-install messages. Some gems may need additional software at run-time that wasn't required for installation (e.g., graphviz for ruby-graphviz).

## Configure and run if me
Instructions in [`README.md`](https://github.com/julianguyen/ifme/blob/master/README.md#configuration-files) from **Configuration Files** onward can be followed as written.

## Database errors
The instructions for [PostgreSQL Bad Connection][pg-bad] may be help resolve various database errors you might encounter. If you're still having problems, try setting `PSQL_HOST="localhost"` in `config/env/test.env` and `config/env/development.env`.

[pg-bad]: https://github.com/julianguyen/ifme/blob/master/Errors.md#postgresql-bad-connection
[upstream]: https://help.github.com/articles/configuring-a-remote-for-a-fork/
[pg-start]: https://www.postgresql.org/docs/9.6/static/server-start.html
[rvm]: https://www.digitalocean.com/community/tutorials/how-to-install-ruby-on-rails-with-rvm-on-debian-8