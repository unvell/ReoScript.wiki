Core Features is an Enum in ReoScript to indicates what built-in features could be provided by ReoScript Runtime for script executing.

### Specify Core Features

When you create ScriptRunningMachine, you may pass the CoreFeatures enum to indicate what features are enabled. By default ReoScript provides for script the Standard Features what same as:

    ScriptRunningMachine srm = new ScriptRunningMachine(CoreFeatures.StandardFeatures);

or if you want to enable all features:

    ScriptRunningMachine srm = new ScriptRunningMachine(CoreFeatures.FullFeatures);

In same case, you may allow your customer to use or edit script directly, but you don't want to customer to use _alert_ internal function, then you can:

    CoreFeatures features = CoreFeatures.StandardFeatures & ~(CoreFeatures.Alert);
    ScriptRunningMachine srm = new ScriptRunningMachine(features);

### Feature List

The following built-in features are available to provide for script executing, they could be enabled or disabled by CoreFeatures enum.

* StandardFeatures
    * Alert: _alert_ internal function
    * Eval: _eval_ internal function
    * AsyncCalling: Async calling such as _setTimeout_ and _setInterval_ internal function 
    * console: _console_ internal object
    * JSON: _JSON_ internal object

* ExtendedFeatures
    * Linq-Like Array Extension Library

* FullFeatures
    * StandardFeatures
    * ExtendedFeatures