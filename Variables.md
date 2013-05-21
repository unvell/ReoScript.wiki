The Variables can be defined by following syntax:

    [var] identifier[ = expression] [, identifier[ = expression]]+;

where

 * **var** keyword used to declare whether the variable is required to store in current call-scope.
 * **identifier** is the name of variable, composed by digits, letters, $ and _.
 * **expression** used to initialize this variable. The value of expression will be evaluated. A null value will be set if expression is ignored.

For example:

    var a = 10;         // declare 'a' in current call-scope, and set 'a' to 10
    var b;              // declare 'b' in current call-scope, 'b' is null

### Declaration List

Variables be declared in same scope if _var_ keyword to be specified.

    var c = 20, d;      // declare 'c' and 'd' in current call-scope, set 'c' to 20 and 'd' to null

### Call-scope

A call-scope is a session of function calling, which be created at function calling start and destroyed at function calling end.

For example, assume that there is 'hello' in script:

    function hello() {
        var a = 10;
        return a;
    }

When we to call this function using `hello();`:

    // root call-scpoe
    hello();

    // new call-scope be created and pushed into call-stack
    // call hello
    {
    var a = 10;        // 'a' be declared in new call-scope 
    return a;          // value of 'a' be returned 
    }                  // calling finished, new call-scope will be destroyed 
                       // 'a' will also be destoryed

    // resume root call-scope
    ...

#### Override 

A variable declared with _var_ keyword in inner scope will always overrides a variable that declared in outer scope. For example:

    var a = 10;
    
    function hello() {
        var a = 20;
        console.log('a = ' + a);
    }

    hello();

The result is:

    a = 20


