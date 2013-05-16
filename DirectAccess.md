ReoScript supports directly to access .Net object in script. The following behavior are available:

* [Improt .Net classes and namespaces](CLR-Type-Importing)
* Create instance of .Net class
* Access property of .Net instance
* [Bind event of .Net instance](CLR-Event-Binding)

## Enable DirectAccess

By default, [ScriptRunningMachine](ScriptRunningMachine) disallows script to access .Net object. To enable DirectAcess, you need to change the [WorkMode](WorkMode) of [ScriptRunningMachine](ScriptRunningMachine) as below:

    ScriptRunningMachine srm = new ScriptRunningMachine();
    srm.WorkMode |= MachineWorkMode.AllowDirectAccess;

## Using DirectAccess

For demo how to use DirectAccess, we define a class in .Net:

    public class User 
    {
      private string nickname = "no name";

      public string Nickname
      {
        get { return nickname; }
        set { nickname = value; }
      }

      public void Hello()
      {
        MessageBox.Show(string.Format("Hello {0}!", nickname));
      }
    }

This _User_ class contains a public property _Nickname_ and a public method _Hello_, we trying to access this property and call the function in script.

In this demo we create the instance of _User_ class in .Net and put it into script context: (instance can also be created in script, see [_import_ keyword](import-keyword).

    srm.SetGlobalVariable("guest", new User());

An object named _guest_ was be created and added into script, so now we can use this object:

    guest.nickname = 'player1';
    guest.hello();

When this script executed, a windows message box will be display. 

    Hello player1!
