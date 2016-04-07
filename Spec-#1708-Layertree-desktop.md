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
![layertree_2](https://cloud.githubusercontent.com/assets/319774/14202627/53fb4fe2-f7f9-11e5-8e54-2028230cb9a7.png)

### Collapse / expand

Groups can be collapsed or expanded using the chevron arrow.

![layertree_2_-_collapse](https://cloud.githubusercontent.com/assets/319774/14202625/53fa266c-f7f9-11e5-9c72-38ba4e5eefca.png)


### Not selected & not visible at current scale

When the groups or layers are not selected, they are grayed out (opacity is lowered).

When some of but not all the layers of a group are selected, the group state icon is specific.

When a layer is not visible at current scale, the label is in italic and a magnifier icon appears after the layer label. A click on the icon zooms the map to visibility (ideally with transition effect).

![layertree_2_-_selected__in_scale](https://cloud.githubusercontent.com/assets/319774/14202628/540bb77e-f7f9-11e5-8dfd-b83d44da6e9f.png)
### Loading

![layertree_2_-_loading](https://cloud.githubusercontent.com/assets/319774/14202623/53f97a14-f7f9-11e5-84d1-d353906e3f40.png)

A loading (animated) icon replaces the "state" icon when the OpenLayers layer(s) is loading.

### Reordering

![page_layertree_2_-_reorder 27](https://cloud.githubusercontent.com/assets/319774/14353840/30ce5ae6-fcdb-11e5-8e98-5bdcc0a1a0ef.png)
![page_layertree_2_-_reorder_dragging 28](https://cloud.githubusercontent.com/assets/319774/14353852/39c37582-fcdb-11e5-88d2-f66e4d0918b5.png)
![layertree_2_-_reorder](https://cloud.githubusercontent.com/assets/319774/14202624/53f9bc68-f7f9-11e5-80e1-9de2c264f542.png)

The reordering of groups can be done by drap&drop. The handle shows up when hovering the group header.

The grabbed group is collapsed while dragging.

A ghost block shows where the group can be dropped.

### Extra actions

#### Group

Actions icons (delete group, metadata information, additional parameters) appear on hover.

Additional parameters (transparency) are available by clicking on the "cog" icon.

![layertree_2_-_group_actions](https://cloud.githubusercontent.com/assets/319774/14202622/53f5f858-f7f9-11e5-8d11-00d2c365415c.png)

#### Leaf nodes

Actions icons (metadata information, additional parameters) appear on hover.

![page_layertree_2_-_layer_actions 29](https://cloud.githubusercontent.com/assets/319774/14203112/3a97a638-f7fc-11e5-9ca3-4ca0a03d1fa7.png)

The possible additional actions are:
 - opacity/transparency (if relevant ie. WMTS layers),
 - more info (metadata),
 - zoom to (if out of scale),
 - show/hide legend.

The list of actions may differ from one node to an other.

### Legend

Complete legend (when available) is displayed using a light gray background.

![page_layertree_2_-_legend 30](https://cloud.githubusercontent.com/assets/319774/14202974/6910de36-f7fb-11e5-9689-4ae8fecbe612.png)

A "hide legend" link appears on hover.

![page_layertree_2_-_legend_hide 31 1](https://cloud.githubusercontent.com/assets/319774/14203175/9df23ca2-f7fc-11e5-8105-ffe4bcb0b2ef.png)

### Time data

For groups or layers with time parameter, a "clock" icon should appear along with the label.

The icon tells the user that the corresponding "layer" has a specific behavior. When clicked a popover with a time slider or a time picker appears.

![layertree_2_-_time_group](https://cloud.githubusercontent.com/assets/319774/14202629/540eccfc-f7f9-11e5-8865-9123809c2c33.png)
![layertree_2_-_time_layer](https://cloud.githubusercontent.com/assets/319774/14202630/540f6194-f7f9-11e5-8d4e-b54e2df4a4eb.png)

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

Check that the features will work correctly:

WMS:
 * [ ] Ajout de couches WMS
 * [ ] Selectionner / deselectionner la couche
 * [ ] Visible par défaut
 * [ ] Grisé quand pas visible
 * [ ] Zoom sur visibilité
 * [ ] Icon de la couche
 * [ ] Affichage de la legende
 * [ ] Legende ouverte par défaut
 * [ ] Definir l'opacité
 * [ ] WMS-time curseur
 * [ ] WMS-time date picker
 * [ ] Affichage de Metadonnée
 * [ ] Loading icon

Testes à effectuer sur un group pure WMS et mixte.

Groupes:
 * [ ] Ouverture / fermeture des groupes
 * [ ] Définir Ouverture par défaut
 * [ ] Defninir l'ordre
 * [ ] Remove Layers block

WMTS
 * [ ] Loading icon
 * [ ] Ajout de couches WMTS
 * [ ] Selectionner / deselectionner la couche
 * [ ] Visible par défaut
 * [ ] Icon de la couche
 * [ ] Affichage de la legende
 * [ ] Legende ouverte par défaut
 * [ ] Definir l'opacité
 * [ ] Affichage de Metadonnée


## Documents
