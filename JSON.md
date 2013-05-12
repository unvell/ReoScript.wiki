## Object

Create object using JSON literal:

    var obj = { name: 'apple', 
                color: 'red',
                amount: 3, };

## JSON

### Convert string to object

Convert string to object using _eval_ function:

    var str = "{name:'apple',color:'red',amount:3}";
    var obj = eval("(" + str + ")");

Or, use _JSON.parse_ to parse JSON string. _JSON.parse_ is more safer than _eval_:

    var str = "{name:'apple',color:'red',amount:3}";
    var obj = JSON.parse(str);

_JSON.parse_ supports to use a _handler_ lambda to process every values:

    var str = "{name:'apple',color:'red',amount:3}";
    var obj = JSON.parse(str, (key, value) => value);



