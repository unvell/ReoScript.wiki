### Choose a way to using ReoScript

ReoScript provides the ability to support script executing in your application. If you planed to use ReoScript in your application, you should firstly consider how do you want to integrate ReoScript with your application. ReoScript commonly could be used in following cases:

 1. Software with Macro or Script feature is required to be available for end-user (like VBA in Excel)
 2. Make extensions for ReoScript in .Net Language, then write and run scripts to call your extensions. (like a shell script)

### How to integrate ReoScript with your application

1. Download ReoScript binary or build source file. Add the following DLLs into reference list of your project.

        Antlr3.Runtime.dll
        Unvell.ReoScript.dll

2. Import the following namespace

        using Unvell.ReoScript;

3. Create [ScriptRunningMachine](ScriptRunningMachine) and keep it in your application session

        ScriptRunningMachine srm = new ScriptRunningMachine();

4. Decide how to run your script 
    * Run script from String
    * Run script from Resource file
    * Run script from File
    * Run script from Stream

    See [ScriptRunningMachine](ScriptRunningMachine).

