# Specifications for "ObjectEditing: Edit Tools"

See https://github.com/camptocamp/c2cgeoportal/issues/2594


## Features

 * [x] Geometry modifications using vertices
 * [x] Draw/Add geometry
 * [x] Draw triangle
 * [x] Erase by drawing
 * [x] Geometry modifications using other source
  * [x] Copy from
  * [x] Delete from
 * [x] Undo
 * [x] Delete feature
 * [x] Save
 * [x] Save on close
 * [x] Styling
 * [x] Refresh WMS layer


## Additionnal features

Here's a list of additionnal features that are a bit technical, but still required to do.

 * [ ] Proper CSS styling of the tools
 * [ ] Make the radius of the triangles configurable
 * [ ] Use the proper configuration to obtain the queryable layers (currently, all queryable layers are returned)
 * [ ] Limit the list of queryable layers to only those of the same geometry type as the feature being edited
 * [ ] The list of queryable layers should be hidden and only shown when using the "Copy from" or "Delete from" tools.
 * [ ] Make an 'instersect' query before executing a delete process to avoid pushing 'blank' change states of geometries


## Multi geometries are required

The OE application requires the saved geometries to be "multi".  So, the tools will expect the types to be multi.

Trying to load a feature in a layer that is not defined as multi should be considered an error.

For the purpose of making this doc simple, all geometries are considered multi.


## JSTS: a JavaScript library to manipulate geometries

The OE tools will require manipulation of geometry, such as: merge, intersect, etc. It would be best to use a client-side library for this to allow a simpler way to undo the changes.

Library: JSTS

 * https://github.com/bjornharrtell/jsts
 * http://bjornharrtell.github.io/jsts/
 * https://www.npmjs.com/package/jsts
 * http://openlayers.org/en/latest/examples/jsts.html
 * http://bjornharrtell.github.io/jsts/1.2.1/doc/


## Main editing directive

We will have a directive responsible of assembling all the components required to do the tool.  This will be the `gmf-objectediting` directive.  It will be responsible of:

 * getting the feature
 * creating the `gmf-objecteditingtools` directive
 * create the `ol.interaction.Modify` interaction
 * ~~create the `ngeo.interaction.Rotate` interaction~~ (not needed as we do not have a right click, but might be needed in the future -> influences the next point.)
 * make sure only one of the above two can be active at a time
 * manage the save, delete and undo actions (detailed later in this doc.)
 * manage the saving on close (detailed later in this doc.)
 * collect the list of layers that can be used for copy (copy from, delete from)
 * managing the style of the feature

To get the feature, the `gmf-objecteditingmanager` service will be injected and its `getFeature` method called. That is the point of entry of the directive. No feature means no editing.  A feature IS returned with an empty geometry if call to the server was made and no feature was found.


## Geometry modifications using vertices

**All geometry types**

When the application loads, the feature is centered on the map and is already "selected", i.e. its vertices are already shown and ready to be moved around. That is the default 'state'.  Activating any other tool removes the vertices.  When no tool is active, the vertices reappear.

A `ol.interaction.Modify` is the interaction always active by default when none of the others are active and the feature is always considered selected in that case.

Note: if at any moment we have a multi geometry that contains 2 polygons that don't intersect with one an other, at any moment when modifying a vertex if the two polygons intersect, we merge them together.


## Editing tools

All of the editing tools (buttons) will be assembled into a single directive: `gmf-objecteditingtools`.  The directive will be responsible of:

 * creating all tools, each taking the form of child directives
 * managing the activation of only one of the tools at a time
 * applying what to do with each features returned by each tool, for example with the draw tool, the `gmf-objecteditingtools` will be responsible of picking the feature drawn and merge/add it to the existing feature
 * ~~managing the style of the feature~~ See `gmf-objectediting` instead.

The directive will have an `active` property to make it exclusive with the modify feature interaction.

The directive will receive as arguments:

 * active {boolean}
 * copyLayers {Array.<ngeo.TreeCtrls>}
 * feature (ol.Feature)

Todo: style of the buttons


## Editing tool: Draw/Add Geometry

**All geometry types**

The tool activates a `ol.interaction.Draw` for points or `ngeo.interaction.Measure` for linestrings and polygons.  The type of geometry being drawn is the same as the type of geometry of the feature, but single (not multi). When the drawing is finished, the drawing is either:

 * added to the multi geom if it doesn't interects with it
 * merged to the multi geom if it intersects with it

**Technical details**

Directive: `gmf-objecteditingtooldraw`

We'll create a `gmf-objecteditingtooldraw` directive, in which it will create a `gmf-createfeature` directive that's responsible of drawing the features.  When the drawing is completed, the `gmf-objecteditingtooldraw` will merge or add it to the existing feature.

After a draw, the tool is ~~immediately deactivated, making the modify interaction back to being active. This is done by the `gmf-objecteditingtools` directive.~~ kept active.


## Editing tool: Draw triangle

**Polygon only**

After activating the tool, a click on the map creates a pre-defined sized triangle feature on the map.  When the drawing is completed, the triangle is merged to the existing polygon(s) if it intersects with it or added to the multi geometry if it doesn't.

After a draw, the tool ~~is immediately deactivated, making the modify interaction back to being active.~~ is kept active.

**Technical details**

Directive: `gmf-objecteditingtooldrawregularpolygonfromclick`

We'll create a new interaction in **ngeo**: `ngeo.interaction.DrawRegularPolygonFromClick`.  It will need to be configured with:

 * radius: {number} The radius size in resolution units of the polygon to create
 * angle: {number|undefined} The angle of the polygon to create
 * sides: {number|undefined} The number of sides. Defaults to `3`.  Must be >= 3.

To create the regular polygon: https://github.com/openlayers/ol3/blob/v3.18.2/src/ol/interaction/draw.js#L792-L797

On click on the map, the polygon is created internally and propagated using events, like any other "Draw" interaction.

We'll create a `gmf-objecteditingtooldrawregularpolygonfromclick` directive responsible of creating the interaction and setting its options.

After a draw, the tool is ~~immediately deactivated, making the modify interaction back to being active. This is done by the `gmf-objecteditingtools` directive.~~ is kept active.


## Editing tool: Eraser

**All geometry types**

After activating the tool, the user can draw a polygon on the map.  Once the drawing is completed, if it intersects with the exiting geometry, the section that intersects is deleted. There is **no** transaction made to the server at this point.

**Technical details**

Directive: `gmf-objecteditingtooleraser`

A `ngeo.interaction.MeasureArea` will be used to draw the geometry. The action to detect the intersections and delete will be done by the `gmf-objecteditingtools` directive.



## Editing tool: Copy or Delete from

After activating any of the "Copy from" or "Delete from" tool, a drop-down list of layers is shown.  The user can then select one of the layers from the list. The selected layer is the one the request is made from. The user can then click on the map at the location of a feature from the selected layer. A WMS GetFeatureInfo request is made, which returns the geometry that is then used to do the action:

 * Delete from: if the geometry intersects with a part of the exiting feature, what intersects is deleted. Otherwise, nothing happens.
 * Copy from: if the geometry intersects with a part of the existing feature, it is merged with it. Otherwise, it is added to it.

If no geometry was returned, do nothing.

**Technical details**

Directive: `gmf-objecteditingtoolcopy`

The same directive is defined twice for the same purpose: fetch the feature using WMS GetFeatureInfo.  The merge/add/delete actions are made by the `gmf-objecteditingtools` directive.

The list of layers that can be used to copy with is built like this:

 * on theme initial load, we fetch ALL layers that are queryable AND that have specific config set in ALL themes
 * the list is static, i.e. it doesn't change even if we toggle on/off layers in the tree or if we load a different theme in the tree
 * the user can select a layer name from the list and click on the map at a location without the layer being visible or without it being even in the tree


The WMS GetFeatureInfo requests are made by the directive itself.

**Question**: ~~It often happens that we want to be able to do WFS requests from a specific layer. It happened in the snapping service. We could have a new kind of service for that in which we would do the request using promises and return the features. The code that called the request is reponsible of doing whatever it wants with the features returned.  Thoughts?~~
 * ~~in general yes, good point! Here we are using WMS GetFeatureInfo though, but maybe there is the same situation with the query.~~
 * Conclusion: The WMS queries will be made internally (no special service will be made).

## State

This part is technical only.

We will always have a `ol.Feature` object with a geometry set OR null. The geometry is null when: we're opening the app with a new feature OR after we deleted a feature.  This determines that the next SAVE request has to be an insert.  After a first save, the next ones are updates.

To manage this, we'll use an inner property `featureState` in the directive with possible values:

 * `new`
 * `existing`


Note: the new/existing handling should be done identically as in the standard editing.
 * answer from @adube: Not exactly. With the standard editing, we don't have an id. In ObjectEditing, we do.


## Action: Undo

Clicking on the "undo" action button will revert the last unsaved change that was made to the geometry. Each click go back to the previous unsaved change. When there are no longer any changes, the button is disabled. 

**Technical details**

The `gmf-objectediting` is responsible of watching any modifications that happen to the feature, by any mean. When a change happens, a copy of the geometry in its current state is added to an array: `geometryChanges`.  When the 'undo' action is clicked, we set a flag that tells the directive not to push the next change, that being: set the geometry of the feature to the last one in the array. Then, remove the last change from the array.

Each tool have an easy way to detect the change, i.e. it is applied once when the tool is done drawing/fetching the feature and the `gmf-objecteditingtools` applying it.  For the `ol.interaction.Modify`, that's different. A move of a pixel would register a change. To avoid having too many changes, we'll apply them only after a short delay, after a "modification".

Note: We are not sure if the geometry is modified on each mouse move in `ol.interaction.Modify`. To investigate.

After registering each change from the `ol.interaction.Modify` interaction, we need to check if there are geometries that intersects with one an other. If that's the case, then merge.  We can even replace the last change with this new one to avoid having 2 steps for this.


## Action: Delete feature

When clicking on this action button, first a confirmation message is shown. On confirmation, a DELETE request is sent to delete the feature on the server-side completely.  After doing that, the modifications are cleared (it's not possible to undo after that).

**Technical details**

We'll keep the `ol.Feature` anyway, but we'll set its geometry to `null`.

~~Note: It is important that we call this "delete feature" and not "delete all".~~ Done

## Action: Save

Clicking on this action button launches a request to save the current modifications. The button is enabled only if there are modifications. After saving, the modifications are cleared.

**Technical details**

The `gmf-editfeature` service will be used to do the save transaction.

**Questions**

 * ~~We need to make sure that MultiGeometry are supported by the server. Does it?~~ GeoMapFish supports multi geometries, yes.
 * ~~Does the 'user' (role) need to be sent with the save transaction?~~ No.  We're already logged in so no need to.


## Save on close

When closing the page, unsaved modifications are saved.

**Technical details**

The `gmf-objectediting` will be responsible of doing this.  On "unload" event of the page, a save request is immediately made. A request is only made if there are unsaved modifications. Having a `ol.Feature` object with its geometry null is not considered having unsaved modifications.


## Styling

Unsaved modifications have to be drawn differently than the saved objects.

 * saved modifications (no modifications made): color is green
 * unsaved modifications: color is red

Note: that all the components of the multi geometry are all of the same color. For example, if we start with a geometry containing a single polygon, it is green.  If we use the Draw tool to add a second polygon next to it, both become red.  Reverting removes the second polygon and we're back to green, or saving instead would make both polygons green.

The fill color must have transparency.

**Technical details**

Modification states will be managed in the `gmf-objectediting` directive. The default style is: "saved modifications". As soon as there are unsaved modifications, we change the style to "unsaved modifications".

We'll store the modifications in an array. We'll watch that array. If empty: no modifications, else there are. We apply the style according to that.


## Refresh WMS layer

After save, the according WMS layer must be refreshed.
