Standard ECMAScript try/catch/finally/throw are supported by ReoScript.

## Catch Error

    try {
      // call function that does not exist should cause a run-time error`
      undefinedfunc();
    } catch(e) {
      // e is instance of Error function
      alert(e.message);
    }