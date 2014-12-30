Highbridge Creative Development Standards
-----------------------------------------

This repository/wiki is used as a guide to the Highbridge Creative, Inc. development standards. All developers/contractors should base their development on these standards as close possible.

See the associated [repository](https://github.com/highbridge/dev-standards) for example code.

## Client Side

* Permissions: folders (0755), files (0644)

### Folder Structure

```
root ---------------------------------
         |         |                 |
        img      styles           scripts
                   |                 |
                -------              ---------------------------------------------------------
                |     |              |           |                    |                      |
               css   sass          main.js       ui                  app                   vendor
                |      |                         |                    |                      |
             main.css  |                    ------------     -------------------      ----------------
                     main.scss              |    |     |     |        |        |      |      |       |
                                        plugin1  |     |  component1  |        |   jquery    |       |
                                              plugin2  |           component2  |          greensock  |
                                                    plugin3                component3             bootstrap
        
```

### HTML


### CSS


### JS

* Javascript is written as plain JS (ie. no Coffeescript should be used)
* Prototyped objects (classes) may be used for objects that may be inherited but should never be used as the main projects namespace.
* A singleton may be used for application code if there is data that should be kept private, but a plain object should be used for the UI namespace.
* A main.js file will be loaded, which will initialize require.js, load all required files, and create the UI/app interactions.
* When js is dependent on HTML classes, a new "js-xxxxx" class should be used on any html elements and no styles should be associated to these classes.
* Any environment specific variables will need to be initialized in the HTMl and loaded via js (ie. {site_url} should be a "data-site-url" attribute on a high-level wrapper of the html).
