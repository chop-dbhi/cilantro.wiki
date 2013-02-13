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