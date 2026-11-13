The original compatibility matrix was tested with **Raknetify2 0.1.0-beta.1.468** on November 11, 2026. Later checks are dated separately.

[Minecraft and loader support](https://github.com/pjscruggs/raknetify2/wiki/Compatibility#minecraft-and-java-versions) · [All tested mod versions](https://github.com/pjscruggs/raknetify2/wiki/Tested-mod-versions) · [Larger combined mod set](https://github.com/pjscruggs/raknetify2/wiki/Tested-mod-set)

**Default** means multichannel mode. **Both** means multichannel and ordered modes. Rows describe the checks that passed with the exact listed versions. Unlisted versions and combinations remain untested.

## Protocol translation

All clients in these checks run Minecraft **26.3**. The server version and translation location are shown separately.

| Translation setup | Exact mod versions | Server | Mode | What worked |
| --- | --- | --- | --- | --- |
| ViaFabric on a Fabric client, with no Via implementation on the server | ViaFabric 0.4.22+188-26.x and ViaVersion 5.12.2 | Fabric 26.2 and 1.21.11 | Both | Translation on the client, encrypted login, dimension changes, chat and clean disconnect. |
| ViaFabricPlus on a Fabric client, with no Via implementation on the server | ViaFabricPlus 5.1.3 | Fabric 26.2 and 1.21.11 | Both | Explicit server-protocol selection, encrypted login, dimension changes, chat and clean disconnect. |
| ViaFabric on the Fabric server, with no Via mod on the NeoForge client | ViaFabric 0.4.22+188-26.x on 26.2, or 0.4.22+184-1.14-1.21 on 1.21.11, with ViaVersion 5.12.2 | Fabric 26.2 and 1.21.11 | Default | Translation on the server and encrypted gameplay from the native 26.3 NeoForge client. |
| ViaVersion and ViaBackwards on Paper, with a ViaFabric client speaking the 26.2 protocol | ViaVersion 5.12.2, ViaBackwards 5.12.2 and ViaFabric 0.4.22+188-26.x | Paper 26.3 build 243 | Both | Translation alongside PacketEvents and TAB, with encrypted gameplay. |

Choose either [ViaFabric](https://github.com/ViaVersion/ViaFabric) or [ViaFabricPlus](https://github.com/ViaVersion/ViaFabricPlus) on a client. Their upstream instructions say to use them separately. The Paper check used Minecraft 26.3 client software translating to the 26.2 wire protocol.

## Fabric networking mods

These rows cover **Minecraft 26.3**. Results for 1.21.11 and older versions are in the [full version table](https://github.com/pjscruggs/raknetify2/wiki/Tested-mod-versions).

| Mod | Tested version | Installed on | Mode | What worked |
| --- | --- | --- | --- | --- |
| [Polymer](https://modrinth.com/mod/polymer) | 0.18.7+26.3 | Server | Default | **Feature checked:** HTTP resource-pack download on the same Minecraft port, plus TCP and RakNet status. Encryption is checked in the Krypton combination below. |
| [Krypton](https://github.com/astei/krypton) | 0.3.2 | Server | Default | **Connection checked:** Loaded with TCP status, RakNet status and encrypted packet exchange. Performance was not measured. |
| [Packet Fixer](https://github.com/TonimatasDEV/PacketFixer) | 3.3.6 | Server | Default | **Feature checked:** Native compression above 8 MiB and strings longer than 32,767 characters with PacketFixer limits enabled. |
| [Fast IP Ping](https://github.com/Fallen-Breath/fast-ip-ping) | v1.0.12-mc26.3 | Client | Default | **Feature checked:** Server-list ping and connection addresses with IPv4, IPv6, hostnames, TCP and RakNet prefixes. |

### Tested networking combinations

| Installed together on the server | Minecraft versions | Mode | Checks |
| --- | --- | --- | --- |
| Polymer + Krypton | 1.21.11 and 26.3 | Default | Shared-port resource-pack HTTP, TCP status and encrypted RakNet packet exchange. |
| PacketFixer + Krypton | 1.18, 1.20.5, 1.21.11, 26.1, 26.2 and 26.3 | Default | Encrypted RakNet exchange with the larger packet and string limits. |
| Polymer + PacketFixer + Krypton | 1.21.11 and 26.3 | Default | Resource-pack HTTP and larger encrypted packets on the same tested setup. |

These rows use the mod versions listed for each Minecraft release in the [version table](https://github.com/pjscruggs/raknetify2/wiki/Tested-mod-versions). Combining passing rows into a different mod set needs its own check.

## Trains, contraptions and schematic placement

Checked November 13, 2026 with Raknetify2 **0.1.0-beta.1.485**. Create was installed unmodified on the server and both clients. No Create configuration or packet-order registration was needed.

| Setup | What the clients and server verified |
| --- | --- |
| Minecraft 1.20.1, Create Fabric 6.0.8.1 build 1744, Fabric API 0.92.12 | One client watched over TCP; the other joined the advertised RakNet UDP port through DNS. With delayed and reordered datagrams, both saw the same two-block train assemble, move, and stop without derailing or losing its attached blocks. Both saw the same eight-block mechanical bearing assemble. This is a release CI check. |
| Minecraft 1.20.1, Create 6.0.8, Forge 47.4.28 | The same train and bearing checks passed on the Forge edition, including the UDP hostname and the TCP control. |
| Minecraft 1.21.1, Create 6.0.8, NeoForge 21.1.266 | Both clients saw the same intact carriage move and stop at the server position, then saw the assembled bearing. The RakNet client used the advertised UDP port with delayed and reordered datagrams. |

The train checks exercised multichannel mode with one carriage and one stationary observer on each connection. They do not cover every Create add-on or train design.

On Fabric 1.20.1, Litematica 0.15.4 and MaLiLib 0.16.3 passed a separate Easy Place test with Carpet 1.4.112 and Carpet Extra 1.4.115. Starting with dirt selected, the player placed red and blue concrete from a schematic. Both observers and the server saw the intended blocks, and exactly one of each color was consumed. The test passed in multichannel and ordered modes.

## Velocity login with LimboAPI and LimboAuth

Checked November 13, 2026 with a Minecraft 1.20.1 client. The results depend on the exact proxy and plugin versions.

| Setup | What worked |
| --- | --- |
| Velocity 3.3.0 build 436, LimboAPI 1.1.26, LimboAuth 1.1.14, Raknetify2 0.1.0-beta.1.485 | With `save-uncompressed-packets: true` in LimboAPI, players could leave before registering, reconnect to register, reach the backend and receive a chat message from it. Previously registered players could reconnect and receive the message again. Both `raknet;` and `raknetl;` passed. |
| Velocity 4.3.1 build 45, LimboAPI 1.2.0, LimboAuth 1.1.14 | With LimboAPI compatibility mode and uncompressed packet caching enabled, TCP and both RakNet prefixes could enter the login world, disconnect and enter it again. Registration failed on TCP too: this LimboAuth build calls a method missing from this Velocity version. See [the LimboAuth report](https://github.com/Elytrium/LimboAuth/issues/208). |

## Mod data and HUDs

All rows below were checked **together on Fabric 26.3**. They include actual mod messages and playable-world transitions.

| Mod | Tested version | Installed on | Mode | What worked |
| --- | --- | --- | --- | --- |
| [Carpet](https://github.com/gnembon/fabric-carpet) | 26.3 | Client and server | Both | **Feature checked:** Carpet handshake and bidirectional custom messages during gameplay. |
| [Servux](https://github.com/maruohon/servux/) | 0.12.2 | Server | Both | **Feature checked:** Structure and HUD metadata messages sent and received by the client. |
| [MiniHUD](https://github.com/maruohon/minihud/) | 0.41.2 | Client | Both | **Feature checked:** Servux HUD data synchronization enabled and a live data-channel join observed. |
| [MaLiLib](https://github.com/maruohon/malilib/) | 0.30.2 | Client | Both | **Connection checked:** Loaded as MiniHUD's required library in the same passing data-exchange setup. |
| [No Chat Reports](https://github.com/Aizistral-Studios/No-Chat-Reports) | Fabric-26.3-v2.21.0 | Client and server | Both | **Connection checked:** Joining, dimension changes and chat with this mod installed. The prevention of chat reports was not separately checked. |
| [Fabric API](https://github.com/FabricMC/fabric-api) | 0.166.0+26.3 | Client and server | Both | **Connection checked:** Loaded in the Carpet, Servux, MiniHUD and No Chat Reports setup. |

## Server and proxy plugins

| Plugin | Tested version | Platform | Mode | What worked |
| --- | --- | --- | --- | --- |
| [PacketEvents](https://github.com/retrooper/packetevents) | 2.14.0+spigot | Paper 26.3 | Both | **Feature checked:** Receive/send callbacks, chunk packets and an injected message received by the client. |
| [TAB](https://github.com/NEZNAMY/TAB) | 6.2.1 | Paper 26.3 | Both | **Feature checked:** Player-list header/footer and scoreboard packets with PacketEvents installed. |
| [ViaVersion](https://github.com/ViaVersion/ViaVersion) + [ViaBackwards](https://github.com/ViaVersion/ViaBackwards) | 5.12.2 + 5.12.2 | Paper 26.3 | Both | **Feature checked:** A forced 26.2 wire protocol, encrypted login, playable worlds, chat and disconnect. |
| [FabricProxy-Lite](https://github.com/OKTW-Network/FabricProxy-Lite) | v2.12.0 | Fabric backend | Both | **Feature checked:** Velocity modern forwarding, forwarded client address and gameplay with 26.2 and 26.3 backends. |
| [FastMOTD](https://github.com/Elytrium/FastMOTD) | 1.0.10 | Velocity 3.5.1 build 615 | Default | **Feature checked:** Server-list responses and RakNet connection handshakes, directly and with PROXY v2 forwarding. |

The Paper rows describe one combined plugin setup with **PacketEvents, TAB, ViaVersion and ViaBackwards installed together**. They do not establish that every plugin which embeds its own PacketEvents copy will work.

The FabricProxy-Lite checks use Velocity **3.5.1 build 615** with a 26.2 backend, and Velocity **4.3.1 build 45** with a 26.3 backend. The FastMOTD row is a separate check on Velocity 3.5.1 build 615. See [proxy setup](https://github.com/pjscruggs/raknetify2/wiki/Velocity-and-BungeeCord).

### Simple Voice Chat

**Simple Voice Chat 2.6.27** was checked on **Minecraft 26.3** with Fabric, Forge 66.1.5, NeoForge 26.3.0.101, Spigot and Paper build 243. These checks use Default mode.

The checks cover the shared gameplay/voice UDP port, voice authentication, encrypted packet transport and coexistence with TCP and RakNet gameplay. They also cover required PROXY v2 forwarding. Native client authentication was exercised with audio disabled. Microphone behavior and audio quality were not tested.

Install the matching voice mod on players' clients and follow the [Simple Voice Chat shared UDP port setup](https://github.com/pjscruggs/raknetify2/wiki/Simple-Voice-Chat). The older Fabric server versions and exact voice mod versions are in the [version table](https://github.com/pjscruggs/raknetify2/wiki/Tested-mod-versions#simple-voice-chat).

## World generation datapacks

These three datapacks were enabled **together on Fabric 26.3**, in **Both** modes.

| Datapack | Tested version | Dimension |
| --- | --- | --- |
| [Terralith](https://github.com/Stardust-Labs-MC/Terralith) | 2.6.5+26.3 | Overworld |
| [Incendium Legacy](https://github.com/Stardust-Labs-MC/Incendium) | 5.5.4+26.3 | Nether |
| [Nullscape](https://github.com/Stardust-Labs-MC/Nullscape) | 2.0.1+26.3 | End |

The checks verify playable chunks during travel through the Overworld, Nether and End, followed by chat and a clean disconnect. They establish transport compatibility with this combination, rather than exhaustive checks of every biome or structure.

## Larger combined mod set

The [tested mod set](https://github.com/pjscruggs/raknetify2/wiki/Tested-mod-set) lists **all 48 named mods**, their exact versions and whether each was installed on the client, server or both. It includes Sodium, Lithium, C2ME, FerriteCore, Litematica, Syncmatica, Xaero's maps and other commonly installed mods.

That larger set has a **development build result for 0.1.0-beta.1.471**. It is kept separate from this page's release results. The check establishes that the full set loaded and completed gameplay together. It does not exercise every individual mod feature.

## Anti-cheat and other untested combinations

Grim has a basic player-tracking check, which is informational. That check does not establish anti-cheat correctness or the absence of false positives. It is not a verified-compatibility entry. Keep checks enabled and evaluate the actual server configuration, including its [delivery mode](https://github.com/pjscruggs/raknetify2/wiki/Ordered-mode).

ProtocolLib, Geyser/Floodgate, hybrid server software and plugins with shaded PacketEvents copies are not covered by the results on this page. Query, Geyser and a separate voice proxy need their own UDP ports. See the [voice proxy notes](https://github.com/pjscruggs/raknetify2/wiki/Simple-Voice-Chat#other-udp-services-and-proxies).

For an unlisted setup or a failed combination, use [Troubleshooting](https://github.com/pjscruggs/raknetify2/wiki/Troubleshooting) and include the Minecraft version, loader, exact mod versions and whether Default or ordered mode was selected.
