## ReoScript
**Script language interpreter for .Net programs**

ReoScript is a powerful JavaScript-like script language engine implemented in C#. It was be designed for inclusion in applications that require a built-in, easy to use script language with high scalability and no dependencies other language like C/C++.

![ReoScript Editor](http://www.unvell.com/ReoScript/images/editor.png)

## Features

- Fully JavaScript statements and operators implement
- [JSON](wiki/JSON) and Array literals
- Fully prototype chain mechanism
- [Lambda Expression](wiki/Lambda-Expression)
- [Enhanced Array Enumerator](wiki/Enumerator) and Collection Operations
- Enhanced Async-calling with arguments passing
- Data exchange with .Net CLR
- [Property Extension](http://www.unvell.com/ReoScript/topics/GetterAndSetter.aspx) and [Function Extension](http://www.unvell.com/ReoScript/topics/NativeFunctionValue.aspx)
- Access .Net object with [DirectAccess](http://www.unvell.com/ReoScript/topics/DirectAccess.aspx)
- [Using .Net Types](http://www.unvell.com/ReoScript/topics/TypeImporting.aspx) and [Event Binding](http://www.unvell.com/ReoScript/topics/EventBinding.aspx)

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

#### How To

* [How to use ReoScript to run JavaScript](wiki/How-to-use-ReoScript-to-run-JavaScript)
* [How to integrate with .Net program](wiki/Integrate-with-.Net-program)
* [How to extend function for script in .Net program](wiki/How-to-extend-function-for-script)
* [How to run script in Windows Console](wiki/Console Runner)

#### Usage

* [Language Specification](wiki/Language-Specification)
    - [Statements](wiki/Statements)
    - [import keyword](wiki/import-keyword)
    - [Lambda Expression](wiki/Lambda-Expression)
    - [String Number and Boolean](wiki/String-Number-and-Boolean)
* [JSON](wiki/JSON)
* [Enumerator](wiki/Enumerator)
* [Constructor And Initializer](Constructor And Initializer)
* [Error Handling](wiki/Error-Handling)

#### Integrate with .Net

* [ScriptRunningMachine](wiki/ScriptRunningMachine)
    - [WorkMode](wiki/WorkMode)
    - [CoreFeatures](wiki/CoreFeatures)
    - [Standard I/O Interface](Standard-IO-Interface)
* [DirectAccess](wiki/DirectAccess)
* [ObjectValue](wiki/ObjectValue)
* [NativeFunctionObject](wiki/NativeFunctionObject)
* [Property Getter and Setter](Property-Getter-and-Setter)
* [CLR Event Binding](CLR-Event-Binding)

## Change Log

Here is [Change Log](wiki/Change Log).

## Third-Party

The following software may be included in this product:

- [ANTLR v3](3rd-Party-Licenses)
- [FastColoredTextBox](3rd-Party-Licenses)

## License

GNU Lesser General Public License (LGPLv3).

Jing, Lu (lujing@unvell.com) 

Copyright(c) 2012-2013 unvell, All Rights Reserved.