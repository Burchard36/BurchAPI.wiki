# PluginInventory Events

*This library comes with a very extensive EventApi for inventories!*

***WARNING!! If you using anything with events with this library PLEASE look into [this](https://github.com/Burchard36/BurchAPI/wiki/Registering-the-PluginInventory) method to register the PluginInventory to the Event Bust!!!***

## Adding an onClose event

Adding an onClose event can be added like so: 

```java
PluginInventory inventory = new PluginInventory(9, "&a&lInventory")
    .onClose((closeEvent) -> {
        // Close event matches InventoryCloseEvent: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/inventory/InventoryCloseEvent.html
    });
```

## Adding an onOpen event

Adding an onOpen event can be added like so:

```java
PluginInventory inventory = new PluginInventory(9, "&a&lInventory");
    .onOpen((openEvent) -> {
        // Open event matches InventoryOpenEvent: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/inventory/InventoryOpenEvent.html
    });
```

## Adding an onClick event

*Please note, if you are wanting to handle click event per item, please see ClickableItem*

To add a onClick event can be added like so:

```java
PluginInventory inventory = new PluginInventory(9, "&a&lInventory")
    .onClick((onClick) -> {
        // Click event matches InventoryCLickEvent: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/inventory/InventoryClickEvent.html
    });
```