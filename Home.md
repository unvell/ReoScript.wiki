# ReoScript

ReoScript is an ECMAScript-like script language interpreter designed to integrate in .NET program. ReoScript makes your application can run script program.

## Features

* ECMAScript-like syntax
* Various methods support to integrate into .NET application
* Support to add customize objects, types and functions
* Directly access to .NET classes; including using .NET framework classes
* Enhanced syntax and extension features, like import keyword and lambda expressions

## Document

* Getting Started
    * [[How to use ReoScript to run JavaScript]]
    * [How to integrate with .NET program](wiki/Integrate-with-.Net-program)
    * [How to extend function for script in .NET program](wiki/How-to-extend-function-for-script)
    * [How to run script in Windows Console](wiki/Console-Runner)
    * [[Language Feature]]
* [Language Specification](Language-Specification)
    - [[Statements]]
    - [[Variables]]
    - [[Functions]]
    - [[String Number and Boolean]]
    - [[Constructor And Initializer]]
    - [[Prototype]]
    - [[Enumerator]]
    - [[Lambda Expression]]
    - [[import keyword]]
    - [[Error Handling]]
    - [[JSON]]
* Integration with .NET
    * [[ScriptRunningMachine]]
        - [[WorkMode]]
        - [[CoreFeatures]]
        - [Standard I/O Interface](Standard-IO-Interface)
    * [[ObjectValue]]
    * [[Reflection]]
    * [[DirectAccess]]
    * [[Property Getter and Setter]]
    * [[NativeFunctionObject]]
    * [[CLR Event Binding]]
    * [[Reflection]]