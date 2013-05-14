A brief of Language Specification of ReoScript.

## Language Elements

- Expression
- Statement
- Expression Statement
- Block

### Expression

An expression contains Mathematical operations, variable assignment, function calling and etc. Expression should not end with semicolon:

    1 + 2 + 3
    a = 10
    func()

Expression can be nested within '(' and ')':

    func() * (1 + 2)

**Expression** could not be executed directly, it should be contained by **Expression Statement** or **Statement**.

### Statement

Statement are language logic control, commonly means that what code should be executed in what case. ReoScript now support the following statements:

- if else
- for/while
- switch
- try catch finally

### Expression Statement



**Expression Statement** should end with semicolon:

    if (1 + 1 == 2) a = 3;

### Block

**Statement** and **Expression Statement** grouped in one scope within '{' and '}' called **Blcok**:

    {
        a = func() * (1 + 2);
        console.log(a);
    }

## Data Types

3 internal types of data are managed and processed in ReoScript.

- Primitive type (null, number, boolean, string)
- Object Value
- .Net Objects (available with AccessDirect)

### Primitive type

### Object Value

ReoScript uses standard ECMAScript/JavaScript data types and wrapper objects.

- Object
- String
- Boolean
- Number
- Array
- Date
- Error

See more details about [wrapper object](String-Number-and-Boolean).

## Language Control

### if else