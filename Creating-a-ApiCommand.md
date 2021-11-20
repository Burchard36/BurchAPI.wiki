# Creating the ApiCommand instance

Instead of using Spigot/Paper's built in Command Handling system, you may use the command handling system provided by BurchAPI! It offers a smooth functional interface API (Just like the PluginInventory!) 

Creating a ApiCommnd requires you to have the 4 arguments:

* String - command name (Eg /commandNameHere)
* String - usage message (Eg Invalid syntax! Usage: /command <something>)
* String - Description of the command
* ArrayList of String's - This for the alises, this can be an empty ArrayList

Together, that will look like this:

```java
ApiCommand command = new ApiCommand("help", "/help <page", "Shows a help menu to the user", new ArrayList<>());
```