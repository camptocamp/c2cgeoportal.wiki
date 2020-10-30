## Features

* [ ] Actuellement : interrogation WMS GetFeatureInfo sur clic et WFS GetFeature sur boîte
* [ ] Mais pose des problèmes de cohérence : résultats différents selon la méthode utilisée
* [ ] Il va donc falloir remettre en cause le comportement de l'outil
* [ ] Et actuellement deux modes pour l'outil ""boîte"" : shift drag ou bouton
* [ ] À remettre en cause aussi probablement

## Layout


## External Resources


## Architecture

### WFS getFeature

- Create a new format for WFS Filter encoding. We decided to implement it in ol3, because we need to update the `writeGetFeature` from WFS format.
- Add support of WFS in `ngeoQuerier`
  - create `wfsSource` object on `ngeoQuerier` sources (no spec yet on this object)
  - add `issueWFSGetFeatureRequest` that parse all layers, check for `wfsSource` on them and call the request.
- See what need to be done as well for the `ngeoQueryResult`, is the format of this object still adapted ?
- Create a `desktopDisplayQueries` directive

### Querying

We should use WFS GetFeature on map click instead of WMS GetFeatureInfo if WFS is available for the layer.
For query Box, we use WFS GetFeature.

WFS GetFeature is available if
- layer is queryable
- wfsSupport is true
- maybe we should check scale range as well ?

To handle the querying we need a `desktopQuery` directive (probably in gmf, depends on overall specificity).
- listen on map click or drag end to call `ngeoQuerier`
- the querier dispatch, depending of layer config, to right service (WFS or WMS)
- result are stored same way in `ngeoQueryResults`

The `ngeoQuerier` must be changed to manage both kind of service. Also, need to check the input(if it's a point or an array).
- if point we send either WMS GFI or WFS GF (with a small bbox around the clicked point)
- if array we send WFS GF only

For both GFI and GF, one request per layer will be send. We can then manage count and result separatly and improve user experience.

## Configuration


## Implementation Examples


## Exit-criteria

* Do a Ctrl drag.
* All the feature in the box should be in the results.
* If using with the grid we should have a message like:
  maximal number of results (200) - number of results: 7454 - 136 results (in the current tab) 

## Documents
