# Basic Example

A complete working example with subcommands, arguments, and tab completion.

## Example: Give Command
```java
package com.yourname.myplugin.commands;

import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;
import pl.inh.commandframework.annotation.*;

@Command(
    name = "give",
    description = "Give items to players",
    permission = "myplugin.give",
    aliases = {"item"}
)
public class GiveCommand {
    
    // /give
    @Default
    public void help(Player player) {
        player.sendMessage("§6Usage: /give <player> <item> <amount>");
    }
    
    // /give Steve DIAMOND 64
    @SubCommand("player")
    @Permission("myplugin.give.others")
    @Cooldown(seconds = 5)
    public void giveToPlayer(
            Player sender,
            @Arg("target") Player target,
            @Arg("item") Material material,
            @Arg("amount") @Range(min = 1, max = 64) int amount) {
        
        // Give the item
        ItemStack item = new ItemStack(material, amount);
        target.getInventory().addItem(item);
        
        // Messages
        sender.sendMessage("§aGave " + amount + "x " + material + " to " + target.getName());
        target.sendMessage("§aYou received " + amount + "x " + material);
    }
}
```

## How It Works

### 1. Command Registration
```java
framework.register(new GiveCommand());
```
The command `/give` is now available!

### 2. Auto Tab-Completion
Type `/give ` and press TAB:
- Shows online player names (auto from `Player` type)

Type `/give Steve ` and press TAB:
- Shows materials like DIAMOND, GOLD_INGOT, etc.

Type `/give Steve DIAMOND ` and press TAB:
- Shows numbers: 1, 5, 10, 64

### 3. Argument Parsing
- `Player target` → Automatically finds online player
- `Material material` → Automatically parses material name
- `int amount` → Automatically converts to integer

### 4. Validation
- `@Range(min = 1, max = 64)` → Validates amount is 1-64
- Invalid values show error message

### 5. Permissions
- Base command needs `myplugin.give`
- Subcommand needs `myplugin.give.others`

### 6. Cooldown
- `@Cooldown(seconds = 5)` → 5 second cooldown per player
- Shows remaining time if on cooldown

## Testing

In-game:
```
/give Steve DIAMOND 64
```

Expected output:
```
Gave 64x DIAMOND to Steve
```

## Next Steps

- [Learn about all annotations](API-Annotations)
- [Create custom tab suppliers](Custom-Suppliers)
- [See more examples](Examples)