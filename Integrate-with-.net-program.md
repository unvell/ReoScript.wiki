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

### Something you may need to consider 

#### Change ScriptRunningMachine WorkMode

#### Change ScriptRunningMachine CoreFeatures
