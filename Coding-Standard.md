# Coding Standards


## PHP & HTML

### Naming Conventions
Use lowercase letters in variable, action/filter, and function names. Use camelCase (never underscores) to separate words. Don’t abbreviate variable names unnecessarily; let the code be unambiguous and self-documenting.

##### Example:
``` 
function someName( $someVariable ) {}
 ```
For function parameter names, it is strongly recommended to avoid reserved keywords as names, as it leads to hard to read and confusing code when using the PHP 8.0 “named parameters in function calls” feature.
Also keep in mind that renaming a function parameter should be considered a breaking change since PHP 8.0, so name function parameters with due care!

Class, trait, interface and enum names should use Upper CamelCase.
``` 
class WalkerCategory extends Walker {}
interface MailerInterface {}
trait ForbidDynamicProperties {}
enum PostStatus {}
``` 


## CSS/SCSS

## JavaScript