# Jeffy Backpacks Continued

An unofficial compatibility continuation of [Jeffy Backpacks](https://github.com/jeffinitup/jeffy-backpacks) by **jeffyjamzhd**, maintained by **Steenuga**.

## Compatibility

- Minecraft 1.6.4
- Better Than Wolves: Community Edition 3.1.1
- Legacy Fabric Loader 0.18.0
- Jeffy Lib 0.1.1 (the original, unmodified library)

Remove the original Jeffy Backpacks JAR before installing this continuation. It retains the original mod ID (`jbp`) and does not need a replacement for Jeffy Lib.

## What changed?

BTW CE 3.1.1 moved the logic of the one-argument inventory insertion method into a new overload. The old mixin injection sites no longer existed, causing a crash when entering a world.

The compatibility patch moves the backpack pickup logic into the existing world-pickup hook, preserving filter priority and overflow storage without relying on internal return ordinals. A matching but full filtered bag falls back to the regular inventory. Empty or null pickups are rejected safely.

The patched JAR was tested successfully in-game by the maintainer on BTW CE 3.1.1. Twelve isolated pickup-logic tests also passed. The original behavior, recipes, progression and assets are otherwise unchanged.

## Languages

- English
- Chinese (original upstream translation)
- Ukrainian — added in version 0.3.2

Select Ukrainian in Minecraft's language settings to use the translation.

## Source and build status

This repository preserves upstream source and history, and contains the equivalent Java source changes for the tested compatibility patch. The tested binary was produced by patching the original 0.3.1 JAR directly; the updated Gradle build has not yet been independently validated. The original development setup uses BTW development artifacts and Fabric Loom.

## Credits and license

- **jeffyjamzhd** — original mod and its source code.
- **Steenuga** — compatibility maintenance and in-game verification.
- **superdave** — original branding art (upstream credit).

The original mod and this continuation are distributed under the MIT license. See [LICENSE](LICENSE) and the [original Modrinth project](https://modrinth.com/mod/jeffy-backpacks).

This project incorporates a precompiled version of [Tiny Remapper](https://github.com/FabricMC/tiny-remapper) (LGPL-3.0).
