There is a console runner available from ReoScript v1.2. The script file could be executed by this shell runner  program.

### Get Console Runner

Download ReoScript binary library or build source file. Console runner could be find in the following path:

    ReoScript\ReoScriptRunner\Bin\Debug

If you build ReoScript with Release configuration. The last folder should be 'Release'.

### Getting Started

1. Open Notepad, write following code and save as file named "Sample.rs":

    Sample.rs:

        function hello() {
          console.log('Hello World!');
        }
   
        hello();

2. In command prompt, execute following command:

        C:\> ReoScript.exe Sample.rs

3. The 'Hello World!' will be printed out:

        C:\> ReoScript.exe Sample.rs
        Hello World!

        C:\> 

### About Core Features Library

All Core Features will be supported if script executed from Console Runner. See more about [CoreFeatures](CoreFeatures).

### Runner Parameters 

* **-workpath**: Specify the work path for Runner

    When another script file may be imported from current script file by [_import_](keyword:-import) keyword. The relative path of script file depends on _workpath_ to locate where does the file exist. e.g.:

    Sample.rs:

        import "other.rs";      // import another script file
        other_func();           // dummy call function defined in other.rs

    By default, ReoScript uses the path where ReoScript.exe was started up as default workpath. If the _workpath_ is C:\\, ReoScript will also find _other.rs_ in C:\\. However, you could explicitly change the _workpath_ to another path as below:

        C:\> ReoScript.exe Sample.rs -workpath "D:\Scripts"

* **-debug**: Enable debug support

    There is an object name 'debug' will be added into GlobalObject in script. The debug object provides the following methods:

    * debug.assert(boolean)
    * debug.assert(result, expect)
    * debug.Stopwatch

    For example:

        C:\> ReoScript.exe Sample.rs -debug

* **-exec**: Run specified script

    Sample.rs:

        function hello() {
          console.log('Hello World!');
        }

    Execute runner with -exec argument:

        C:\> ReoScript.exe Sample.rs -exec "hello();"
        Hello World!
        
        C:\> 
        