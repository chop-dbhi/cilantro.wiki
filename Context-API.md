See example nodes here: https://github.com/cbmi/avocado/wiki/Context-Validation#examples

There are two distinct models for interacting with a `Context` instance (as define in Avocado). The `ContextModel` contains all the descriptive data such as `name`, `user`, `description`, the `session` flag, etc. The actual context data tree (containing conditions and branches) is located in the `json` attribute:

```coffeescript
# Get the session context for this user
cxt = c.data.contexts.getSession()
cxt.get('session') # true
json = cxt.get('json') # { ... } or null
```

### Initializion

The `json` data as a whole is initialized as a `ContextNodeModel` and stored as the `root` property. The recursive contents (including the branch children and beyond) are parsed _on demand_ for client-side components requesting of nodes corresponding to a given `concept` or `field`. This also reduces the overhead of parsing and initializing many objects for large tree structures.

```coffeescript
cxt.root instanceof ContextNodeModel # true
cxt.root.get('children') # [{ ... }, ...] uninitialized objects
```

### Shared API

The below APIs apply to `ContextNodeModel`, but for convenience, the `ContextModel` also contains these methods which _proxy_ the call to the `root` node.

### Fetching Nodes

As mentioned above, nodes that have or more containing nodes are initialized as needed. Nodes can currently be fetched based the `concept` or `field` property. Descendants are recursed until one or more nodes _at the current level_ match the property.

```coffeescript
cxt.fetch({concept: 4}) # [...]
cxt.fetch({field: 10}) # [...]
```

_Note, fetching by `concept` and `field` is not supported since a good use case has yet to suffice this need._

### Creating Nodes

Nodes are initialized like any other object by data passed into the constructor. The contents of the data determines the [[type of node|Context-API#node-types]] it is and affects the behavior.

```coffeescript
node = new ContextNodeModel({ ... })
```

### Add/Remove

Other nodes can be added and removed from branch nodes. Attempting to use these methods on non-branch nodes will cause an error.

```coffeescript
cxt.add(node)
cxt.remove(node)
```

### Node Types

Below are the supported node types with the required and optional attributes listed. Note, any additional attributes can be added to the node data and will be persisted between client and server. This may be useful if the client has additional state that must be persisted across sessions.

- Condition
    - required: `operator`, `value`, `field`
    - optional: `concept`, `nulls`
- Branch
    - required: `type`, `children`, `concept`, and either `field` or `concept`
- Composite
    - _Note, there is no support yet in Cilantro for constructing composite nodes._
    - required: `composite`