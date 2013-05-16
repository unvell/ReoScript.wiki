### Architecture

ReoScript provides the ability to support script executing in your application. Before you integrate ReoScript with your application, it is have a think about what kind of script you want to execute and how the script you want to be executed.

#### What ReoScript can do?

The following features are available:

 * 

#### What you want to do?

According to your mind, 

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