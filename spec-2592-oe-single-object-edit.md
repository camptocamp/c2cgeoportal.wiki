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

Tools that will not be added (noteworthy):

 * Theme selector
 * Search

## Layout

Will be the same as the `desktop_alt` application, with the exception of the query results being shown in a `FeatureWindow` instead of a `FeatureGrid`.

## Theme selection & Layers

The application will not have any theme selector.  Instead, as single theme is configured in the main controller  (option through the template of the main directive) which is loaded by the application.  All layers of the theme are loaded 'as-is'.


## BackgroundLayer selector

The application will introduce the background layer selector tool. How it's added will be similar to the GMF desktop applications.


## Editing panel

The editing panel should be active (opened), by default.