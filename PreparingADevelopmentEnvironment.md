These instructions will help you get a development instance of the PSAP application running on your Mac. If you have a choice, the Brew method is simpler, but if you are already using MacPorts, go ahead and use that.

# OS X 10.10 with Homebrew

## Preparing your environment

### 1) Install the Xcode Command Line Tools

(If you already have Xcode installed, you can skip this step.)

Open up a Terminal window and type `gcc`. This will cause an alert to pop up asking you to install the tools. Click Install. If no alert pops up, continue.

### 2) Install Homebrew

If Homebrew is already installed, skip this step. Otherwise, follow the instructions on the [Brew home page](http://brew.sh).

### 3) Install dependencies:

(All the lines that begin with `$` mean that you have to type them into a Terminal window, found in `/Applications/Utilities`.)

`$ brew install git`

`$ brew install ImageMagick`

`$ brew install ffmpeg --with-x264 --with-a52`

`$ brew install postgres`

`$ initdb /usr/local/var/postgres`

To start PostgreSQL at login, follow the instructions it gives you. Otherwise, it will be explained how to start and stop it manually later. (This saves a meager amount of RAM when you're not using it.)

### 4) Install RVM:

`$ \curl -sSL https://get.rvm.io | bash -s stable`

`$ source ~/.bash_profile`

### 5) Install Ruby

`$ rvm install ruby-2.1.1`

### 6) Install Bundler

`$ gem install bundler`

### 7) Check out the PSAP code:

`$ git clone https://github.com/PresConsUIUC/PSAP.git psap`

`$ cd psap`

### 8) Install the gems required by the application:

`$ bundle install`

### 9) Configure PSAP to use the database

`$ cp config/database.template.yml config/database.yml`

`$ open config/database.yml -a /Applications/TextEdit.app`

In the `development:` and `test:` sections, change `username:` to your OS X username, and leave `password:` blank. Then File --> Save.

## Getting mail to work (optional)

This is optional; if you skip it, you can still log in and explore 99% of the application's functionality.

At this point, the application is installed and ready to run, with one exception: if you want outgoing emails to work -- necessary for new user signups, user account email address changes, and password resets:

1) `$ cp config/mail.template.yml config/mail.yml`

2) Open `config/mail.yml` and add your own settings. (If you are on the project, these already exist; contact a project member for more information.)

## Running the application

See [RunningTheApplication](RunningTheApplication).

----

# OS X 10.10 with MacPorts

## Preparing your environment

### 1) Install the Xcode Command Line Tools

(If you already have Xcode installed, you can skip this step.)

Open up a Terminal window and type `gcc`. This will cause an alert to pop up asking you to install the tools. Click Install. If no alert pops up, continue.

### 2) Install MacPorts

If MacPorts is already installed, skip this step. Otherwise, follow the instructions in the "Quickstart" section here: [https://www.macports.org/install.php](https://www.macports.org/install.php)

### 3) Install dependencies:

(All the lines that begin with `$` mean that you have to type them into a Terminal window, found in Applications/Utilities/Terminal.)

`$ sudo port install git`

`$ sudo port install ImageMagick`

`$ sudo port install ffmpeg +x264 +a52`

`$ sudo port install postgresql94-server`

### 4) Set up PostgreSQL:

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

### 5) Install RVM:

`$ sudo port install curl`

`$ \curl -sSL https://get.rvm.io | bash -s stable`

`$ source ~/.bash_profile`

### 6) Install Ruby 2.1.1

`$ rvm install ruby-2.1.1`

If you get a message about "permission denied" related to `/etc/openssl`, ignore it.

### 7) Install Bundler

`$ gem install bundler`

### 8) Check out the PSAP code:

`$ git clone https://github.com/PresConsUIUC/PSAP.git psap`

`$ cd psap`

### 9) Install the gems required by the application:

`$ bundle config build.pg --with-pg-config=/opt/local/lib/postgresql94/bin/pg_config`

`$ bundle install`

### 10) Configure PSAP to use the database

`$ cp config/database.template.yml config/database.yml`

## Getting mail to work (optional)

This is optional; if you skip it, you can still log in and explore 99% of the application's functionality.

At this point, the application is installed and ready to run, with one exception: if you want outgoing emails to work -- necessary for new user signups, user account email address changes, and password resets:

1) `$ cp config/mail.template.yml config/mail.yml`

2) Open `config/mail.yml` and add your own settings. (If you are on the project, these already exist; contact a project member for more information.)

## Running the application

See [RunningTheApplication](RunningTheApplication).
