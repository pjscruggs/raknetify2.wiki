Velocity and BungeeCord sit between players and backend Minecraft servers. Install Raknetify2 on the proxy and on each client that will connect over RakNet.

```text
Raknetify2 client --UDP--> Velocity or BungeeCord --TCP--> backend server
```

The backend servers do not need Raknetify2 for this connection path. They still need the mods, plugins, and forwarding support required by your network. Raknetify2 does not translate Minecraft versions or change the proxy's account authentication.

## Install the proxy plugin

1. Confirm that ordinary TCP connections through your proxy work, including authentication and switching between backend servers.
2. Stop the proxy and download the matching plugin from [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases).
3. Put `raknetify2-velocity-*-all.jar` or `raknetify2-bungee-*-all.jar` in the proxy's `plugins` folder. Remove any older Raknetify or Raknetify2 plugin from that folder.
4. Install the appropriate Raknetify2 client mod using the [installation guide](https://github.com/pjscruggs/raknetify2/wiki/Installation).
5. Check the listener settings below, restart the proxy, and inspect its log for RakNet listener errors.
6. Allow public UDP traffic to the proxy and restrict backend gameplay ports as described in [Firewall and router configuration](https://github.com/pjscruggs/raknetify2/wiki/Firewall-and-router-configuration#velocity-or-bungeecord).

Use compatible Raknetify2 releases on the client and proxy. Check [Compatibility](https://github.com/pjscruggs/raknetify2/wiki/Compatibility) before mixing releases.

## Velocity

The `bind` setting in `velocity.toml` selects Velocity's Minecraft listening address and TCP port. Raknetify2 normally uses the same port number for UDP. The `[servers]` entries identify the backend servers. Keep those entries pointed at the backend TCP addresses. See Velocity's [configuration reference](https://docs.papermc.io/velocity/configuration/).

To use a separate UDP port, add this JVM argument before `-jar` in Velocity's startup command:

```text
-Draknetify.velocity.portOverride=25570
```

Replace `25570` with your chosen port. This changes the RakNet UDP port while retaining Velocity's TCP port and backend addresses. Restart Velocity after changing the argument.

Configure player forwarding on both Velocity and its backends. Use modern forwarding when the backend software supports it, and keep its forwarding secret private. Follow the backend-specific instructions in Velocity's [player information forwarding guide](https://docs.papermc.io/velocity/player-information-forwarding/). Keep the backend firewall restrictions in place alongside forwarding.

## BungeeCord

In BungeeCord's `config.yml`, the `host` value under each `listeners` entry identifies a Minecraft listening address and TCP port. Raknetify2 normally adds UDP on that port number. The `servers` entries hold backend TCP addresses. These settings are described in the [BungeeCord configuration guide](https://www.spigotmc.org/wiki/bungeecord-configuration-guide/).

For a separate UDP port, add this JVM argument before `-jar` in BungeeCord's startup command:

```text
-Draknetify.bungee.portOverride=25570
```

The override belongs to the whole proxy process. For a configuration with multiple Minecraft listeners, check the actual RakNet endpoints in the startup log before adding firewall rules. Restart BungeeCord after changing the argument.

Preserve account authentication at the proxy. For Spigot backends, BungeeCord's [IP forwarding guide](https://www.spigotmc.org/wiki/bungeecord-ip-forwarding/) pairs `ip_forward: true` on the proxy with `settings.bungeecord: true` on the backend. Forwarding alone does not prevent someone from connecting directly to a backend. Restrict backend access using the [firewall instructions](https://github.com/pjscruggs/raknetify2/wiki/Firewall-and-router-configuration#velocity-or-bungeecord).

## Choose the address players use

Both proxy overrides accept ports from `1` through `65534`. Invalid values are ignored, so verify the bound UDP port in the startup log. Remove the argument and restart to return to the Minecraft listener's port number.

Players connect to the proxy's public hostname and UDP port, for example `raknet;play.example.com:25570`. When a router translates ports, use its public UDP port in the client address. Addresses without the `raknet;` prefix continue to use the proxy's TCP listener.

Leave Query, Geyser, and other UDP services on separate UDP ports. A different TCP port does not resolve a UDP socket conflict.

## Voice Chat and additional UDP forwarding

Simple Voice Chat uses its own proxy plugin and UDP port on Velocity and BungeeCord. Follow the [Voice Chat proxy guidance](https://github.com/pjscruggs/raknetify2/wiki/Simple-Voice-Chat#other-udp-services-and-proxies) for that setup.

If a separate UDP relay sits in front of your Minecraft proxy and sends PROXY protocol v2 headers, configure Raknetify2 using [UDP forwarding and PROXY protocol](https://github.com/pjscruggs/raknetify2/wiki/UDP-forwarding-and-PROXY-protocol). Installing Velocity or BungeeCord by itself does not require that configuration.

## Check the connection

Test from outside your local network with a Raknetify2 client. Join through the proxy, switch between the backend servers you use, and confirm that player identity and permissions remain correct.

- If TCP through the proxy works but RakNet times out, check the proxy's UDP listener, public port, IPv4 and IPv6 routes, and firewall rules.
- If both transports fail when the proxy connects to a backend, check that backend's TCP address, access rules, and player forwarding configuration.
- If the proxy reports an occupied UDP port, check for Query, Geyser, a voice proxy, or another process bound to it.

For reports, include both proxy and backend logs from the same connection attempt. See [Troubleshooting](https://github.com/pjscruggs/raknetify2/wiki/Troubleshooting#report-a-bug) for the version information to include.
