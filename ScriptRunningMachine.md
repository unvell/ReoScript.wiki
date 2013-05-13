ScriptRunningMachine is the main class of ReoScript to run script in .Net program. 

## Using ScriptRunningMachine

### Create

Create ScriptRunningMachine using default constructor:

    ScriptRunningMachine srm = new ScriptRunningMachine();

ScriptRunningMachine will be created with default Standard Features. If you want change what kind of features could be used in script you may use the following constructor:

    ScriptRunningMachine srm = new ScriptRunningMachine(CoreFeatures.FullFeatures);

For more details about CoreFeatures Specification, [see here](CoreFeatures).

### Run script

#### Load
