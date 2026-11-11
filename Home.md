# Raknetify2

**[Read the wiki in your language (145 languages)](https://github.com/pjscruggs/raknetify2/wiki/Languages)**

Raknetify2 uses RakNet over UDP for Minecraft multiplayer. It separates traffic into ordering channels so that packet loss on one channel can leave unrelated traffic flowing. This can keep interactions responsive while the connection is recovering missing data or transferring chunks.

Raknetify2 is an independently maintained fork of [Raknetify](https://github.com/RelativityMC/raknetify), originally developed by ishland. The fork adds support for newer Minecraft versions and maintains the transport, platform integrations, and compatibility tests.

## Get started

1. [Check Minecraft and mod compatibility](https://github.com/pjscruggs/raknetify2/wiki/Compatibility).
2. [Choose a download and install it](https://github.com/pjscruggs/raknetify2/wiki/Installation).
3. Connect with an address such as `raknet;play.example.com`.

## Server guides

- [Velocity and BungeeCord](https://github.com/pjscruggs/raknetify2/wiki/Velocity-and-BungeeCord)
- [Firewall and router configuration](https://github.com/pjscruggs/raknetify2/wiki/Firewall-and-router-configuration)
- [Automatic transfers](https://github.com/pjscruggs/raknetify2/wiki/Automatic-transfers)
- [UDP forwarding and PROXY protocol](https://github.com/pjscruggs/raknetify2/wiki/UDP-forwarding-and-PROXY-protocol)
- [Sharing a UDP port with Simple Voice Chat](https://github.com/pjscruggs/raknetify2/wiki/Simple-Voice-Chat)
- [Troubleshooting and bug reports](https://github.com/pjscruggs/raknetify2/wiki/Troubleshooting)

Mod authors can use the [packet ordering interface](https://github.com/pjscruggs/raknetify2/wiki/Mod-integration) to declare dependencies between custom payloads and Minecraft traffic.

## Project links

- [Downloads](https://github.com/pjscruggs/raknetify2/releases)
- [Source code](https://github.com/pjscruggs/raknetify2)
- [Issue tracker](https://github.com/pjscruggs/raknetify2/issues)
- [Build and compatibility checks](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml)

Raknetify2 uses the [MIT license](https://github.com/pjscruggs/raknetify2/blob/main/LICENSE) and retains the original copyright notices. Its networking implementation builds on Raknetify and [netty-raknet](https://github.com/RelativityMC/netty-raknet).
