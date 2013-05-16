The built-in function **setTimeout** and **setInterval** calls specified function after a given milliseconds. These two functions forces the [ScriptRunningMachine](ScriptRunningMachine) to start a new thread to continue run script. 

The **setTimeout** and **setInterval** functions performs asynchronous calling in ReoScript.

### setTimeout and clearTimeout

_setTimeout_ function calls specified code **once** after a given milliseconds.

    function start() { }
    setTimeout(start, 1000);        // call 'start' after one second

_setTimeout_ returns a counter which could be used when you want to cancel the asynchronous-calling:

    var id = setTimeout(start, 1000);
    ...
    clearTimeout(id);

### setInterval and clearInterval

_setInterval_ function calls specified code **every** given milliseconds.

    function show_current_time() {
        console.log('the time is ' + new Date());
    }

    setInterval(show_current_time, 1000);

Like _setTimeout_ the counter id could be used to cancel this calling:

    var id = setInterval(show_current_time, 1000);
    clearTimeout(id);

### Script will keeps running after Run

Assume that code in below will be executed:

    function check_run() {
      if (!request_quit) {
        setTimeout(check_run, 1000);
      }
    }

This script will keeps check the _request_quit_ flag per second. If _request_quit_ is false, _setTimeout_ will be invoked again and again. This script will keeps running after _check_run_ to be invoked until the _request_quit_ be set to true. 

However, if your code may causes the script keeps running like above, you need to use _IsRunning_ to check whether the script currently is running on.

    bool running = srm.IsRunning;

If running is true, it means script is running now. If you want to kill it immediately, you could use _ForceStop_ method:

    srm.ForceStop();

  
### Pass Arguments when calling setTimeout and setInterval 

ReoScript allows you pass arguments when you calling setTimeout or setInterval functions:

    function run(obj) {
        console.log('Object is ' + obj.name);
    }

    setTimeout(run, 1000, {name: 'obj1'});

