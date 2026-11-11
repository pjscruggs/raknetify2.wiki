**[Tested mods and plugins](https://github.com/pjscruggs/raknetify2/wiki/Tested-mods-and-plugins)** lists the mods by name, their exact tested versions, where they were installed, and which features worked.

The release results currently cover **Raknetify2 0.1.0-beta.1.468**, checked **November 11, 2026**. The larger combined mod set has a separately labeled development build result. Unlisted versions and combinations remain untested.

<a name="other-mods"></a>

## Find your mod

| Category | Projects | Results |
| --- | --- | --- |
| Protocol translation | ViaFabric, ViaFabricPlus, ViaVersion and ViaBackwards | [Tested client/server arrangements](https://github.com/pjscruggs/raknetify2/wiki/Tested-mods-and-plugins#protocol-translation) |
| Fabric networking | Polymer, Krypton, PacketFixer and Fast IP Ping | [Tested versions and behavior](https://github.com/pjscruggs/raknetify2/wiki/Tested-mods-and-plugins#fabric-networking-mods) |
| Mod data and HUDs | Carpet, Servux, MiniHUD, MaLiLib and No Chat Reports | [Tested features](https://github.com/pjscruggs/raknetify2/wiki/Tested-mods-and-plugins#mod-data-and-huds) |
| Server and proxy plugins | Simple Voice Chat, PacketEvents, TAB, FabricProxy-Lite and FastMOTD | [Plugin results and setup](https://github.com/pjscruggs/raknetify2/wiki/Tested-mods-and-plugins#server-and-proxy-plugins) |
| World generation | Terralith, Incendium and Nullscape | [Tested datapack combination](https://github.com/pjscruggs/raknetify2/wiki/Tested-mods-and-plugins#world-generation-datapacks) |
| Larger mod sets | 48 named mods, including Sodium, Lithium, C2ME, Litematica, Syncmatica and Xaero maps | [Development build mod-set results](https://github.com/pjscruggs/raknetify2/wiki/Tested-mod-set) |

For older Minecraft versions, use the [full tested-version table](https://github.com/pjscruggs/raknetify2/wiki/Tested-mod-versions). Everything needed to read a compatibility result is on these wiki pages.

## What a result means

- **Feature checked** means the named behavior was exercised, such as a Servux data exchange or a Polymer resource-pack download.
- **Connection checked** means the listed mod was installed while the listed connection or gameplay checks passed.
- **Tested together** means the complete listed mod set was installed during a passing gameplay check. Each mod's own features were not all exercised.

A passing result applies to its Minecraft version, loader, client/server arrangement and delivery mode. It does not extend automatically to other versions or a different mod combination.

## Minecraft and Java versions

| Raknetify2 platform | Minecraft versions covered by the release | Java | Loader |
| --- | --- | --- | --- |
| Fabric | Released versions from 1.18 through 1.20.4 | 17 or newer | Fabric Loader 0.15.2 or newer |
| Fabric | Released versions from 1.20.5 through 1.21.11 | 21 or newer | Fabric Loader 0.15.2 or newer |
| Fabric | 26.1, 26.1.1, 26.1.2, 26.2 and 26.3 | 25 or newer | Fabric Loader 0.19.5 or newer |
| Fabric snapshot | 26.4-snapshot-8 | 25 or newer | Fabric Loader 0.19.5 or newer |
| Forge | 26.3 | 25 or newer | Tested with Forge 66.1.5 |
| NeoForge | 26.3 | 25 or newer | Tested with NeoForge 26.3.0.101 |
| Spigot or Paper | 26.3 | 25 or newer | Paper build 243 and the matching Spigot build |

Use a Fabric Loader release that supports your Minecraft version. The Fabric Loader numbers above are Raknetify2's minimum requirements. Snapshot support is specific to the listed snapshot. Install the matching JAR using the [installation guide](https://github.com/pjscruggs/raknetify2/wiki/Installation).

## Client and server versions

Use the same Raknetify2 release on the client and the server or proxy accepting its connection when possible. Check release notes before mixing releases. Encrypted RakNet connections require the authenticated encryption protocol at both ends. Original Raknetify and Raknetify2 releases from before that protocol cannot make these encrypted connections to updated peers.

Raknetify2 carries Minecraft's existing game protocol. Connecting different Minecraft versions requires a compatible translation setup. The [translation results](https://github.com/pjscruggs/raknetify2/wiki/Tested-mods-and-plugins#protocol-translation) distinguish translation on the client from translation on the server.

## Setup notes and known limits

- [Ordered mode](https://github.com/pjscruggs/raknetify2/wiki/Ordered-mode) is a separately negotiated delivery policy. A result marked Default covers multichannel mode. A result marked Both covers multichannel and ordered modes.
- Simple Voice Chat needs the [configuration for sharing a port](https://github.com/pjscruggs/raknetify2/wiki/Simple-Voice-Chat). Other UDP services need their own ports.
- Anti-cheat compatibility needs more than a successful login. See the [anti-cheat testing limits](https://github.com/pjscruggs/raknetify2/wiki/Tested-mods-and-plugins#anti-cheat-and-other-untested-combinations).
- For a problem with a larger mod set, follow [Troubleshooting](https://github.com/pjscruggs/raknetify2/wiki/Troubleshooting) and include the exact mod versions and delivery mode.
