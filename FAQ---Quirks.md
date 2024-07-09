## Lando not working when it was before

I had the tooling that was provided by the drupal10 recipe just stop working all together. I could rename the project and it started working again. For things like this, I highly recommend deleting files for your project name in ~/.lando/cache/[project-name].*
See also https://docs.lando.dev/help/purging-containers.html