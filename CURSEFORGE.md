# No Resource Pack Warnings (NeoForge)

An unofficial, client-only **NeoForge** port of [No Resource Pack Warnings](https://github.com/SpaceWalkerRS/no-resource-pack-warnings) (originally by **Space Walker**, MIT License) updated for **Minecraft 26.3 and 26.4** (Java 25).

## What It Does

Minecraft flags resource packs whose `pack_format` does not match the current game version with red warning overlays, blocks selection behind an extra confirmation dialog, and automatically strips them from your selected list on launch. Many texture, font, and audio packs continue working fine across minor updates.

**No Resource Pack Warnings (NeoForge)** quietly removes those compatibility nags:

- Removes the red incompatibility background and warning text in the Resource Packs screen.
- Skips the *"Are you sure you want to load this pack?"* confirmation popup when enabling older or newer packs.
- Prevents Minecraft from automatically unloading previously enabled resource packs after a game update.

## Technical Notes (NeoForge 26.3 & 26.4)

- **Client-only & zero dependencies**: Only requires NeoForge `26.3+` on the client; safe to add to any modpack without installing on servers.
- **Cross-version 26.3 / 26.4 compatibility**: Uses clean `PackCompatibility#isCompatible()` redirects across `Options#updateResourcePacks`, `Options#loadSelectedResourcePacks`, `TransferableSelectionList.PackEntry#extractContent`, and `PackEntry#handlePackSelection`, seamlessly supporting both MC 26.3 and MC 26.4's updated `extractContent` UI signature in a single JAR.
- **Standalone NeoForge Port**: Official Fabric builds are maintained separately by Space Walker; this project provides up-to-date NeoForge builds for MC 26.3 and 26.4.

## Credits & License

- **Original Mod & Author**: [SpaceWalkerRS/no-resource-pack-warnings](https://github.com/SpaceWalkerRS/no-resource-pack-warnings) by **Space Walker**
- **NeoForge 26.3 / 26.4 Port**: Maintained by **YuMageMC**
- **Source Code & Issues**: [github.com/MageY-mc/no-resource-pack-warnings-neoforge](https://github.com/MageY-mc/no-resource-pack-warnings-neoforge)
- **License**: MIT License (same as upstream)
