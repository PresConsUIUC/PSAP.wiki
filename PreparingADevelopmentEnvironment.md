These instructions will assist in getting the PSAP application running on your local machine. They are intended to be as quick as possible.

## OS X

### Preparing your environment

#### 1) Install a package manager

You could choose Brew instead, but these instructions use MacPorts. Follow the instructions in the "Quickstart" section here: [https://www.macports.org/install.php](https://www.macports.org/install.php)

#### 2) Install Git:

`$ sudo port install git`

#### 3) Install ImageMagick:

`$ sudo port install ImageMagick`

#### 4) Install PostgreSQL:

`$ sudo port install postgresql94-server`

#### 5) Set up PostgreSQL:

`$ sudo mkdir -p /opt/local/var/db/postgresql94`

`$ sudo chown -R postgres:postgres /opt/local/var/db/postgresql94`

`$ sudo mkdir -p /opt/local/var/log/postgresql94`

`$ sudo chown -R postgres:postgres /opt/local/var/log/postgresql94`

`$ sudo -u postgres /opt/local/lib/postgresql94/bin/initdb -D /opt/local/var/db/postgresql94/defaultdb`

Change the postgres user's locale:

`$ sudo su - postgres`

`$ cat <<EOT >> ~/.profile`

`export LC_ALL=en_US.UTF-8`

`export LANG=en_US.UTF-8`

`EOT`

`$ source ~/.profile`

Start the server:

`$ sudo su postgres -c '/opt/local/lib/postgresql94/bin/pg_ctl -D
/opt/local/var/db/postgresql94/defaultdb start'`

Create a psap user:

`$ /opt/local/lib/postgresql94/bin/psql`

`postgres=# UPDATE pg_database SET datistemplate=false`
`WHERE datname='template1';`

`postgres=# DROP DATABASE Template1;`

`postgres=# CREATE DATABASE template1 WITH OWNER=postgres ENCODING='UTF-8'` `LC_COLLATE='en_US.UTF-8' LC_CTYPE='en_US.UTF-8' TEMPLATE template0;`

`postgres=# UPDATE pg_database SET datistemplate=true WHERE` `datname='template1';`

`postgres=# CREATE USER psap WITH password 'psap';`

`postgres=# ALTER USER psap CREATEDB;`

`postgres=# \q`

#### 6) Install RVM:

`$ sudo port install curl`

`$ \curl -sSL https://get.rvm.io | bash -s stable`

`$ source ~/.bash_profile`

#### 7) Install Ruby 2.1.1

`$ rvm install ruby-2.1.1`

If you get a message about "permission denied" related to `/etc/openssl`, ignore it.

#### 8) Install Bundler

`$ gem install bundler`

Or, if it complains about permissions:
`$ sudo gem install bundler`

#### 9) Check out the PSAP code:

`$ git clone https://github.com/PresConsUIUC/PSAP.git psap`

`$ cd psap`

#### 10) Install the gems required by the application:

`$ bundle install`

#### 11)

`$ cp config/database.yml.template config/database.yml`

### Getting mail to work (optional)

At this point, the application is installed and ready to run, with one exception: if you want outgoing emails to work -- necessary for new user signups, user account email address changes, and password resets:

1) Copy `config/mail.template.yml` to `config/mail.yml`

2) Open `config/mail.yml` and add your own settings. (If you are on the project, these already exist; contact a project member for more information.)

The above is optional; if you skip it, you can still log in and explore 99% of the application's functionality.

### Running the application

#### 1) Start PostgreSQL:

`$ sudo su postgres -c '/opt/local/lib/postgresql94/bin/pg_ctl -D /opt/local/var/db/postgresql94/defaultdb start'`

#### 2) Seed the database:

`$ bundle exec rake db:setup`

#### 3) Start the built-in web server:

`$ rails server`

This command won't stop running; just leave the terminal window open.

#### 4) Go to [http://localhost:3000/](http://localhost:3000/) in a web browser.

Sign in as "normal" or "admin" with password "password".

### Stopping the application:

1) Stop Rails:

ctrl+c in the terminal window from which you launched `rails server`.

2) Stop PostgreSQL:

`sudo su postgres -c '/opt/local/lib/postgresql94/bin/pg_ctl -D /opt/local/var/db/postgresql94/defaultdb stop'`

### In the future, to update to the latest changes:

`$ git pull`

`$ bundle exec rake db:setup`


***

## Linux

This hasn't been written yet, but the steps are substantially the same as OS X with the substitution of `apt-get` or `yum` etc. commands for MacPorts commands.
