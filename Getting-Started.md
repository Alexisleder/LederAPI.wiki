# Getting Started

LederAPI is a compile-time contract. At runtime, LederProtections registers its
implementation with Bukkit's `ServicesManager`.

## Requirements

- Java 21 for the Minecraft 1.21.x baseline; Java 25 for Minecraft 26.1+.
- Spigot/Bukkit API matching the target server.
- LederProtections installed as the runtime provider.
- Gradle or Maven for the consuming addon.

## Build and publish to Maven Local

The artifact is currently published locally for development; no public Maven
repository is configured yet. From the LederAPI repository root:

```text
gradlew.bat clean build publishToMavenLocal
```

On Linux/macOS use `./gradlew clean build publishToMavenLocal`.

## Add it to an addon

Keep your own Bukkit dependency as `compileOnly` and add LederAPI as
`compileOnly`. Since the artifact is in Maven Local, declare that repository:

```groovy
repositories {
    mavenLocal()
}

dependencies {
    compileOnly("org.spigotmc:spigot-api:1.21.1-R0.1-SNAPSHOT")
    compileOnly("com.alexisleder:lederprotections-api:1.0.0")
}
```

Use the Spigot API version matching your target platform. Do not use
`implementation`, shade, or relocate LederAPI into your addon jar. The
LederProtections plugin jar supplies these classes on the server.

Declare the optional relationship in your `plugin.yml`:

```yml
softdepend:
  - LederProtections
```

## Load the service safely

Obtain the API during `onEnable`, after Bukkit has loaded soft dependencies:

```java
import com.alexisleder.lederprotections.api.LederProtectionsApi;
import org.bukkit.Bukkit;

LederProtectionsApi api = Bukkit.getServicesManager().load(LederProtectionsApi.class);
if (api == null) {
    // LederProtections is absent: continue in standalone mode if supported.
    return;
}

if (!LederProtectionsApi.API_VERSION.equals(api.getApiVersion())) {
    getLogger().warning("Unsupported LederProtections API: " + api.getApiVersion());
    return;
}
```

If LederProtections is installed but its service is absent or incompatible,
fail closed for protection-dependent behavior; do not treat a broken
integration as unrestricted standalone access.

## Threading

Call all API methods on the server's primary thread. If an addon receives an
asynchronous callback, schedule the API access with Bukkit's synchronous
scheduler before reading Bukkit state.
