# Registering the PluginInventory

You only need to register the plugin inventory if you are using ClickableItems or events from the PluginInventory. To register
the PluginInventory you will need a instance of a JavaPlugin (Preferably your own), and register it like so:

```java
PluginInventory inventory = new PluginInventory(9, "&a&lInventory")
    .register(yourPluginInstanceExtendingJavaPlugin);
```