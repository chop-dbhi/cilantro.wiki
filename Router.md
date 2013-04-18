Cilantro comes with a router class which support a view different use cases. Routes are registered using a set of configuration options (below) that automatically setup a route handler to show all registered views that match and hide all views that do not.

It's primary use case is for easily registering page-level views:

```javascript
define(['cilantro.ui'], function(c) {
    var views = {
        query: new c.ui.QueryWorkflow,
        results: new c.ui.ResultsWorkflow,
    };

    c.router.register([{
        id: 1,
        route: 'query/',
        view: views.query
    }, {
        id: 2,
        route: 'results/',
        view: views.results
    }]);
});
```

When the app navigates to `/query/` for instance, the `pages.query` view will be rendered and displayed on the page. Where on the page it is rendered is determined by two options.

- The router itself has an `el` option that defines the scope of where views will be rendered
- The route options can supply an `el` option for further limiting the scope within the router's `el`

The Cilantro `ui.main` option is used for the `el` option when initializing the primary router (it defaults to `body`).

## Example

Given a page:

```html
<body>
    ...
    <div id=main>
        <div id=region1></div>
        ...
    </div>
    ...
</body>
```

The pre-load Cilantro options would be defined like:

```javascript
var cilantro = {
    ...
    ui: {
        main: '#main'
    }
};
```

This would initialize the primary router `c.router` with it's `el` set to `#main`. Any views registered would be rendered in `#main` or in a sub-element of `#main`.

The next step is registering the routes:

```javascript
var views = {
    query: new c.ui.QueryWorkflow,
    results: new c.ui.ResultsWorkflow,
};

c.router.register([{
    id: 1,
    el: '#region1',
    route: 'query/',
    view: views.query
}, {
    id: 2,
    el: '#region1',
    route: 'results/',
    view: views.results
}];
```

The `el` option defined on each of the routes above define where the view will be rendered. If left undefined the view would be rendered in `#main` itself. The behavior of these two routes would simply show/hide the contents of the two views when toggling between `/query/` and `/results/`.

## Options

### id

A string or number that acts as a unique identifier for referencing this particular route config. This is used internally for registering routes and is used when unregistering routes.

### view

A `Backbone.View` instance that will be rendered when the route is navigated to. For lazily loading a view, an AMD module path can be defined instead that will be loaded when the route is navigated to for the first time. This is useful for views or pages that are expensive to load up front or if it's not a common route that is navigated to. This must return a `Backbone.View` instance that will be rendered once loaded.

### route

The [URL _route_](http://backbonejs.org/#Router-routes) fragment that will trigger the view to be loaded or conversely unloaded.

### el

Optional DOM selector that is contained within the router's `el`.

## Multiple Routers

For very dynamic pages where a lot of views are loaded for a given route, it may be desirable to break up the routes per region of the page. A router can be defined that targets a specific region of the page (such as `#region1` from the example above) so all routes registered to that router are inherently scoped to that element.

From the above example, a second router could be created already scoped to `#region1` which to prevent needing to supply the `el` option on the routes themselves.

```javascript
var router1 = new c.Router({
    el: '#region1'
});

router1.register([{
    id: 1,
    route: 'query/',
    view: views.query
}, {
    id: 2,
    route: 'results/',
    view: views.results
}];
```