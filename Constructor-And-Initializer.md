### Constructor

Actually a constructor in script is a normal function, that is, any function could create new instance if it be called using 'new' keyword.

So the syntax of constructor is same as the function:

    function Apple() {
    }

Commonly we just use first letter in uppercase to identify that function will be used as constructor.

A constructor could be used to create new instance only when it be called by new keyword. Likewise, the 'this' keyword always point to its owner to a function. So we use 'this' keyword in constructor to modify the object itself:

    function Apple() {
        this.color = 'red';
    }

It absolutely done same things as below:

    var apple = new Apple();
    apple.color = 'red';

### Initializer

Initializer is a feature only available in ReoScript to simplify the code by merging construction and property settings.

    var newApple = new Apple() {
        color : 'red',
    };
	
It is same as:

    var newApple = new Apple();
    newApple.color = 'red';
