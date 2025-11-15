# Quick Start

Get your first command working in 5 minutes!

## Step 1: Initialize Framework

In your main plugin class:
```java
package com.yourname.myplugin;

import org.bukkit.plugin.java.JavaPlugin;
import pl.inh.commandframework.CommandFramework;

public class MyPlugin extends JavaPlugin {
    
    private CommandFramework framework;
    
    @Override
    public void onEnable() {
        // Initialize the framework
        framework = new CommandFramework(this);
        
        // Register your commands
        framework.register(new HelloCommand());
        
        getLogger().info("Plugin enabled!");
    }
    
    @Override
    public void onDisable() {
        // Clean up
        if (framework != null) {
            framework.unregisterAll();
        }
    }
}
```

## Step 2: Create Your First Command
```java
package com.yourname.myplugin.commands;

import org.bukkit.entity.Player;
import pl.inh.commandframework.annotation.*;

@Command(
    name = "hello",
    description = "Says hello!",
    permission = "myplugin.hello"
)
public class HelloCommand {
    
    @Default
    public void execute(Player player) {
        player.sendMessage("§aHello, " + player.getName() + "!");
    }
}
```

## Step 3: Build & Test
```bash
./gradlew shadowJar
```

Copy the JAR to your server's `plugins/` folder and start the server.

In-game, type:
```
/hello
```

You should see: **Hello, [YourName]!**

## That's it! 🎉

No `plugin.yml` entries needed - the command registers automatically!

## Next Steps

- [Add subcommands](Subcommands)
- [Add arguments](Arguments)
- [Add tab completion](Built-in-Suppliers)
- [See complete examples](Examples)