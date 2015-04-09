Highbridge Creative Development Standards
-----------------------------------------

This repository/wiki is used as a guide to the Highbridge Creative, Inc. development standards. All developers/contractors should follow these standards as close as possible.

See the associated [repository](https://github.com/highbridge/dev-standards) for example code.

* [Naming Conventions / Code Formatting](https://github.com/highbridge/dev-standards/wiki/Naming-Conventions)
* [SCRUM Development Lifecycle](https://github.com/highbridge/dev-standards/wiki/Development-Lifecycle)
* [Trello Lifecycle](https://github.com/highbridge/dev-standards/wiki/Trello-Lifecycle)
* [Git Conventions](https://github.com/highbridge/dev-standards/wiki/Git-Conventions)

## Client Side

**DEPRECATED! We have moved to Browserify/gulp.js but haven't had a chance to update the docs. Anything non-require.js is still relevant. [See the migration notes](https://github.com/highbridge/dev-standards/wiki/Gulp-&-Browserify-Migration.)**

### Folder Structure

```
img

fonts

styles
   |
   |--css
   |   └-- main.css
   |
   └--sass
       └-- main.scss

scripts
  |
  |--app
  |   └-- component1.js
  |
  |--plugins
  |    └-- plugin1.js
  |
  |--ui
  |   └-- page.js
  |
  |--vendor
  |    |-- jquery
  |    |-- bootstrap
  |    └-- greensock
  |
  |-- config.js
  └-- main.js
        
```

### Development Golden Rules

* Permissions: folders (0755), files (0644)
* 4 whitespaces (no tabs!)
* UTF-8 encoding (files/databases)
* Use only unix line endings ("\n")
* Clean code formatting, robust comments. ie. If a new developer needs to take over the project he/she should have no trouble picking up where you left off.

#### CSS

* **Use SCSS syntax** (not Sass) — it's easier to read and more flexible.

#### JS
* **Javascript is written as plain JS** (ie. no Coffeescript should be used)
* 'use strict'; is good practice.
* FunctionExpressions should "almost" always be used instead of FunctionDeclarations and should always end in a `;` (if you fully understand javascript "hoisting" you can ignore this).
* Prototyped objects (classes) may be used for objects that may be inherited but should never be used as the main projects namespace.
* A singleton may be used for application code if there is data that should remain private, but a plain object should be used for the UI namespace.
* For more detail / information on the above 3 items read **[this](http://addyosmani.com/resources/essentialjsdesignpatterns/book)**.
* A config.js file will be loaded, which will initialize require.js, load all required files, and create the UI/app interactions.
* When js is dependent on HTML classes, a new **"js-xxxxx"** class should be used on any html elements and no styles should be associated to these classes.
* Any environment specific variables will need to be initialized in the HTML and loaded via js (ie. if using Expression Engine {site_url} should be a "data-site-url" attribute on a high-level wrapper of the html).

## Server Side

`// coming soon`
