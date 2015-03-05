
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

## II. Naming

    * Use camelCase, not underscores, for variable, function and method names, arguments;
    * Naming of methods should be based generally on its task/function
    * Do not misspell function and variable names;
           Ex: isValed (isValid), int saerch (search) 
    * Do not use Bedazzling names;
           Ex: marrypoppins = (superman + starship) /god;
    * Do not use misleading names;
           Ex: The method name isValid(x) should check if x is a valid value but instead, the developer named that
               method to addValue(x)
    * Do not use repeating alphabet variables;
           Ex: ii,jj,kk
    * Do not use mathematical operators for variable names
           Ex: openParen, slash, asterisk, equals
    * Do not use similar-sounding, similar looking variable names

## III. Documentation

    * Comments on the output Nested loops and conditions, functions are encouraged for easier maintenance 
      and efficiency
    * Complex calculations should also have its comments .
  

## IV. Testing

    * Write 3-4 test cases;
    * Test codes even it handles error cases and machine crashes;

## V. Program Design

    * Do not use dummy interface;
    * Use local variable inside the method if it is really needed; 
    * Do not use three dimensional arrays;
    * Methods should not have side effects;
   
## VI. Coding Obfuscation

    * Long lines must be avoided;
    * Do not convert indirectly;
    * Avoid too much nested loops;
    * Use exceptions handler when needed;
    * After every if else, loop statements, indent the code with 4 spaces;
    * After every try catch statements, indent the code with 5 spaces;
      Ex : try{
                String dBname = "bank";
                String host="jdbc:mysql://localhost:3306/bank";
                String username="root";
                String password="root";
                Connection con = DriverManager.getConnection( host, username, password );
           }catch(SQLException e){
    * Indent the error message after the catch statement with 5 spaces
      Ex :  }catch(SQLException e){
                 System.out.println(e.getMessage());
    * Do not use confounding imports;
      Ex : import MyPackage.Read; 
           import MyPackage.Write
     Do not use
           import Mypackage. *;
          