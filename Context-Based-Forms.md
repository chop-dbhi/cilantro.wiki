A _context-based form_ provides an interface for interacting with context nodes. It encapsulates the necessary actions and controls for adding, updating and removing context nodes.

There are two basic types of forms:

- `FieldForm`
- `ConceptForm` - handles context node data for a given `Concept` instance.

The `FieldForm` is only aware of the `Field` instance it represents. For example, given three fields `ingredient_name`, `quantity`, and `unit` (which makes up a concept named `Ingredient`). There a `FieldForm` and `ContextNodeModel` instance associated with each one of the fields. The form's job is to manage the state of the `ContextNodeModel` as a whole (see also [[Field Controls]]).

```coffeescript
# field model instance for 'ingredient_name'
model = c.data.fields.get(1)

# fetch the context node for the current session for this field
context = c.data.contexts.getSession().fetch(field: model.id)

# initialize a new field form representing the field with
# context as the state.
form = new c.ui.FieldForm
    model: model
    context: context
```

The `ConceptForm` provides the same API as `FieldForm` and manages it's own `ContextNodeModel` that acts as a container for it's associated fields. For example, there would be a single `ConceptForm` associated with the concept "Ingredient", but it would also handle creating separate `FieldForm` (and `ContextNodeModel` instances) for each of it's fields.

```coffeescript
# field model instance for 'ingredient'
model = c.data.concepts.get(1)

# fetch the context node for the current session for this concept
context = c.data.contexts.getSession().fetch(concept: model.id)

# initialize a new concept form representing the concept with
# context as the state.
form = new c.ui.ConceptForm
    model: model
    context: context
```