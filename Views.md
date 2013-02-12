## Introduction

All Cilantro views extend Marionette views, but also have the following extensions:

- Pub/Sub - `Marionette.View` has `publish`, `subscribe`, and `unsubscribe` methods as well as supports the `subscribers` object
    - The motivation for this is to ensure view handlers can be unsubscribed if the view is removed to prevent memory leaks. All handlers are kept track of by the respective view and unsubscribed prior to being [closed](https://github.com/marionettejs/backbone.marionette/blob/master/docs/marionette.view.md#view-close)

## Concept Views

### Concept

Base view class for rendering a `ConceptModel`.

**Options**

- `model` - `ConceptModel`

### ConceptIndexItem

Extends `Concept` to be rendered as an list item in `ConceptIndex`.

### ConceptIndex

Renders a collection of concepts grouped by their parent category. Each group is further _sectioned_ by their sub-category if one exists.

**Options**

- `collection` -  `ConceptCollection`

### ConceptSearch

Search autocomplete for concepts. 

**Options**

- `collection` - `ConceptCollection` instance
    - Utilizes the `collection.search` method to perform a server-side search

### ConceptWorkspace

Container for `ConceptForm` views.

### ConceptForm

Contained in `ConceptWorkspace` and is the main interactive area for users to view data concept/field information and modify filters.

**Options**

- `model` - `ConceptModel`
- `filterModel` - `FilterModel`

## Field-based Views

### FieldContainer? (rename)

Contained with the `ConceptForm` containing views for a single `FieldModel`.

### FieldStats

Contained with the `FieldContainer` rendering read-only stats about the underlying data.

**Options**

- `model` - `FieldModel`

### FieldControl

Contained within `FieldContainer` rendering the form inputs/interactive controls for editing a filter.

**Options**

- `model` - `FieldModel`

### FieldChart

Subclass of `FieldControl` to render an interactive chart.

**Options**

- `model` - `FieldModel`

## Filter-based views

### NamedFilter

List of concept-level filters. Items can be clicked which will activate the concept.

- `model` - `NamedFilterModel`

### Filter

Filter view within `NamedFilter` corresponding to a concept-level filter.

**Options**

- `model` - `FilterModel`