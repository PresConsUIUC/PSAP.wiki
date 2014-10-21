PSAP is configured to use Capistrano for deployment. At UIUC, it runs in
Passenger Standalone, reverse-proxied behind Apache.

See [here](https://wiki.cites.illinois.edu/wiki/display/libit/psap.library.illinois.edu) for information about the psap.library.illinois.edu VM.

See [here](https://wiki.cites.illinois.edu/wiki/display/libit/psap-stage.library.illinois.edu) for information about the psap-stage.library.illinois.edu VM.

You must change the secret key when you deploy. The command `rake secret`
generates a new random secret you can use. Copy it from the console output to
a file called `.secret` in the application root.

Initially, only one user exists: an administrator with username of `admin` and
password `password.` Immediately after deploying, you should log in as this
user and change the password.
