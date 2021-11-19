# How do you create an inventory?

*Creating on is rather simple, you take a* `PluginInventory` *instance and initialize it like so*:

```java
final PluginInventory inventory = new PluginInventory(9, "&a&lInventory!");
```

***

You may notice there is 2 arguments, the 1st argument is for the inventory slot count, which goes by increments of 9 up to a maximum of 54. The second argument is what the inventory will be named.