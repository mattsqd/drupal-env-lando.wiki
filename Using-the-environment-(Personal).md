This project is just Lando with some additional helpers. All normal Lando commands can be run, however, do not start Lando until you have run:

`./robo.sh lando:init` once.

That command steps you through some different personal functionality that you can set up. If you'd like to run any of them again, you can use:

`./robo.sh | grep ' 'lando:`

The most interesting command is `./robo.sh lando:set-personal-services`. This will let you turn on things like a mail capture and database admin.

Also of note is `./robo.sh lando:duplicate-project`. This will let you create another separate environment for the same project. In this way, you can work on features or pull requests concurrently without breaking your current environment. 