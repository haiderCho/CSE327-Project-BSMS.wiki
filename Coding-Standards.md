<h1 align="center"> Coding Standards </h1>

<h2 align="center"> PHP & HTML </h2>

 ### Indentation:
 Use an indent of 4 spaces and don't use any tab because different computers use different setting for tab. 

 ### Line length:
 It is recommended to keep lines at approximately 75-85 characters long for better code readability.

 ### Naming Conventions
 Use lowercase letters in variable, action/filter, and function names. Use camelCase (never underscores) to separate words. Don’t abbreviate variable 
 names unnecessarily; let the code be unambiguous and self-documenting.

  ##### Example:
  ``` 
  function name( $variable ) {}
  function someName( $someVariable ) {}
   ```
 For function parameter names, it is strongly recommended to avoid reserved keywords as names, as it leads to hard to read and confusing code when using 
 the PHP 8.0 “named parameters in function calls” feature.
 Also keep in mind that renaming a function parameter should be considered a breaking change since PHP 8.0, so name function parameters with due care!

 Class, trait, interface and enum names should use Upper CamelCase.

  ##### Example:
  ``` 
  class WalkerCategory extends Walker {}
  interface MailerInterface {}
  trait ForbidDynamicProperties {}
  enum PostStatus {}
  ``` 

 ### Control Structures:
 These include if, for, while, switch, etc. Control statements should have one space between the control keyword and opening parenthesis, to distinguish 
 them from function calls. You are strongly encouraged to always use curly braces even in situations where they are technically optional.

  ##### Example:
  ``` 
  if ((condition1) || (condition2)) {
     action1;
  } elseif ((condition3) && (condition4)) {
     action2;
  } else {
     default action;
  }
  ``` 
### Doctype and layout
All documents must be using the HTML5 doctype and the `<html>` element should have a `"lang"` attribute. The `<head>` should also at a minimum include `"viewport"` and `"charset"` meta tags.

  ##### Example:
  ``` 
  <!DOCTYPE html>
  <html lang="en">
    <head>
      <meta charset="utf-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1">
      <title>Example Site</title>
    </head>
    <body></body>
  </html>
  ``` 

 ### Including meta data
 Classes should ideally only be used as styling hooks. If you need to include additional data in the HTML document, for example to pass data to 
 JavaScript, then the HTML5 data- attributes should be used.
  ``` 
  <a class="btn" data-format="csv">Download CSV</a>
  ``` 
These can then be accessed easily via jQuery using the `.data()` method.
  ``` 
  jQuery('.btn').data('format'); //=> "csv"

  // Get the contents of all data attributes.
  jQuery('.btn').data(); => {format: "csv"}
  ``` 
One thing to note is that the JavaScript API for datasets will convert all attribute names into camelCase. So `"data-file-format"` will become `fileFormat`.

  #### For example:
  ``` 
  <a class="btn" data-file-format="csv">Download CSV</a>
  ``` 
  #### Will become:
  ``` 
  jQuery('.btn').data('fileFormat'); //=> "csv"
  jQuery('.btn').data(); => {fileFormat: "csv"}
  ``` 

<h2 align="center"> CSS/SCSS </h2>

 ### Formatting
 All CSS documents must use two spaces for indentation and files should have no trailing whitespace. 

 Other formatting rules:
 * Use soft-tabs with a two space indent.
 * Use double quotes.
 * Use shorthand notation where possible.
 * Put spaces after : in property declarations.
 * Put spaces before { in rule declarations.
 * Use hex color codes #000 unless using rgba().
 * Always provide fallback properties for older browsers.
 * Use one line per property declaration.
 * Always follow a rule with one line of whitespace.
 * Always quote url() and @import() contents.
 * Do not indent blocks.

  ##### Example:
  ``` 
  .media {
    overflow: hidden;
    color: #fff;
    background-color: #000; /* Fallback value */
    background-image: linear-gradient(black, grey);
  }

  .media .img {
    float: left;
    border: 1px solid #ccc;
  }

  .media .img img {
    display: block;
  }

  .media .content {
    background: #fff url("../images/media-background.png") no-repeat;
  }
  ``` 
 ### Naming
All ids, classes and attributes must be lowercase with hyphens used for separation.

  ##### Example:
  ``` 
  /* GOOD */
  .dataset-list {}

  /* BAD */
  .datasetlist {}
  .datasetList {}
  .dataset_list {}
  ``` 
  ### Comments
Comments should be used liberally to explain anything that may be unclear at first glance, especially IE workarounds or hacks.

  ##### Example:
  ``` 
  .prose p {
    font-size: 1.1666em /* 14px / 12px */;
  }

  .ie7 .search-form {
    /*
      Force the item to have layout in IE7 by setting display to block.
      See: http://reference.sitepoint.com/css/haslayout
    */
    display: inline-block;
  }
  ``` 
### Modularity and specificity
Try keep all selectors loosely grouped into modules where possible and avoid having too many selectors in one declaration to make them easy to override.

  ##### Example:
  ``` 
  /* Avoid */
  ul#dataset-list {}
  ul#dataset-list li {}
  ul#dataset-list li p a.download {}
  ``` 

Instead here we would create a dataset “module” and styling the item outside of the container allows you to use it on it’s own e.g. on a dataset page:

  ##### Example:
  ``` 
  .dataset-list {}
  .dataset-list-item {}
  .dataset-list-item .download {}
  ``` 
In the same vein use classes make the styles more robust, especially where the HTML may change. For example when styling social links:

  ##### Example:
  ``` 
  <ul class="social">
    <li><a href="">Twitter</a></li>
    <li><a href="">Facebook</a></li>
    <li><a href="">LinkedIn</a></li>
  </ul>
  ``` 

You may use pseudo selectors to keep the HTML clean:

  ##### Example:
  ``` 
  .social li:nth-child(1) a {
    background-image: url(twitter.png);
  }

  .social li:nth-child(2) a {
    background-image: url(facebook.png);
  }

  .social li:nth-child(3) a {
    background-image: url(linked-in.png);
  }
  ``` 

However this will break any time the HTML changes for example if an item is added or removed. Instead we can use class names to ensure the icons always match the elements (Also you’d probably sprite the image :).

  ##### Example:
  ``` 
  .social .twitter {
    background-image: url(twitter.png);
  }

  .social .facebook {
    background-image: url(facebook.png);
  }

  .social .linked-in {
    background-image: url(linked-in.png);
  }
  ``` 
Avoid using tag names in selectors as this prevents re-use in other contexts.

  ##### Example:
  ``` 
  /* Cannot use this class on an <ol> or <div> element */
  ul.dataset-item {}
  ``` 
Also ids should not be used in selectors as it makes it far too difficult to override later in the cascade.

  ##### Example:
  ``` 
  /* Cannot override this button style without including an id */
  .btn#download {}
  ``` 

<h2 align="center"> JavaScript </h2>

<h3 align="center"> 
<a href="https://www.crockford.com/code.html"> Original Source </a>
</h3>

This is a set of coding conventions and rules for use in JavaScript programming. It is inspired by the Sun document Code Conventions for the Java Programming Language. It is heavily modified of course because JavaScript is not Java.

### JavaScript Files

JavaScript programs should be stored in and delivered as `.js` files.

JavaScript code should not be embedded in HTML files unless the code is specific to a single session. Code in HTML adds significantly to pageweight with no opportunity for mitigation by caching and compression.

`<script src=filename.js>` tags should be placed as late in the body as possible. This reduces the effects of delays imposed by script loading on other page components. There is no need to use the language or type attributes. It is the server, not the script tag, that determines the MIME type.

### Indentation
The unit of indentation is four spaces. Use of tabs should be avoided because (as of this writing in the 21st Century) there still is not a standard for the placement of tabstops. The use of spaces can produce a larger filesize, but the size is not significant over local networks, and the difference is eliminated by minification.

### Line Length
Avoid lines longer than 80 characters. When a statement will not fit on a single line, it may be necessary to break it. Place the break after an operator, ideally after a comma. A break after an operator decreases the likelihood that a copy-paste error will be masked by semicolon insertion. The next line should be indented 8 spaces.

### Comments
Be generous with comments. It is useful to leave information that will be read at a later time by people (possibly yourself) who will need to understand what you have done. The comments should be well-written and clear, just like the code they are annotating. An occasional nugget of humor might be appreciated. Frustrations and resentments will not.

It is important that comments be kept up-to-date. Erroneous comments can make programs even harder to read and understand.

Make comments meaningful. Focus on what is not immediately visible. Don't waste the reader's time with stuff like

``` js
i = 0; // Set i to zero.
```

Generally use line comments. Save block comments for formal documentation and for commenting out.

### Variable Declarations
All variables should be declared before used. JavaScript does not require this, but doing so makes the program easier to read and makes it easier to detect undeclared variables that may become implied globals. Implied global variables should never be used.

The var statements should be the first statements in the function body.

It is preferred that each variable be given its own line and comment. They should be listed in alphabetical order.

``` js
var currentEntry, // currently selected table entry
    level = 0,    // indentation level
    size;         // size of table
```

JavaScript does not have block scope, so defining variables in blocks can confuse programmers who are experienced with other C family languages. Define all variables at the top of the function.

Use of global variables should be minimized. Implied global variables should never be used.

### Function Declarations
All functions should be declared before they are used. Inner functions should follow the var statement. This helps make it clear what variables are included in its scope.

There should be no space between the name of a function and the ( (left parenthesis) of its parameter list. There should be one space between the ) (right parenthesis) and the { (left curly brace) that begins the statement body. The body itself is indented four spaces. The } (right curly brace) is aligned with the line containing the beginning of the declaration of the function.

``` js
function outer(c, d) {
    var e = c * d;

    function inner(a, b) {
        return (e * a) + b;
    }

    return inner(0, 1);
}
```

This convention works well with JavaScript because in JavaScript, functions and object literals can be placed anywhere that an expression is allowed. It provides the best readability with inline functions and complex structures.

``` js
function getElementsByClassName(className) {
    var results = [];
    walkTheDOM(document.body, function (node) {
        var a;                  // array of class names
        var c = node.className; // the node's classname
        var i;                  // loop counter

       // If the node has a class name, then split it into a list of simple names.
       // If any of them match the requested name, then append the node to the set of results.
        if (c) {
            a = c.split(' ');
            for (i = 0; i < a.length; i += 1) {
                if (a[i] === className) {
                    results.push(node);
                    break;
                }
            }
        }
    });
    return results;
}
```

If a function literal is anonymous, there should be one space between the word function and the ( (left parenthesis). If the space is omited, then it can appear that the function's name is function, which is an incorrect reading.

``` js
div.onclick = function (e) {
    return false;
};

that = {
    method: function () {
        return this.datum;
    },
    datum: 0
};
```

Use of global functions should be minimized.

When a function is to be invoked immediately, the entire invocation expression should be wrapped in parents so that it is clear that the value being produced is the result of the function and not the function itself.

``` js
var collection = (function () {
    var keys = [], values = [];

    return {
        get: function (key) {
            var at = keys.indexOf(key);
            if (at >= 0) {
                return values[at];
            }
        },
        set: function (key, value) {
            var at = keys.indexOf(key);
            if (at < 0) {
                at = keys.length;
            }
            keys[at] = key;
            values[at] = value;
        },
        remove: function (key) {
            var at = keys.indexOf(key);
            if (at >= 0) {
                keys.splice(at, 1);
                values.splice(at, 1);
            }
        }
    };
}());
```

### Names

Names should be formed from the 26 upper and lower case letters (A .. Z, a .. z), the 10 digits (0 .. 9), and _ (underbar). Avoid use of international characters because they may not read well or be understood everywhere. Do not use $ (dollar sign) or \ (backslash) in names.

Do not use _ (underbar) as the first character of a name. It is sometimes used to indicate privacy, but it does not actually provide privacy. If privacy is important, use the forms that provide private members. Avoid conventions that demonstrate a lack of competence.

Most variables and functions should start with a lower case letter.

Constructor functions which must be used with the new prefix should start with a capital letter. JavaScript issues neither a compile-time warning nor a run-time warning if a required new is omitted. Bad things can happen if new is not used, so the capitalization convention is the only defense we have.

Global variables should be in all caps. (JavaScript does not have macros or constants, so there isn't much point in using all caps to signify features that JavaScript doesn't have.)

### Statements

#### Simple Statements

Each line should contain at most one statement. Put a ; (semicolon) at the end of every simple statement. Note that an assignment statement which is assigning a function literal or object literal is still an assignment statement and must end with a semicolon.

JavaScript allows any expression to be used as a statement. This can mask some errors, particularly in the presence of semicolon insertion. The only expressions that should be used as statements are assignments and invocations.

#### Compound Statements

Compound statements are statements that contain lists of statements enclosed in { } (curly braces).

The enclosed statements should be indented four more spaces.
The { (left curly brace) should be at the end of the line that begins the compound statement.
The } (right curly brace) should begin a line and be indented to align with the beginning of the line containing the matching { (left curly brace).
Braces should be used around all statements, even single statements, when they are part of a control structure, such as an if or for statement. This makes it easier to add statements without accidentally introducing bugs.
Labels

Statement labels are optional. Only these statements should be labeled: while, do, for, switch.

#### return Statement

A return statement with a value should not use ( ) (parentheses) around the value. The return value expression must start on the same line as the return keyword in order to avoid semicolon insertion.

#### if Statement

The if class of statements should have the following form:

``` js
if (condition) {
    statements
}

if (condition) {
    statements
} else {
    statements
}

if (condition) {
    statements
} else if (condition) {
    statements
} else {
    statements
}
```

#### for Statement

A for class of statements should have the following form:

``` js
for (initialization; condition; update) {
    statements
}

for (variable in object) {
    if (filter) {
        statements
    } 
}
```

The first form should be used with arrays and with loops of a predeterminable number of iterations.

The second form should be used with objects. Be aware that members that are added to the prototype of the object will be included in the enumeration. It is wise to program defensively by using the hasOwnProperty method to distinguish the true members of the object:

``` js
for (variable in object) {
    if (object.hasOwnProperty(variable)) {
        statements
    } 
}
```

#### while Statement

A while statement should have the following form:

``` js
while (condition) {
    statements
}
```

#### do Statement

A do statement should have the following form:

``` js
do {
    statements
} while (condition);
```

Unlike the other compound statements, the do statement always ends with a ; (semicolon).

#### switch Statement

A switch statement should have the following form:

``` js
switch (expression) {
case expression:
    statements
default:
    statements
}
```

Each case is aligned with the switch. This avoids over-indentation.

Each group of statements (except the default) should end with break, return, or throw. Do not fall through.

#### try Statement

The try class of statements should have the following form:

``` js
try {
    statements
} catch (variable) {
    statements
}

try {
    statements
} catch (variable) {
    statements
} finally {
    statements
}
```

#### continue Statement

Avoid use of the continue statement. It tends to obscure the control flow of the function.

#### with Statement

The with statement should not be used.

### Whitespace

Blank lines improve readability by setting off sections of code that are logically related.

Blank spaces should be used in the following circumstances:

A keyword followed by ( (left parenthesis) should be separated by a space.

``` js
while (true) {
```

A blank space should not be used between a function value and its ( (left parenthesis). This helps to distinguish between keywords and function invocations.
All binary operators except . (period) and ( (left parenthesis) and [ (left bracket) should be separated from their operands by a space.
No space should separate a unary operator and its operand except when the operator is a word such as typeof.
Each ; (semicolon) in the control part of a for statement should be followed with a space.
Whitespace should follow every , (comma).
Bonus Suggestions

### {} and []

Use {} instead of new Object(). Use [] instead of new Array().

Use arrays when the member names would be sequential integers. Use objects when the member names are arbitrary strings or names.

### , (comma) Operator

Avoid the use of the comma operator except for very disciplined use in the control part of for statements. (This does not apply to the comma separator, which is used in object literals, array literals, var statements, and parameter lists.)

### Block Scope

In JavaScript blocks do not have scope. Only functions have scope. Do not use blocks except as required by the compound statements.

### Assignment Expressions

Avoid doing assignments in the condition part of if and while statements.

Is

``` js
if (a = b) {
```

a correct statement? Or was

``` js
if (a == b) {
```

intended? Avoid constructs that cannot easily be determined to be correct.

### === and !== Operators.

It is almost always better to use the === and !== operators. The == and != operators do type coercion. In particular, do not use == to compare against falsy values.

### Confusing Pluses and Minuses

Be careful to not follow a + with + or ++. This pattern can be confusing. Insert parents between them to make your intention clear.

``` js
total = subtotal + +myInput.value;
```

is better written as

``` js
total = subtotal + (+myInput.value);
```

so that the + + is not misread as ++.

### eval is Evil
The eval function is the most misused feature of JavaScript. Avoid it.
eval has aliases. Do not use the Function constructor. Do not pass strings to setTimeout or setInterval.