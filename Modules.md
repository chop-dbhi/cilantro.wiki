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

## cilantro/ui

**Depends on `cilantro`**

Cilantro UI is composed of all the UI/DOM related components such as views, regions, and layouts. This extends the base `cilantro` object directly under the namespace `cilantro.ui`. Additional extensions include:

- Backbone.Marionette
- Bootstrap
- Bootstrap TypeSelect
    - Extension of typeahead to support autocomplete multi-select
- jQuery UI
- jQuery Easing
- jQuery Panels (pending deprecation)
- jQuery Scroller (pending deprecation)

UI components are broken down into three categories:

- Views - `cilantro.ui.views`
    - Self-contained reusable, extensible components
- Regions - `cilantro.ui.regions`
    - Multi-view components that represent a medium/large or complex section of a page
- Layouts - `cilantro.ui.layouts`
    - Multi-region components that represent a complete (or near complete) intended workflow