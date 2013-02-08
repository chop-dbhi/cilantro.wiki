Cilantro supports a set of configuration options that can be defined prior loading Cilantro on the page.

## Options

### url

The default API endpoint that will be used when `openSession` is called.

### credentials

The default set of credentials to use when `openSession` is called.

## Methods

Two methods exists on `cilantro` for getting/setting configuration options post-load.

## getOption

Supports dot-delimited syntax on the keys:

```javascript
cilantro.getOption('foo.bar.baz');
```

## setOption

Supports dot-delimited syntax on the keys, but will not create intermediate objects/arrays:

```javascript
// This is valid..
cilantro.config = {
    foo: {
        bar: {
            baz: {}
        }
    }
};
cilantro.setOption('foo.bar.baz', 1);

// And this..
cilantro.config = {
    foo: [{
        bar: {
            baz: {}
        }
    }]
};
cilantro.setOption('foo.0.bar.baz', 1);

// Not this..
cilantro.config = {};
cilantro.setOption('foo.bar.baz', 1);
```