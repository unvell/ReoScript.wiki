### Run JavaScript in .Net program

Download ReoScript binary library or build source code. The following two DLLs should be added into target project.

* Antlr3.Runtime.dll
* Unvell.ReoScript.dll

And import this namespace:

* using Unvell.ReoScript;

There is a main class named [ScriptRunningMachine](ScriptRunningMachine) available in ReoScript, you should use it to load/run JavaScript.

    ScriptRunningMachine srm = new ScriptRunningMachine();

Now there is a run-time machine and default context was be created. (Learn more about [ScriptRunningMachine](ScriptRunningMachine))

    srm.Run("alert('hello world!');");

A message box with text 'hello world' will be display.

### Different between ReoScript and JavaScript

There is a brief of what the different between ReoScript and JavaScript:

1. ReoScript requests more stricter syntax check. Except [block](Language-Specification) (non-anonymous function, if, for, switch and etc.), all [Sentences](Language-Specification) in ReoScript should be end with semicolons.

        function count() { return 10 }         // error
        function count() { return 10; }        // ok

        var a = function() { return 10; }      // error
        var a = function() { return 10; };     // ok

2. [GlobalObject](GlobalObject) named _window_ in JavaScript but named _script_ in ReoScript.

        window.hello = function() { };         // JavaScript
        script.hello = function() { };         // ReoScript

3. Iteration for...in over on Array returns element self 

        var arr = [1, 5, 'ok', false];
        for(e in arr) console.log(e);

    The result is:

        JavaScript    ReoScript
        0             1
        1             5
        2             ok
        3             false

    See about [Enumeration](Enumeration).

4. Regular Expressions currently not supported. However, you can make an extension such as extended native function to support .Net Regular Expressions for script. (See [How to extend function for script](How-to-extend-function-for-script))

### Run ReoScript in Windows Console

You may also run a file that contains whole ReoScript in Windows Console by [ReoScript Runner](Console-Runner). It available since ReoScript v1.2. (See [ReoScript Runner](Console-Runner))
