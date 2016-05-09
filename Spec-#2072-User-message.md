## Features

* [ ] Having a way to display a user notification message

Can be used when:
* geolocation failure
* display the disclaimer.
* query an unqueryable layer (no queryable layer?).
* all? errors.
* ~~when a user is logged in~~ -> should be managed in the login panel
* ~~print failure~~ -> should be managed in the print panel
* ~~map query without results~~ -> should be managed in the results component (window or grid).
* ~~save success in the editing~~ -> should be managed in the dedicated panel.

## Layout

`validated`

![screenshot from 2016-03-14 14 21 52](https://cloud.githubusercontent.com/assets/319774/13745877/b8711e3c-e9f0-11e5-971f-da76580f7de6.png)
![screenshot from 2016-03-14 14 22 21](https://cloud.githubusercontent.com/assets/319774/13745879/b95d28a4-e9f0-11e5-81d7-95a8c2900d03.png)

Components should have their own messaging system as much as possible. For example, the login or print components show errors in their dedicated panel.

Any message (warnings, info, errors) should be displayed with a consistent style throughout the application. Developers should use the [bootstrap helper classes](http://getbootstrap.com/css/#helper-classes-colors) (or [alerts](http://getbootstrap.com/components/#alerts)) as much as possible.

![screenshot from 2016-05-04 16 19 28](https://cloud.githubusercontent.com/assets/319774/15016985/0589737c-1214-11e6-9bb6-cc60a0fd2f61.png)


The global notification system should be used when:
 - components don't have a dedicated panel,
 - when actions have an influence on several elements of the interface (layertree + map for example), 
 - when the message is global (geolocation error message).

If there are several messages at the same time, they will be displayed on top of each other. The latest below the oldest.

## External Resources

We can get inspiration from the notify service of geoportail v3.
https://github.com/Geoportail-Luxembourg/geoportailv3/blob/master/geoportailv3/static/js/notifyservice.js

## Architecture

We should probably have:
- something to manage a message that is display a certain time
- something to manage to display more than one message displayed at the same time
- less class to have the message at the good default places
- other less classes come from bootstrap

A `notifyService` same as https://github.com/Geoportail-Luxembourg/geoportailv3/blob/master/geoportailv3/static/js/notifyservice.js

But define a `service` instead of a `factory`, and add methods for danger, warning, success etc..

On notifier call, if a element is given then display in this element, otherwise display in body.

## Configuration

All kind of alerts should be supported (ie. http://getbootstrap.com/components/#alerts). The notify service should be able to be called with the type of alert.

## Implementation Examples


## Exit-criteria

* Open the example.
* Click on a button.
* A message will be display.
* Wait.
* The message will be hidden.
* Translations are made

## Documents

