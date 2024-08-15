Use the navigation on the right to learn more about the environment. Sections will be labeled either:
* Shared: These are commands that effect the environment for all. These are things that will cause code changes that will be committed.
* Personal: These are commands that only effect ones own machine.

# Installation (Shared)

This project is just one module in the parent project, [Drupal Env](https://github.com/mattsqd/drupal-env). Installation steps can be found in [the wiki](https://github.com/mattsqd/drupal-env/wiki). Please follow it's installation steps to continue. It should guide you through the steps of allowing you to choose this project as a local environment.

More information:
* [Post installation tasks](/mattsqd/drupal-env/wiki/Post-installation) (from the Drupal Env parent project):
* [Configuring the environment](/mattsqd/drupal-env-lando/wiki/Configuring-the-environment-(Shared))

# Starting the environment (Personal)

Required software:

* https://getcomposer.org/ (Version 2 installed locally)
* https://lando.dev/download/ (Must be using the latest)

Running this command will get you started immediately `composer install && ./robo.sh lando:init`
That is only required the first time. Afterwards you will use: `./composer.sh` instead of `composer`. And starting Lando is the same as any other Lando project: `lando start`.

More information:
* [Using the environment](/mattsqd/drupal-env-lando/wiki/Using-the-environment-(Personal))
* [Xdebug](/mattsqd/drupal-env-lando/wiki/XDebug-(Personal))
* [FAQ/Quirks](/mattsqd/drupal-env-lando/wiki/FAQ---Quirks)



