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

### Method to extend ReoScript for your application

Although ReoScript provides [[DirectAccess]] mechanism to access .Net object directly, it is recommended that writing wrapper object and method for script in your application. 

For example, assume that there is a .Net object with a method:

    public class Application
    {
        public void Start() { ... }
    }

With [[DirectAccess]], you would be able to call 'Start' method from script directly:

    var app = new Application();
    app.start(); 

But if you reformed your .Net program, like renaming method, the script will be unavailable. For usability it is recommended that writing wrapper method for your application and script. 

1. Create wrapper object - create a class inheriting from [[ObjectValue]], keep an instance of original object. And add methods that you want to provide for script.

        public class ApplicationObject : ObjectValue 
        {
            public Application Application { get; set; }

            public ApplicationObject() {
                // keep original instance
                this.Application = new Application();
 
                // add wrapper method
                this["start"] = new NativeFunctionObject("start", (ctx, owner, args)=> {
                    this.Application.Start();
                });
            }
        }

    About function extension please see [[NativeFunctionObject]].

2. Import this wrapper object type into script context

        // prepare srm
        ScriptRunningMachine srm = new ScriptRunningMachine();

        // import .Net type into srm
        srm.ImportType(typeof(ApplicationObject), "Application");

Then the Application class will be available to script.

    var app = new Application();
    app.start();

    
    
         