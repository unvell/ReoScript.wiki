There is a console runner provided from ReoScript v1.2. The script file could be executed by this shell runner  program.

### Get Console Runner

Download ReoScript binary library or build source file. Console runner could be find in the following path:

    ReoScript\ReoScriptRunner\Bin\Debug

If you build ReoScript with Release configuration. The last folder should be 'Release'.

### Getting Started

1. Open Notepad, write following code and save as file named "Sample.rs":

        function hello() {
          console.log('Hello World!');
        }
   
        hello();

2. In command prompt, execute following command:

        C:\> ReoScript.exe Sample.rs

3. The 'Hello World!' should be printed in console:

        C:\> ReoScript.exe Sample.rs
        Hello World!

        C:\>

### Core Features Library

All Core Features will be supported by Console Runner. See more about [Core Features](Core-Features).