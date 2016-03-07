## Features

* [ ] Non-flush mode have to be implemented as in GM 1.6 (maybe a different plugins)

## Layout

In the "add" mode, there's no visual information telling that a theme as been added.

See Questions section below.

[WIP]



## External Resources


## Architecture


## Configuration


## Implementation Examples


## Exit-criteria

* Select a "Theme".
* The "Theme" should be added.
* The `/theme/<theme>` shouldn't be added in the URL.
* Select an other "Theme".
* The new "Theme" should be added and the previous one should stay.
* Reselect on of the previous "Theme".
* A message should be visible, and ... hidden after a moment.

## Documents

## Questions

**What should happen when clicking on a theme already added?**

Problem: what does theme already added mean?
See ![](http://i.imgur.com/gdMN5pz.gif)

Answer: The tree should show a message talking about "groups" instead of themes.

For example: "The groups 'group 1', 'group 2' as already been added".

**Do we need to tell which themes have already been added?**

Answer: No