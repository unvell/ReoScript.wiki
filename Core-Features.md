Core Features is an Enum to indicate what built-in features could be provided by ReoScript run-time for script executing.

### Change Core Features

When you create ScriptRunningMachine, you may pass the CoreFeatures enum to indicate what features are enabled. By default ReoScript provides Standard Features what same as:

    ScriptRunningMachine srm = new ScriptRunningMachine(CoreFeatures.StandardFeatures);

Or if you want to enable all features:

    ScriptRunningMachine srm = new ScriptRunningMachine(CoreFeatures.FullFeatures);

In same case, you may want to allow your customer to use or edit script, but you don't want customer could use _alert_ internal function, then you can:

    CoreFeatures features = CoreFeatures.StandardFeatures & ~(CoreFeatures.Alert);
    ScriptRunningMachine srm = new ScriptRunningMachine(features);

Now the built-in _alert_ function will not be provided. If the following script be executed...

    srm.Run("alert('hello');");

There is a run-time exception caused.

    Function is not defined: alert

In fact, even not change CoreFeatures there is another way to disable _alert_ function.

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