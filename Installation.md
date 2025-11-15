# Installation

## Gradle (Kotlin DSL)

Add JitPack repository and the dependency to your `build.gradle.kts`:
```kotlin
plugins {
    kotlin("jvm") version "1.6.10"
    id("com.github.johnrengelman.shadow") version "7.1.2"
}

repositories {
    mavenCentral()
    maven("https://repo.papermc.io/repository/maven-public/")
    maven("https://jitpack.io")  // Add JitPack
}

dependencies {
    compileOnly("io.papermc.paper:paper-api:1.18.2-R0.1-SNAPSHOT")
    
    // CommandFramework
    implementation("com.github.R3pentless:commandframework:1.0.0")
}

tasks {
    shadowJar {
        archiveClassifier.set("")
        
        // Relocate to avoid conflicts
        relocate("pl.inh.commandframework", "yourpackage.libs.commandframework")
    }
    
    build {
        dependsOn(shadowJar)
    }
}

java {
    toolchain.languageVersion.set(JavaLanguageVersion.of(17))
}
```

## Gradle (Groovy)

Add to your `build.gradle`:
```groovy
plugins {
    id 'com.github.johnrengelman.shadow' version '7.1.2'
}

repositories {
    mavenCentral()
    maven { url 'https://repo.papermc.io/repository/maven-public/' }
    maven { url 'https://jitpack.io' }
}

dependencies {
    compileOnly 'io.papermc.paper:paper-api:1.18.2-R0.1-SNAPSHOT'
    implementation 'com.github.R3pentless:commandframework:1.0.0'
}

shadowJar {
    archiveClassifier = ''
    relocate 'pl.inh.commandframework', 'yourpackage.libs.commandframework'
}
```

## Maven

Add JitPack repository and dependency to your `pom.xml`:
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.R3pentless</groupId>
        <artifactId>commandframework</artifactId>
        <version>1.0.0</version>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-shade-plugin</artifactId>
            <version>3.3.0</version>
            <executions>
                <execution>
                    <phase>package</phase>
                    <goals>
                        <goal>shade</goal>
                    </goals>
                    <configuration>
                        <relocations>
                            <relocation>
                                <pattern>pl.inh.commandframework</pattern>
                                <shadedPattern>yourpackage.libs.commandframework</shadedPattern>
                            </relocation>
                        </relocations>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

## Verify Installation

Build your plugin:
```bash
./gradlew build
```

You should see no errors. The framework is now shaded into your plugin JAR!

## Next Steps

- [Quick Start](Quick-Start) - Create your first command
- [Basic Example](Basic-Example) - See a complete example