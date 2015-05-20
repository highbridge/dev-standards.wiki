Highbridge Creative Development Standards
-----------------------------------------

This repository/wiki is used as a guide to the Highbridge Creative, Inc. development standards. All developers/contractors should follow these standards as close as possible.

See the associated [repository](https://github.com/highbridge/dev-standards) for example code. Or view it in action [here](http://highbridge.github.io/).

* [Naming Conventions / Code Formatting](https://github.com/highbridge/dev-standards/wiki/Naming-Conventions)
* [SCRUM Development Lifecycle](https://github.com/highbridge/dev-standards/wiki/Development-Lifecycle)
* [Trello Lifecycle](https://github.com/highbridge/dev-standards/wiki/Trello-Lifecycle)
* [Git Conventions](https://github.com/highbridge/dev-standards/wiki/Git-Conventions)

## Client Side

**Browserify** is a JavaScript preprocessor that enables the use of Common.js module loading in web browsers. This means when developing JavaScript our code can be structured the same way for the server-side and client-side.

**Gulp** is a task runner/automation tool which handles compiling our JavaScript, SCSS, and minification. A basic gulpfile watches for changes in our scripts/styles and compiles changes on the fly.

In order to avoid complicated shims and dependency issues, all 3rd party scripts that cannot be loaded as browserify modules are automatically combined into a single "deps.min.js" file. This applies to scripts like jQuery, History.js, and jQuery validate.


# Getting Started
First, you'll need to have node.js and npm installed on your system. 

If on a mac, you can install npm using homebrew (note: to use homebrew you will need the XCode command line tools installed):

Install homebrew using ruby:
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Install npm using brew:

```
brew install npm
```

Once you have npm, installing gulp from the command line is easy:

```
sudo npm install -g gulp
```

After cloning a project, you'll then need to make sure you have all of the project dependencies installed.

```
npm install
```

Once that finishes, you'll be able to simply run gulp:

```
gulp
```

By default this will start watching all JS and CSS files for changes and compile them accordingly. If for some reason you only want to compile one or the other, you can also run:

```
gulp deps
gulp js
gulp css
```


# Directory structure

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
  |--deps
  |    |-- jquery.js
  |    |-- bootstrap.js
  |    └-- greensock.js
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
