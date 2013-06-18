ReoScript provides the ability to execute script in your application. It usually could be used in the following cases:

* **Application with script execution** 

    Software with Macro or Script execution is required to be available for end-user. (like VBA in Excel)

* **Script to be ran under a native library that is provided by your Application**

    You have a library written in .NET program, and you want to your end-user can use them by writing script.

* **Console Script Execution**

    Some batch process program, Daily build, File publish or something else. You are able to make extensions for ReoScript in .NET program, and writing and running the script in console.

### Setup ReoScript

1. Download ReoScript binary or build source file. Add the following DLLs into reference list of your project.

        Antlr3.Runtime.dll
        Unvell.ReoScript.dll

2. Import the following namespace

        using Unvell.ReoScript;

3. Create [[ScriptRunningMachine]] and keep the instance

        ScriptRunningMachine srm = new ScriptRunningMachine();

4. Run script from different source 
    * Run script in text

            srm.Run("console.log('hello world');");
    * Run script from internal resource

            using(MemoryStream ms = new MemoryStream(Resources.script)) {
                srm.Load(ms);
            }
    * Run script from specified file

            srm.Load("C:\\scripts\\main.rs");
    * Run script from specified stream (could be a network, or unzipped stream etc.)

            srm.Load(new NetworkStream(...));

    See [[ScriptRunningMachine]].

### The practices to integrate ReoScript in your application

There are two practices to integrate ReoScript in your application.
- Wrapper Objects, Properties and Methods (Manual Mode)
- [[DirectAccess]] (Automatic Mode)

#### Wrapper Objects, Properties and Methods (Manual Mode)

To connect the script world and .NET world, the wrapper objects, properites and methods are necessary to be written.

                  +-----------------------------------------------+
                  +                 Script world                  +
                  +--- Wrapper objects, properties and methods ---+  
                  +               .NET Application                +
                  +-----------------------------------------------+
 

Although ReoScript provides [[DirectAccess]] mechanism to access .NET object directly, it is recommended that writing wrapper objects and methods for script in your application. 

For example, assuming there is a .NET object with one method and property:

    public class Application
    {
        public void Start() { ... }
        public string Name { get; set; }
    }

With [[DirectAccess]], you would be able to call 'Start' method from script directly:

    var app = new Application();
    app.start();

Or access its property like:

    app.name = 'stuff';

But if you reformed your .NET program, like renaming method, the script will be unavailable. For usability it is recommended that writing wrapper method for your application and script. 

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


    
         