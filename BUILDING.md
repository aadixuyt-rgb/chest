# Building ChestESP

This repository contains the ChestESP 1.4.1 source for Minecraft 1.21.4 (Fabric), with the requested custom behavior.

## Build

Use JDK 21 and an installed Gradle version compatible with Fabric Loom 1.11, then run:

```sh
gradle build
```

The remapped Fabric mod JAR is produced under `build/libs/`.

## Custom behavior

- The saved `enable` setting controls ChestESP and is retained in the mod configuration.
- Switching ChestESP on or off displays `CHEST ESP ON` or `CHEST ESP OFF` above the hotbar.
- ESP is restricted to ordinary chests. Trapped chests, Ender Chests, barrels, shulker boxes, other containers and chest vehicles are not included.

Original project: https://github.com/Wurst-Imperium/ChestESP
License: GPL-3.0-or-later (see LICENSE.txt).
