## Features

* [ ] Non-flush mode have to be implemented as in GM 1.6 (maybe a different plugins)

## Layout

In the "add" mode, there's no visual information telling that a theme as been added. It should behave the same as the "standard" theme selector but without the "active" style.

Also, no name of "current theme" should be displayed since it's not relevant.

<img width="650" alt="capture d ecran 2016-03-23 a 10 45 00" src="https://cloud.githubusercontent.com/assets/319774/13981676/c9e87510-f0e5-11e5-8c58-11cf70fb8504.png">

The tree should show a message talking about "groups" instead of themes.
For example: "The groups 'group 1', 'group 2' as already been added".
Note: the theme selector is not responsible of managing the messages.

## External Resources


## Architecture
Creation d'un nouveau service qui gère les groupes de couche. Ce service est configuré pour fonctionner un mode add ou flush.

Fonctions:
 - `setTheme(groups)`: ajoute ou remplace les groupes.
 - `addGroup(group)`: ajoute un group dans la liste existante (utilisé par le add_group du search)
 - `getGroups()`: ?

Ce service est utilisé par le layertree, le search, le permalink.
Il remplace l'utilisation de la variable `mainCtrl.theme` (a valider)

## Configuration

## Exit-criteria

* Select a "Theme".
* The "Theme" should be added.
* The `/theme/<theme>` shouldn't be added in the URL.
* Select an other "Theme".
* The new "Theme" should be added and the previous one should stay.
* Reselect on of the previous "Theme".
* A message should be visible, and ... hidden after a moment.
* Translations are made

## Documents