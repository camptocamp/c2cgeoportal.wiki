## Feature

Allow the user the choose a scale value for the print, it can be any value, it's not restricted to the value provided by the print spec.

## Layout

![print scale](https://cloud.githubusercontent.com/assets/100959/22785788/02ff1c02-eed6-11e6-9153-f1d8588d12d4.png)


On blur or when the enter key is pressed, the scale is applied and the scale menu is closed.

## Implementation notes

This is an optional feature, deactivated by default (create a new `gmfPrintOptions` object).

The input should be a number input `<input type="number" min="1" ...`