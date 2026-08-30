# CreeperRain

A focused Minecraft Paper plugin that creates an escalating Creeper challenge.

**Wave 1: 5 Creepers → +5 min: 10 → +5 min: 20 → +5 min: 40 → continue doubling.**

## Compatibility

- Paper / Minecraft: **1.21.8**
- Java: **21**
- Runtime dependencies: **Paper only**
- Event state is in memory and does not persist across server restarts.

## Installation

Build the project with Java 21 and Gradle, then copy `build/libs/CreeperRain-1.0.0.jar` into the Paper server `plugins` directory. Start/restart the server and run `/creeperrain start`.

## Commands

- `/creeperrain start` — starts the event and immediately spawns 5 Creepers per eligible player.
- `/creeperrain stop` — stops future waves; already spawned Creepers remain.
- `/creeperrain status` — displays wave state and countdown.
- `/creeperrain reload` — safely reloads configuration.

Alias: `/crain`

All commands require `creeprain.admin` and support console execution.

## Configuration

`initial-amount` controls the first wave. `interval-seconds` defaults to 300 (5 minutes).

Spawn settings control the 8–20 block default radius, retry count, and water/lava avoidance.

World modes:

- `ALL` — every eligible world.
- `WHITELIST` — only `enabled-worlds`.
- `BLACKLIST` — excludes `disabled-worlds`.

Eligible players are online, alive, non-spectators in an allowed world.

## Performance protection

Exponential spawning becomes expensive very quickly. The plugin therefore clamps each wave with:

- `limits.maximum-creepers-per-player-per-wave`
- `limits.maximum-total-creepers-per-wave`

No per-player or per-Creeper scheduler tasks are created, and entity spawning stays on the server thread.

## Reload behavior

`/creeperrain reload` preserves the active wave and running state. If the event is active, the next-wave timer is recreated using the newly loaded interval.

## Build

From the project root:

```text
gradle build
```

The plugin JAR is produced under `build/libs/`.

## Project structure

```text
CreeperRain/
├── build.gradle
├── settings.gradle
├── gradle.properties
├── README.md
└── src/main/
    ├── java/com/creeprain/
    │   ├── CreeperRainPlugin.java
    │   ├── command/CreeperRainCommand.java
    │   ├── manager/CreeperRainManager.java
    │   ├── task/WaveTask.java
    │   └── util/
    │       ├── MessageUtil.java
    │       └── SpawnLocationUtil.java
    └── resources/
        ├── plugin.yml
        └── config.yml
```
