# Specifications for "ObjectEditing: Editing of a Single Object"

## Features

 * [ ] Base setup for JavaScript code
 * [ ] Base setup for Style (Less) code
 * [ ] Build tool adjustments (JavaScript, Less, Css)
 * [ ] Application for "Edition" with the following tools:
  * [ ] West and East panels
  * [ ] 2 empty tools on the right panel for future Query and Editing
  * [ ] Layer tree in the West
  * [ ] BaseLayer switcher
 * [ ] Theme selection

We do not remove any specific tools for the moment, as long as it does not interfere with the single object editing.

## Layout

Will be the same as the `desktop` application (and not with `desktop_alt`, because the standard configurations are normally put into `desktop`), with the exception of the query results being shown in a `FeatureWindow` instead of a `FeatureGrid`.

Note: we are aiming to implement the tools for editing, and the integration / config at the customer is secondary at this stage.


## BackgroundLayer selector

The application will introduce the background layer selector tool. How it's added will be similar to the GMF desktop applications.


## Editing panel

The editing panel should be active (opened), by default.