These instructions pick up where [PreparingADevelopmentEnvironment](PreparingADevelopmentEnvironment) left off.

## 1) Change to the psap folder

`$ cd ~/Projects/psap` (or wherever you put the application)

## 2) Start the application

`$ bin/rails server`

This command won't stop running; just leave the terminal window open, and type ctrl+C or close it to stop it.

If you get any errors about missing gems, run `$ bundle install`.

If you get any errors about database migrations, run `$ bundle exec rake db:migrate`.

# Accessing the website

## From the same computer:

Open [http://localhost:3000/](http://localhost:3000/) in a web browser.

Sign in as `normal` or `admin` with password `password`.

## From another device, like a phone:

1) Ensure that both the device and the server are on the same network.

2) Do a Spotlight search for "network utility" and open it.

3) Choose "Wi-Fi (enX)" in the pull-down menu.

4) Connect to that IP address in your device's web browser: http://x.x.x.x:3000/

# Updating to the latest changes

## Updating the application to the latest version from GitHub

`$ git pull`

## Updating static HTML content (CIDG, advanced help, user manual)

`$ git pull`

`$ bundle exec rake psap:seed_static_content`

## Updating assessment questions

Ask @adolski about this.

# Resetting user data

`$ bundle exec rake db:setup`

(This will wipe out any user data that already exists.)