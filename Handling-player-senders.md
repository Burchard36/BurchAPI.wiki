# Handling Player sender's

Handling Player senders is done via functional interface GUI like so:

```java
ApiCommand command = new ApiCommand("help", "/help <page", "Shows a help menu to the user", new ArrayList<>())
    .onPlayerSender((playerSent) -> {
        final Player sendingPlayer = playerSent.getSendingPlayer();
        final List<String> args = playerSent.args();
    });

```

As you see, playerSent is a custom event, and it holds the args sent from the command as well as the NonNull Command sending Player