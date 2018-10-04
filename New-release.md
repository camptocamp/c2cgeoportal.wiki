## In ngeo
* Change the version to `2.4.0-dev.x` in the `package.json`
* `git add package.json`
* `git commit -m "Do the release 2.4.0-dev.x"`
* `git tag 2.4.0-dev.x`
* `git push origin 2.4.0-dev.x`
* Wait that Travis build

## In c2cgeoportal
* Change the ngeo version to `2.4.0-dev.x` in the `geoportal/package.json`
* `git add geoportal/package.json`
* `git commit -m "Update ngeo to version 2.4.0-dev.x"`
* `git tag 2.4.0.dev.x`
* `git push origin 2.4.0.dev.x`
* Wait that Travis build

## In demo
https://camptocamp.github.io/c2cgeoportal/master/integrator/upgrade_application.html#from-a-version-2-3-and-next

Before step 12:

* Manually edit the `checker_url` (port ind entry point) in the `project.yaml` file.
* `./docker-run rm /build/c2ctemplate-cache.json`
* `./docker-run --home make --makefile=<user>.mk docker-compose.yaml`

At the end run `./scripts/publish <instance>` to publish it on the demo 2.4.

## For 2.3

https://camptocamp.github.io/c2cgeoportal/2.3/integrator/upgrade_application.html#from-a-version-2-3-and-next

Then update the global project

Send release email