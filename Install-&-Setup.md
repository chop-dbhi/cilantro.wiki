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

Set the `data-main` attribute to `cilantro.ui` when including require.js
(add this after the above script tag)

```html
<script data-main="cilantro.ui" src="/path/to/require.js"></script>
```

### Optional

Although not technically required, it is highly recommended you include the default Cilantro stylesheet:

```html
<link rel=stylesheet href="/path/to/cilantro.css">
```