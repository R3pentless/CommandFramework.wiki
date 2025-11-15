

# Advanced Usage

## Contextual Tab Suppliers

Suppliers that use previous arguments:

```java
// Register contextual supplier
registry.register("valid-enchants", context -> {
    String itemName = context.getPreviousArg(1);
    
    try {
        Material material = Material.valueOf(itemName.toUpperCase());
        ItemStack item = new ItemStack(material);
        
        return Arrays.stream(Enchantment.values())
            .filter(e -> e.canEnchantItem(item))
            .map(e -> e.getKey().getKey())
            .toList();
    } catch (Exception e) {
        return List.of();
    }
});

// Use in command
@SubCommand("enchant")
public void enchant(Player player,
                   @Arg("item") Material material,
                   @Arg("enchant") @Tab(value = "valid-enchants", context = true) String enchant,
                   @Arg("level") int level) {
    // Tab for enchant shows only valid ones for the item!
}
```

## Cached Suppliers

For expensive operations:

```java
public class CachedSupplier implements TabSupplier {
    
    private List<String> cache;
    private long lastUpdate;
    
    @Override
    public List<String> getSuggestions(TabContext context) {
        long now = System.currentTimeMillis();
        
        if (cache == null || now - lastUpdate > 30000) {
            cache = loadFromDatabase(); // Expensive!
            lastUpdate = now;
        }
        
        return context.filter(cache);
    }
}
```

## Permission-Based Suppliers

```java
registry.register("admin-warps", context -> {
    if (!context.hasPermission("warp.admin")) {
        return List.of();
    }
    
    return adminWarps.stream()
        .map(Warp::getName)
        .toList();
});
```

## Custom Parsers

```java
// Register parser
framework.getParserRegistry().register(UUID.class, (sender, input) -> {
    try {
        return UUID.fromString(input);
    } catch (IllegalArgumentException e) {
        throw new IllegalArgumentException("Invalid UUID format!");
    }
});

// Use in command
@SubCommand("lookup")
public void lookup(CommandSender sender, @Arg("uuid") UUID uuid) {
    // UUID is automatically parsed!
}
```

## Complex Data Types

```java
public record Coordinates(int x, int y, int z) {}

// Parser
framework.getParserRegistry().register(Coordinates.class, (sender, input) -> {
    String[] parts = input.split(",");
    if (parts.length != 3) {
        throw new IllegalArgumentException("Format: x,y,z");
    }
    
    return new Coordinates(
        Integer.parseInt(parts[0]),
        Integer.parseInt(parts[1]),
        Integer.parseInt(parts[2])
    );
});

// Command
@SubCommand("tp")
public void teleport(Player player, @Arg("coords") Coordinates coords) {
    player.teleport(new Location(player.getWorld(), coords.x(), coords.y(), coords.z()));
}
```

## Global Cooldowns

```java
@Cooldown(seconds = 60, global = true)
public void broadcast(CommandSender sender, @Arg("message") String message) {
    // Cooldown applies to ALL players, not per-player
    Bukkit.broadcastMessage(message);
}
```

## Unregistering Commands

```java
// Unregister specific command
framework.unregister("oldcommand");

// Unregister all
framework.unregisterAll();
```

## Dynamic Suppliers

Suppliers that change based on game state:

```java
// Update supplier dynamically
registry.register("active-events", context -> {
    return eventManager.getActiveEvents().stream()
        .map(Event::getName)
        .toList();
});

// When events change, suggestions automatically update!
```

## Multi-Language Support

```java
registry.register("languages", context -> 
    List.of("en", "pl", "de", "fr", "es")
);

@SubCommand("language")
public void setLanguage(Player player, @Arg("lang") @Tab("languages") String lang) {
    player.setMetadata("language", new FixedMetadataValue(plugin, lang));
    player.sendMessage("§aLanguage set to: " + lang);
}
```

## Validation Examples

```java
// Range validation
@Arg("level") @Range(min = 1, max = 100) int level

// Double range
@Arg("multiplier") @Range(minDouble = 0.1, maxDouble = 5.0) double multiplier

// Optional with default
@Arg("radius") @Optional("10") @Range(min = 1, max = 100) int radius
```

## Combining Features

```java
@Command(name = "spawn")
public class SpawnCommand {
    
    @SubCommand("create")
    @Permission("spawn.admin.create")
    @Cooldown(seconds = 5)
    public void create(
            Player player,
            @Arg("name") String name,
            @Arg("world") @Tab("worlds") World world,
            @Arg("x") int x,
            @Arg("y") @Range(min = 0, max = 256) int y,
            @Arg("z") int z,
            @Arg("protected") @Optional("true") boolean isProtected) {
        
        Location location = new Location(world, x, y, z);
        spawnManager.createSpawn(name, location, isProtected);
        
        player.sendMessage("§aSpawn created: " + name);
    }
}
```

## Error Handling

```java
@SubCommand("teleport")
public void teleport(Player player, @Arg("warp") @Tab("warps") String warpName) {
    Warp warp = warpManager.getWarp(warpName);
    
    if (warp == null) {
        player.sendMessage("§cWarp '" + warpName + "' not found!");
        return;
    }
    
    if (!warp.hasPermission(player)) {
        player.sendMessage("§cYou don't have permission to use this warp!");
        return;
    }
    
    player.teleport(warp.getLocation());
    player.sendMessage("§aTeleported to " + warpName);
}
```
