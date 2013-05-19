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

## Setup

### Clone and create a branch

```bash
git clone git@github.com:cbmi/cilantro.git
git checkout -b feature1 thin-client
```

### Install local dependencies

The [Node Package Manager (NPM)](https://npmjs.org) is used to install [Grunt](http://gruntjs.com) and all the other packages for building and testing the code base. The [Bower](http://bower.io) repository is used to fetch and manage third-party libraries such as jQuery and Backbone.

```bash
npm install
bower install
```

### Run default task

This will copy files into the various locations

```bash
grunt
```

### Run the watch task while developing

This will watch and rebuild CoffeeScript files, SCSS files and the Jasmine runner.

```bash
grunt watch
```