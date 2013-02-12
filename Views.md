## Implementation Notes

- When using `_.template`, pass it a settings object to define a variable name for the data. This improves the speed greatly, otherwise Underscore will use with statements _for every attribute used in the template_.

```javascript
// Second argument is null since that is where the data itself would go
// if this was a one-off template.
var compiled = _.template('<h1><%= data.title %></h1>', null, {variable: 'data'});
compiled({title: 'Hello World'});
```

## Concept-based Views

### ConceptIndex

_Left-hand side list of concept options for query purposes_

- Models: `ConceptCollection`

### Concept

_Contained with the `ConceptIndex` rendering details for a single concept_

- Models: `ConceptModel`, `NamedFilter`

### ConceptSearch
_Visually sits within/above the `ConceptIndex`. Auto-complete, a standard _pop-over_ element appears with the results._

- Base: `Search`?
- Models: `ConceptCollection`

### ConceptSearchItem

_Appears when filtered via the search input. Appears in the pop-over element mentioned above._

- Base: `SearchItem`?
- Models: `ConceptModel` via `ConceptCollection`

### ConceptWorkspace

_Container for `ConceptForm` views_

### ConceptForm

_Contained in `ConceptWorkspace` and is the main interactive area for users to view data concept/field information and modify filters._

- Models: `ConceptModel`, `FieldModel` (contained in the concept), `FilterModel` (specific to the concept)

## Field-based Views

### FieldContainer? (rename)

_Contained with the `ConceptForm` containing views for a single `FieldModel`_

### FieldStats

_Contained with the `FieldContainer` rendering read-only stats about the underlying data._

- Models: `FieldModel`

### FieldControl

_Contained within `FieldContainer` rendering the form inputs/interactive controls for editing a filter._

- Models: `FieldModel`
- Subclasses: `FieldChart`

## Filter-based views

### NamedFilter

_Right-hand side rendering of a named filtered. This contains the _concept_ filters that can be removed/activated within the UI.

- Models: `NamedFilterModel`

### Filter

_Filter view within `NamedFilter` corresponding to a concept-level filter._

- Models: `FilterModel`