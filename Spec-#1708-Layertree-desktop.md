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

## Layout

![page_layertree 13](https://cloud.githubusercontent.com/assets/319774/14014826/526077e2-f1b5-11e5-801f-bd9220f8a524.png)

### Collapse / expand

Groups can be collapsed or expanded using the chevron arrow.

![page_layertree_-_collapse 14](https://cloud.githubusercontent.com/assets/319774/14019380/ce4a75c0-f1d2-11e5-9458-077a66d0086d.png)


### Not selected & not visible at current scale

![page_layertree_1 14](https://cloud.githubusercontent.com/assets/319774/13913653/30858eb4-ef49-11e5-93fa-501cf70d6794.png)

### Loading

![page_layertree_-_loading 14](https://cloud.githubusercontent.com/assets/319774/14019252/1ef4b612-f1d2-11e5-9277-eb14b3665ebd.png)

A loading (animated) icon replaces the "state" icon when the layer is loaded.

### Reordering

![layertree_-_reorder](https://cloud.githubusercontent.com/assets/319774/13913362/3a16a830-ef46-11e5-8403-6e77338c3d33.png)

The reordering of groups can be done by drap&drop. The handle is the group header (ie. clicking anywhere in the header bar except on buttons).

The cursor changes when hovering the group header (grab).

The cursor changes when the group is dragged (grabbing).

### Extra actions

Additional actions are available by clicking on the "cog" icon.

![layertree_-_group_actions](https://cloud.githubusercontent.com/assets/319774/13913358/37f880b4-ef46-11e5-9cc3-5f02622d8f39.png)

For leaf nodes, the actions button is displayed only on hover.

![layertree_-_layer_actions](https://cloud.githubusercontent.com/assets/319774/13913360/38f08a0c-ef46-11e5-82fd-63cfdbd40cb5.png)

The possible extra actions are:
 - opacity/transparency,
 - deletion,
 - more info (metadata),
 - zoom to,
 - show/hide legend,

The list of actions may differ from one node to an other.

### Time data

For groups or layers with time parameter, a "clock" icon should appear along with the label.

The icon tells the user that the corresponding "layer" has a specific behavior. When clicked a popover with a time slider or a time picker appears.

![layertree_-_time_group](https://cloud.githubusercontent.com/assets/319774/13913364/3c681d12-ef46-11e5-9127-9d76371842cf.png)
![layertree_-_time_layer](https://cloud.githubusercontent.com/assets/319774/13913366/3e60a530-ef46-11e5-86f0-6295505788d9.png)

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
