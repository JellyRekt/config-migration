# Config Migration

Versioned migrations for Bukkit plugin configuration files. Your plugin registers one migration per config format change. On startup, the migrator runs the ones a server's config hasn't had yet, in order, and records the version reached under a key you choose.

Requires Java 16 or later, so it runs on servers from Spigot 1.16.5 on.

## Dependency

```xml
<dependency>
    <groupId>com.jellyrekt</groupId>
    <artifactId>config-migration</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</dependency>
```

Until 1.0.0 is released, the snapshot comes from Maven Central's snapshot repository:

```xml
<repository>
    <id>central-snapshots</id>
    <url>https://central.sonatype.com/repository/maven-snapshots/</url>
    <releases><enabled>false</enabled></releases>
    <snapshots><enabled>true</enabled></snapshots>
</repository>
```

## Shading

Bundle the library into your plugin jar, and **relocate it**. Plugins on a server share one class path. If two plugins each bundle `com.jellyrekt.configuration.migration` without relocating it, one loads the other's copy, which can be a different version.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.6.0</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
            <configuration>
                <relocations>
                    <relocation>
                        <pattern>com.jellyrekt.configuration.migration</pattern>
                        <shadedPattern>your.plugin.package.libs.configmigration</shadedPattern>
                    </relocation>
                </relocations>
            </configuration>
        </execution>
    </executions>
</plugin>
```

## Usage

```java
import com.jellyrekt.configuration.migration.ConfigMigrator;

public final class MyPlugin extends JavaPlugin {

    private static final ConfigMigrator MIGRATOR = ConfigMigrator.builder("config-version")
            // version 1: move max-balance under limits
            .addNext(config -> {
                config.set("limits.max-balance", config.get("max-balance"));
                config.set("max-balance", null);
            })
            // version 2: add limits.min-balance
            .addNext(config -> config.set("limits.min-balance", 0))
            .build();

    @Override
    public void onEnable() {
        saveDefaultConfig();
        MIGRATOR.migrate(getConfig());
        saveConfig();
    }
}
```

### Registering migrations

`ConfigMigrator.builder(versionPath)` takes the config key that holds the version. Each `addNext` adds the next version, starting at 1. A config without the key is at version 0. Set the key in your default `config.yml` to the newest version, so a fresh install runs no migrations.

Once a migration is released, never remove or reorder it. Its version is its position, so either change would make servers skip or repeat migrations.

### Writing a migration

A migration receives the config and changes it in memory: rename or move keys, write defaults, convert values. It shouldn't save the file or touch anything outside the config. Saving is your plugin's job, after `migrate` returns.

### A config newer than the plugin

If the config's version is higher than the newest migration, for example after a server owner downgrades your plugin, `migrate` throws an `IllegalStateException` and leaves the config unchanged:

```text
config-version is 3, but the newest version this migrator knows is 2
```

## Licence

[MIT](LICENSE)
