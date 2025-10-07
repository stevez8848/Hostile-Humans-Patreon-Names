# Building Hostile Humans Patreon Names Locally

This project targets **Minecraft 1.18.2** on the Forge platform and now uses a **Java 21** toolchain. Follow the steps below to compile the mod jar on your machine.

## Prerequisites

1. **Install JDK 21**
   * The Gradle build is configured to use a Java 21 toolchain. Install a JDK 21 distribution (e.g., Eclipse Temurin, Microsoft Build of OpenJDK, Adoptium) and make sure `java -version` reports 21.x.
   * ForgeGradle still compiles the mod against Java 17 bytecode. The build now enables Gradle's toolchain auto-download feature, so the required Java 17 runtime will be fetched automatically during the first build. You no longer need to install JDK 17 manually.
2. **Install Git** (if you plan to clone the repository rather than download a ZIP).
3. **(Optional) Install a Gradle wrapper-compatible shell**
   * On Windows you can use PowerShell or Command Prompt.
   * On macOS/Linux use any POSIX shell.
4. **Ensure network access to the Forge and Modrinth/Curse Maven repositories**
   * The build pulls dependencies from `https://maven.minecraftforge.net/` and `https://cursemaven.com/`. Proxy or firewall rules that block these domains will cause HTTP 403/401 errors when running Gradle.

## First-time setup

```bash
# clone the repository
 git clone https://github.com/<your-account>/Hostile-Humans-Patreon-Names.git
 cd Hostile-Humans-Patreon-Names

# (optional) refresh dependencies if you already have an older Gradle cache
 ./gradlew --refresh-dependencies
```

Gradle will download all required toolchains and dependencies into the local `.gradle/` cache on the first run. This can take several minutes depending on your connection speed.

## Building the mod jar

```bash
./gradlew build
```

* On Windows use `gradlew.bat build`.
* The `build` task automatically runs `reobfJar`, so the resulting jar is already re-obfuscated for distribution.
* If dependency downloads fail with HTTP 403 errors, verify that the Maven endpoints mentioned above are reachable from your network and that you are not behind a restrictive proxy.

When the task completes successfully, the compiled mod jar will be located at:

```
build/libs/hostile_humans_1.18.2-<version>.jar
```

Replace `<version>` with the current project version defined in `gradle.properties`.

## Useful auxiliary tasks

* `./gradlew runClient` – launches a Forge client with the mod loaded for quick testing.
* `./gradlew runServer` – starts a dedicated server instance for multiplayer testing.
* `./gradlew runData` – executes the data generator to (re)produce JSON assets.

All of the above commands will also honour the configured Java 21 toolchain.

