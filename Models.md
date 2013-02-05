Currently all models in Cilantro correspond to some persisted object on the server. All model classes have the  `Model` suffix to differentiate them from view classes.

_All endpoints mentioned assume use of Serrano and are mounted at `/api`._

### DataConcept

- Model: `ConceptModel`
- Collection: `ConceptCollection`
- URL: `/api/concepts/`

**Capabilities**

- Search via `q=...` param on collection
- Convenience methods for returning a filtered set of _formatter-enabled_ vs. _query-enabled_ concepts
    - See https://github.com/cbmi/avocado/issues/68 and https://github.com/cbmi/avocado/issues/69

**Implementation Details**

- Use `embed=0` to prevent fetching a redundant set of fields (see https://github.com/cbmi/serrano/issues/24) 

### DataField

- Model: `FieldModel`
- Collection: `FieldCollection`
- URL: `/api/fields/`

**Capabilities**

- Search via `q=...` param on collection

### DataContext

- Model: `NamedFilterModel`
- Collection: `NamedFilterCollection`
- Node Model: `FilterModel`
    - Strictly corresponds to the query conditions for the query
- URL: `/api/contexts/`