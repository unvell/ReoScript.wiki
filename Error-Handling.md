Standard ECMAScript try/catch/finally/throw are supported by ReoScript.

## Catch Error

    try {
      // call non-existed function should cause a run-time error
      undefinedfunc();
    } catch(e) {
      // e is instance of Error function
      alert(e.message);
    }

## Finally

    allocMemory();
   
    try {
      // do something and error here
      undefinedfunc();
    } catch(e) {
      console.log(e);
    } finally {
      releaseMemory();
    }
