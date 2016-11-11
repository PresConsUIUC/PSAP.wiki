These instructions will help you get a development instance of the PSAP application running on your Mac.

# Preparing your environment

## 1) Install the Xcode Command Line Tools

(If you already have Xcode installed, you can skip this step.)

Open up a Terminal window and type `gcc`. This will cause an alert to pop up asking you to install the tools. Click Install. If no alert pops up, continue.

## 2) Install Homebrew

If Homebrew is already installed, skip this step. Otherwise, follow the instructions on the [Brew home page](http://brew.sh).

## 3) Install dependencies:

(All the lines that begin with `$` mean that you have to type them into a Terminal window, found in `/Applications/Utilities`.)

`$ brew install git`

`$ brew install ImageMagick`

`$ brew install ffmpeg --with-x264 --with-a52 --with-libvpx --with-libvorbis`

`$ brew install postgres`

## 4) Set up PostgreSQL

`$ initdb /usr/local/var/postgres`

`$ ln -sfv /usr/local/opt/postgresql/*.plist ~/Library/LaunchAgents`

`$ launchctl load ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist`

This will cause PostgreSQL to be started every time you log in to your Mac. When you are permanently done using the PSAP, do:

`$ launchctl unload ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist`

## 5) Install RVM:

`$ \curl -sSL https://get.rvm.io | bash -s stable`

`$ source ~/.bash_profile`

## 6) Check out the PSAP code:

`$ git clone https://github.com/PresConsUIUC/PSAP.git psap`

`$ cd psap`

## 7) Install Ruby

`$ rvm install "$(< .ruby-version)"`

## 8) Install Bundler

`$ gem install bundler`

## 9) Install the gems required by the application:

`$ bundle install`

## 10) Configure the application

`$ cp config/database.template.yml config/database.yml`

`$ cp config/psap.template.yml config/psap.yml`

## 11) Get mail to work (optional)

At this point, the application is installed and ready to run, with one exception: if you want outgoing emails to work -- necessary for new user signups, user account email address changes, and password resets:

1) `$ cp config/mail.template.yml config/mail.yml`

2) Open `config/mail.yml` and add your own settings. (If you are on the project, these already exist; contact a project member.)

# Running the application

See [RunningTheApplication](RunningTheApplication).