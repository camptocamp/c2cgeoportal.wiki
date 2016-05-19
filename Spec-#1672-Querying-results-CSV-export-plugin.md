## Features

* [ ] Plug in system to add action function on grid view only
* [ ] CSV-Export (as existing in CGXP)

## Layout

`validated`

See https://github.com/camptocamp/c2cgeoportal/wiki/Spec-%231655-Result-in-a-grid

## External Resources


## Architecture

* We should do it as a plugin to be able to add more functionalities

## Configuration

* `csvSeparator`: Specifies the separator character for the exported CSV docs. Default is ',' (comma).
* `csvIncludeHeader`: Specifies if the header row has to be included in the CSV. Default is True.
* `csvQuote`: Specifies the character to delimit strings in the exported CSV docs. Default is '"' (double quote).
* `csvExtension`: The extension to use for the exported csv file. Default is 'csv'.
* `csvEncoding`:  encoding to use for the exported csv file. Default is 'UTF-8'.
* `csvExportLikeCurrentGrid`: If true, export only the visible columns and in
  the same order as in the featureGrid. Default is false.

## Implementation Examples


## Exit-criteria

* Do a query.
* Select some lines.
* Export as CSV.
* The selected lines should be exported.
* Translations are taken

## Documents

