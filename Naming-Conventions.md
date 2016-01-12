## General

* Project names:
  * lowercase, hyphens replace whitespace
  * __"project-name"__

* Git repositories:
  * lowercase, hyphens replace whitespace
  * __"repo-name"__

* Git branches
  * lowercase, hyphens replace whitespace, trello card id (if it has one)
  * __"branch-name-127"__

* Git tags
  * lowercase "v", version number
  * __"v1.0.3"__

* directories
  * lowercase, underscores replace whitespace, (if code permissions 0755)
  * __"directory_name"__

* files
  * lowercase, hyphens replace whitespace, lowercase extensions, (if code permissions 0644)
  * __"file-name.ext"__

## Code

* 4 spaces for tabs (don't use tabs!)
* Clean spacing, robust comments, and good variable names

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

* **Use [box-sizing: border-box](http://www.paulirish.com/2012/box-sizing-border-box-ftw)** for all elements.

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

* **When listing multiple selectors, put each on its own line** for better readability.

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


#### Mobile first

* Whenever it makes sense to do so (i.e. when the mobile version requires fewer rules), **structure your CSS with mobile-first principles in mind.** Use *min-width* media queries to add/change styles as the viewport size increases, rather than removing styles as the viewport shrinks.

  **Do this:**

    ```
  .module {
      background: #333;
      height: 300px;
      @media (min-width: 768px) {
        border: 1px solid #fff;
        float: left;
        width: 25%;
      }
  }
    ```

  **Not this:**

    ```
  .module {
      background: #333;
      border: 1px solid #fff;
      float: left;
      height: 300px;
      width: 25%;
      @media (max-width: 767px) {
        border: 0 none;
        float: none;
        width: auto;
      }
  }
    ```

#### Bourbon

* **[Bourbon](http://bourbon.io)** is very useful for most projects. If using the generic package.json/Gruntfile `npm install` will install node-bourbon, and `grunt` will auto compile scss using bourbon.

* If using Bourbon, take advantage of the available mixins/add-ons as much as possible to keep your SCSS uncluttered and to handle vendor prefixes. For example:

    ```
    .element {
        @include backface-visibility(hidden);
        @include position(absolute, 0 0 null null);
        @include transition(color .4s ease);
    }
    ```

  instead of:

    ```
    .element {
        -moz-backface-visibility: hidden;
        -webkit-backface-visibility: hidden;
        backface-visibility: hidden;
        position: absolute;
        right: 0;
        top: 0;
        -moz-transition: color .4s ease;
        -webkit-transition: color .4s ease;
        transition: color .4s ease;
    }
    ```

#### Variables

* Include a **_path-to-assets.scss file to define variables for locations of images, fonts, and other assets** used in your SCSS.

* **For color variables, use names that are [meaningful and easier to remember](http://bensmithett.com/stop-using-so-many-sass-variables/)**.

#### Selectors/specificity

* **Avoid overly specific selectors,** as they make it harder to reuse or override styles. With most projects, it's likely we'll end up moving things around in the future or building out new sections that include similar elements. Selectors such as

    ```
   	.item-beer .beer-slider-left .beer-slider-pager
   	.leaders .leader-link .col-leader .circle-leader
   	```

  are too reliant on their context within the HTML structure, overly powerful, and hard to reuse. As a general rule, selectors should be specific enough to prevent styles from affecting unintended elements, and no more specific than that. Use more generic selectors and add more classes to the markup if needed.

* **Avoid repeating styles** whenever possible. In the following example, the two selectors have very similar styles, but are too specific to be reused, so several lines of CSS are repeated. A better solution would be to create a class (e.g. *.button*) that can be used more widely and modified for specific variations if needed.

    ```
    .widget ul li a {
        border: 4px solid blue;
        color: blue;
        display: block;
        font-size: 3.6rem;
        padding: 0.2rem 1.9rem 0.3rem;
        text-transform: uppercase;
    }

    .article .read-more {
        border: 4px solid blue;
        color: blue;
        display: inline-block;
        font-size: 3.6rem;
        padding: 1rem 2rem;
        text-transform: uppercase;
    }
    ```

* **[Respect the global CSS namespace.](http://blog.kaelig.fr/post/44554267597/please-respect-the-global-css-namespace)**

* **Use classes, not IDs, for CSS selectors.**

* **Don't use !important** unless absolutely necessary. 

#### Units

* **Font-size:** Use *rem* and/or *em* for font sizes whenever possible. Avoid using *px* for font-size.

* **Line-height:** In most cases, units should not be used, just a number. For example, use *line-height: 1.4* instead of *line-height: 1.4em*. [(Reference)](http://tzi.fr/css/line-height-units)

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

### PHP

* Comments
  * double asterisk for class, method _"/**  **/"_
  * double slash for inline comments _"//"_
  * single asterik + dashes for section breaks _"/* ------ delineated section ------ */"_

* Classes
  * First character Capitalized, then lowercase, underscores replace whitespace
  * "Class_name"

* Methods/Functions
 * lowercase, underscores replace whitespace
 * __"method_name"__

* variables
 * lowercase, underscores replace whitespace
 * avoid 1 letter variables: $t, $i, $x
 * __"$variable_name"__

* Constants
 * uppercase, underscores replace whitespace
 * __"CONSTANT_NAME"__
 

```php
     <?php 
           /**
             * Class_name
             *  - description of class purpose
             *
             * @package package-name
             * @author Developer Joe, Developer Fred, Developer Sally  -  Highbridge Creative, Inc.
             * @version x.x.x
             */
            class Class_name extends Another_class {
                
                 const CONSTANT = 'constant value';

                 private $instance_var = 12345;

                /**
                  * method_name
                  *  - description of method purpose/use
                  *
                  * @access public|private|protected
                  * @param int|string|array|boolean|mixed $param_name param description
                  * @return void|int|string|array|boolean|mixed
                  */
                  public function_name($param_name) {
                     
                        // example inline comment
                        // TODO future improvement/task (TODOs are parsed by eclipse and several other IDEs)
                        
                        // brackets on same line and newline for each array declaration
                        $array_name = array(
                                'index_1' => NULL,
                                'index_2' => NULL,
                                'index_3' => $this->instance_var,
                                'index_4' => array(
                                       'index_1' => $some_var,
                                       'index_2' => NULL
                                 ) // ending paren lines up with declaration
                         );

                        // brackets on same line, 1 whitespace
                        if ($this != $that) {
                            // this is != to that!
                        } elseif ($thats > $this) {
                            // that is > than this!
                        } else {
                            // else
                        }

                        // ternary operator
                        $some_var = isset($this_var) ? $this_var : $that_var

                        // long ternary operator
                        $some_var = isset($this_is_a_long_var_name) && empty($another_long_var_name) ?
                                    ($this_var + $that_var + $another_var) / $divide_it :
                                    ($other_long_conditional + $other_long_conditional2) / $divide_that;


                        return $return;
                      
                  }

            }
     ?>
```

### Javascript

* Comments
  * double asterisk for functions/namespaces _"/**  **/"_
  * double slash for inline comments _"//"_
  * single asterik + dashes for section breaks _"/* ------ delineated section ------ */"_

* variables/functions
 * lowercase, camelCase
 * avoid 1 letter variables/function names: t, i, x
 * __"var variableName = x"__

* Classes (prototyped objects)
 * First letter uppercase, CamelCase
 * __"var ClassName = function(){...}"__

* Inheritance
 * lowercase, camelCase
 * __"var inheritanceObj = new ClassName()"__

* Objects
 * lowercase, camelCase
 * __"var objName = {}"__


```javascript
/**
 * namespace
 *  - this is a singleton namespace
 */
var namespace = (function() {

    /**
     * @var {int|boolean|...} varName
     *  - Description of namespace global var
     */
    var variable = true;

    /**
     * @var {object} defaults
     *  - Description of object purpose
     */
    var defaults = {
          var1 : 'string',
          var2 : false,
          var3 : null,

          /**
           * function1
           *   - A description of the function
           * 
           * @param string param1
           * @param boolean param2
           */
          function1 : function(param1, param2) {

               // function stuff here

          }
    }; // ending bracket lines up with declaration
    
    /* ----- functions related to x (delineation)  ----- */

    /**
     * function2
     * 
     * @param {object} params description of param
     */
    function function2(params) {

        // short arrays
        var array = ['string', 'string', {'index1' : var1 }];

        // lengthy arrays
        var array = [
            {'index' : var1, 'index' : var2 },
            'string',
            ['2d','array',null] 
        ];

        // shorthands
        var params = params || {}; 
        var shorthandif = (typeof this_var != 'undefined') ? true : false;
        $.extend(defaults, params); // jquery merge objects

        // conditionals
        if (!defaults.param1) {
           return false;
        } else if(defaults.param2 == 'this') {
           // elseif
        } else {
           // else
        }

    };

})(); // end namespace

// jquery formatting
$(document).ready(function(){
  
    $('body').on('click', '.class', function() { // whitespace between params and after function declaration
          
         // indentation

    }); // ending brackets align with initial binding jquery object

});

```