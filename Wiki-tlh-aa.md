# Raknetify2 · tlhIngan Hol (tlhIngan wo&#x27;)

[Hol](https://github.com/pjscruggs/raknetify2/wiki/Languages)

- [wa'DIch nav](#rk-home)
- [jom](#rk-installation)
- [Velocity BungeeCord je](#rk-velocity-and-bungeecord)
- [SIr'o' Hung pat He wIvwI' je](#rk-firewall-and-router-configuration)
- [nelchuqbogh patmey](#rk-compatibility)
- [wa' He, patlh rap](#rk-ordered-mode)
- [QujwI'pu' Qay'eghmoHmeH](#rk-automatic-transfers)
- [UDP De' ngeHqa'meH mIw, PROXY mIw je](#rk-udp-forwarding-and-proxy-protocol)
- [Simple Voice Chat](#rk-simple-voice-chat)
- [Qagh SammeH](#rk-troubleshooting)
- [Quj choHwI'mey rar](#rk-mod-integration)
- [UDP 'oSwI'mey](#rk-udp-proxies)

## QujwI&#x27; law&#x27;

Minecraft De&#x27;wI&#x27;mey turwI&#x27;mey je rarmoH RakNet.

[lI&#x27; · GitHub](https://github.com/pjscruggs/raknetify2/releases)

| Minecraft | Raknetify2 | De&#x27;wI&#x27; / turwI&#x27; |
| --- | --- | --- |
| Fabric | `mods/raknetify2-fabric-*.jar` | De&#x27;wI&#x27; / turwI&#x27; |
| Forge | `mods/raknetify2-forge-*.jar` | De&#x27;wI&#x27; / turwI&#x27; |
| NeoForge | `mods/raknetify2-neoforge-*.jar` | De&#x27;wI&#x27; / turwI&#x27; |
| Spigot / Paper | `plugins/raknetify2-spigot-*.jar` | turwI&#x27; |
| Velocity | `plugins/raknetify2-velocity-*.jar` | Velocity |
| BungeeCord | `plugins/raknetify2-bungee-*.jar` | BungeeCord |

### turwI&#x27; chel

1. **QujwI&#x27; law&#x27;**
2. **turwI&#x27; chel**
3. **turwI&#x27; ngu&#x27;meH mI&#x27;**

   | | turwI&#x27; ngu&#x27;meH mI&#x27; |
   | --- | --- |
   | RakNet · UDP | `raknet;play.example.com:25565` |
   | TCP | `play.example.com:25565` |

4. **pItlh**
5. **turwI&#x27; rar**

### F3 · Raknetify2

| | F3 |
| --- | --- |
| RakNet · UDP | chu&#x27;lu&#x27; · MTU 1400 |
| TCP | chu&#x27;be&#x27;lu&#x27; |

### Velocity / BungeeCord

1. De&#x27;wI&#x27; · Raknetify2 → UDP → Velocity / BungeeCord · Raknetify2
2. Velocity / BungeeCord → TCP → turwI&#x27;

| | rarmeH mI&#x27; · UDP | Java |
| --- | --- | --- |
| Fabric / Forge / NeoForge | 1–65534 | `-Draknetify.fabric.portOverride=25570` |
| Spigot / Paper ≥ 0.1.0-beta.1.431 | 1–65535 | `-Draknetify.spigot.portOverride=25570` |
| Velocity | 1–65534 | `-Draknetify.velocity.portOverride=25570` |
| BungeeCord | 1–65534 | `-Draknetify.bungee.portOverride=25570` |

### rarmeH poH natlhlu&#x27;

| turwI&#x27; ngu&#x27;meH mI&#x27; | UDP |
| --- | --- |
| `raknet;play.example.com:25580` | `play.example.com:25580` → NAT → `192.0.2.10:25570` |
| turwI&#x27; · `192.0.2.10` | `25570/udp` |

### `config/raknetify2-compatibility.json`

turwI&#x27; / Velocity / BungeeCord

| | JSON |
| --- | --- |
| ① ② ③ | `{"mode":"ordered"}` |
| ① ∥ ② ∥ ③ | `{"mode":"multichannel"}` |

### Simple Voice Chat

| turwI&#x27; | Raknetify2 · UDP 25565 | Simple Voice Chat |
| --- | --- | --- |
| Fabric / Forge / NeoForge | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `config/voicechat/voicechat-server.properties` · `port=-1` |
| Spigot / Paper | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `plugins/voicechat/voicechat-server.properties` · `port=-1` |

[Simple Voice Chat · Velocity / BungeeCord](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup)

### PROXY protocol v2 · UDP

| turwI&#x27; ngu&#x27;meH mI&#x27; | `trustedProxies` | RakNet |
| --- | --- | --- |
| `192.0.2.10` · PROXY v2 / UDP | `["192.0.2.10"]` | ✓ |
| `192.0.2.11` · PROXY v2 / UDP | `["192.0.2.10"]` | ✗ |
| De&#x27;wI&#x27; → RakNet / UDP | `["192.0.2.10"]` | ✗ |

`config/raknetify2-proxy-protocol.json`

```json
{"trustedProxies":["192.0.2.10"]}
```

### Minecraft ≥ 1.20.5 · `/transfer`

1. turwI&#x27; A · Fabric / Forge / NeoForge · `config/raknetify2-transfers.json`

   ```json
   {"destinations":[{"host":"play.example.com","tcpPort":25565,"udpPort":25570}]}
   ```

2. turwI&#x27; B · `play.example.com` · `server.properties` → `accepts-transfers=true`
3. turwI&#x27; A · `/transfer play.example.com 25565 Alex` → De&#x27;wI&#x27; (Alex) → RakNet · `play.example.com:25570`

### `PacketOrdering`

| | Minecraft |
| --- | --- |
| `ui` | DuHmey |
| `entity` | Hom loD |
| `world_interaction` | buqmey |
| `effects` | pay&#x27;an |
| `chunk` | ngoghmey |

[PacketOrdering.java](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java)

### Ghu&#x27;vam lughajlu&#x27;!

- Fabric · [`compatibility.json`](https://github.com/pjscruggs/raknetify2/releases) · `gameVersions` / `runtimes` / `depends`
- Forge / NeoForge / Spigot / Paper · [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases)

[QaghvaD ja&#x27;](https://github.com/pjscruggs/raknetify2/issues)

<a name="rk-home"></a>

## wa'DIch nav

<a name="rk-home--raknetify2"></a>

### Raknetify2

tay' Minecraft QujwI'pu' law'DI', UDP lo'bogh RakNet lo' Raknetify2. He SarDaq De' veyHommey ngeH. wa' HeDaq patlh chImHa' bIH. pa' ngabchugh veyHom, latlh HemeyDaq latlh De' ngeHtaHlaH. De' ngabpu'bogh ngeHqa'taHvIS pagh qo' 'ay'mey ngeHtaHvIS, SIbI' DuvangmoHlaH Quj.

[Raknetify](https://github.com/RelativityMC/raknetify) chenmoHpu' ishland. 'oHvo' chen Raknetify2. DaH 'oH leH latlhpu'. Minecraft Segh chu'vaD QapmoH 'ej De' ngeHmeH mIw, pat Sar rarwI'mey, nIqHommey waHmeH mIwmey je leH.

<a name="rk-home--get-started"></a>

### yItagh

1. [Minecraft Segh Quj choHwI'mey je nelchuq 'e' yI'ol](#rk-compatibility).
2. [ta yIwIv, yIlI', 'ej yIjom](#rk-installation).
3. Da rarbogh yIper. chovnatlh: `raknet;play.example.com`.

<a name="rk-home--server-guides"></a>

### turwI' loHwI'vaD mIwmey

- [Velocity BungeeCord je](#rk-velocity-and-bungeecord)
- [SIr'o' Hung pat He wIvwI' je](#rk-firewall-and-router-configuration)
- [QujwI'pu' Qay'eghmoHmeH](#rk-automatic-transfers)
- [UDP De' ngeHqa'meH mIw, PROXY mIw je](#rk-udp-forwarding-and-proxy-protocol)
- [wa' UDP He lo' Simple Voice Chat Raknetify2 je](#rk-simple-voice-chat)
- [Qagh SammeH je ja'meH](#rk-troubleshooting)

Quj choHwI' chenmoHwI'pu'vaD lI' [De' veyHom patlhmoHmeH rarwI'](#rk-mod-integration). Minecraft De' lo'bogh veyHom'e' ngu'laH. vaj ngeHmeH patlh ngu'laH.

<a name="rk-home--project-links"></a>

### jInmol bopbogh navmey

- [lI'meH](https://github.com/pjscruggs/raknetify2/releases)
- [nIqHom chenmoHmeH ngoq](https://github.com/pjscruggs/raknetify2)
- [Qaghmey tetlh](https://github.com/pjscruggs/raknetify2/issues)
- [chenmoHmeH, patmey waHmeH je](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml)

[MIT chaw'](https://github.com/pjscruggs/raknetify2/blob/main/LICENSE) lo' Raknetify2. qonwI'pu' wa'DIch DIbmey bopbogh De' pol. Raknetify [netty-raknet](https://github.com/RelativityMC/netty-raknet) je De' ngeHmeH ngoq lo'.

<a name="rk-installation"></a>

## jom

[GitHub Releases](https://github.com/pjscruggs/raknetify2/releases)Daq Segh yIlI'. bIjompa', SeghvetlhvaD poQbogh Minecraft Segh, Quj choHwI'mey taghmoHwI' je yInuD.

| nuqDaq Dajom? | ta | ta'a' |
| --- | --- | --- |
| Fabric QujwI' De'wI' pagh turwI' | `raknetify2-fabric-*.jar` | `mods` |
| Forge QujwI' De'wI' pagh turwI' | `raknetify2-forge-*.jar` | `mods` |
| NeoForge QujwI' De'wI' pagh turwI' | `raknetify2-neoforge-*.jar` | `mods` |
| Spigot pagh Paper turwI' | `raknetify2-spigot-*.jar` | `plugins` |
| Velocity 'oSwI' | `raknetify2-velocity-*.jar` | `plugins` |
| BungeeCord 'oSwI' | `raknetify2-bungee-*.jar` | `plugins` |

JAR ta DachoHpa', QujwI' De'wI' Quj yImevmoH pagh turwI' yImevmoH. ta chu' Dachelpa', Daqvamvo' Raknetify JAR wa'DIch, Hoch Raknetify2 JAR ngo' je tIteq.

Minecraft Quj Dalo'bogh, Quj choHwI' vey Dalo'bogh ghap ta'a'Daq QujwI' ta yIlan. turwI' pagh 'oSwI' ta DaSuqchugh, turwI' pagh 'oSwI' DaqDaq yIlan. ta'a' chenmoHbe'pu'chugh taghmoHwI', yIchenmoH.

<a name="rk-installation--direct-server-connections"></a>

### turwI' rar QujwI' De'wI'. 'oSwI' lo'be'

1. taghmoHwI'lIjvaD Qapbogh QujwI' choHwI' yIjom.
2. turwI'Daq Quj choHwI' rap yIjom. Spigot/Paper lo'laHbogh turwI'Daq Spigot/Paper nIqHomHom yIjomlaH.
3. turwI'Daq pawlaHmeH UDP De', [SIr'o' Hung pat He wIvwI' je mIwmey](#rk-firewall-and-router-configuration) tIpab.
4. QujwI' De'wI'Daq Quj, turwI' je tItaghqa'.
5. «turwI' chel» yIwIv. turwI' ngu'meH De' yIghItlh, `raknet;play.example.com`, `raknet;play.example.com:25565` ghap rur.

`raknet;` nungbe'chugh turwI' ngu'meH De', TCP lo'.

QujwI' De'wI'Daq neH nIqHom Dajomchugh, Hopbogh turwI'vaD RakNet Danobbe'. RakNet He chernIS turwI' loHwI'. motlh latlh turwI' muvbogh QujwI'vaD 'utbe' De'wI'Daj He wIvwI'Daq Hurvo' ngeHqa'meH chut.

<a name="rk-installation--velocity-and-bungeecord"></a>

### Velocity BungeeCord je

nelchuqbogh 'oSwI' nIqHomHom QujwI' De'wI' choHwI' je tIjom. 'IjmeH He, 'em turwI'vaD ngeHqa'meH mIw, naw'meH chut, QujwI'pu'vaD Daq je Del [Velocity BungeeCord je](#rk-velocity-and-bungeecord).

<a name="rk-installation--a-separate-udp-listener-port"></a>

### pImbogh UDP 'IjmeH He mI'

'oSwI' lo'be'bogh Minecraft turwI'vaD bIngDaq Java DuH qar yIwIv. 'oSwI' DaloHchugh, [Velocity BungeeCord je 'IjmeH DuHmey](#rk-velocity-and-bungeecord) tIlaD.

| pat | Java DuH | chaw'lu'bogh He mI'mey |
| --- | --- | --- |
| Fabric, Forge, NeoForge ghap turwI' | `-Draknetify.fabric.portOverride=25570` | `1` mung. `65534` 'aqroS |
| Spigot pagh Paper turwI' | `-Draknetify.spigot.portOverride=25570` | `1` mung. `65535` 'aqroS |

'IjmeH ngoq rap lo' Forge NeoForge je. vaj DuHchaj pong ngaS je `fabric`. `25570` yIteq. UDP He mI' DawIvbogh yIghItlh.

Spigot / Paper ≥ [0.1.0-beta.1.431](https://github.com/pjscruggs/raknetify2/releases/tag/v0.1.0-beta.1.431)

Java taghmeH ra'meH mu'tlheghDaq `-jar` nungnIS DuH. turwI' loHwI' JVM DuH DaqDaq Dachel je. turwI' yItaghqa'. UDP Dapochbogh He mI'Daq paw 'e' yIchaw'. Hur He mI' 'oHchugh je `25570`'e', `raknet;play.example.com:25570` yIlo'. mI' choHchugh He wIvwI', QujwI' De'wI'Daq Hur mI' yIghItlh. choHbe' TCP He mI'.

Spigot/PaperDaq UDPvaD Minecraft TCP 'IjwI' De'wI' Daq rap lo'lu'. He mI' waS wIvlu'chugh pagh UDP He lo'taHchugh latlh, taghlaHbe' RakNet. UDP Daq mI' je Da'olmeH, taghmeH ta yIlaD. TCP He mI' Dalo'qa'meH, DuH yIteq 'ej yItaghqa'.

latlh Hur UDP He mI' poSmoHlaH je He wIvwI' pagh UDP 'oSwI'. 'IjmeH He tu'lu'boghDaq De' ngeHqa'laH. turwI' Java DuHmey choHnISbe'lu'.

<a name="rk-installation--development-builds"></a>

### chenchoHtaHbogh Seghmey

[GitHub Actions](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml)Daq Qappu'bogh `main` Qu' yIpoSmoH 'ej `Artifacts` vey yIlI'. Qu' chenmoHbogh tamey DalI'meH GitHub mab DapoQ. DungDaq jommeH tetlh yIlaD 'ej veyDaq JAR qar yIwIv.

<a name="rk-velocity-and-bungeecord"></a>

## Velocity BungeeCord je

QujwI'pu', Minecraft 'em turwI'mey je jojDaq Qap Velocity BungeeCord je. 'oSwI'Daq Raknetify2 yIjom. RakNet lo'choHbogh Hoch QujwI' De'wI'Daq je yIjom.

```text
Raknetify2 QujwI' De'wI' --UDP--> Velocity pagh BungeeCord --TCP--> 'em turwI'
```

HevamvaD Raknetify2 poQbe' 'em turwI'mey. Quj choHwI'mey, nIqHomHommey, ngeHqa'meH mIwmey poQbogh SIr'o'lIj je poQtaH. Minecraft Seghmey mughbe' Raknetify2 'ej mab 'olmeH mIw choHbe'.

<a name="rk-velocity-and-bungeecord--install-the-proxy-plugin"></a>

### 'oSwI' nIqHomHom jom

1. 'oSwI' veghchugh TCP 'ej motlhchugh rarwI', Qap 'e' yI'ol. mab 'ollaH 'oSwI' 'ej wa' 'em turwI'vo' latlhDaq jaHlaH QujwI' 'e' yI'ol.
2. 'oSwI' yImevmoH 'ej [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases)vo' nIqHomHom qar yIlI'.
3. 'oSwI' `plugins` ta'a'Daq `raknetify2-velocity-*-all.jar` pagh `raknetify2-bungee-*-all.jar` yIlan. ta'a'vetlhvo' Raknetify pagh Raknetify2 nIqHomHom ngo' yIteq.
4. [jommeH mIw](#rk-installation) yIpab 'ej QujwI' De'wI'vaD Raknetify2 choHwI' qar yIjom.
5. bIngDaq 'IjmeH DuHmey tInuD, 'oSwI' yItaghqa', 'ej taDajDaq RakNet 'IjmeH Qagh yInej.
6. 'oSwI'Daq Hur UDP paw 'e' yIchaw'. 'em turwI' Quj Hemey DavuSmeH [SIr'o' Hung pat He wIvwI' je mIwmey](#rk-firewall-and-router-configuration--velocity-or-bungeecord) tIpab.

QujwI' De'wI'Daq 'oSwI'Daq je nelchuqbogh Raknetify2 Seghmey tIlo'. Segh pIm Dalo'pa', [nelchuqbogh patmey](#rk-compatibility) tInuD.

<a name="rk-velocity-and-bungeecord--velocity"></a>

### Velocity

`velocity.toml`Daq `bind` wIvlu'DI' Velocity Minecraft 'IjmeH Daq, TCP He mI' je wIvlu'. motlh UDPvaD mI' rap lo' Raknetify2. 'em turwI'mey per `[servers]`. pa' 'em turwI'mey TCP Daqmey tIpol. [Velocity DuHmey Delbogh nav](https://docs.papermc.io/velocity/configuration/) yIlaD.

UDPvaD latlh He mI' Dalo'meH Velocity taghmeH ra'wI'Daq `-jar` nungbogh JVM DuHvam yIchel:

```text
-Draknetify.velocity.portOverride=25570
```

`25570` yIteq. mI' DawIvbogh yIghItlh. choH RakNet UDP He mI'. choHbe' Velocity TCP He, 'em turwI' Daqmey je. DuH DachoHta'DI' Velocity yItaghqa'.

VelocityDaq 'em turwI'meyDaq je QujwI' De' ngeHqa'meH DuHmey tIcher. mIw chu' lo'laHchugh 'em nIqHom, yIlo' 'ej ngaQmoHwI'Daj yIpeghmoH. [Velocity QujwI' De' ngeHqa'meH nav](https://docs.papermc.io/velocity/player-information-forwarding/) yIlaD 'ej 'em turwI'lIj mIw yIpab. 'em Hung pat chut tIpol je.

<a name="rk-velocity-and-bungeecord--bungeecord"></a>

### BungeeCord

BungeeCord `config.yml`Daq Hoch `listeners` 'ay'Daq `host` tu'lu'. Minecraft 'IjmeH Daq TCP He mI' je per 'oH. motlh mI' rapDaq UDP 'IjwI' chel Raknetify2. 'em TCP Daqmey ngaS `servers`. [BungeeCord DuHmey Delbogh nav](https://www.spigotmc.org/wiki/bungeecord-configuration-guide/) yIlaD.

UDPvaD latlh He mI' Dalo'meH BungeeCord taghmeH ra'wI'Daq `-jar` nungbogh JVM DuHvam yIchel:

```text
-Draknetify.bungee.portOverride=25570
```

Hoch 'oSwI'vaD Qap DuHvam. Minecraft 'IjwI' law' Dalo'chugh, Hung pat chut Dachelpa', taghmeH taDaq RakNet Daqmey He mI'mey je tI'ol. DuH DachoHta'DI' BungeeCord yItaghqa'.

'oSwI'Daq mab 'olmeH mIw yIpol. Spigot 'em turwI'Daq [BungeeCord IP ngeHqa'meH mIw](https://www.spigotmc.org/wiki/bungeecord-ip-forwarding/) DapabmeH, 'oSwI'Daq `ip_forward: true` yIcher 'ej 'emDaq `settings.bungeecord: true` yIcher. ngeHqa'meH DuH neH Dalo'chugh, 'oSwI' veghbe'bogh vay' 'em turwI' rar 'e' botbe'. [Hung pat mIw](#rk-firewall-and-router-configuration--velocity-or-bungeecord) yIpab 'ej 'em turwI' naw'laHbogh ghotpu' tIvuS.

<a name="rk-velocity-and-bungeecord--choose-the-address-players-use"></a>

### QujwI'pu'vaD Daq wIv

cha' 'oSwI' DuHmeyvaD `1`vo' `65534`vaD Hoch He mI'mey chaw'lu'. mI' waS wIvlu'chugh, lo'be' 'oSwI'. vaj taghmeH taDaq UDP He mI'na' yI'ol. Minecraft 'IjwI' mI' Dalo'qa'meH, DuH yIteq 'ej yItaghqa'.

'oSwI' Hur pong, UDP He mI' je lo' QujwI'pu'. chovnatlh: `raknet;play.example.com:25570`. mI' choHchugh He wIvwI', QujwI' De'wI'Daq Hur UDP He mI' yIghItlh. `raknet;` nungbe'chugh Daq pong, 'oSwI' TCP 'IjwI' lo'taH.

Query, Geyser, latlh UDP chavwI'mey jevaD pImbogh UDP Hemey tIwIv. ngugh pImchugh TCP He mI' neH, UDP He rap poQtaH cha' nIqHom.

<a name="rk-velocity-and-bungeecord--voice-chat-and-additional-udp-forwarding"></a>

### ghogh QumwI' latlh UDP ngeHqa'wI' je

VelocityDaq BungeeCordDaq je, 'oSwI' nIqHomHomDaj, UDP He mI'Daj je lo' Simple Voice Chat. [ghogh QumwI' 'oSwI' chermeH mIw](#rk-simple-voice-chat--other-udp-services-and-proxies) yIpab.

Minecraft 'oSwI' tlhopDaq latlh UDP ghochwI' Dalo'chugh 'ej PROXY v2 bI'reS De' ngeHchugh, [UDP De' ngeHqa'meH mIw, PROXY mIw je](#rk-udp-forwarding-and-proxy-protocol) yIpab 'ej Raknetify2 yIcher. Velocity pagh BungeeCord neH Dajomchugh, DuHvam DapoQbe'.

<a name="rk-velocity-and-bungeecord--check-the-connection"></a>

### rarwI' waH

SIr'o'lIj Hurvo' Raknetify2 QujwI' De'wI' yIwaH.  'oSwI' yIvegh 'ej 'em turwI'mey Dalo'bogh tImuv. turwI'mey DachoHtaHvIS, lugh QujwI' per, naw'meH chaw'mey je 'e' yI'ol.

- 'oSwI' veghbogh TCP Qapchugh 'ach tlhoy loSta'DI' baqchugh RakNet, 'oSwI' UDP 'IjwI', Hur He mI', IPv4 He, IPv6 He, Hung pat chutmey je tInuD.
- 'em turwI' rartaHvIS 'oSwI', lujchugh cha' mIw, 'em turwI' TCP Daq, naw'meH chut, QujwI' De' ngeHqa'meH DuHmey je tInuD.
- UDP He mI' lo'taH latlh 'e' maqchugh 'oSwI', mI' lo'bogh Query, Geyser, ghogh 'oSwI', latlh Qu' ghap yInej.

bIja'DI', wa' rarwI' nIDbogh 'oSwI' ta 'em turwI' ta je tIlab. Seghmey DapermeH [Qagh SammeH mIw](#rk-troubleshooting--report-a-bug) yIlaD.

<a name="rk-firewall-and-router-configuration"></a>

## SIr'o' Hung pat He wIvwI' je

turwI' loHwI'vaD navvam. RakNet luHevbogh turwI' 'oSwI' ghapDaq QapnIS UDP He. motlh Minecraft TCP 'IjwI' mI' rap lo' Raknetify2.

QujwI'pu' turwI' je rarbogh Sum SIr'o' Dalo'chugh, turwI' Sum Daq yIlo' 'ej De'wI'Daj Hung patDaq UDP yIchaw'. He wIvwI'lIj IPv4 NAT veghnISchugh 'Internet De', He ngeHqa'meH chut DapoQ.

<a name="rk-firewall-and-router-configuration--choose-the-destination-and-port"></a>

### Daq He mI' je wIv

<a name="rk-firewall-and-router-configuration--direct-server"></a>

#### turwI' neH

Hurvo' UDP De' yIngeH. Raknetify2 Minecraft turwI' je lo'bogh De'wI'Daq pawnIS. turwI' RakNet UDP 'IjmeH He mI' yIwIv. De'wI' Hung patDaq Hevetlh yIchaw'. Minecraft rarwI' motlhvaD TCP He yIpol.

chovnatlh: UDP `25570`Daq 'Ijchugh Raknetify2, Hur UDP Hevo' turwI' Sum DaqDaq He `25570`Daq yIngeHqa'. turwI' TCP He mI' 'oHtaHlaH `25565`'e'. latlh UDP He DawIvmeH [turwI' 'IjwI' DuHmey](#rk-installation--a-separate-udp-listener-port) tIlaD.

<a name="rk-firewall-and-router-configuration--velocity-or-bungeecord"></a>

#### Velocity pagh BungeeCord

Raknetify2 'oSwI' nIqHomHom lo'bogh Velocity BungeeCord ghap De'wI'Daq Hur UDP De' yIngeH. 'oSwI' RakNet UDP 'IjmeH HeDaq yIngeHqa'. Minecraft TCP rarwI' motlhvaD 'oSwI' Hur TCP He yIpol.

'em Minecraft turwI'mey rar 'oSwI'. TCP lo'. 'oSwI'Daq Raknetify2 Dajomchugh, QujwI'pu'vaD 'em turwI'mey Quj UDP Hemey DapoSmoHnISbe'.

| rarwI' | chaw'lu'bogh naw'meH mIw |
| --- | --- |
| 'oSwI'Daq leng QujwI'pu' | Hurvo' RakNet 'IjwI'Daq leng UDP De'. poStaH je Hur TCP He |
| 'em turwI'meyDaq leng 'oSwI' | 'em Minecraft TCP Hemey: wIvlu'bogh 'oSwI' De'wI'mey neH pawlaH |
| 'oSwI' veghbe'taHvIS 'em turwI' Quj HeDaq leng QujwI'pu' | yIbottaH, IPv6 lo'chugh je |

wa' De'wI' Davu'bogh Dalo'chugh 'ej De'wI'vamDaq 'oSwI' 'em turwI'mey je Qapchugh, 'em turwI'meyvaD De'wI' DaqDaj'e' wIvlu'laH (loopback). DaqvetlhvaD 'oSwI' yIcher. pImchugh De'wI'mey, SIr'o' Hung pat pagh SIr'o' le' yIlo': 'oSwI' De'wI'mey neH naw'laH 'em TCP Hemey. ngaSwI'Daq Qapbogh pat, latlh tu'lu'bogh De'wI' jevaD SIr'o' rurmoHmeH chut rap tIcher. [Velocity 'em turwI' QanmeH nav](https://docs.papermc.io/velocity/security/), [BungeeCord Hung pat nav](https://www.spigotmc.org/wiki/firewall-guide/) je tIlaD.

QujwI' De' ngeHqa'meH mIw Hung pat chutmey je tIlo' nItebHa'. 'em turwI' rarDI' vay', 'oSwI' veghbe'laHchugh, mab 'olmeH mIw junlaH. nIqHomHom DajommoHmeH, ngeHqa'meH DuH DachermeH, UDP He DachoHmeH je [Velocity BungeeCord je](#rk-velocity-and-bungeecord) yIlaD.

<a name="rk-firewall-and-router-configuration--public-and-local-port-numbers"></a>

#### Hur He mI', qoDDaq 'IjmeH He mI' je

mI' choHchugh He wIvwI', pImlaH Hur He mI' 'IjmeH He mI' je:

| DuH | lo'nISbogh He mI' |
| --- | --- |
| QujwI' De'wI'Daq turwI' ngu'meH De' | Hur UDP He mI' |
| He wIvwI' ngeHqa'meH chut: Hur He mI' | Hur UDP He mI' |
| He wIvwI' ngeHqa'meH chut: qoD He mI' | RakNet 'IjwI' UDP He mI' |
| De'wI' Hung pat: Sum He mI' | RakNet 'IjwI' UDP He mI' |

<a name="rk-firewall-and-router-configuration--ipv4-port-forwarding"></a>

### IPv4 Hevo' ngeHqa'

IPv4 He wIvwI' 'emDaq turwI' Dalo'chugh:

1. RakNet Hevbogh De'wI' Sum IPv4 Daq yISam. reH Daq rap lo'meH De'wI', DHCPvaD Daqvetlh yIpol pagh Daq choHbe'bogh yIwIv. vaj De'wI' rapDaq ngeHqa'taH chut.
2. QujwI'pu'vaD Hur UDP He mI' yIwIv. mI'vamvaD ngeHqa'meH chut yIchel.
3. chutvaD De'wI' Sum Daq, RakNet 'IjwI' UDP He mI' je tIwIv.
4. De'wI' Hung patDaq 'IjmeH He 'el UDP De' 'e' yIchaw'.

chovnatlh: UDP `25565`Daq 'Ijchugh turwI', chutDaq Hur He `25565`, ghoch Daq `192.168.1.100`, ghoch He `25565` je tIwIvlaH. chovnatlh Daq yIteq 'ej turwI'lIj Sum Daqna' yIghItlh.

Minecraft TCP rarwI' motlhvaD TCP chut yIpol. UDP De' ngeHqa'be' TCP chut neH.

<a name="rk-firewall-and-router-configuration--when-forwarding-still-fails"></a>

#### ngeHqa'meH mIw lujtaH

He wIvwI'lIjDaq pawpa' De', NAT lo' latlh He wIvwI' pagh 'Internet nobwI' 'e' yI'ol. cha' He wIvwI' DaloHchugh cha'logh ngeHqa'nIS. QujwI'pu' law'vaD wa' NAT lo'chugh 'Internet nobwI' (CGNAT), Hur IPv4 Daq DanoblaH'a' yIghel. SetqIn Hurvo' UDP De' HevlaHbogh turwI' ghom SIr'o' 'och ghap yIlo'. 'Internet nobwI' NAT choHlaHbe' He wIvwI'lIj chut. Hur WAN Daq poQbogh mIw Del [TP-Link He ngeHqa'meH nav](https://www.tp-link.com/us/support/faq/1379/).

<a name="rk-firewall-and-router-configuration--ipv6-firewall-rules"></a>

### IPv6 Hung pat chutmey

wIvlu'bogh UDP He yIchaw', He wIvwI' IPv6 Hung patDaq, De'wI' Hung patDaq je. RakNet Hevbogh De'wI' IPv6 Daq yIghoSmoH.

pongvaD IPv6 Daq noblu'bogh yInuD: De'wI'vetlh per'a'? IPv6 DaqDaj choHlu'chugh, DNS ta, Daqvetlh lo'bogh Hoch Hung pat chutmey je tIchoH.

wa' pongvaD IPv4 Daq IPv6 Daq je noblu'chugh, Hoch DaqDaq QapnIS He. rarqa'laHchugh wa' QujwI' 'ej rarqa'laHbe'chugh latlh, cha' chut ghom tInuD.

IPv4 ngeHqa'wI' mI' choHchugh, QujwI'pu' mI' lo'DI' IPv6 'IjwI' luSIchlaH 'e' yI'ol. IPv6 He cherbe' IPv4 He mI' choHwI'.

<a name="rk-firewall-and-router-configuration--hosting-providers-and-tunnels"></a>

### turwI' nobwI'pu', SIr'o' 'ochmey je

QujwI'pu'vaD Hur Daq Danob. DaqvetlhDaq UDP chaw'nIS turwI' nobwI' pagh SIr'o' 'och. turwI' Hung pat, He mI'mey nobbogh nobwI', SIr'o' Hung pat chutmey je tInuD.

latlh UDP 'oSwI' lo'lu'chugh 'ej QujwI' Daq ngeHqa'meH PROXY v2 lo'chugh, [UDP De' ngeHqa'meH mIw, PROXY mIw je](#rk-udp-forwarding-and-proxy-protocol) yIpab. UDP HeDaq pawlaHbogh nIqHommey tIvuS: 'oSwI' Davoqbogh neH yIchaw'.

<a name="rk-firewall-and-router-configuration--check-the-connection"></a>

### rarwI' waH

turwI' Sum SIr'o' Hurvo' Raknetify2 QujwI' nIqHom chu' yIlo'. `raknet;play.example.com:25565` rur Daq pong. naDev Hur UDP He mI' yIlo'.

He DawaHmeH RakNet rarwI'na' yIlo'. janglu'be'chugh, UDP nejwI' Sovchu'be'laH. Sovbe'bogh waHmeH QIn chaghlaH Qapbogh nIqHom'e'. mIwvam Del [Nmap UDP nejmeH nav](https://nmap.org/book/scan-methods-udp-scan.html).

Qapchugh TCP, TCP He neH Da'ol. tlhoy loSta'DI' baqchugh RakNet, [Qagh SammeH nav](#rk-troubleshooting) yIpab: 'IjwI', ngeHqa'lu'bogh ghoch, UDP He mI', Hung pat chutmey je tInuD.

<a name="rk-compatibility"></a>

## nelchuqbogh patmey

DalI'bogh Segh neH yInuD. chenmoHwI'pu' ngoqDaq tu'lu'bogh DuH chu' HutlhlaH Segh noblu'pu'bogh.

<a name="rk-compatibility--minecraft-and-java-versions"></a>

### Minecraft Segh Java Segh je

Fabric Dalo'chugh `compatibility.json` yIlI'. JAR noblu'bogh Seghvo' yISuq. `gameVersions`Daq Minecraft SeghlIj yInej. ghIq `runtimes`Daq 'ay' qar yInej 'ej `depends`Daq poQbogh Dochmey tInuD. laDlu'meH neH JSON ta. `mods` ta'a'Daq Dalan 'utbe'.

Forge, NeoForge, Spigot/Paper ghap Dalo'chugh, taDaq, lI'meH navDaq je Seghmey poQlu'bogh tInuD. wa' taghmoHwI'Daq Qapchugh, latlhDaq Qap 'e' tobbe'.

Java Segh Dalo'nISbogh 'ej Raknetify2 maqbogh Segh'e' 'oH rav'e'. Segh chu'qu' poQlaH Minecraft pagh taghmoHwI'. Hoch wej DochvaD Qapbogh Java Segh yIwIv.

<a name="rk-compatibility--client-and-server-versions"></a>

### QujwI' De'wI' Segh turwI' Segh je

DuHchugh, QujwI' De'wI'Daq, rarwI' Hevbogh turwI'Daq pagh 'oSwI'Daq je Raknetify2 Segh rap yIlo'. Segh pIm Dalo'pa' Segh De' yIlaD. RakNet De' meSlu'DI', cha' DopDaq De' meSmeH, De' teH 'olmeH je mIw lo'nISlu'. mIwvetlh cherlu'pa' chenpu'bogh Raknetify2 Seghmey, Raknetify wa'DIch je lo'lu'chugh, Segh chu'vaD rarwI'vaD mIwvam lo'laHbe'lu'.

Minecraft Quj mIw motlh lo'bogh De' qeng Raknetify2. Minecraft Segh pIm rar 'e' DaneHchugh, Seghmeyvetlh De' mUGHbogh nIqHom DapoQ.

<a name="rk-compatibility--other-mods"></a>

### latlh Quj choHwI'mey

[chenmoHmeH mIw](https://github.com/pjscruggs/raknetify2/blob/main/.github/workflows/build.yml)Daq Polymer, Krypton, PacketFixer, Fast IP Ping je waHlu'. wIvlu'bogh Seghmey ghom je neH waHlu'. wa' ghom DanuDDI', Seghvetlh chenmoHmeH ta yIlaD.

Quj choHwI' vey tInDaq Qagh Daghochchugh, [Qagh SammeH nav](#rk-troubleshooting) yIpab. Hoch choHwI' Segh mI' tIghItlh.

<a name="rk-ordered-mode"></a>

## wa' He, patlh rap

<a name="rk-ordered-mode--ordered-mode"></a>

### wa' He, patlh rap

motlh wa' De' HeDaq veyHom ngabpu'bogh loStaHvIS Raknetify2, veyHomvetlh lupoQbe'bogh latlh HemeyDaq ngeHtaHlaH. wa' He mIwDaq Hoch Minecraft veyHomDaq wa' He neH lo'lu'. ngabchugh veyHom, ngeHqa'lu'pa' loSnIS Hoch veyHom veb. Dopvetlhvo' ngeHlu'bogh Hoch veyHom qellu'. Quj chut pabbe'bogh QujwI'pu' SammeH nIqHom lupoQbogh patlh pol mIwvam. 'ach loStaHvIS, veyHomvetlh poQbe'bogh De' ngeHtaHlaHbe'.

<a name="rk-ordered-mode--enabling-ordered-mode"></a>

### wa' He mIw chu'

1. RakNet rarwI' Hevbogh turwI'Daq pagh 'oSwI'Daq, Hoch RakNet QujwI' De'wI'Daq je wa' He mIw lo'laHbogh Raknetify2 Segh yIjom.
2. turwI' pagh 'oSwI' QapmeH ta'a'Daq `config/raknetify2-compatibility.json` yIchenmoH. `config` ta'a' tu'be'lu'chugh yIchenmoH.
3. mu'tlheghmeyvam tIchel:

   ```json
   {"mode": "ordered"}
   ```

4. turwI' pagh 'oSwI' yItaghqa'.

pe'vIl wIvnISbe' QujwI'. turwI' DuH lo'choH QujwI' De'wI'. DuH ta chenmoHnISbe' QujwI', RakNet turwI' Daq choHnISbe' je.

wa' Dopvo' latlhDaq Hoch Minecraft veyHommey ngeHlu'meH wa' He neH lo'lu'. veyHom Dabogh latlh De' lubuvmeH De', qo' choHmeH De' je ngaS. pawbej 'ej patlh rap lupol.

<a name="rk-ordered-mode--proxy-setups"></a>

### 'oSwI' DuHmey

Velocity pagh BungeeCord veghchugh QujwI'pu', 'oSwI'vetlhDaq wa' He mIw yIcher, 'em turwI'Daq Quj chut pabbe'wI' nejbogh nIqHom lo'lu'chugh je.

'em turwI' choHchugh QujwI', QaptaH chut. wa' He mIw lo'lu'DI', ratlh'a' QujwI' De'wI' 'e' ghelmeH QIn ngeH 'em turwI'. jangbe' 'oSwI', QujwI' De'wI'na'Daq QIn ngeHqa'.

<a name="rk-ordered-mode--checking-the-setting"></a>

### DuH 'ol

wa'DIch RakNet rarwI' lIngDI', ra'wI' jIHDaq ghu'vam maq:

```text
Raknetify2 compatibility: ordered (updated clients required, genuine acknowledgements)
```

mIw luwIvbogh cha' Dop nelchuqDI', taDaq `ordered compatibility negotiated` ghItlhlu' 'ej latlh Dop Daq ngu'lu'.

Quj chut pabbe'wI' nejbogh nIqHom yIchu'taH 'ej patlIj yIwaH.

<a name="rk-ordered-mode--older-clients"></a>

### QujwI' De'wI' ngo'

wa' He mIw lo'laHbe'bogh RakNet QujwI' De'wI' rarlaHbe' mIwvam poQbogh turwI'. QujwI' De'wI'Daq Raknetify2 yIchu'moH. SetqIn turwI' pagh 'oSwI' TCP Daq, He mI' je tIlo'. bI'reSDaq `raknet;` yIghItlhQo'.

<a name="rk-ordered-mode--returning-to-multichannel-mode"></a>

### He law' mIw lo'qa'

taDaq ghItlhvam yIlan:

```json
{"mode": "multichannel"}
```

ghIq turwI' pagh 'oSwI' yItaghqa'. ta Dateqchugh, bItaghqa'DI' He law' mIw lo'qa'lu' je.

<a name="rk-ordered-mode--configuration-problems"></a>

### DuH ta Qaghmey

wa' DuH neH ngaSnIS ta. `mode` 'oH pongDaj'e'. `"ordered"` pagh `"multichannel"` 'oH De'Daj'e'. potlh Degh tIn Degh mach je pIm.

DuH ta waSchugh pagh laDlaHbe'chugh nIqHom, RakNet rarwI' lajbe'. ta yItI' 'ej nIqHom yItaghqa'.

ra'wI' jIHDaq `multichannel` tu'lu'taHchugh, ta Daq yI'ol: RakNet rarwI' Hevbogh turwI' pagh 'oSwI' QapmeH ta'a'Daq lanlu''a'? ghIq nIqHomvetlh yItaghqa'.

<a name="rk-automatic-transfers"></a>

## QujwI'pu' Qay'eghmoHmeH

wIvlu'bogh turwI'Daq QujwI' De'wI' QayDI' Fabric, Forge, NeoForge turwI', RakNet lo'laHbogh QujwI'vaD RakNet wIvlaH. [Java Edition 1.20.5](https://feedback.minecraft.net/hc/en-us/articles/26136167989005-Minecraft-Java-Edition-1-20-5-Armored-Paws) taghpu'bogh Minecraft QaymeH mIw lo'. cha' DopDaq Minecraft Segh taghmoHwI' je lulo'laHbogh Raknetify2 Segh Dalo' 'e' yI'ol.

Qaybogh turwI'Daq, QujwI' De'wI'Daq je Raknetify2 yIjom. 'IjmeH RakNet He nelbogh poSmoHnIS ghoch 'ej Qaybogh Minecraft QujwI'pu' lajnIS.

DungDaq wej taghmoHwI'vo' Qaylu'chugh Qap DuHvam. QaymeH tavam laDbe' Spigot/Paper, Velocity, BungeeCord nIqHomHommey.

<a name="rk-automatic-transfers--configure-the-sending-server"></a>

### Qaybogh turwI' cher

Qaybogh turwI' ta'a'Daq `config/raknetify2-transfers.json` yIchenmoH:

```json
{
  "destinations": [
    {
      "host": "play.example.com",
      "tcpPort": 25565,
      "udpPort": 25570
    }
  ]
}
```

chovnatlh pong He mI'mey je tIteq. ghoch De'na' yIghItlh 'ej Qaybogh turwI' yItaghqa'. tetlh rapDaq latlh ghoch tIchel.

| De' 'ay' | qech |
| --- | --- |
| `host` | ghoch De'wI' pong pagh IP Daq. ngeHmeH mIw moHaq He mI' je ghajbe'. |
| `tcpPort` | QaymeH QIn wa'DIchDaq ghoch He mI' |
| `udpPort` | Qaylu'pu'bogh QujwI' De'wI' rarbogh Hur RakNet He mI' |

raplaH TCP UDP je He mI'mey. UDP He mI' choHchugh He wIvwI', tavamDaq Hur mI' yIlo'. JSON mI'mey tIghItlh.

QaymeH QInDaq ghoch pong motlh TCP He mI' je tIlo'. QaymeH mIw lo'laH 'e' maq'a' QujwI' De'wI'? 'e' nuD Raknetify2. lo'laHchugh QujwI' De'wI' 'ej tetlhDaq ghoch tu'lu'chugh, wIvlu'bogh UDP He mI' lo'. latlh QujwI' De'wI'vaD, tetlhDaq tu'be'lu'bogh ghochvaD je Daq wa'DIch lo'taH.

QaymeH QInDaq pong, TCP He mI' je nuDlu'. pongDaq Degh tIn Degh mach je pIm buSbe'lu'. pong bertlhamDaq DNS DoD, Daq rap perbogh IPv6 ghItlh pIm je buSbe'lu'. DNS lo'be'lu'. wa' Daq perbogh cha' pong tu'lu'chugh, cha'logh tetlhDaq pong ghItlhnISlu'. Hoch pong pIm 'oSbogh wa' Degh chaw'be'lu'.

<a name="rk-automatic-transfers--destination-setup"></a>

### ghoch cher

Minecraft `server.properties` lo'chugh ghoch, `accepts-transfers=true` yIcher 'ej yItaghqa'. ghoch 'oSwI'vaD latlh QaymeH DuH tu'lu'laH. motlh Qaylu'bogh QujwI' lajbe' Minecraft. motlh rarwI' lo'laHchugh je QujwI', Qapbe'laH QaymeH mIw.

ghoch RakNet 'IjwI', Hur UDP ngeHqa'meH He, De'wI' Hung pat je cherta'nISlu'. QujwI' De'wI'vaD Daq ngeHlu'bogh neH wIv Qaybogh turwI' DuH ta.

wa' pongvaD IPv4 Daq IPv6 Daq je noblu'chugh, cha' Hemey tIwaH. QaymeH mIw DanuDpa', RakNet lo'taHvIS QujwI' De'wI' ghoch rar 'e' yInID. QayQo'.

ghochDaq mab 'olmeH chut naw'meH chut je tIpol. QujwI'vaD chaw' nobbe' DuHvam 'ej turwI' 'olmeH mIw qa'be'.

<a name="rk-automatic-transfers--configuration-errors-and-disabling"></a>

### DuH ta Qaghmey, chu'Ha'meH mIw je

De' 'ay' Hutlhchugh, Sovbe'bogh 'ay' pong ngaSchugh, He mI' waS ngaSchugh, pagh cha'logh ghoch rap ghajchugh ta, taghtaHvIS nIqHom Qagh ja'. turwI' ta yIlaD, JSON yItI', 'ej yItaghqa'.

mIw wIv'eghmoHbogh Dachu'Ha'meH, DuH ta yIteq pagh `{"destinations": []}` yIlo'. ghIq Qaybogh turwI' yItaghqa'. QaymeH QInmeyDajDaq Daq wa'DIch lo'taH.

<a name="rk-udp-forwarding-and-proxy-protocol"></a>

## UDP De' ngeHqa'meH mIw, PROXY mIw je

RakNet De' ngeHqa'laH UDP 'oSwI'. PROXY v2 lo'chugh, QujwI' De'wI' Daq wa'DIch pol. 'IjwI'lIjvaD bI'reS De'vetlh ngeHchugh tlhop UDP 'oSwI', DuHvam yIchu'. He wIvwI' motlh ngeHqa'meH mIwvaD 'utbe'.

ngeHqa'lu'bogh UDP De' Hevbogh turwI'Daq pagh Minecraft 'oSwI'Daq `config/raknetify2-proxy-protocol.json` yIchenmoH:

```json
{
  "trustedProxies": ["192.0.2.10"]
}
```

chovnatlh yIteq. UDP 'oSwI' mung IP Daqna' pagh DaloHbogh CIDR Daq ghom yIghItlh. HeDaq NAT tu'lu'chugh, NAT veghpu'DI' De', 'IjwI' leghbogh Daq rap Dalo'nIS. IPv4 IPv6 Daqmey je laj. DNS pong lajbe'. Hevbogh turwI' pagh 'oSwI' yItaghqa'.

UDP De' ngeHtaHvIS, PROXY v2 bI'reS De' chelmeH ngeHqa'bogh 'oSwI' yIcher. tetlhDaq tu'lu'bogh mungvo' neH ngeHqa'lu'bogh QujwI' Daq laj Raknetify2. DuHvam chu'lu'taHvIS, bI'reS De'vetlh Hutlhbogh RakNet rarwI' lajbe'. choHbe' TCP 'IjwI' DuHmey.

<a name="rk-udp-forwarding-and-proxy-protocol--trust-and-access"></a>

### voqmeH, naw'meH je

QujwI' Daq DelmeH tetlhDaq tu'lu'bogh Hoch 'oSwI' voqlu'. 'em turwI' Hung patDaq UDP He naw'laHbogh De'wI'mey tIvuS. wIvlu'bogh 'oSwI' neH yIchaw'. DuHchugh, Daq ghom Davoqbogh yImachmoH.

`trustedProxies` neH ghajnIS ta. wa' Daq pagh Daq law' ngaSnIS. chImchugh tetlh Qagh. waSchugh ta, taghlaHbe' RakNet 'IjwI'.

'oSwI' Hutlhbogh UDP rarwI' Dalo'qa'meH, ta yIteq 'ej 'IjwI' yItaghqa'. ngugh ngeHqa'meH nIqHom, Hung pat chut je tIchoH. He chu' tIlo'moH.

DuH Dacherpu'DI' Qapbe'chugh rarwI', 'em turwI'Daq pawbogh 'oSwI' mung Daqna' yInuD. Daq ghom Davoqbogh yInuD je. PROXY v2 bI'reS De' ngeH'a' UDP 'oSwI' 'e' yI'ol.

Minecraft 'oSwI' DajommeH 'ej 'em turwI' DachermeH, [Velocity BungeeCord je](#rk-velocity-and-bungeecord) yIlaD.

<a name="rk-simple-voice-chat"></a>

## Simple Voice Chat

Fabric, Forge, NeoForge, Spigot, Paper je turwI'meyDaq wa' UDP 'IjwI' lulo'laH Raknetify2 Simple Voice Chat je.

turwI'Daq, ghogh lo' neHbogh Hoch QujwI' De'wI'Daq je Simple Voice Chat yIjom. latlh DuHmey DachermeH [turwI' chermeH navDaj](https://modrepo.de/minecraft/voicechat/wiki/server_setup) yIpab.

Raknetify2 tavaD turwI' ta'a' wa'DIchDaq `config` ta'a' yIlo', Spigot/Paper Dalo'chugh je. patlIjvaD bIngDaq perbogh DaqDaq ratlh Simple Voice Chat taDaj'e'.

<a name="rk-simple-voice-chat--share-the-gameplay-port"></a>

### Quj He mI' rap lo'

1. turwI' ta'a'Daq `config/raknetify2-voicechat.json` yIchenmoH 'ej De'vam yIghItlh:

   ```json
   {"enabled": true}
   ```

2. Simple Voice Chat turwI' DuH taDaq `port=-1` yIcher. Quj choHwI' lo'bogh turwI'Daq `config/voicechat/voicechat-server.properties` 'oH ta'e'. Spigot/PaperDaq `plugins/voicechat/voicechat-server.properties` 'oH.
3. wa' RakNet 'IjwI' neH wIvlaHchugh pat, `bind_address` yIchImmoH. UDP He mI'vetlhDaq 'IjwI' law' ghajchugh turwI',  Dalo'choHbogh 'IjwI' Sum Daq yIghItlh.
4. turwI' yItaghqa' 'ej rarta'bogh wa' QujwI'vaD `/voicechat test <PLAYERNAME>` yIlo'.

pImchugh RakNet 'IjwI' He mI' Minecraft He mI' je, ghogh `port`vaD Sum UDP He mI'na' yIghItlh. `-1` yIlo'Qo'. chovnatlh: Sum UDP `25570`Daq 'Ijchugh RakNet, `port=25570` yIcher.

latlh Hur Daq pagh He mI' poQchugh QujwI' De'wI'mey, `voice_host` yIcher. Hur UDP `25580`vo' Sum UDP `25570`Daq ngeHqa'chugh He wIvwI', `port=25570` `voice_host=play.example.com:25580` je tIlo'. `voice_host`Daq Hur Daq yIghItlh. Sum 'IjwI' wIv `bind_address`.

Simple Voice Chat API lo' Raknetify2 'ej UDP He rap nob. ghogh QumwI' 'ol 'ej De' meS Simple Voice Chat. TCP RakNet ghap lo'taHvIS QujwI', ghogh QumwI' lo'laH.

<a name="rk-simple-voice-chat--other-udp-services-and-proxies"></a>

### latlh UDP nIqHommey 'oSwI'mey je

Query Geyser jevaD UDP He mI' pIm tIwIv. wa' He lulo'meH mIwvam lo'laH Simple Voice Chat neH.

VelocityDaq BungeeCordDaq ghap ghogh 'oSwI' He lunelmoHbe' nIqHommey. [Simple Voice Chat 'oSwI' chermeH nav](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup) yIpab 'ej ghogh 'oSwI'vaD UDP He mI'Daj yInob. ghogh 'oSwI' nIqHomHomna' Dalo'chugh, Hur `voice_host` DachermeH 'oSwI' ghogh DuHmey DachoHnIS. 'em turwI'mey `voice_host` DuHmey buSHa' nIqHomHomvetlh.

UDP SIr'o' 'och motlh Dalo'chugh, `voice_host`Daq Hur De'wI' pong, UDP He mI' je tIghItlh: pa'vo' turwI'vamDaq ngeHqa'lu'nIS.

<a name="rk-simple-voice-chat--disable-sharing-or-resolve-a-socket-conflict"></a>

### wa' He lo'meH mIw chu'Ha' pagh He qay'bejbogh Qagh tI'

tavamDaq `No RakNet listener matches the voice bind address and port` ghItlhlu'chugh, taghpu' RakNet 'e' yI'ol. ghogh He mI' Sum Daq je, RakNet 'IjwI' mI' Daq je tInuD: rap'a'?

`Multiple RakNet listeners match the voice bind address` ja'chugh, `bind_address`Daq wa' Sum Daq nelbogh yIwIv 'ej yItaghqa'.

UDP He noblaH wa' Simple Voice Chat nIqHomHom neH. taghtaHvIS latlh nIqHomHom He nobtaH 'e' maqchugh, wa' He nobwI' yIwIv.

Raknetify2 ghogh rarwI' Dachu'Ha'meH, Raknetify2 ghogh DuH taDaq `{"enabled": false}` yIghItlh pagh ta yIteq. Simple Voice ChatvaD latlh UDP He mI' yInob, Hung pat pagh ngeHqa'meH chut tIchoH, turwI' yItaghqa'.

<a name="rk-troubleshooting"></a>

## Qagh SammeH

<a name="rk-troubleshooting--tcp-works-but-raknet-times-out"></a>

### Qap TCP 'ach tlhoy loSta'DI' baq RakNet

nuDmeH mIw patlh yIpab:

1. taghmoHwI'Daj Minecraft SeghDaj jevaD Raknetify2 Quj choHwI' qar ghaj QujwI' De'wI'.
2. rarwI' lajbogh turwI'Daq pagh 'oSwI'Daq Raknetify2 jomlu'pu' 'ej taghpu'DI' 'IjmeH Qagh tu'be'lu'.
3. Daq pong bI'reSDaq `raknet;` ghItlhlu' 'ej Hur UDP He mI' lo'lu'.
4. He mI'vetlhDaq UDP luchaw' turwI' nobwI', He wIvwI', De'wI' Hung pat je.
5. De'wI' wIvlu'bogh per pong IPv4 DaqDaj IPv6 DaqDaj je 'ej Qap cha' Hemey Hung pat chutmey.

TCP Qapchugh, TCP He neH Da'ol. UDP ngeHqa'meH mIw, IPv6 naw'meH mIw je DawaHmeH [SIr'o' Hung pat He wIvwI' je](#rk-firewall-and-router-configuration) yIlaD. chu'lu'chugh PROXY mIw, 'IjwI' luSIchmeH wIvlu'bogh 'ej voqlu'bogh 'oSwI' luveghnIS QujwI' De'wI'mey.

<a name="rk-troubleshooting--address-already-in-use"></a>

### Daq lo'taH latlh

UDP He mI' lo'bogh latlh nIqHom yInej. Query, Geyser latlh UDP nIqHommey jevaD pImnIS He mI'mey. [He rap lo'meH mIw](#rk-simple-voice-chat) lo'laH Simple Voice Chat.

Sum UDP He mI' DachoHmeH ['oSwI' Hutlhbogh turwI' DuHmey](#rk-installation--a-separate-udp-listener-port) pagh [Velocity BungeeCord je DuHmey](#rk-velocity-and-bungeecord) tIlo'. Spigot/Paper DuHvaD Segh poQbogh yInuD. He wIvwI' Hur He neH DachoHchugh, Sum He rap lupoQtaH cha' nIqHom.

<a name="rk-troubleshooting--joining-works-but-transfers-fail"></a>

### muvlaH QujwI' 'ach QaymeH mIw luj

ghoch `raknet;` Daq yIlo' 'ej ghoch yIrar. QaymeH mIw yIlo'Qo'. lujchugh, ghoch 'IjwI' pagh SIr'o' He yItI' wa'DIch.

Qapchugh rarwI', Qaylu'bogh QujwI'pu' laj'a' ghoch 'e' yI'ol. `server.properties` lo'bogh Minecraft turwI'vaD `accepts-transfers=true` 'ut. Qaylu'be'chugh, muvDI' QujwI' DuHvam waHbe'.

ghIq QaymeH QIn pong TCP He mI' je tInuD. Qaybogh turwI' `config/raknetify2-transfers.json` De' lurur'a'? taghqa'pu'DI' turwI' ta laDpu' 'ej RakNet QaymeH mIw lo'laH QujwI' De'wI' 'e' yI'ol. [QujwI'pu' Qay'eghmoHmeH](#rk-automatic-transfers) yIlaD.

<a name="rk-troubleshooting--encryption-or-protocol-errors"></a>

### meSmeH pagh SIr'o' mIw Qaghmey

cha' DopDaq Raknetify2 Seghmey tInuD. meSmeH mIw choHchugh Segh chu', wa'logh QujwI' De'wI', turwI' pagh 'oSwI' je tIchu'moH. bInuDtaHvIS turwI' mab 'olmeH DuHmey tIpol.

<a name="rk-troubleshooting--mod-specific-failures"></a>

### wa' Quj choHwI' Qagh

Qagh qaSmoHbogh Qu' yIqon. chovnatlh: qengbogh Doch tetlh poSmoH, jo vey Hev, qo' choH, Dol chenmoH. DuHchugh latlh patDaq noHmeH neH nIqHom yIjom 'ej Qu' rap yIwaH: wa'logh TCP, wa'logh RakNet.

Minecraft veyHom motlh patlh lupoQlaH ngoq chu' De' veyHommey. [De' veyHom patlhmoHmeH rarwI'](#rk-mod-integration) lulo'laH Quj choHwI' qonwI'pu' 'ej nIteb lupoQbogh veyHommey lungu'laH.

<a name="rk-troubleshooting--report-a-bug"></a>

### Qagh ja'

[Raknetify2 Qagh tetlhDaq](https://github.com/pjscruggs/raknetify2/issues) Qagh yIja'. De'vam yIchel:

- cha' DopDaq Minecraft, Java, taghmoHwI', Raknetify2 je Segh mI'mey.
- turwI' 'oSwI' je nIqHom Seghmey. UDP De' ngeHqa'bogh Hoch 'oSwI' Segh je.
- jomlu'bogh Hoch latlh Quj choHwI'mey, Seghmeychaj je.
- Qagh qaSqa'moHmeH mIw, qaS 'e' DapIHbogh wanI' je.
- TCPDaq mIw rap Dalo'chugh, Qap'a'?
- wa' nIDmeH wanI'vaD QujwI' De'wI' ta, turwI' ta, 'oSwI' ta je 'ay'mey potlh.

tamey Dalabpa', naw'meH ngoq, pegh mu'mey, latlh pegh De' je tIteq. Qagh SammeH Qagh QInmey, Qagh qaSDI' chu'lu'taHbogh ngoq tetlh je tIpol.

<a name="rk-mod-integration"></a>

## Quj choHwI'mey rar

Quj choHwI'vaD De' veyHomDaj ngeHmeH, Minecraft De' patlh 'utbogh ngu'laH Raknetify2. veyHom Dalo'pa', nIteb Dol, qo' 'ay', qengbogh Doch tetlh, latlh Dotlh ghap chenmoHnISchugh veyHom nungbogh, mIwvam yIlo'.

<a name="rk-mod-integration--ordering-groups"></a>

### patlhmoHmeH ghommey

| ghom | ghom De' |
| --- | --- |
| `ui` | qo' Dotlh poQbe'bogh DuH tetlhmey, QujwI' Qu'mey je |
| `entity` | Dol chenmoHmeH, teqmeH, vIHmoHmeH je |
| `world_interaction` | qengbogh Doch tetlhmey, qo' Dotlh poQbogh latlh Qu'mey je |
| `effects` | wabmey, HapHomHeymey je |
| `chunk` | puH, buq'Ir, wovmoHmeH De' je choHmoHmeH |

Hoch ghom HeDaq pawbej veyHommey 'ej patlh lupol. ghom pIm veyHommeyDaq pImlaH pawmeH patlh. veyHomlIjvaD 'utbogh De' ghom yIwIv.

<a name="rk-mod-integration--optional-fabric-integration"></a>

### Fabric rarwI' lo'laH 'ach 'utbe'

Quj choHwI'lIj `fabric.mod.json`Daq `raknetify:packet_channels` taghmeH Daq yISam 'ej nobwI' yIchel. JDK Seghmey lo' nobwI' 'ej `Consumer<BiConsumer<String, String>>` QapmoH. qonwI' Hev. Quj choHwI' veyHom ngu'wI', patlhmoHmeH ghom je laj qonwI'.

jomlu'pu'bogh per De'lIjDaq 'ay'vam yIchel. chovnatlh Segh pong yIteq 'ej nobwI' SeghlIj pong naQ yIghItlh:

```json
{
  "entrypoints": {
    "raknetify:packet_channels": [
      "com.example.mod.OrderingProvider"
    ]
  }
}
```

`fabric.mod.json` Hoch latlh De' yIpol. taghmeH DaqmeylIj tIpol je. ta 'ay' neH 'oH ngoqvam'e'.

chovnatlh: Dol vIHmoHwI' choHbogh nIqHomvaD `example:entity_path` ngu'wI' `entity` ghomDaq qonlaH. nobwI' ngoq ngaS [PacketOrdering API nav](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java).

Raknetify2 Hutlhchugh pat, taghmeH Daqvam chu'be' Fabric. taghtaHvIS nobwI', ngu'wI'mey ghommey je ngu'nIS. tagh rIntaH latlh Quj choHwI' 'e' pIHnISbe'.

<a name="rk-mod-integration--registration-behavior"></a>

### qonmeH chutmey

Raknetify2 tu'lu'chugh, taghtaHvIS Forge NeoForge Quj choHwI'mey, turwI' 'oSwI' nIqHomHommey je, `PacketOrdering.register(identifier, group)` lulo'laH. `com.ishland.raknetify.api.PacketOrdering` 'oH Segh pong'e'. QujwI'pu' rarwI' Dalajpa' yIqon. Raknetify2 Hutlhchugh pat 'ej 'utbe'chugh rarwI', Raknetify2 Seghmey laDbe'nIS rarwI' ngoqlIj.

rarwI' chu'vaD Qap ghItlhlu'bogh chutmey. taghtaHvIS chutmey Hevpu'bogh lulo'taH rarwI' ngo'. chut rap qonqa'lu' net chaw'. ngu'wI' rapvaD pImchugh ghommey, lajbe'lu'.

ngoq chu' veyHom ngu'wI'meyvaD pong ghom le' lugh wIvnISlu'. MinecraftvaD neH `minecraft` pong ghom. wa' DopDaq 128 chut 'oH 'aqroS'e'. Hoch pa' tu'lu'taHbogh chutmey, latlh Quj choHwI'mey chutmey je toglu'. API pong ghom mIw pabnIS ngu'wI'. 255 ASCII Degh 'oH 'aqroS'e'.

rarwI' chenmoHtaHvIS chu'bogh cha' RakNet Dop, chutmeychaj lunobchuq. veyHomvaD chut ghajbe'chugh turwI' pagh 'oSwI', latlh Dop chut lo'laH. chut ghajchugh, chutDaj'e' lo'. latlh Dop chut Qap rarwI'vetlhDaq neH.

<a name="rk-udp-proxies"></a>

## UDP 'oSwI'mey

UDP ngeHqa'wI'mey, ngeHqa'lu'bogh QujwI' Daqmey je DaSovmeH, [UDP De' ngeHqa'meH mIw, PROXY mIw je](#rk-udp-forwarding-and-proxy-protocol) yIlaD.

Minecraft 'oSwI' DachermeH, [Velocity BungeeCord je](#rk-velocity-and-bungeecord) yIlaD.

[English (US)](https://github.com/pjscruggs/raknetify2/wiki/Home)
