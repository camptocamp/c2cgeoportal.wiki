## Features

* [ ] Non-flush mode have to be implemented as in GM 1.6 (maybe a different plugins)

## Layout

In the "add" mode, there's no visual information telling that a theme as been added. It should behave the same as the "standard" theme selector but without the "active" style.

The tree should show a message talking about "groups" instead of themes.
For example: "The groups 'group 1', 'group 2' as already been added".
Note: the theme selector is not responsible of managing the messages.

## External Resources


## Architecture


## Configuration
 * `gmf-layertree-flush-mode`: Enable the flush mode. Default is true, if false enable the add mode

## Implementation Examples
http://geoportail-demo.epfl.ch/
login: pierre.giraud@camptocamp.com / FP1234

## Exit-criteria

* Select a "Theme".
* The "Theme" should be added.
* The `/theme/<theme>` shouldn't be added in the URL.
* Select an other "Theme".
* The new "Theme" should be added and the previous one should stay.
* Reselect on of the previous "Theme".
* A message should be visible, and ... hidden after a moment.

## Documents