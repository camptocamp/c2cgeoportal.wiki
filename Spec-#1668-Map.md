# Info Bar
## Features

* [ ] Information bar like in Lux.
* [ ] Scale shooser.
* [ ] Coordinate chooser - mouse coordinates.
* [ ] Mouse coordinates
  - Lié à l'ajout du bouton i dans l'interface (comme dans Luxembourg et les mockups de Pierre)
  - Le chiffrage inclut l'implémentation de la barre d'information
  - La barre en elle même n'a pas été designée par Pierre
  - Est-ce que cette barre est dans les layout T et M ?
* [ ] Elevation (optional).
* [ ] Display contextual information on right click.
* [ ] Desktop.


* [ ] Scale change ??
  - Non designé par Pierre
  - Deux modes actuellement : clic et hover
  - A-t-on vraiment besoin d'avoir deux modes ?
  - Le chiffrage suppose qu'on a qu'un mode

## Layout

https://pgiraud.github.io/ngeo/design_map_info/examples/contribs/gmf/apps/desktop/
Code: https://github.com/camptocamp/ngeo/compare/master...pgiraud:design_map_info?expand=1

Elements in the bar should be static (stay in place) as much as possible (for example update of coordinates should not change the position of other elements). It's weird to see elements moving while hovering the map.
It's important to use a monospace font for mouse position display.

![screenshot from 2016-03-11 17 31 48](https://cloud.githubusercontent.com/assets/319774/13708489/28c9be62-e7af-11e5-9048-42bfc38a9318.png)


![screenshot from 2016-03-11 17 32 53](https://cloud.githubusercontent.com/assets/319774/13708521/4f23c3fa-e7af-11e5-83d3-c98975bf51d0.png)


## External Resources


## Architecture


## Configuration


## Implementation Examples


## Exit-criteria


## Documents

