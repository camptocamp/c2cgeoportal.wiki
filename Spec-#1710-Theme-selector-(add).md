## Features

* [ ] Non-flush mode have to be implemented as in GM 1.6 (maybe a different plugins)

## Layout

See Questions section below.

[WIP]



## External Resources


## Architecture


## Configuration


## Implementation Examples


## Exit-criteria


## Documents

## Questions

**Do we want to keep the "remove" group from tree feature?**

[PGD] We currently cannot tell users which themes are currently loaded since we don't really load themes but groups. And a theme can be several groups. If we don't allow group removal it would be possible to have a list of loaded themes.
But then there will be an issue with the permalinks since permalinks don't know nothing about themes.

**What messages should be displayed**

[PGD] "Theme changed", "Theme added", "Theme already added"?

**What should happen when clicking on a theme already added?**

Problem: what does theme already added mean?
See ![](http://i.imgur.com/gdMN5pz.gif)

**Do we need to tell which themes have already been added?**

![](https://cloud.githubusercontent.com/assets/319774/13317933/2bee124e-dbb8-11e5-94bc-4fe99813e249.png)

![screenshot from 2016-02-25 11 47 27](https://cloud.githubusercontent.com/assets/319774/13317950/471ce716-dbb8-11e5-8f51-6ead304f9b96.png)

![screenshot from 2016-02-25 11 48 16](https://cloud.githubusercontent.com/assets/319774/13317953/4df29bee-dbb8-11e5-93e2-05c9bed8b11c.png)