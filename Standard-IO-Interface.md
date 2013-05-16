### Standard I/O Interface for script

There is 4 built-in functions provided for script:

    function __stdin__() {}           // read a byte from Standard Input
    function __stdout__(obj) {}       // write an object to Standard Output
    function __stdinln__() {}         // read a string line from Standard Input
    function __stdoutln__(line) {}    // write a string line to Standard Output

The _console_ object wraps these functions:

    console.read = function() { return __stdin__(); };
    console.readline = function() { return __stdinln__(); };

    console.write = function(t) { __stdout__(t); };
    console.log = function(t) { __stdoutln__(t); };

### Standard I/O Interface for .Net

There are two interface used in Standard I/O Interface in .Net:

    interface IStandardInputProvider;
    interface IStandardOutputListener;

When data redirected by built-in standard i/o functions, the implementation of above interface will be invoked.

Only one _IStandardInputProvider_ can be set to SRM using the following method:

    srm.StandardInputProvider = new MyInputProvider();

One or more _IStandardOutputListener_ could be added into SRM using the following method:

    srm.AddStandardOutputListener(new MyOutputListener());