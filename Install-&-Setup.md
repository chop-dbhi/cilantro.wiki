Add Cilantro CSS to `<head>`

```html
<link rel=stylesheet href="/path/to/cilantro.css">
```

Define the base Cilantro configuration options

```javascript
var cilantro = {
    url: '/api/',
    autoload: true
};
```

Set the `data-main` attribute to `cilantro.ui` when including require.js
(add this after the above script tag)

```html
<script data-main="cilantro.ui" src="/path/to/require.js"></script>
```