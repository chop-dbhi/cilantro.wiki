## HTML Templates

Since there is no HTML page to embed templates into, templates must be defined either within a module (messy) or in external files and dynamically loaded (not messy).

Simply create (or resuse) a HTML file in `templates/` and use the RequireJS `tpl` plugin to load the compiled template.

```coffeescript
define [
    '../../core'
    'tpl!templates/views/foo.html'
], (c, compiledFoo) ->

    class Foo extends c.Marionette.ItemView
        template: compiledFoo

    { Foo }
```

### Multiple Templates

A pattern when multiple templates need to be included is using the CS splat syntax and wrapping the templates in an object using Underscore's [`_.object` function](http://underscorejs.org/#object). Even for a single template, this is the preferred pattern for clarity.

```coffeescript
define [
    '../../core'
    'tpl!templates/views/foo.html'
    'tpl!templates/views/bar.html'
    'tpl!templates/views/baz.html'
    'tpl!templates/views/qux.html'
], (c, templates...) ->

    # Uses Underscore object function zip together the keys and compiled
    # templates and produces an object.
    templates = c._.object ['foo', 'bar', 'baz', 'qux'], templates

    class Foo extends c.Marionette.ItemView
        template: templates.foo

    class Bar extends c.Marionette.ItemView
        template: templates.bar

    ...
```

## Layouts

When defining a layout subclass, a convention to make the layout more extensible is defining a `regionViews` object that maps the region name to the default view class:

```coffeescript
class SomeLayout extends c.Marionette.Layout
    regions:
        region1: '.region1'
        region2: '.region2'
        ...

    # Map corresponding view class to region. This makes it
    # easier to extend. This can also be a function that returns
    # an object.
    regionViews:
        region1: SomeView1
        region2: SomeView2
        ...

    # Define an options object or function that returns an object
    # to pass into the region on initialization.
    regionViewOptions:
        region1: ->
        region2: ->
        ...

    # Iterate over each region view, instantiate a view with options
    # (most likely derived from this layout), and show it in the region.
    onRender: ->
        regionViews = c._.result(@, 'regionViews')
        regionViewOptions = c._.result(@, 'regionViewOptions')

        for key, klass of regionViews
            options = c._.result(regionViewOptions, key)
            view = new klass(options)
            @[key].show view
```