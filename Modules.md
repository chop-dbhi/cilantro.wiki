## cilantro

Also referred as **cilantro core**, this contains the core libraries including:

- jQuery
- Underscore
- Backbone
- Serrano

There are a few extensions as well:

- Extension to `Backbone.Router` to enable registering routes at runtime
    - This may eventually switch to [Marionette's AppRouter](https://github.com/marionettejs/backbone.marionette/blob/master/docs/marionette.approuter.md) if the goals align
- Pub/Sub
    - `cilantro` is extended directly
- Various utilities
    - Numbers
    - Grouper
- Backbone AJAX queue extension
- Backbone _deferrable_
    - Extends Backbone classes to have built-in deferred support using jQuery promises