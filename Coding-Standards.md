# ## # Coding Standards

## I. Structure
    * Add a single space after each comma delimiter;
    * Add a single space around binary operators (==, &&, ...), with the exception of the concatenation   
      (.) operator;
    * Place unary operators (!, --, ...) adjacent to the affected variable;
    * Add a comma after each array item in a multi-line array, even after the last one;
    * Add a blank line before return statements, unless the return is alone inside a statement-group  
      (like an if statement);
    * Use braces to indicate control structure body regardless of the number of statements it contains;
    * Define one class per file - this does not apply to private helper classes that are not intended to 
      be instantiated from the outside and thus are not concerned by the PSR-0 standard;
    * Declare class properties before methods;
    * Declare public methods first, then protected ones and finally private ones. The exceptions to this  
      rule are the class constructor and the setUp and tearDown methods of PHPUnit tests, which should  
      always be the first methods to increase readability;
    * Use parentheses when instantiating classes regardless of the number of arguments the constructor 
      has;

## Naming

    * Use camelCase, not underscores, for variable, function and method names, arguments;
    * Method names that are long and containing several words can be partially named with acronyms;
    * Do not misspell function and variable names;
           Ex: isValed (isValid), int saerch (search) 
    * Do not use Bedazzling names;
           Ex: marrypoppins = (superman + starship) /god;
    * Do not use misleading names;
    * Do not use variables like ii,jj,kk;
## Documentation
  

## Testing

## Program Design
   * Do not use dummy interface;
   * Use local variable inside the method if it is really needed
   * 