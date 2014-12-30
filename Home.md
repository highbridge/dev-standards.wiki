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

* **When using a comment to indicate the end of an element, put the comment on the same line as the closing tag.**

    ```
	</div><!-- /.menu__item__group -->
    ```

  instead of:

    ```
	</div>
	<!-- /.menu__item__group -->
    ```

### CSS

#### General

* **Use SCSS syntax** (not Sass) — it's easier to read and more flexible.

* **Use box-sizing: border-box** for all elements. http://www.paulirish.com/2012/box-sizing-border-box-ftw

* **Put a blank line between rules** and **alphabetize all declarations** for consistency. Ignore vendor-specific prefixes for sorting purposes. However, multiple vendor-specific prefixes for a certain CSS property should be kept sorted (e.g. -moz prefix comes before -webkit). 

    ```
	html {
		background: $color;
	}

	.highlight {
		background: fuchsia;
		border: 1px solid;
		-moz-border-radius: 4px;
		-webkit-border-radius: 4px;
		border-radius: 4px;
		color: black;
		text-align: center;
		text-indent: 2em;
	}
    ```

* **Use lowercase and separate words with hyphens** when naming selectors. Avoid camelcase.

* **When listing multiple selectors, put each on its own line** for better readability. For example:

    ```
	.beer-desc, 
	.beer-image {
	    float: left;
	}
    ```

  instead of:

    ```
	.beer-desc, .beer-image {
	    float: left;
	}
    ```

* Ideally, **don't nest blocks of SCSS longer than ~50 lines.** It becomes confusing when it doesn't fit on one screen and you can't see the parent selector without scrolling. Sometimes it can't be avoided (especially when there are media queries involved), but try to think about whether something really needs to be nested, or if there's a cleaner/less specific way to accomplish it.

* Include a **_path-to-assets.scss file to define variables for locations of images, fonts, and other assets** used in your SCSS.

* **[Bourbon](http://bourbon.io)** is very useful for most projects.

#### Selectors/specificity

* **Avoid overly specific selectors,** as they make it harder to reuse or override styles. With most projects, it's likely we'll end up moving things around in the future or building out new sections that include similar elements. Selectors such as

    ```
   	.item-beer .beer-slider-left .beer-slider-pager
   	.leaders .leader-link .col-leader .circle-leader
   	```

  are too reliant on their context within the HTML structure, overly powerful, and hard to reuse. As a general rule, selectors should be specific enough to prevent styles from affecting unintended elements, and no more specific than that. Use more generic selectors and add more classes to the markup if needed.

* **[Respect the global CSS namespace.](http://blog.kaelig.fr/post/44554267597/please-respect-the-global-css-namespace)**

* **Use classes, not IDs, for CSS selectors.**

* **Don't use !important** unless absolutely necessary. 

#### Clearing floats

* **Use @extend and a silent class for clearfix** instead of putting empty containers in the HTML (http://blog.teamtreehouse.com/a-better-clearfix-with-sass)

    ```
	%clfx {
		&:after, &:before {
		content: " ";
		display: table;
	}

	&:after { 
		clear: both;
	}
    ```

#### Typography

* When using web fonts, **use the correct fonts for bold and italic**. For example, if there's a separate file for the italic style of a font, use that with *font-style: normal* rather than the normal style of the font with *font-style: italic* (which creates a faux italic that doesn't look as nice).


### JS
* Javascript is written as plain JS (ie. no Coffeescript should be used)
* Prototyped objects (classes) may be used for objects that may be inherited but should never be used as the main projects namespace.
* A singleton may be used for application code if there is data that should be kept private, but a plain object should be used for the UI namespace.
* A main.js file will be loaded, which will initialize require.js, load all required files, and create the UI/app interactions.
* When js is dependent on HTML classes, a new "js-xxxxx" class should be used on any html elements and no styles should be associated to these classes.
* Any environment specific variables will need to be initialized in the HTMl and loaded via js (ie. {site_url} should be a "data-site-url" attribute on a high-level wrapper of the html).
