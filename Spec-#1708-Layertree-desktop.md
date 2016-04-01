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

![layertree_2](https://cloud.githubusercontent.com/assets/319774/14109644/5009dc4c-f5c3-11e5-8677-16649dfd8c59.png)

### Collapse / expand

Groups can be collapsed or expanded using the chevron arrow.

![layertree_2_-_collapse](https://cloud.githubusercontent.com/assets/319774/14109861/58d7d8c8-f5c4-11e5-9548-87c69374bf6f.png)


### Not selected & not visible at current scale

When the groups or layers are not selected, they are grayed out (opacity is lowered).

When some of but not all the layers of a group are selected, the group state icon is specific.

When a layer is not visible at current scale, the label is in italic and a magnifier icon appears after the layer label. A click on the icon zooms the map to visibility (ideally with transition effect).

![page_layertree_2_-_selected__in_scale 26](https://cloud.githubusercontent.com/assets/319774/14202125/96d652d8-f7f6-11e5-813b-ceff4f0df037.png)

### Loading

![layertree_2_-_loading](https://cloud.githubusercontent.com/assets/319774/14109996/f9cff8d2-f5c4-11e5-885e-90f88682838f.png)

A loading (animated) icon replaces the "state" icon when the OpenLayers layer(s) is loading.

### Reordering

![layertree_2_-_reorder](https://cloud.githubusercontent.com/assets/319774/14110059/2b5587c8-f5c5-11e5-9e49-b63d380b3280.png)

The reordering of groups can be done by drap&drop. The handle is the group header (ie. clicking anywhere in the header bar except on buttons).

The cursor changes when hovering the group header (grab).

The cursor changes when the group is dragged (grabbing).

### Extra actions

Additional actions are available by clicking on the "cog" icon.

![layertree_2_-_group_actions](https://cloud.githubusercontent.com/assets/319774/14110079/4736a31e-f5c5-11e5-84a7-1b628c8b1d32.png)

For leaf nodes, the actions button is displayed only on hover.

![layertree_2_-_layer_actions](https://cloud.githubusercontent.com/assets/319774/14110081/48bbd13c-f5c5-11e5-9e33-7c0ad8d1f66d.png)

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

![layertree_2_-_time_group](https://cloud.githubusercontent.com/assets/319774/14110097/5ebb7f96-f5c5-11e5-9810-9c6f9e2aa6d9.png)
![layertree_2_-_time_layer](https://cloud.githubusercontent.com/assets/319774/14110098/5ebbee9a-f5c5-11e5-8baf-1259c9b0fe19.png)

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
