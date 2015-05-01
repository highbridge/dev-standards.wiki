Originally, our development standards were based around Require.js and Grunt. After deploying a couple sites using this process we discovered a number of pitfalls primarily surrounding use of jQuery and other plugins that did not support require's AMD module philosophy. Since then we've decided to replace our old dev standards with the use gulp and browserify.


# About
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