# Features
* Define start and end point (and show them on the map)
* Calculate route between points using an [OSRM backend](http://project-osrm.org/)
* Reverse start and end point (to calculate the return route)
* Move start and end point on the map
* Display route in map and route details (duration & distance) in panel
* Select a different routing profile (for example: car, bike)

# Layout
## Define start and end point / Calculate route between points
### Draw start location
The user has to click the button next to the start location input to enable the draw interaction.
![Enable drawing to set start point](https://user-images.githubusercontent.com/621371/26967429-76fed2ce-4cfe-11e7-8bb4-f20c9b476763.png)

Then, the user can click on the map to set the start location:
![Set start point on map](https://user-images.githubusercontent.com/621371/26967391-576d1ede-4cfe-11e7-9d38-0231cf9bf671.png)

Then, the user has to click the button to start drawing the end location:
![Enable drawing of end point](https://user-images.githubusercontent.com/621371/26967394-576f0d2a-4cfe-11e7-91b9-f757113f4156.png)

By clicking on the map, the end point is set. This triggers the automatic calculation of the route.
![Set end point, route gets calculated](https://user-images.githubusercontent.com/621371/26967390-576ad3ae-4cfe-11e7-91e6-e5de3ce705bb.png)

Additional information like duration and distance of the route appear in the routing panel.

If a better description for the start and/or end point exists, the coordinates in the input element get replaced by it. This waypoint name is part of the OSRM response.


## Reverse start and end point
### Before
![reverse-before](https://user-images.githubusercontent.com/621371/26969010-7b5323ba-4d04-11e7-8eb6-74b217a3736f.png)
### After
![reverse-after](https://user-images.githubusercontent.com/621371/26969009-7b367dbe-4d04-11e7-95ab-3f1b5437b3e2.png)


## Move start and end point on the map
TODO

## Select a different routing profile
TODO
