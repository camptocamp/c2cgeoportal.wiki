## Feature

Display a translatable message inside the result area of the search if none of the dataset return a result.

## Implementation note

Typeahead is already able to display a message by using the [`templates.notFound` template](https://github.com/twitter/typeahead.js/blob/master/doc/jquery_typeahead.md#datasets) but it only works at a dataset level; it means that if a specific dataset has 0 result, the message if displayed even if the others have results.

See also:
 * https://github.com/twitter/typeahead.js/issues/780
 * https://github.com/corejavascript/typeahead.js/issues/60