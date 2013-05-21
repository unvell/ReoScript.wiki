ReoScript provides the ability to execute script for your application. If you planed to use ReoScript in your application, you should firstly consider about how do you want to use ReoScript in your application. ReoScript commonly could be used in following cases:

* **Application with script executing** - Software with Macro or Script is required to be available for end-user. (like VBA in Excel)
* **Console Script** - Make extensions for ReoScript in .Net Language, then write and call ReoScript engine to run scripts to call your extensions. 

### How to integrate ReoScript with your application

1. Download ReoScript binary or build source file. Add the following DLLs into reference list of your project.

        Antlr3.Runtime.dll
        Unvell.ReoScript.dll

2. Import the following namespace

        using Unvell.ReoScript;

3. Create [ScriptRunningMachine](ScriptRunningMachine) and keep it in your application session

        ScriptRunningMachine srm = new ScriptRunningMachine();

4. Run script from different source 
    * Run script from String

            srm.Run("console.log('hello world');");
    * Run script from Internal Resource

            using(MemoryStream ms = new MemoryStream(Resources.script)) {
                srm.Load(ms);
            }
    * Run script from File

            srm.Load("C:\\scripts\\main.rs");
    * Run script from Stream

            srm.Load(new NetworkStream(...));

See [ScriptRunningMachine](ScriptRunningMachine).