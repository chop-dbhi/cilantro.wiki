## Configuration

Define the RequireJS configuration options:

```javascript
var require = {
    baseUrl: '/path/to/scripts'
};
```

Define the base Cilantro configuration options:

```javascript
var cilantro = {
    url: '/serrano/compatible/endpoint/',
    autoload: true
};
```

Define a `main.js` (under the `baseUrl`) to setup the Cilantro routes. This makes Cilantro aware of which URLs is has control over and what to show on each one:

```javascript
require(['cilantro.ui'], function(c) {

    c.router.register([{
        id: 1,
        route: 'workspace/',
        view: new c.WorkspaceWorkflow({
            el: 'main'
        })
    }, {
        id: 2,
        route: 'query/',
        view: new c.ui.QueryWorkflow({
            el: 'main'
        })
    }, {
        id: 3,
        route: 'results/',
        view: new c.ResultsWorkflow({
            el: 'main'
        })
    }]);

    c.Backbone.history.start({pushState: true});
});
```

Include require.js and use the [`data-main` attribute](http://requirejs.org/docs/api.html#jsfiles) to load the main.js above. _Note: this sets the `baseUrl` and is technically redundant to the setting we defined above. However if the `data-main` is not used, the above setting is necessary, so there is no harm done here._:

```html
<script data-main="/path/to/scripts/main.js" src="/path/to/require.js"></script>
```

### Optional

Although not technically required, it is highly recommended you include the default Cilantro stylesheet:

```html
<link rel=stylesheet href="/path/to/cilantro.css">
```