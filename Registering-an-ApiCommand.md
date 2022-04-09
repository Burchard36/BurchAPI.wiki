# How to register my ApiCommand?

Registering a ApiCommand is rather simple, here is how its done:

```java
ApiCommand command = new ApiCommand("help", "/help <page", "Shows a help menu to the user", new ArrayList<>());

BurchAPI.registerCommand(command);

```

And simple as that! Its registered and available to be used!