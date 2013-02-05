### Concept*

- `ConceptIndex`
    - Models: `ConceptCollection`
    - UI: Left-hand _list_ of concept options for query purposes
- `Concept`
    - Models: `ConceptModel`, `NamedFilter`
    - UI: Contained with the `ConceptIndex` rendering details for a single concept
- `ConceptSearch`
    - Base: `Search`
    - Models: `ConceptCollection`
    - UI: Visually sits within/above the `ConceptIndex`. Auto-complete, a standard _pop-over_ element appears with the results.
- `ConceptSearchItem`
    - Base: `SearchItem`
    - Models: `ConceptModel` via `ConceptCollection`
    - UI: Appears when filtered via the search input. Appears in the pop-over element mentioned above.
- `ConceptWorkspace`
    - UI: Container for `ConceptForm` views
- `ConceptForm`
    - Models: `ConceptModel`, `FieldModel` (contained in the concept), `FilterModel` (specific to the concept)
    - UI: Contained in `ConceptWorkspace` and is the main interactive area for users to view data concept/field information and modify filters

### Field*

- `FieldContainer`? (rename)
    - UI: Contained with the `ConceptForm` containing views for a single `FieldModel`
- `FieldStats`
    - Models: `FieldModel`
    - UI: Contained with the `FieldContainer` rendering read-only stats about the underlying data
- `FieldControl`
    - Models: `FieldModel`
    - Subclasses: `FieldChart`
    - UI: Contained within `FieldContainer` rendering the form inputs/interactive controls for editing a filter

### NamedFilter*/Filter*

- `NamedFilter`
    - Models: `NamedFilterModel`
    - UI: Right-hand side rendering of a named filtered. This contains the _concept_ filters that can be removed/activated within the UI
- `Filter`
    - Models: `FilterModel`
    - UI: Filter view within `NamedFilter` corresponding to a concept-level filter