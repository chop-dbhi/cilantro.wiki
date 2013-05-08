## View Types

### _Empty_ Views

These views represent the default or empty state of a data-driven view. Marionette has a formal notion of this type of view via the [`emptyView` option](https://github.com/marionettejs/backbone.marionette/blob/master/docs/marionette.collectionview.md#collectionviews-emptyview) for collections. When the collection is empty, the _empty_ view is displayed.

Cilantro comes with an `EmptyView` class that automatically adds the `empty-view` class (in addition to any other classes in `className`).
