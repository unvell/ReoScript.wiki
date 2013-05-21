## ReoScript
**Script language engine for .Net programs**

ReoScript is a powerful JavaScript-like script language engine implemented in C#. It was designed for inclusion in applications that require a built-in, easy to use script language with high scalability and no dependencies other language like C/C++.

See [[What is ReoScript]].

![ReoScript Editor](http://www.unvell.com/ReoScript/images/editor.png)

## Features

- Fully JavaScript [Statements](wiki/Statements) and operators implement
- [JSON](wiki/JSON) and Array literals
- Fully prototype chain mechanism
- [Lambda Expression](wiki/Lambda-Expression)
- [Enhanced Array Enumerator](wiki/Enumerator) and Collection Operations
- [Enhanced Async-calling](wiki/Enhanced-Async-Calling) with arguments passing
- Data exchange with .Net CLR
- [Property Extension](wiki/Property-Getter-And-Setter) and [Function Extension](wiki/NativeFunctionObject)
- Access .Net object with [DirectAccess](wiki/DirectAccess)
- [Using .Net Types](wiki/CLR-Type-Importing) and [Event Binding](wiki/CLR-Event-Binding)

ReoScript is not completely compliant to JavaScript/ECMAScript standard, it has stricter syntax check and own additional syntax, function and object in order to enhance usability of data exchange. 

ReoScript provides a simple script Editor it can be used to write and execute script directly. The Editor can also be included in application and provided to end-user.

ReoScript also support run script file from Windows Console using [Console Runner](wiki/Console-Runner) it was available since ReoScript 1.2.

## Getting Started

### Hello World!

1. Download or build the following DLLs, add they into reference list of target project

        Antlr3.Runtime.dll
        Unvell.ReoScript.dll

2. Import the following namespace
    
        using Unvell.ReoScript;

3. Create [ScriptRunningMachine](ScriptRunningMachine) and run script
    
        ScriptRunningMachine srm = new ScriptRunningMachine();
        srm.Run("alert('hello world!');");

    (Semicolons at end of line in ReoScript are required)


### Development Documents

* Getting Started
    * [How to use ReoScript to run JavaScript](wiki/How-to-use-ReoScript-to-run-JavaScript)
    * [How to integrate with .Net program](wiki/Integrate-with-.Net-program)
    * [How to extend function for script in .Net program](wiki/How-to-extend-function-for-script)
    * [How to run script in Windows Console](wiki/Console Runner)
* [Language Specification](wiki/Language-Specification)
    - [[Variables]]
    - [Statements](wiki/Statements)
    - [String Number and Boolean](wiki/String-Number-and-Boolean)
    - [Constructor And Initializer](wiki/Constructor-And-Initializer)
    - [Enumerator](wiki/Enumerator)
    - [Lambda Expression](wiki/Lambda-Expression)
    - [import keyword](wiki/import-keyword)
    - [Error Handling](wiki/Error-Handling)
    - [JSON](wiki/JSON)
* Integrate with .Net
    * [ScriptRunningMachine](wiki/ScriptRunningMachine)
        - [WorkMode](wiki/WorkMode)
        - [CoreFeatures](wiki/CoreFeatures)
        - [Standard I/O Interface](wiki/Standard-IO-Interface)
    * [ObjectValue](wiki/ObjectValue)
    * [DirectAccess](wiki/DirectAccess)
    * [Property Getter and Setter](wiki/Property-Getter-and-Setter)
    * [NativeFunctionObject](wiki/NativeFunctionObject)
    * [CLR Event Binding](wiki/CLR-Event-Binding)

## What is the new?

See [Change Log](wiki/Change Log).

## Third-Party

The following software may be included in this product:

- [ANTLR v3](wiki/3rd-Party-Licenses)
- [FastColoredTextBox](wiki/3rd-Party-Licenses)

## License

GNU Lesser General Public License (LGPLv3).

Jing, Lu (lujing@unvell.com) 

Copyright(c) 2012-2013 unvell, All Rights Reserved.