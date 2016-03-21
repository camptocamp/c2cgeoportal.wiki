## Features

Be aware of the flush and non-flush modes DESKTOP : Transparency, Zoomto, Metadata, Legend, Timeslider options as in GM 1.6

 * [x] Ajout de couches WMS
 * [x] Selectionner / deselectionner la couche
 * [x] Ajout de couches WMTS
 * [x] Visible par défaut
 * [x] Grisé quand pas visible
 * [x] Zoom sur visibilité
 * [ ] Ouverture / fermeture des groupes
 * [ ] Définir Ouverture par défaut
 * [x] Icon de la couche
 * [x] Affichage de la legende
 * [x] Legende ouverte par défaut
 * [ ] Definir l'opacité "layer interne"
 * [ ] Definir l'opacité "layer externe"
 * [ ] WMS-time curseur
 * [ ] WMS-time date picker
 * [ ] Defninir l'ordre
 * [ ] <s>Ajout de couches depuis le Full-text search</s>
 * [x] Metadonnée
 * [ ] <s>Layer disclamer ?</s>
 * [ ] Loading icon
 * [ ] Remove Layers block

## Questions

 * In 1.6, the actions buttons are only visible on mouse over; they are always visible in 2.0. Is it correct?
 * Is the remove layer group button always present ? or it depends on the flush/add mode ?


## Layout


## External Resources


## Architecture

### Node actions 

_The goal of this section is to talk about which Bootstrap component, **popover** or **dropdown**, we should use to show node actions to the user._

<img width="240" alt="capture d ecran 2016-03-17 a 14 25 20" src="https://cloud.githubusercontent.com/assets/8366681/13847209/4cb232d6-ec4c-11e5-9b3c-0068be99fadc.png">

**Popover**

_Strength:_

* The popover component seems to compute automatically its position to be displayed correctly

<img width="241" alt="capture d ecran 2016-03-17 a 14 35 13" src="https://cloud.githubusercontent.com/assets/8366681/13847462/918a5374-ec4d-11e5-89ca-9c31eccc146f.png">
![capture d ecran 2016-03-17 a 14 36 42](https://cloud.githubusercontent.com/assets/8366681/13847478/b5bfbe5a-ec4d-11e5-88b7-0c8703fd6f4e.png)

The second screenshot has been taken at the bottom of the HTML page. As shown, the popover content is expanded on the right and toward the top.

* There is a property called placement which accept a value named "auto". Therefore the component chooses itself if it should be displayed on the right, left, bottom, top of its anchor point.

_Weakness:_

*  There is no configuration to dismiss the popover **only** by clicking anywhere on the page but its content.

**Dropdown**

_Strength:_

_Weakness:_

* Dropdown component doesn't compute the space remaining to the bottom of the page. We must compute by ourself and decide to use a "dropdown" or a "dropup" regarding its position 

![capture d ecran 2016-03-17 a 14 49 45](https://cloud.githubusercontent.com/assets/8366681/13847852/853473be-ec4f-11e5-8eab-18c4545ad10a.png)

### UI Components

We probably need components like:
* https://github.com/angular-ui/ui-date
* https://github.com/angular-ui/ui-slider

## Configuration


## Implementation Examples


## Exit-criteria


## Documents
