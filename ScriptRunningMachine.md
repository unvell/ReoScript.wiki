ScriptRunningMachine (something called SRM) is the main class of ReoScript to run script in .Net program. 

## Prepare ScriptRunningMachine

Create ScriptRunningMachine using default constructor:

    ScriptRunningMachine srm = new ScriptRunningMachine();

ScriptRunningMachine will be created with default Standard Features. If you want change what kind of features could be used in script you may use the following constructor:

    ScriptRunningMachine srm = new ScriptRunningMachine(CoreFeatures.FullFeatures);

For more details about CoreFeatures Specification, [see here](CoreFeatures).

## Using ScriptRunningMachine to Run Script

ScriptRunningMachine provides two types of method to run script:

### Load

* void Load(string filepath)
* void Load(Uri uri)
* void Load(Stream stream)

### Run

* object Run(string script)
* object Run(FileInfo fileInfo)

_Load_ method used to load script library, run script without return final result. _Run_ method usually used to run a piece of code of script, such as invoking function of script and retrieving return value.

### Run script from string

    srm.Run("alert('hello world!');");

### Run script from file

    srm.Load("C:\folder\Script.rs");

### Calculate Expression

You may use _srm.CalcExpression_ to calculate an expression and get its result. (See [Language Specification](Language-Specification) to learn about ReoScript Expression)

    object result = srm.CalcExpression("2 * (3 + 4)");

The result is:

    14

## Integrated with .Net program

### Understand GlobalObject

There is a invisibility object existed in script context, see code below:

    a = 10;    // assume a does not exist

If we use the following code to view the value of "a" in JavaScript:

    console.log(window.a);

The '10' will be printed in console:

    10

In fact, "a" was be defined as property existed in global object called _window_. In ReoScript, there is also global object but called _script_:

    debug.assert( a === script.a );

When the code of script running in most outer scope (not called inner function), all variables will be defined as property of global object even the function define:

    function start() {
        console.log('start!');
    }

It same as the following code:

    script.start = function() {
        console.log('start!');
    };

Call this global function:

    start();

Or call it using following syntax:

    script.start();

### Modify GlobalObject in .Net program

GlobalObject can be accessed directly from .Net program using the following methods:

 * srm.SetGlobalVariable(string key, object object)
 * srm.GetGlobalVariable(string key)
 * srm.RemoveGlobalVariable(string key)
 * srm[string key] = object;

#### Add variable into GlobalObject

Modify SRM in .Net program:

    srm["k"] = 10;

Then use this variable in ReoScript:

    console.log(k);

The result is:

    10

#### Add function into GlobalObject

For define a function in .Net program and use it in script, you may use [NativeFunctionObject](NativeFunctionObject) class. 

    srm["exec"] = new NativeFunctionObject("exec", (ctx, owner, args) =>
    {
      if (args.Length <= 0) return null;

      string exeName = Convert.ToString(args[0]);
      System.Diagnostics.Process.Start(exeName);

      return null;
    });

Then call this function in script:

    exec("notepad.exe");

The Windows Notepad should be started up.
