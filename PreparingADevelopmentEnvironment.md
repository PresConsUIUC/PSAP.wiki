These instructions are provided to assist in getting the PSAP application running on your local machine. 

## OS X

### Preparing your environment

#### 1) Install a package manager

These instructions use MacPorts. Follow the instructions in the "Quickstart" section here: [https://www.macports.org/install.php](https://www.macports.org/install.php)

#### 2) Install Git:

`$ sudo port install git`

#### 3) Install MySQL:

`$ sudo port install mysql56`

#### 4) Install RVM:

`$ sudo port install curl`

`$ \curl -sSL https://get.rvm.io | bash -s stable`

Then, close your terminal window and open another one.

#### 5) Install Ruby 2.1.1

`$ rvm install ruby-2.1.1`

#### 6) Install Bundler

`$ gem install bundler`

Or, if it complains about permissions:
`$ sudo gem install bundler`
#### 7) Check out the PSAP code:

`$ git clone https://github.com/PresConsUIUC/PSAP.git psap`

`$ cd psap`

#### 8) Install the gems required by the application:

`$ bundle install`

#### 9)

`$ cd config`

`$ ln -s database.yml.template database.yml`

`$ cd ..`

### Running the application

#### 1) Seed the database:

`$ bundle exec rake db:setup`

#### 2) Start the built-in web server:

`$ rails server`

This command won't stop running; just leave the terminal window open.

#### 3) Go to [http://localhost:3000/](http://localhost:3000/) in a web browser.

Sign in as "normal" or "admin" with password "password".

### In the future, to update to the latest changes:

`$ git pull`

`$ bundle exec rake db:setup`


***

## Linux Mint
(This is all outdated)

In the terminal window, go to Edit -> Profile Preferences (or right-click in the window and go to Profiles -> Profile Preferences)

Choose the Title and Command tab

Check "Run command as a login shell"

Click close, open a new terminal window, and close that one

    $ sudo apt-get install build-essential openssl \
      libreadline6 libreadline6-dev curl git-core zlib1g zlib1g-dev \
      libssl-dev libyaml-dev libsqlite3-0 libsqlite3-dev sqlite3 \
      libxml2-dev libxslt-dev autoconf libc6-dev ncurses-dev automake \
      libtool bison
    $ curl -L https://get.rvm.io | bash -s stable --rails --autolibs=enabled
    $ source ~/.bash_profile
    $ sudo apt-get install nodejs
    $ rvm install 2.1.1
    $ rvm use --default 2.1.1
    $ gem install rails