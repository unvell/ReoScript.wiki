The _import_ keyword is ReoScript own syntax there is no support in ECMAScript/JavaScript. The following features are provided by _import_ keyword:

1. Import other script file into current script context
2. Import .Net class and use it in script
3. Import .Net namespace and use the all of classes from the namespace

### Import other script file

In HTML and JavaScript, we can use the `<script/>` to import a JavaScript file.

    <script language="JavaScript" src="js/common.js"/>

ReoScript could runs with plain script and there is no one file like HTML could be used to merge more script file into one file, any script file be firstly executed could use _import_ keyword to import another one script file:

    import common.js;

    function login(usr, pwd) {
      var hashedPwd = hash_password(pwd);

      if(hashedPwd != ...) {
        return false;
      }

      ...

      return true;
    }

I mean that you may put a set of code of script into one script file and use it in other script by _import_ keyword.

And, _import_ keyword will check whether the script file is already 


CLR Type Importing

ReoScript supports directly accessing .Net object with DirectAcess. For creating an instance of .Net Type in script, the Type should be imported into ScriptRunningMachine.

Enable DirectAccess

Set Work Mode to enable DirectAccess:

srm.WorkMode |= MachineWorkMode.AllowDirectAccess;
There are two ways to import the .Net Type into ScriptRunningMachine.

Import CLR Type in .Net program

To import CLR Type in .Net program, use ImportType method of ScriptRunningMachine as below:

srm.ImportType(typeof(LinkLabel));
Once the type be imported, script can create the instance of Type.

srm.Run(" var link = new LinkLabel(); ")
Knowledge: when ImportType be used to import a .Net Type, ScriptRunningMachine creates a standard JavaScript/ECMAScript constructor function which named .Net Type Name. The constructor would be registered in global object as below: 
function LinkLabel() { }

Import CLR Namespace in .Net program

To import all of Type that belongs to a namespace, you can also import the namespace using ImportNamespace:

srm.ImportNamespace("System.Windows.Forms");
Enable Importing CLR Type in Script

To allow .Net Type Importing in script, change the Work Mode of ScriptRunningMachine as below:

srm.WorkMode |= MachineWorkMode.AllowImportTypeInScript;
Import CLR Type and Namespace in Script

Type or namespace can be imported in script using import keyword:

// import type in script
import System.Windows.Forms.Form;   // import Type
import System.Drawing.*;            // import Namespace
Then an instance of Form can be created as below:

var f = new Form();  // create windows form
f.show();            // show form