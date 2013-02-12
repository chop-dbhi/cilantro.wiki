## Dependencies

- NodeJS
    - OS X - `brew install node`
- CoffeeScript
    - Any OS - `npm install -g coffee-script`
- Ruby
    - OS X - already installed
- RubyGems
    - OS X - already installed
- Sass
    - Any OS - `gem install sass`
- Bourbon
    - Any OS - `gem install bourbon`

## Setup

- Clone and create a branch:

```bash
git clone git@github.com:cbmi/cilantro.git
git checkout -b feature1 thin-client
```

- Run `make` to build the CoffeeScript files and combine third-party JavaScript files into the `build/` directory

**NOTE:** the output of `make optimize` is intended for releases only. If you run it, don't commit the files under `dist/`.

## Overview

Cilantro is broken down into two primary components: **models** and **ui**. Models and collections act as the data containers and interact with the server via the Serrano REST API. Views, regions, and layouts provide the HTML representation and behavior of that data to the user.

The high-level directory structure looks something like this:

```
cilantro.coffee
cilantro/
|.. ui.coffee
|.. ui/
    |.. core.coffee
    |.. views.coffee
    |.. views/
        |.. *
    |.. regions.coffee
    |.. regions/
        |.. *
    |.. layouts.coffee
    |.. layouts/
        |.. *
models.coffee
models/
|.. *
```

## Views, Regions and Layouts

Everything should start out as a view, they may evolve into a region (or at least composite views) if they contain views themselves. Layouts contain regions and are reserved for facilitating desired workflows in the UI.

### The Gallery

Nothing is better than being able to easily preview and interact with a UI component by itself. This confirms the desired look and feel, but more importantly how the component behaves in the simplest environment.

Cilantro comes with a gallery page that is intended to preview views, regions and layouts in isolation. This helps the development process (reduces the time and steps needed to get to the state of testing the component) and provides a great way to see what Cilantro provides out-of-the-box.

### View Boilerplate

The boilerplate steps include:

- create a CoffeeScript file somewhere in the `coffee/cilantro/ui/` directory
    - use your judgement to where it should exist
- add the import to the parent file, e.g. `views.coffee` that bubbles down the `ui.coffee` file
- create a JavaScript file in `gallery/`, e.g. `gallery/views/path.js` that initializes a view (optionally with some data) and return it:

```javascript
define(['cilantro', 'cilantro/ui'], function(c) {
    var view = new c.ui.views.SomeView({
        ...
    });
    return view;
});
```
- add a navigation entry to `gallery/index.html`
    - something like `<li><a data-module="./views/path.js">NameOfView</a></li>`