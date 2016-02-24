## Features

* [ ] On the search field we can search for coordinates
* [ ] We can search with different coordinates system (configurable)
* [ ] We use the application extent (configurable) to see if the coordinate system is valid
* [ ] The user should be able to inverse the coordinate
* [ ] Add a symbol for point
* [ ] Add a symbol for coordinate

Remarque:
With the projection system 21781, 2056, 4326 and by inversion the coordinates we never had a coverage in the Switzerland :-)


## Layout

To be defined (with and without groups...)

## External Resources

no

## Architecture

We probably need a service that do the "multi projection" recognition and conversion because it will be also used by the permalink and the API.

## Configuration

* List of coordinate system
* Style to display the coordinate
* Style to display the point
* Application extent? if we can't get it from the map

## Implementation Examples
* https://map.veloland.ch/


## Exit-criteria


## Documents

