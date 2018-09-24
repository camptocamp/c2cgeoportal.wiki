## In ngeo
* Change the version to `2.4.0-dev.x` in the `package.json`
* `git add -p`
* `git commit -m "Do the release 2.4.0-dev.x"`
* `git tag 2.4.0-dev.x`
* `git push origin 2.4.0-dev.x`
* Wait that Travis build

## In c2cgeoportal
* Change the ngeo version to `2.4.0-dev.x` in the `geoportal/package.json`
* `git add -p`
* `git commit -m "Do the release 2.4.0.devx"`
* `git tag 2.4.0.devx`
* `git push origin 2.4.0.devx`
* Wait that Travis build

## In demo
https://camptocamp.github.io/c2cgeoportal/master/integrator/upgrade_application.html#from-a-version-2-3-and-next