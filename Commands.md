# Commands

Commands are defined using the `@Command` annotation on a class.

## Basic Command
```java
@Command(name = "test")
public class TestCommand {
    
    @Default
    public void execute(Player player) {
        player.sendMessage("Test command!");
    }
}
```

## @Command Parameters

### name (required)
The command name (without `/`).
```java
@Command(name = "economy")  // /economy
```

### permission (optional)
Permission required to use the command.
```java
@Command(
    name = "admin",
    permission = "myplugin.admin"
)
```

### description (optional)
Command description (shown in `/help`).
```java
@Command(
    name = "warp",
    description = "Teleport to saved locations"
)
```

### aliases (optional)
Alternative command names.
```java
@Command(
    name = "economy",
    aliases = {"eco", "money", "balance"}
)
// All work: /economy, /eco, /money, /balance
```

## Command Methods

### @Default Method
Executes when no subcommand is specified.
```java
@Default
public void defaultMethod(Player player) {
    player.sendMessage("Default action!");
}
```

### @SubCommand Methods
Executes for specific subcommands.
```java
@SubCommand("help")
public void help(Player player) {
    player.sendMessage("Help text");
}

@SubCommand("reload")
@Permission("myplugin.reload")
public void reload(CommandSender sender) {
    sender.sendMessage("Reloaded!");
}
```

## Sender Types

Commands can accept different sender types:

### Player Only
```java
@Default
public void execute(Player player) {
    // Only players can run this
}
```

### Any Sender
```java
@Default
public void execute(CommandSender sender) {
    // Players and console can run this
}
```

### Optional Player
```java
@Default
public void execute(CommandSender sender, @Arg("target") @Optional Player target) {
    if (sender instanceof Player && target == null) {
        target = (Player) sender;
    }
    // Use target
}
```

## Complete Example
```java
@Command(
    name = "admin",
    permission = "myplugin.admin",
    description = "Admin commands",
    aliases = {"adm"}
)
public class AdminCommand {
    
    @Default
    public void help(CommandSender sender) {
        sender.sendMessage("§6Admin Commands:");
        sender.sendMessage("§e/admin kick <player> [reason]");
        sender.sendMessage("§e/admin ban <player> [reason]");
    }
    
    @SubCommand("kick")
    public void kick(
            CommandSender sender,
            @Arg("player") Player target,
            @Arg("reason") @Optional("No reason") String reason) {
        
        target.kickPlayer(reason);
        sender.sendMessage("§aKicked " + target.getName());
    }
    
    @SubCommand("ban")
    @Permission("myplugin.admin.ban")
    public void ban(
            CommandSender sender,
            @Arg("player") Player target,
            @Arg("reason") @Optional("Banned") String reason) {
        
        target.ban(reason);
        sender.sendMessage("§aBanned " + target.getName());
    }
}
```

## Next Steps

- [Subcommands](Subcommands) - Learn about subcommands
- [Arguments](Arguments) - Working with arguments
- [Permissions](Permissions) - Permission system