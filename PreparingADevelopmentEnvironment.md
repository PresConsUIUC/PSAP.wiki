These instructions will assist in getting the PSAP application running on your local machine. They are intended to be as quick as possible.

## OS X

### Preparing your environment

#### 1) Install Xcode

[https://developer.apple.com/xcode/downloads/](https://developer.apple.com/xcode/downloads/)

#### 2) Install a package manager

You could choose Brew instead, but these instructions use MacPorts. Follow the instructions in the "Quickstart" section here: [https://www.macports.org/install.php](https://www.macports.org/install.php)

#### 3) Install dependencies:

`$ sudo port install git`

`$ sudo port install ImageMagick`

`$ sudo port install ffmpeg +x264 +a52`

`$ sudo port install postgresql94-server`

#### 4) Set up PostgreSQL:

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

#### 5) Install RVM:

`$ sudo port install curl`

`$ \curl -sSL https://get.rvm.io | bash -s stable`

`$ source ~/.bash_profile`

#### 6) Install Ruby 2.1.1

`$ rvm install ruby-2.1.1`

If you get a message about "permission denied" related to `/etc/openssl`, ignore it.

#### 7) Install Bundler

`$ gem install bundler`

#### 8) Check out the PSAP code:

`$ git clone https://github.com/PresConsUIUC/PSAP.git psap`

`$ cd psap`

#### 9) Install the gems required by the application:

`$ bundle config build.pg --with-pg-config=/opt/local/lib/postgresql94/bin/pg_config`

`$ bundle install`

#### 10)

`$ cp config/database.template.yml config/database.yml`

### Getting mail to work (optional)

This is optional; if you skip it, you can still log in and explore 99% of the application's functionality.

At this point, the application is installed and ready to run, with one exception: if you want outgoing emails to work -- necessary for new user signups, user account email address changes, and password resets:

1) `$ cp config/mail.template.yml config/mail.yml`

2) Open `config/mail.yml` and add your own settings. (If you are on the project, these already exist; contact a project member for more information.)

### Running the application

#### 1) Start PostgreSQL:

`$ sudo launchctl load -w /Library/LaunchDaemons/org.macports.postgresql94-server.plist`

The above command will start PostgreSQL **and** make it start up every time your computer boots. To stop that:

`$ sudo launchctl unload /Library/LaunchDaemons/org.macports.postgresql94-server.plist`

#### 2) Seed the database:

`$ bundle exec rake db:setup`

#### 3) Start the built-in web server:

`$ rails server`

This command won't stop running; just leave the terminal window open, and type ctrl+C or close it to stop it.

#### 4) Go to [http://localhost:3000/](http://localhost:3000/) in a web browser.

Sign in as "normal" or "admin" with password "password".

### In the future, to update to the latest changes:

`$ git pull`

`$ bundle exec rake db:setup`

***

## Linux

This hasn't been written yet, but the steps are substantially the same as OS X with the substitution of `apt-get` or `yum` etc. commands for MacPorts commands.