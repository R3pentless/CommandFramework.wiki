<html><head></head><body><h1>CommandFramework</h1>
<p>Simple annotation-based command system for Minecraft 1.18.2 plugins.</p>
<h2>Installation</h2>
<pre><code class="language-kotlin">repositories {
    maven("https://jitpack.io")
}

dependencies {
    implementation("com.github.R3pentless:commandframework:1.0.0")
}

tasks.shadowJar {
    relocate("pl.inh.commandframework", "yourpackage.libs.commandframework")
}
</code></pre>
<h2>Quick Start</h2>
<p><strong>1. Initialize in your plugin:</strong></p>
<pre><code class="language-java">public class MyPlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        CommandFramework framework = new CommandFramework(this);
        framework.register(new TestCommand());
    }
}
</code></pre>
<p><strong>2. Create a command:</strong></p>
<pre><code class="language-java">@Command(name = "test", permission = "plugin.test")
public class TestCommand {
    
    @Default
    public void execute(Player player) {
        player.sendMessage("Hello!");
    }
    
    @SubCommand("give")
    public void give(Player sender,
                     @Arg("player") Player target,
                     @Arg("item") Material item,
                     @Arg("amount") @Range(min=1, max=64) int amount) {
        
        target.getInventory().addItem(new ItemStack(item, amount));
        sender.sendMessage("§aGave " + amount + "x " + item);
    }
}
</code></pre>
<p><strong>3. That's it!</strong></p>
<ul>
<li>✅ No plugin.yml needed</li>
<li>✅ Auto tab-completion</li>
<li>✅ Type-safe arguments</li>
<li>✅ Built-in validation</li>
</ul>
<h2>Features</h2>

Feature | Example
-- | --
Subcommands | @SubCommand("help")
Permissions | @Permission("plugin.admin")
Cooldowns | @Cooldown(seconds = 5)
Optional args | @Arg("player") @Optional Player target
Range validation | @Range(min = 1, max = 100)
Aliases | aliases = {"eco", "money"}


<h2>Custom Tab Suppliers</h2>
<pre><code class="language-java">framework.getSupplierRegistry().register("kits", context -&gt; 
    kitManager.getAllKits().stream()
        .map(Kit::getName)
        .toList()
);

// Use in command:
@Arg("kit") @Tab("kits") String kitName
</code></pre>
<h2>Custom Parsers</h2>
<pre><code class="language-java">framework.getParserRegistry().register(CustomType.class, (sender, input) -&gt; {
    // Parse input and return CustomType
    return new CustomType(input);
});
</code></pre>
<h2>Examples</h2>
<p>See <a href="https://claude.ai/chat/Examples">Examples</a> page for complete working examples.</p>
<h2>Support</h2>
<ul>
<li><strong>Issues</strong>: <a href="https://github.com/R3pentless/commandframework/issues">GitHub Issues</a></li>
<li><strong>Source</strong>: <a href="https://github.com/R3pentless/commandframework">GitHub</a></li>
</ul></body></html># CommandFramework

Simple annotation-based command system for Minecraft 1.18.2 plugins.

## Installation

```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    implementation("com.github.R3pentless:commandframework:1.0.0")
}

tasks.shadowJar {
    relocate("pl.inh.commandframework", "yourpackage.libs.commandframework")
}
```

## Quick Start

**1. Initialize in your plugin:**

```java
public class MyPlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        CommandFramework framework = new CommandFramework(this);
        framework.register(new TestCommand());
    }
}
```

**2. Create a command:**

```java
@Command(name = "test", permission = "plugin.test")
public class TestCommand {
    
    @Default
    public void execute(Player player) {
        player.sendMessage("Hello!");
    }
    
    @SubCommand("give")
    public void give(Player sender,
                     @Arg("player") Player target,
                     @Arg("item") Material item,
                     @Arg("amount") @Range(min=1, max=64) int amount) {
        
        target.getInventory().addItem(new ItemStack(item, amount));
        sender.sendMessage("§aGave " + amount + "x " + item);
    }
}
```

**3. That's it!**

- ✅ No plugin.yml needed
- ✅ Auto tab-completion
- ✅ Type-safe arguments
- ✅ Built-in validation

## Features

| Feature | Example |
|---------|---------|
| **Subcommands** | `@SubCommand("help")` |
| **Permissions** | `@Permission("plugin.admin")` |
| **Cooldowns** | `@Cooldown(seconds = 5)` |
| **Optional args** | `@Arg("player") @Optional Player target` |
| **Range validation** | `@Range(min = 1, max = 100)` |
| **Aliases** | `aliases = {"eco", "money"}` |

## Annotations Reference

### @Command (class)
```java
@Command(
    name = "economy",              // required
    permission = "plugin.economy", // optional
    description = "Economy system", // optional
    aliases = {"eco", "money"}     // optional
)
```

### @SubCommand (method)
```java
@SubCommand("pay")  // Creates /economy pay
```

### @Default (method)
```java
@Default  // Executes when no subcommand
```

### @Arg (parameter)
```java
@Arg("player") Player target  // Required argument
```

### @Optional (parameter)
```java
@Arg("amount") @Optional("10") int amount  // Default value
```

### @Range (parameter)
```java
@Arg("amount") @Range(min = 1, max = 64) int amount
```

### @Tab (parameter)
```java
@Arg("kit") @Tab("available-kits") String kit  // Custom tab supplier
```

### @Permission (method)
```java
@Permission("plugin.admin")  // Extra permission for subcommand
```

### @Cooldown (method)
```java
@Cooldown(seconds = 5, message = "&cWait {time}s!")
```

## Auto Tab-Completion

Arguments automatically get tab-completion based on name or type:

| Argument | Shows |
|----------|-------|
| `@Arg("player") Player` | Online players |
| `@Arg("world") World` | World names |
| `@Arg("item") Material` | Material names |
| `@Arg("amount") int` | Numbers: 1, 5, 10, 64 |
| `@Arg("mode") GameMode` | creative, survival, etc. |
| `@Arg("enabled") boolean` | true, false |
| Any enum | Enum values |

## Custom Tab Suppliers

```java
framework.getSupplierRegistry().register("kits", context -> 
    kitManager.getAllKits().stream()
        .map(Kit::getName)
        .toList()
);

// Use in command:
@Arg("kit") @Tab("kits") String kitName
```

## Custom Parsers

```java
framework.getParserRegistry().register(CustomType.class, (sender, input) -> {
    // Parse input and return CustomType
    return new CustomType(input);
});
```

## [Examples](https://claude.ai/chat/Examples)

See [Examples](Examples) page for complete working examples.

## Support

- **Issues**: [[GitHub Issues](https://github.com/R3pentless/commandframework/issues)](https://github.com/R3pentless/commandframework/issues)
- **Source**: [[GitHub](https://github.com/R3pentless/commandframework)](https://github.com/R3pentless/commandframework)