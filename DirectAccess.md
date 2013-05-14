ReoScript supports directly to access .Net object in script. The following behavior are available:

* Improt .Net classes and namespaces
* Create instance of .Net class
* Access property of .Net instance
* Bind Event of .Net instance

## Enable DirectAccess

By default, [ScriptRunningMachine](ScriptRunningMachine) disallows script to access .Net object. To enable DirectAcess, you may need to change the [WorkMode](WorkMode) of [ScriptRunningMachine](ScriptRunningMachine) as below:

    ScriptRunningMachine srm = new ScriptRunningMachine();
    srm.WorkMode |= MachineWorkMode.AllowDirectAccess;

## Using DirectAccess

For demo how to use DirectAccess, we define a Class in .Net as below:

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

The _User_ class contains a public property _Nickname_ and a public method _Hello_, we trying to use this propety 
Create its instance and add into script context:
srm.SetGlobalVariable("guest", new User());
Now it's possible to access the .Net instance directly:
srm.Run(@"
  guest.nickname='player1';
  guest.hello();
");