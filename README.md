# No Resource Pack Warnings (NeoForge)

Unofficial NeoForge port of [SpaceWalkerRS/no-resource-pack-warnings](https://github.com/SpaceWalkerRS/no-resource-pack-warnings) for **Minecraft 26.3 and 26.4** (Java 25, client-only).

## Features

- Hides red incompatibility banners and warning tooltips on outdated resource packs in the Resource Packs screen.
- Skips the confirmation screen when selecting resource packs with a mismatched pack format.
- Stops Minecraft from automatically unselecting outdated resource packs on startup or reload.

## Building

Requires **Java 25** (configured via Gradle toolchain):

```bash
./gradlew clean build
```

Output JARs are written to `build/libs/`.

## Credits & License

- Original mod by **Space Walker**: https://github.com/SpaceWalkerRS/no-resource-pack-warnings
- NeoForge 26.3 / 26.4 port by **YuMageMC**
- Licensed under the **MIT License** (see [LICENSE](LICENSE)).
