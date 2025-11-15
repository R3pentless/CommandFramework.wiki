# CommandFramework  
[![Build](https://img.shields.io/github/actions/workflow/status/R3pentless/CommandFramework/gradle.yml?branch=main)](https://github.com/R3pentless/CommandFramework/actions)  
[![Release](https://img.shields.io/github/v/release/R3pentless/CommandFramework)](https://github.com/R3pentless/CommandFramework/releases)  
[![License](https://img.shields.io/github/license/R3pentless/CommandFramework)](LICENSE)  
[![Issues](https://img.shields.io/github/issues/R3pentless/CommandFramework)](https://github.com/R3pentless/CommandFramework/issues)  

**Simple annotation-based command system for Minecraft 1.18.2 plugins.**

---

## ✅ Features
- **No plugin.yml needed**
- **Auto tab-completion**
- **Type-safe arguments**
- **Built-in validation**
- **Cooldowns, permissions, aliases, optional args**

---

## 📦 Installation

<details>
<summary>Gradle (Kotlin DSL)</summary>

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
</details>

---

## 🚀 Quick Start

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

---

## 🛠 Advanced Features
| Feature | Example |
|---------|---------|
| **Subcommands** | `@SubCommand("help")` |
| **Permissions** | `@Permission("plugin.admin")` |
| **Cooldowns** | `@Cooldown(seconds = 5)` |
| **Optional args** | `@Arg("player") @Optional Player target` |
| **Range validation** | `@Range(min = 1, max = 100)` |
| **Aliases** | `aliases = {"eco", "money"}` |

---

## 🔌 Custom Tab Suppliers
```java
framework.getSupplierRegistry().register("kits", context -> 
    kitManager.getAllKits().stream()
        .map(Kit::getName)
        .toList()
);

// Use in command:
@Arg("kit") @Tab("kits") String kitName
```

## 🔍 Custom Parsers
```java
framework.getParserRegistry().register(CustomType.class, (sender, input) -> {
    return new CustomType(input);
});
```

---

## 📚 Documentation & Examples
- [Examples](https://github.com/R3pentless/CommandFramework/tree/main/examples)
- [Wiki](https://github.com/R3pentless/CommandFramework/wiki)

---

## 💬 Support
[![Issues](https://img.shields.io/github/issues/R3pentless/CommandFramework)](https://github.com/R3pentless/CommandFramework/issues)  
[![Source](https://img.shields.io/badge/GitHub-Source-blue)](https://github.com/R3pentless/CommandFramework)  
[![Releases](https://img.shields.io/github/v/release/R3pentless/CommandFramework)](https://github.com/R3pentless/CommandFramework/releases)

---
