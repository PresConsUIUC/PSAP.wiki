These instructions pick up where [PreparingADevelopmentEnvironment](PreparingADevelopmentEnvironment) left off. Once that is complete, the following instructions will get the application running in development mode.

## 1) Start PostgreSQL:

### Automatically at boot

Start: `$ sudo launchctl load -w /Library/LaunchDaemons/org.macports.postgresql94-server.plist`

Stop: `$ sudo launchctl unload /Library/LaunchDaemons/org.macports.postgresql94-server.plist`

### One time only

`$ sudo su postgres -c '/opt/local/lib/postgresql94/bin/pg_ctl -D /opt/local/var/db/postgresql94/defaultdb start'`

## 2) Seed the database:

`$ bundle exec rake db:setup`

## 3) Start the built-in web server:

`$ rails server`

This command won't stop running; just leave the terminal window open, and type ctrl+C or close it to stop it.

## 4) Go to [http://localhost:3000/](http://localhost:3000/) in a web browser.

Sign in as "normal" or "admin" with password "password".

### Using another device, like a smartphone, as a client:

1) Ensure that both the device and the server are on the same network

2) Start the PSAP application as usual as in step 3 above

3) In a terminal window, type 'ifconfig', look for the entry labeled "en1", and note the IP address ("inet")

4) Connect to it on port 3000 in your device's web browser: x.x.x.x:3000

# In the future, to update to the latest changes:

`$ git pull`

`$ bundle exec rake db:setup`

During this step, if you get an error about the database being in use, you might have to stop the web server (see above) and try again.

If you get any errors about missing gems, run `$ bundle install`.