If you would like to go through the entire configuration of Lando again, please use:

`./robo.sh lando-admin:init`

If you would like to run through just one of the items called by the above, you can see what commands are available with:

`./robo.sh | grep ' 'lando-admin:`

Most notably, if you'd like to update your node, search, or cache service use: `./robo.sh lando-admin:set-optional-shared-services`

If you'd like to update the services that are part of the Lando Drupal recipe (PHP, database, web server): `./robo.sh lando-admin:set-required-shared-services`