These instructions pick up where [PreparingADevelopmentEnvironment](PreparingADevelopmentEnvironment) left off.

## 1) Change to the psap folder:

`$ cd ~/Projects/psap` (or wherever you put the application)

## 2) Start PostgreSQL

### Automatically at login (consumes about 50MB of RAM constantly)

Start: `$ launchctl load ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist`

Stop: `$ launchctl unload ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist`

### *OR* one time only

`$ postgres -D /usr/local/var/postgres`

Type ctrl+C or close the terminal window to stop it.

## 3) Seed the database:

`$ bundle exec rake db:setup`

(This will wipe out any user data that already exists.)

## 4) Start the built-in web server:

`$ bin/rails server`

This command won't stop running; just leave the terminal window open, and type ctrl+C or close it to stop it.

# Accessing the website

## From the same computer:

Open [http://localhost:3000/](http://localhost:3000/) in a web browser.

Sign in as "normal" or "admin" with password "password".

## From another device, like a phone:

1) Ensure that both the device and the server are on the same network.

2) Do a Spotlight search for "network utility" and open it.

3) Choose "Wi-Fi (enX)" in the pull-down menu.

4) Connect to that IP address in your device's web browser: http://x.x.x.x:3000

# Updating to the latest changes:

## Updating application code:

`$ git pull`

If you get any errors about missing gems, run `$ bundle install`.

If you get any errors about database migrations, run `$ bundle exec rake db:migrate.` This shouldn't harm any of the content in the database.

## Updating static HTML content (CIDG, advanced help, user manual)

`$ bundle exec rake psap:seed_static_content`