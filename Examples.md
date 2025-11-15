# Examples

## Economy System

```java
@Command(name = "economy", aliases = {"eco", "money"})
public class EconomyCommand {
    
    @Default
    public void balance(Player player) {
        double balance = getBalance(player);
        player.sendMessage("§aBalance: $" + balance);
    }
    
    @SubCommand("pay")
    @Cooldown(seconds = 3)
    public void pay(Player sender,
                    @Arg("player") Player target,
                    @Arg("amount") @Range(min = 1) double amount) {
        
        if (transfer(sender, target, amount)) {
            sender.sendMessage("§aPaid $" + amount);
            target.sendMessage("§aReceived $" + amount);
        } else {
            sender.sendMessage("§cInsufficient funds!");
        }
    }
    
    @SubCommand("set")
    @Permission("economy.admin")
    public void set(CommandSender sender,
                   @Arg("player") Player target,
                   @Arg("amount") double amount) {
        
        setBalance(target, amount);
        sender.sendMessage("§aSet balance to $" + amount);
    }
    
    @SubCommand("top")
    public void top(CommandSender sender,
                   @Arg("page") @Optional("1") int page) {
        showTopBalances(sender, page);
    }
}
```

## Warp System

```java
@Command(name = "warp")
public class WarpCommand {
    
    private final WarpManager manager;
    
    public WarpCommand(WarpManager manager) {
        this.manager = manager;
        
        // Register tab supplier
        manager.registerSupplier();
    }
    
    @Default
    public void teleport(Player player,
                        @Arg("warp") @Tab("warps") String warpName) {
        
        Warp warp = manager.getWarp(warpName);
        if (warp == null) {
            player.sendMessage("§cWarp not found!");
            return;
        }
        
        player.teleport(warp.getLocation());
        player.sendMessage("§aTeleported to " + warpName);
    }
    
    @SubCommand("create")
    @Permission("warp.admin")
    public void create(Player player,
                      @Arg("name") String name,
                      @Arg("category") @Tab("categories") @Optional("general") String category) {
        
        manager.createWarp(name, player.getLocation(), category);
        player.sendMessage("§aWarp created!");
    }
    
    @SubCommand("delete")
    @Permission("warp.admin")
    public void delete(CommandSender sender,
                      @Arg("warp") @Tab("warps") String warpName) {
        
        manager.deleteWarp(warpName);
        sender.sendMessage("§aWarp deleted!");
    }
    
    @SubCommand("list")
    public void list(CommandSender sender,
                    @Arg("category") @Tab("categories") @Optional String category) {
        
        List<Warp> warps = category == null 
            ? manager.getAllWarps()
            : manager.getWarpsByCategory(category);
        
        sender.sendMessage("§6Warps: " + warps.size());
        warps.forEach(w -> sender.sendMessage("§e- " + w.getName()));
    }
}

// WarpManager
public class WarpManager {
    
    public void registerSupplier(SupplierRegistry registry) {
        registry.register("warps", context -> 
            getAllWarps().stream()
                .map(Warp::getName)
                .toList()
        );
        
        registry.register("categories", context ->
            getCategories()
        );
    }
}
```

## Admin Commands

```java
@Command(name = "admin", permission = "plugin.admin")
public class AdminCommand {
    
    @Default
    public void help(CommandSender sender) {
        sender.sendMessage("§6Admin Commands:");
        sender.sendMessage("§e/admin kick <player> [reason]");
        sender.sendMessage("§e/admin gamemode <mode> [player]");
        sender.sendMessage("§e/admin tp <player1> <player2>");
    }
    
    @SubCommand("kick")
    public void kick(CommandSender sender,
                    @Arg("player") Player target,
                    @Arg("reason") @Optional("Kicked") String reason) {
        
        target.kickPlayer(reason);
        sender.sendMessage("§aKicked " + target.getName());
    }
    
    @SubCommand("gamemode")
    public void gamemode(CommandSender sender,
                        @Arg("mode") GameMode mode,
                        @Arg("player") @Optional Player target) {
        
        if (target == null && !(sender instanceof Player)) {
            sender.sendMessage("§cConsole must specify player!");
            return;
        }
        
        Player player = target != null ? target : (Player) sender;
        player.setGameMode(mode);
        sender.sendMessage("§aSet gamemode to " + mode);
    }
    
    @SubCommand("tp")
    public void teleport(CommandSender sender,
                        @Arg("player") Player player1,
                        @Arg("target") Player player2) {
        
        player1.teleport(player2);
        sender.sendMessage("§aTeleported " + player1.getName() + " to " + player2.getName());
    }
    
    @SubCommand("heal")
    public void heal(Player sender,
                    @Arg("player") @Optional Player target) {
        
        Player toHeal = target != null ? target : sender;
        toHeal.setHealth(20.0);
        toHeal.setFoodLevel(20);
        sender.sendMessage("§aHealed " + toHeal.getName());
    }
}
```

## Kit System with Custom Supplier

```java
@Command(name = "kit")
public class KitCommand {
    
    private final KitManager manager;
    
    public KitCommand(KitManager manager) {
        this.manager = manager;
    }
    
    @Default
    public void getKit(Player player,
                      @Arg("kit") @Tab("available-kits") String kitName) {
        
        Kit kit = manager.getKit(kitName);
        if (!player.hasPermission("kit." + kitName)) {
            player.sendMessage("§cNo permission!");
            return;
        }
        
        kit.give(player);
        player.sendMessage("§aReceived kit: " + kitName);
    }
    
    @SubCommand("list")
    public void list(Player player) {
        manager.getKits().stream()
            .filter(k -> player.hasPermission("kit." + k.getName()))
            .forEach(k -> player.sendMessage("§e- " + k.getName()));
    }
}

// Custom supplier
public void registerSupplier(SupplierRegistry registry) {
    registry.register("available-kits", context -> {
        Player player = context.getPlayer();
        if (player == null) return List.of();
        
        return kits.values().stream()
            .filter(kit -> player.hasPermission("kit." + kit.getName()))
            .map(Kit::getName)
            .toList();
    });
}
```