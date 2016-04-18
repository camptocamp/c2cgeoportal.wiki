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

### Query BOX

- Create `ngeoQuerier` wfs sources for the queries.
- Implement a method (in a specific service or in `ngeoQuerier`) to transform wfs sources into WFS Filter Encoding BBOX and build the XML post content of the GetFeature request.
- Issue the request with the given BBOX.


## Configuration


## Implementation Examples


## Exit-criteria

* Do a Ctrl drag.
* All the feature in the box should be in the results.
* If using with the grid we should have a message like:
  maximal number of results (200) - number of results: 7454 - 136 results (in the current tab) 

## Documents

