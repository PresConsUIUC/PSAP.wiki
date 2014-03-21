Here is a crash course on installing Ruby 2.1.1 with Rails 4.x for development purposes. There are actually multiple ways to do it; these are merely examples:

### Mac
    Install Xcode from the App Store
    $ sudo gem update rails
    $ sudo gem install rails

### Linux Mint
    In the terminal window, go to Edit -> Profile Preferences
    Choose the Title and Command tab
    Check "Run command as a login shell"
    Click close, open a new terminal window, and close that one

    $ sudo apt-get --force-yes install build-essential openssl \
      libreadline6 libreadline6-dev curl git-core zlib1g zlib1g-dev \
      libssl-dev libyaml-dev libsqlite3-0 libsqlite3-dev sqlite3 \
      libxml2-dev libxslt-dev autoconf libc6-dev ncurses-dev automake \
      libtool bison
    $ sudo apt-get install curl
    $ curl -L https://get.rvm.io | bash -s stable --rails --autolibs=enabled
    $ echo '[[ -s "$HOME/.rvm/scripts/rvm" ]] \
      && . "$HOME/.rvm/scripts/rvm" # Load RVM function' >> ~/.bash_profile
    $ source ~/.bash_profile
    $ sudo apt-get install nodejs
    $ rvm install 2.1.1
    $ rvm use --default 2.1.1
    $ gem install rails
    $ bundle install