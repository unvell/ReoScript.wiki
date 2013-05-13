ScriptRunningMachine is the main class of ReoScript to run script in .Net program. 

## Using ScriptRunningMachine

### Create

Create ScriptRunningMachine using default constructor:

    ScriptRunningMachine srm = new ScriptRunningMachine();

ScriptRunningMachine will be created with default Standard Features. If you want change what kind of features could be used in script you may use the following constructor:

    ScriptRunningMachine srm = new ScriptRunningMachine(CoreFeatures.FullFeatures);

For more details about CoreFeatures Specification, [see here](CoreFeatures).

### Run Script

ScriptRunningMachine provides two types of method to run script:

#### Load

* void Load(string filepath)
* void Load(Uri uri)
* void Load(Stream stream)

#### Run

* object Run(string script)
* object Run(FileInfo fileInfo)

_Load_ method used to load script library, run script without return final result.

_Run_ method usually used to run a piece of code of script, such as invoking function of script and retrieving return value.

#### Run script from string

    srm.Run(" alert('hello world!') ");

#### Run script from file

    srm.Load("C:\folder\Script.rs");

### Calculate Expression

Expression differents with Statements, [see here](Expression-Statements] to learn what is ReoScript Expression.


