See example nodes here: https://github.com/cbmi/avocado/wiki/Context-Validation#examples

There are two distinct models for interacting with a `Context` instance (as defined in Avocado). The `ContextModel` contains all the descriptive data such as `name`, `user`, `description`, the `session` flag, etc. The actual context data tree (containing conditions and branches) is located in the `json` attribute:

```coffeescript
# Get the session context for this user
cxt = c.data.contexts.getSession()
json = cxt.get('json') # { ... } or null
```

### Initialization

The `json` data as a whole is initialized as a branch node (see [[Node Types|Context-API#node-types]] below) and stored as the `root` property. Each node in the tree is converted into it's respective type. The branch nodes are special since they contain other node attributes contained in the `children` array.

When a branch node is constructed, a corresponding `children` collection is created to contain the child nodes. Having a Backbone collection enables _listening to_ and manipulating the collection rather than manually managing it (with an array).

```coffeescript
root instanceof ContextNodeModel # true, base type
root instanceof BranchNodeModel # true
root.children instanceof ContextNodeCollection # true
```

### Fetching Nodes

One of the difficulties when working with a tree structure is accessing arbitrary nodes at various depths. Each node class comes with a `fetch` method which takes `query` attributes that are used to match the node the interest. Although any set of attributes can be used, the most common is using `concept` and/or `field`. Generally the node corresponding to a concept is found first, then the node for a given field (associated with the concept) is fetched _within_ the concept node.

```coffeescript
cnode = root.fetch({concept: 4})
fnode = cnode.fetch({field: 10})
```

#### Fetch or Create

A common use case is fetching a node given some lookup object and creating a new node if no match is found. The `fetch` method described above takes an option `create` that specifies a node type. If a match is not found, a new node is created of the specified type with the `query` attributes as the initial attributes for the node.

```coffeescript
node = root.fetch({concept: 2, field: 15}, {create: 'condition'})
```

### Node Types

Below are the supported node types with the required and optional attributes listed. Note, any additional attributes can be added to the node data and will be persisted between client and server. This may be useful if the client has additional state that must be persisted across sessions.

- [[Branch Nodes]]
- [[Condition Nodes]]
- [[Composite Nodes]]