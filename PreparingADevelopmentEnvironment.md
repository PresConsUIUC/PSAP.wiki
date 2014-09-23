These instructions are provided to assist in getting the PSAP application running on your local machine using a SQLite3 database for easy setup.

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

`$ source ~/.bash_profile`

#### 5) Install Ruby 2.1.1

`$ rvm install ruby-2.1.1`

If you get a message about "permission denied" related to `/etc/openssl`, ignore it.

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

`$ cp config/database.yml.template config/database.yml`

### Getting mail to work (optional)

At this point, the application is installed and ready to run, with one exception: if you want outgoing emails to work -- necessary for new user signups, user account email address changes, and password resets:

1) Copy `config/mail.template.yml` to `config/mail.yml`

2) Open `config/mail.yml` and add your own settings. (If you are on the project, these already exist; contact a project member for more information.)

The above is optional; if you skip it, you can still log in and explore 99% of the application's functionality.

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

## Linux

This hasn't been written yet, but the steps are substantially the same as OS X with the substitution of `apt-get` or `yum` etc. commands for MacPorts commands.
