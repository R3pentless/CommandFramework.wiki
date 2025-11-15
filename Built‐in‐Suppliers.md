# Built-in Tab Suppliers

CommandFramework includes smart tab-completion suppliers that work automatically.

## How It Works

Suppliers are **auto-matched** by argument name or type:
```java
@Arg("player") Player target
// Automatically uses PlayerSupplier - shows online players
```

## Available Suppliers

### PlayerSupplier
**Triggers**: `player`, `players`, `target`, `Player.class`

Shows: Online player names
```java
@Arg("player") Player target
// Tab: Steve, Alex, Notch...
```

### WorldSupplier
**Triggers**: `world`, `worlds`, `World.class`

Shows: Loaded world names
```java
@Arg("world") World world
// Tab: world, world_nether, world_the_end
```

### MaterialSupplier
**Triggers**: `item`, `items`, `material`, `block`, `Material.class`

Shows: Material names (smart filtering)
```java
@Arg("item") Material material
// Tab: DIAMOND, GOLD_INGOT, STONE...
// Type "DIA" → DIAMOND, DIAMOND_SWORD, DIAMOND_PICKAXE...
```

### NumberSupplier
**Triggers**: `amount`, `count`, `number`, `int.class`, `Integer.class`

Shows: Common numbers
```java
@Arg("amount") int amount
// Tab: 1, 5, 10, 64, 100
// Type "32" → 32, 64, 320
```

### BooleanSupplier
**Triggers**: `boolean`, `enabled`, `toggle`, `boolean.class`, `Boolean.class`

Shows: `true`, `false`
```java
@Arg("enabled") boolean enabled
// Tab: true, false
```

### GameModeSupplier
**Triggers**: `gamemode`, `mode`, `GameMode.class`

Shows: Game modes
```java
@Arg("mode") GameMode mode
// Tab: creative, survival, adventure, spectator
```

### EnchantmentSupplier
**Triggers**: `enchantment`, `enchant`, `Enchantment.class`

Shows: Enchantment names
```java
@Arg("enchant") Enchantment enchantment
// Tab: sharpness, protection, efficiency...
```

## Enum Support

**ANY enum automatically gets tab-completion:**
```java
public enum Rank {
    PLAYER, VIP, ADMIN
}

@Arg("rank") Rank rank
// Tab: player, vip, admin
```

## Explicit Suppliers

Use `@Tab` to specify a supplier:
```java
@Arg("player") @Tab("online-players") Player target
```

## Next Steps

- [Custom Suppliers](Custom-Suppliers) - Create your own
- [Contextual Suppliers](Contextual-Suppliers) - Dynamic suggestions