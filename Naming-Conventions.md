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

* 3 spaces for tabs (don't use tabs!)
* Clean spacing, robust comments, and good variable names

### php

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

                        // shorthand
                        $some_var = isset($this_var) ? $this_var : $that_var

                        // long shorthand
                        $some_var = isset($this_is_a_long_var_name) && empty($another_long_var_name) ?
                                    ($this_var + $that_var + $another_var) / $divide_it :
                                    ($other_long_conditional + $other_long_conditional2) / $divide_that;


                        return $return;
                      
                  }

            }
     ?>
```

### javascript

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