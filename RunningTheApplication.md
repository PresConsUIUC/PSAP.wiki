These instructions pick up where [PreparingADevelopmentEnvironment](PreparingADevelopmentEnvironment) left off.

## Homebrew

### 1) Start PostgreSQL

#### Automatically at login

Start: `$ launchctl load ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist`

Stop: `$ launchctl unload ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist`

#### One time only

`$ postgres -D /usr/local/var/postgres`

### 2) Seed the database:

`$ bundle exec rake db:setup`

(This will wipe out the PSAP database if it already exists.)

### 3) Start the built-in web server:

`$ rails server`

This command won't stop running; just leave the terminal window open, and type ctrl+C or close it to stop it.



## MacPorts

### 1) Start PostgreSQL:

#### Automatically at boot

Start: `$ sudo launchctl load -w /Library/LaunchDaemons/org.macports.postgresql94-server.plist`

Stop: `$ sudo launchctl unload /Library/LaunchDaemons/org.macports.postgresql94-server.plist`

#### One time only

`$ sudo su postgres -c '/opt/local/lib/postgresql94/bin/pg_ctl -D /opt/local/var/db/postgresql94/defaultdb start'`

### 2) Seed the database:

`$ bundle exec rake db:setup`

(This will wipe out the PSAP database if it already exists.)

### 3) Start the built-in web server:

`$ rails server`

This command won't stop running; just leave the terminal window open, and type ctrl+C or close it to stop it.

----

## Accessing the website

### From the same computer:

Open [http://localhost:3000/](http://localhost:3000/) in a web browser.

Sign in as "normal" or "admin" with password "password".

### From another device, such as a smartphone:

1) Ensure that both the device and the server are on the same network

2) Do a Spotlight search for "network utility" and open it

3) Choose "Wi-Fi (enX)" in the pull-down menu

4) Connect to that IP address in your device's web browser: http://x.x.x.x:3000

## In the future, to update to the latest changes:

`$ git pull`

`$ bundle exec rake db:setup`

During this step, if you get an error about the database being in use, stop the web server (see above) and try again.

If you get any errors about missing gems, run `$ bundle install`.

If you get any errors about database migrations, run `$ bundle exec rake db:migrate.` This shouldn't harm any of the content in the database.