## JavaScript Object

Create object using JSON literal in ReoScript:

    var obj = { name: 'apple', 
                color: 'red',
                amount: 3 };

Access properties of _obj_:

    console.log(obj.name + ": " + obj.color);

The text below will be printed out:

    apple: red

## JSON

### Convert string to object

Convert string to object using _eval_ function:

    var str = "{name:'apple', color:'red', amount:3}";
    var obj = eval("(" + str + ")");

Or use _JSON.parse_ to parse JSON string. _JSON.parse_ supported by ReoScript internal function(using ANTLR) runs in very low level, it is more faster and safer than _eval_:

    var str = "{name:'apple', color:'red', amount:3}";
    var obj = JSON.parse(str);

_JSON.parse_ supports to use a _handler_ lambda to process every values:

    var str = "{name:'apple', color:'red', amount:3}";
    var obj = JSON.parse(str, (key, value) => value);

The _obj_ is:

    {
      name: 'apple', 
      color: 'red',
      amount: 3
    }

### Convert object to string

Convert object to string by _JSON.stringify_ method:

    var obj = {name: 'apple', color: 'red', amount: 3};
    var str = JSON.stringify(obj);

The _str_ will be:

    {name:"apple",color:"red",amount:3}

You may also provide the _handler_ lambda to process what kind of result you want to be converted from a value:

    var obj = {name: 'apple', color: 'red', amount: 3};
    var str = JSON.stringify(obj, (key, value) => (key == 'amount' ? String(value) : value));
    
The _str_ will be:

    {name:"apple",color:"red",amount:"3"}

## ReoScript Extension

### Convert .Net object to JSON string

DotNetObject is a .Net class defined in C#:

    public class Fruit
    {
      public string Name { get; set; }
      public string Color { get; set; }
      public int Amount { get; set; }
    }

Create an instance and add into script context:

    Fruit apple = new Fruit() {
      Name = "apple",
      Color = "red",
      Amount = 5
    };

    srm["obj"] = apple;

Now convert it into JSON string:

    var str = JSON.stringify(obj);

The str will be:

    {Name:"apple",Color:"red",Amount:5}
