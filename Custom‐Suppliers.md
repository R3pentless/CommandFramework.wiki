# Custom Tab Suppliers

Create your own tab-completion suppliers for custom data.

## Simple Supplier

Register a static list:
```java
@Override
public void onEnable() {
    CommandFramework framework = new CommandFramework(this);
    
    // Register custom supplier
    framework.getSupplierRegistry().register("ranks", 
        TabSupplier.of(List.of("VIP", "MVP", "ADMIN"))
    );
    
    framework.register(new RankCommand());
}
```

Use in command:
```java
@SubCommand("set")
public void setRank(
        Player sender,
        @Arg("player") Player target,
        @Arg("rank") @Tab("ranks") String rank) {
    
    // rank will be: VIP, MVP, or ADMIN
    setPlayerRank(target, rank);
}
```

## Dynamic Supplier
```java
framework.getSupplierRegistry().register("warps", context -> {
    return warpManager.getAllWarps().stream()
        .map(Warp::getName)
        .toList();
});
```

## Player-Specific Supplier

Show only data relevant to the command sender:
```java
framework.getSupplierRegistry().register("my-warps", context -> {
    Player player = context.getPlayer();
    if (player == null) return List.of();
    
    return warpManager.getPlayerWarps(player.getUniqueId()).stream()
        .map(Warp::getName)
        .toList();
});
```

## Permission-Based Supplier
```java
framework.getSupplierRegistry().register("admin-commands", context -> {
    if (!context.hasPermission("myplugin.admin")) {
        return List.of();
    }
    
    return List.of("ban", "kick", "mute", "warn");
});
```

## Contextual Supplier

Access previous arguments:
```java
framework.getSupplierRegistry().register("enchantments-for-item", context -> {
    // Get previous argument (the item)
    String itemName = context.getPreviousArg(1);
    
    try {
        Material material = Material.valueOf(itemName.toUpperCase());
        ItemStack item = new ItemStack(material);
        
        // Return only valid enchantments for this item
        return Arrays.stream(Enchantment.values())
            .filter(ench -> ench.canEnchantItem(item))
            .map(ench -> ench.getKey().getKey())
            .toList();
    } catch (IllegalArgumentException e) {
        return List.of();
    }
});
```

Usage:
```java
@SubCommand("enchant")
public void enchant(
        Player player,
        @Arg("item") Material material,
        @Arg("enchantment") @Tab(value = "enchantments-for-item", context = true) String enchant) {
    
    // enchant suggestions are filtered based on the item!
}
```

## Cached Supplier

For expensive operations:
```java
public class CachedWarpSupplier implements TabSupplier {
    
    private List<String> cache;
    private long lastUpdate;
    private final long cacheTime = 30000; // 30 seconds
    
    @Override
    public List<String> getSuggestions(TabContext context) {
        long now = System.currentTimeMillis();
        
        if (cache == null || now - lastUpdate > cacheTime) {
            cache = loadWarpsFromDatabase(); // Expensive!
            lastUpdate = now;
        }
        
        return context.filter(cache);
    }
    
    private List<String> loadWarpsFromDatabase() {
        // Database query...
        return List.of();
    }
}

// Register
framework.getSupplierRegistry().register("warps", new CachedWarpSupplier());
```

## Complete Example: Kit System
```java
public class KitManager {
    
    private final Map<String, Kit> kits = new HashMap<>();
    
    public void registerSuppliers(SupplierRegistry registry) {
        // All kits
        registry.register("kits", context -> 
            new ArrayList<>(kits.keySet())
        );
        
        // Kits with permission
        registry.register("available-kits", context -> 
            kits.values().stream()
                .filter(kit -> context.hasPermission("kits." + kit.getName()))
                .map(Kit::getName)
                .toList()
        );
        
        // Kits by category
        registry.register("kit-categories", context -> 
            kits.values().stream()
                .map(Kit::getCategory)
                .distinct()
                .toList()
        );
    }
}

@Command(name = "kit")
public class KitCommand {
    
    @SubCommand("get")
    public void getKit(
            Player player,
            @Arg("kit") @Tab("available-kits") String kitName) {
        // Player only sees kits they have permission for!
    }
    
    @SubCommand("list")
    public void listKits(
            Player player,
            @Arg("category") @Tab("kit-categories") @Optional String category) {
        // Shows kit categories
    }
}
```

## Next Steps

- [Contextual Suppliers](Contextual-Suppliers) - Advanced context usage
- [API Reference](API-Suppliers) - Full API documentation