# Raknetify2 · la .lojban. (la jbogu&#x27;e)

[bangu](https://github.com/pjscruggs/raknetify2/wiki/Languages)

- [lo krasi papri](#rk-home)
- [lo nu ci'erse'a](#rk-installation)
- [la'oi Velocity e la'oi BungeeCord](#rk-velocity-and-bungeecord)
- [lo bandu samtci e lo ke pluta cuxna minji](#rk-firewall-and-router-configuration)
- [lo nu sarxe](#rk-compatibility)
- [lo se porsi pa pluta tadji](#rk-ordered-mode)
- [lo zmiku ke kelci benji](#rk-automatic-transfers)
- [lo UDP refmri e lo PROXY tadji](#rk-udp-forwarding-and-proxy-protocol)
- [Simple Voice Chat](#rk-simple-voice-chat)
- [lo nu cfikalte](#rk-troubleshooting)
- [lo nu jorne lo nunkei jmina](#rk-mod-integration)
- [lo UDP midju](#rk-udp-proxies)

## sormei kelci

.i la .raknet. cu jorne lo se servero lo servero be la .mainkraft. lo skami tcana ciste

[kibycpa · GitHub](https://github.com/pjscruggs/raknetify2/releases)

| Minecraft | Raknetify2 | se servero / servero |
| --- | --- | --- |
| Fabric | `mods/raknetify2-fabric-*.jar` | se servero / servero |
| Forge | `mods/raknetify2-forge-*.jar` | se servero / servero |
| NeoForge | `mods/raknetify2-neoforge-*.jar` | se servero / servero |
| Spigot / Paper | `plugins/raknetify2-spigot-*.jar` | servero |
| Velocity | `plugins/raknetify2-velocity-*.jar` | Velocity |
| BungeeCord | `plugins/raknetify2-bungee-*.jar` | BungeeCord |

### samci&#x27;ejudri jmina

1. **sormei kelci**
2. **samci&#x27;ejudri jmina**
3. **.i samci&#x27;ejudri li**

   | | .i samci&#x27;ejudri li |
   | --- | --- |
   | RakNet · UDP | `raknet;play.example.com:25565` |
   | TCP | `play.example.com:25565` |

4. **mulno**
5. **jongau**

### F3 · Raknetify2

| | F3 |
| --- | --- |
| RakNet · UDP | selpli · MTU 1400 |
| TCP | na selpli |

### Velocity / BungeeCord

1. se servero · Raknetify2 → UDP → Velocity / BungeeCord · Raknetify2
2. Velocity / BungeeCord → TCP → servero

| | Port Number · UDP | Java |
| --- | --- | --- |
| Fabric / Forge / NeoForge | 1–65534 | `-Draknetify.fabric.portOverride=25570` |
| Spigot / Paper ≥ 0.1.0-beta.1.431 | 1–65535 | `-Draknetify.spigot.portOverride=25570` |
| Velocity | 1–65534 | `-Draknetify.velocity.portOverride=25570` |
| BungeeCord | 1–65534 | `-Draknetify.bungee.portOverride=25570` |

### .i temci fliba

| .i samci&#x27;ejudri li | UDP |
| --- | --- |
| `raknet;play.example.com:25580` | `play.example.com:25580` → NAT → `192.0.2.10:25570` |
| servero · `192.0.2.10` | `25570/udp` |

### `config/raknetify2-compatibility.json`

servero / Velocity / BungeeCord

| | JSON |
| --- | --- |
| ① ② ③ | `{"mode":"ordered"}` |
| ① ∥ ② ∥ ③ | `{"mode":"multichannel"}` |

### Simple Voice Chat

| servero | Raknetify2 · UDP 25565 | Simple Voice Chat |
| --- | --- | --- |
| Fabric / Forge / NeoForge | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `config/voicechat/voicechat-server.properties` · `port=-1` |
| Spigot / Paper | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `plugins/voicechat/voicechat-server.properties` · `port=-1` |

[Simple Voice Chat · Velocity / BungeeCord](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup)

### PROXY protocol v2 · UDP

| .i samci&#x27;ejudri li | `trustedProxies` | RakNet |
| --- | --- | --- |
| `192.0.2.10` · PROXY v2 / UDP | `["192.0.2.10"]` | ✓ |
| `192.0.2.11` · PROXY v2 / UDP | `["192.0.2.10"]` | ✗ |
| se servero → RakNet / UDP | `["192.0.2.10"]` | ✗ |

`config/raknetify2-proxy-protocol.json`

```json
{"trustedProxies":["192.0.2.10"]}
```

### Minecraft ≥ 1.20.5 · `/transfer`

1. servero A · Fabric / Forge / NeoForge · `config/raknetify2-transfers.json`

   ```json
   {"destinations":[{"host":"play.example.com","tcpPort":25565,"udpPort":25570}]}
   ```

2. servero B · `play.example.com` · `server.properties` → `accepts-transfers=true`
3. servero A · `/transfer play.example.com 25565 Alex` → se servero (Alex) → RakNet · `play.example.com:25570`

### `PacketOrdering`

| | Minecraft |
| --- | --- |
| `ui` | loi te cuxna |
| `entity` | bogypre |
| `world_interaction` | sorcu |
| `effects` | .i pilno |
| `chunk` | bliku |

[PacketOrdering.java](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java)

### ca to&#x27;ebo tugni favytcini .a&#x27;e

- Fabric · [`compatibility.json`](https://github.com/pjscruggs/raknetify2/releases) · `gameVersions` / `runtimes` / `depends`
- Forge / NeoForge / Spigot / Paper · [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases)

[ternoi lo srera](https://github.com/pjscruggs/raknetify2/issues)

<a name="rk-home"></a>

## lo krasi papri

<a name="rk-home--raknetify2"></a>

### Raknetify2

la'oi Raknetify2 cu pilno la'oi RakNet fi lo nu so'i prenu cu kelci la'oi Minecraft kei sepi'o la'oi UDP .i le datni bakfu cu se benji fo so'i pluta .i ro pluta cu ralte lo porsi be le ri bakfu .i va'o lo nu lo bakfu cu canci kei lo na'e sarcu bakfu cu kakne lo ka ranji lo nu klama fo lo drata pluta .i ja'e bo lo se kelci cu kakne lo ka sutra spuda ca lo nu refmri lo canci datni gi'a benji lo tumla pagbu

la'oi Raknetify2 cu se krasi [la'oi Raknetify](https://github.com/RelativityMC/raknetify) noi la'oi ishland pu finti .i lo drata prenu cu se zukte lo ka cikre le cnino .i ri jmina lo ka sarxe lo cnino versiio be la'oi Minecraft kei gi'e cikre lo benji samtci .e lo ke skami ciste jorne .e lo sarxe cipra

<a name="rk-home--get-started"></a>

### lo cfari

1. [ko lanli lo nu la'oi Minecraft e lo nunkei jmina cu sarxe](#rk-compatibility)
2. [ko cuxna lo se kibycpa gi'e ci'erse'a ri](#rk-installation)
3. ko samjongau fo lo judri poi mupli fa `raknet;play.example.com`

<a name="rk-home--server-guides"></a>

### lo ve ctuca be lo servero jitro

- [la'oi Velocity e la'oi BungeeCord](#rk-velocity-and-bungeecord)
- [lo bandu samtci e lo ke pluta cuxna minji](#rk-firewall-and-router-configuration)
- [lo zmiku ke kelci benji](#rk-automatic-transfers)
- [lo ke UDP refmri e lo PROXY tadji](#rk-udp-forwarding-and-proxy-protocol)
- [lo nu la'o gy. Simple Voice Chat .gy. cu kansa pilno lo UDP vorme](#rk-simple-voice-chat)
- [lo nu cfikalte je notci lo samcfi](#rk-troubleshooting)

lo finti be lo nunkei jmina cu kakne lo ka pilno [lo bakfu porsi jorne](#rk-mod-integration) lo nu jarco lo du'u makau po'u lo Minecraft datni cu bilga lo ka lidne lo se benji be lo jmina

<a name="rk-home--project-links"></a>

### lo veirjudri be lo se gunka

- [lo se kibycpa](https://github.com/pjscruggs/raknetify2/releases)
- [lo samselpla](https://github.com/pjscruggs/raknetify2)
- [lo vreji be lo samcfi](https://github.com/pjscruggs/raknetify2/issues)
- [lo nu zbasu e lo nu cipra lo ka sarxe](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml)

la'oi Raknetify2 cu pilno [lo ke MIT jaspu](https://github.com/pjscruggs/raknetify2/blob/main/LICENSE) gi'e ralte lo krasi selci'a be lo ka ponse lo samselpla .i la'oi Raknetify e [la'oi netty-raknet](https://github.com/RelativityMC/netty-raknet) cu jicmu lo benji samtci

<a name="rk-installation"></a>

## lo nu ci'erse'a

ko kibycpa lo gubni versiio [la'o gy. GitHub Releases .gy.](https://github.com/pjscruggs/raknetify2/releases) .i pu lo nu ci'erse'a kei ko lanli lo Minecraft versiio e lo ke jmina co'a zei samtci poi sarcu le versiio

| lo se ci'erse'a stuzi | lo datnyvei | lo datnyveiste |
| --- | --- | --- |
| lo se servero a lo servero pe la'oi Fabric | `raknetify2-fabric-*.jar` | `mods` |
| lo se servero a lo servero pe la'oi Forge | `raknetify2-forge-*.jar` | `mods` |
| lo se servero a lo servero pe la'oi NeoForge | `raknetify2-neoforge-*.jar` | `mods` |
| lo servero pe la'oi Spigot a la'oi Paper | `raknetify2-spigot-*.jar` | `plugins` |
| lo midju servero pe la'oi Velocity | `raknetify2-velocity-*.jar` | `plugins` |
| lo midju servero pe la'oi BungeeCord | `raknetify2-bungee-*.jar` | `plugins` |

ko sisti lo nu pilno le se servero a le servero pu lo nu basygau le JAR datnyvei .i pu lo nu jmina le cnino kei ko vimcu le krasi Raknetify JAR e ro lo laldo Raknetify2 JAR le mintu ciste

le datnyveiste be le se servero cu pagbu le me la'oi Minecraft ciste a le jmina gunma poi do co'a pilno ke'a .i le datnyveiste be le servero a le midju cu pagbu le se ci'erse'a pe ri .i va'o lo nu le co'a samtci na pu zbasu le sarcu datnyveiste kei ko zbasu ri

<a name="rk-installation--direct-server-connections"></a>

### lo nu samjongau lo se servero lo servero fi'o kansa no midju

1. ko ci'erse'a lo nunkei jmina poi sarxe le do co'a samtci ku'o le se servero
2. ko ci'erse'a le sarxe nunkei jmina le servero .i cumki fa lo nu ci'erse'a le Spigot/Paper jmina lo sarxe servero
3. ko curmi lo nu la'oi UDP cu jai jongau fi le servero kei ta'i [lo tadji be lo bandu samtci e lo ke pluta cuxna minji](#rk-firewall-and-router-configuration)
4. ko sisti gi'e za'ure'u cfagau le se servero e le servero
5. ko samci'ejudri jmina lo judri poi mupli fa `raknet;play.example.com` a `raknet;play.example.com:25565`

lo judri poi na se lidne zoi gy. `raknet;` .gy. cu se pilno fi lo nu samjongau sepi'o la'oi TCP

lo nu ci'erse'a le jmina le se servero po'o cu na rinka lo nu lo darno servero cu kakne lo ka pilno la'oi RakNet .i lo jitro be le servero cu bilga lo ka sabji lo RakNet vorme .i lo kelci poi klama le servero pe lo drata prenu cu na cafne nitcu lo ke nerkla refmri javni pe le ri pluta cuxna minji

<a name="rk-installation--velocity-and-bungeecord"></a>

### la'oi Velocity e la'oi BungeeCord

ko ci'erse'a le sarxe midju jmina e le se servero jmina .i [lo papri be la'oi Velocity e la'oi BungeeCord](#rk-velocity-and-bungeecord) cu ciksi le vorme e le refmri fi lo trixe servero e lo nerkla jimte e lo judri poi le kelci cu bilga lo ka pilno

<a name="rk-installation--a-separate-udp-listener-port"></a>

### lo frica UDP vorme

va'o lo nu jongau fi le Minecraft servero fi'o kansa no midju kei ko tcimi'e sepi'o lo Java parametre pe le cnita .i lo jitro be lo midju cu tcidu [lo ve ctuca be lo vorme pe la'oi Velocity e la'oi BungeeCord](#rk-velocity-and-bungeecord)

| lo skami ciste | lo Java parametre | lo se curmi vorme namcu |
| --- | --- | --- |
| lo servero pe la'oi Fabric a la'oi Forge a la'oi NeoForge | `-Draknetify.fabric.portOverride=25570` | `1` bi'o `65534` |
| lo servero pe la'oi Spigot a la'oi Paper | `-Draknetify.spigot.portOverride=25570` | `1` bi'o `65535` |

la'oi Forge e la'oi NeoForge cu pilno lo mintu vorme samtci .i ja'e bo zoi gy. `fabric` .gy. cu ji'a pagbu le cmene be le parametre .i ko basygau lo UDP vorme namcu poi do djica tu'a ke'a ku'o zoi gy. `25570` .gy.

Spigot / Paper ≥ [0.1.0-beta.1.431](https://github.com/pjscruggs/raknetify2/releases/tag/v0.1.0-beta.1.431)

ko jmina le parametre pu zoi gy. `-jar` .gy. ne'i le Java cmavo bo minde .a ne'i le JVM parametre vasru pe lo sabji be le skami .i ko za'ure'u cfagau le servero gi'e curmi lo UDP nerkla be le vorme .i va'o lo nu le gubni vorme cu ji'a se namcu `25570` kei ko pilno `raknet;play.example.com:25570` .i va'o lo nu le pluta cuxna minji cu galfi le namcu kei ko pilno le gubni namcu ne'i le judri be le se servero .i le TCP namcu cu stali

la'oi Spigot/Paper cu pilno lo mintu jibni judri fi lo UDP vorme e lo Minecraft TCP vorme .i lo tolmapti namcu a lo UDP vorme poi drata samtci cu pu pilno ke'a cu fanta lo nu la'oi RakNet cu cfari .i ko lanli le cfari vreji lo ka facki le UDP judri e le namcu .i ko vimcu le parametre gi'e za'ure'u cfagau mu'i lo nu xruti fi le TCP namcu

lo pluta cuxna minji a lo UDP midju cu kakne lo ka cupra lo frica gubni UDP vorme je refmri le datni le slabu vorme .i na nitcu lo nu galfi le Java parametre be le servero

<a name="rk-installation--development-builds"></a>

### lo cnino ba'e na mulno se zbasu

ko cukygau lo snada nu zbasu pe `main` ne'i [la'o gy. GitHub Actions .gy.](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml) gi'e kibycpa le bakfu be lo datnyvei pe `Artifacts` .i la'oi GitHub cu nitcu lo jaspu be do mu'i lo nu do kibycpa lo se zbasu .i ko pilno le ci'erse'a vreji pe le gapru lo nu cuxna lo JAR datnyvei le bakfu

<a name="rk-velocity-and-bungeecord"></a>

## la'oi Velocity e la'oi BungeeCord

la'oi Velocity a la'oi BungeeCord cu midju lo kelci lo trixe Minecraft servero .i ko ci'erse'a la'oi Raknetify2 le midju e ro se servero poi ba pilno la'oi RakNet

```text
lo Raknetify2 se servero --UDP--> la'oi Velocity a la'oi BungeeCord --TCP--> lo trixe servero
```

le trixe servero na nitcu la'oi Raknetify2 mu'i ti poi jorne pluta .i ku'i ri nitcu ro nunkei jmina e ro drata jmina e lo refmri tadji poi le do samseltcana cu nitcu ke'a .i la'oi Raknetify2 na fanva lo versiio be la'oi Minecraft gi'e na galfi le tadji be lo nu cipra lo du'u le kelci cu jetnu ponse le jaspu

<a name="rk-velocity-and-bungeecord--install-the-proxy-plugin"></a>

### lo nu ci'erse'a le midju jmina

1. ko cipra lo nu ka'e pilno la'oi TCP lo nu jorne fo le midju gi'e snada lo nu cipra le jaspu kei e lo nu galfi lo se cuxna trixe servero
2. ko sisti le midju gi'e kibycpa le sarxe jmina [la'o gy. GitHub Releases .gy.](https://github.com/pjscruggs/raknetify2/releases)
3. ko punji `raknetify2-velocity-*-all.jar` a `raknetify2-bungee-*-all.jar` le `plugins` datnyveiste pe le midju .i ko vimcu ro laldo Raknetify ja Raknetify2 jmina le datnyveiste
4. ko ci'erse'a le sarxe Raknetify2 jmina le se servero ta'i [lo ci'erse'a ve ctuca](#rk-installation)
5. ko lanli le vorme parametre pe le cnita .i ko za'ure'u cfagau le midju gi'e zgana lo du'u xu lo RakNet vorme cfila cu se notci ne'i le vreji
6. ko curmi lo gubni UDP benji fi le midju gi'e jimte lo nu nerkla le nunkei vorme be le trixe servero kei ta'i [lo ve ctuca be lo bandu samtci e lo ke pluta cuxna minji](#rk-firewall-and-router-configuration--velocity-or-bungeecord)

ko pilno lo sarxe Raknetify2 versiio bu'u le se servero e le midju .i pu lo nu pilno lo frica versiio kei ko tcidu [lo papri be lo nu sarxe](#rk-compatibility)

<a name="rk-velocity-and-bungeecord--velocity"></a>

### Velocity

zoi gy. `bind` .gy. ne'i `velocity.toml` cu cuxna le Minecraft judri e le TCP vorme be la'oi Velocity .i lo UDP vorme be la'oi Raknetify2 cu ta'e se namcu le mintu .i `[servers]` cu liste le trixe servero .i ko ralte le TCP judri be le trixe servero ne'i le liste .i ko tcidu [lo Velocity tcimi'e ve ctuca](https://docs.papermc.io/velocity/configuration/)

mu'i lo nu pilno lo frica UDP vorme kei ko jmina le JVM parametre pu `-jar` ne'i le cfari minde be la'oi Velocity

```text
-Draknetify.velocity.portOverride=25570
```

ko basygau lo vorme namcu poi do cuxna ke'a ku'o `25570` .i ti galfi le RakNet UDP vorme gi'e ralte le Velocity TCP vorme e le trixe judri .i ko za'ure'u cfagau la'oi Velocity ba lo nu galfi

ko tcimi'e la'oi Velocity e le trixe servero lo nu refmri le kelci datni .i va'o lo nu le trixe samtci cu kakne kei ko pilno lo cabna refmri tadji gi'e mipri le ri ckiku .i ko cuxna lo javni be le do trixe samtci ne'i [lo Velocity ve ctuca be lo nu refmri le kelci datni](https://docs.papermc.io/velocity/player-information-forwarding/) .i ko ji'a ralte le bandu javni be le trixe servero

<a name="rk-velocity-and-bungeecord--bungeecord"></a>

### BungeeCord

ne'i le BungeeCord `config.yml` lo `host` pe ro `listeners` cmima cu jarco le Minecraft vorme judri e le TCP namcu .i la'oi Raknetify2 cu ta'e jmina lo UDP vorme poi se namcu le mintu .i `servers` cu vasru lo TCP judri be lo trixe servero .i ko tcidu [lo BungeeCord tcimi'e ve ctuca](https://www.spigotmc.org/wiki/bungeecord-configuration-guide/)

mu'i lo nu pilno lo frica UDP vorme kei ko jmina le JVM parametre pu `-jar` ne'i le cfari minde be la'oi BungeeCord

```text
-Draknetify.bungee.portOverride=25570
```

ti poi parametre cu galfi le mulno midju samru'e .i va'o lo nu le samru'e cu pilno so'i Minecraft vorme kei ko catlu le cfari vreji gi'e facki le jetnu RakNet judri e le vorme pu lo nu jmina lo bandu javni .i ko za'ure'u cfagau la'oi BungeeCord ba lo nu galfi

ko ralte lo cipra be lo jaspu bu'u le midju .i va'o lo nu le trixe cu me la'oi Spigot kei [lo BungeeCord ve ctuca be lo nu refmri lo IP judri](https://www.spigotmc.org/wiki/bungeecord-ip-forwarding/) cu minde tu'a `ip_forward: true` bu'u le midju e tu'a `settings.bungeecord: true` bu'u le trixe .i lo nu refmri po'o na fanta lo nu da jorne le trixe fi'o kansa no midju .i ko jimte lo nu nerkla ta'i [lo bandu javni](#rk-firewall-and-router-configuration--velocity-or-bungeecord)

<a name="rk-velocity-and-bungeecord--choose-the-address-players-use"></a>

### lo nu cuxna le judri be fi le kelci

ro le re midju parametre cu curmi lo vorme namcu be `1` bi'o `65534` .i na pilno lo na drani namcu .i ja'e bo ko cipra le jetnu UDP vorme sepi'o le cfari vreji .i ko vimcu le parametre gi'e za'ure'u cfagau mu'i lo nu xruti fi le Minecraft vorme namcu

lo kelci cu pilno le gubni skami cmene e le UDP vorme be le midju poi mupli fa `raknet;play.example.com:25570` .i va'o lo nu le pluta cuxna minji cu galfi lo namcu kei ko pilno le gubni UDP namcu ne'i le judri .i lo judri poi na se lidne `raknet;` cu di'i se pilno fi lo TCP vorme be le midju

ko dunda lo frica UDP vorme la'oi Query e la'oi Geyser e ro drata UDP samtci .i lo frica TCP vorme na cikre lo nu re samtci cu djica lo ka pilno pa mintu UDP vorme

<a name="rk-velocity-and-bungeecord--voice-chat-and-additional-udp-forwarding"></a>

### lo voksa tavla e lo drata UDP refmri

la'o gy. Simple Voice Chat .gy. cu pilno le ri midju jmina e le ri UDP vorme bu'u la'oi Velocity e la'oi BungeeCord .i ko tcidu [lo ve ctuca be lo voksa midju](#rk-simple-voice-chat--other-udp-services-and-proxies) mu'i lo nu tcimi'e

va'o lo nu lo drata UDP refmri cu jibni lo crane be le Minecraft midju gi'e benji lo PROXY v2 cfari datni le vorme kei ko tcimi'e la'oi Raknetify2 ta'i [lo ve ctuca be lo UDP refmri e lo PROXY tadji](#rk-udp-forwarding-and-proxy-protocol) .i lo nu ci'erse'a la'oi Velocity a la'oi BungeeCord po'o na nitcu ti

<a name="rk-velocity-and-bungeecord--check-the-connection"></a>

### lo nu cipra lo nu jorne

ko cipra sepi'o lo Raknetify2 se servero noi bartu le do jibni samseltcana .i ko jorne fo le midju gi'e basti lo trixe servero lo drata poi do pilno ke'a .i ko cipra lo du'u le kelci cu stali lo ka se cmene je se curmi lo drani

- va'o lo nu la'oi TCP cu snada fo le midju .ije la'oi RakNet cu denpa za'o le temci jimte kei ko lanli le midju UDP vorme e le gubni namcu e le IPv4 pluta e le IPv6 pluta e le bandu javni
- va'o lo nu ro le re tadji cu fliba ca lo nu le midju cu jongau fi le trixe kei ko lanli le trixe TCP judri e le nerkla javni e le ke kelci datni refmri parametre
- va'o lo nu le midju cu notci lo du'u da pu pilno le UDP vorme kei ko sisku la'oi Query a la'oi Geyser a lo voksa midju a lo drata samru'e poi pilno le vorme

ko jmina le midju vreji e le trixe vreji pe lo mintu nun troci le notci .i [lo papri be lo nu cfikalte](#rk-troubleshooting--report-a-bug) cu liste le versiio poi sarcu le notci

<a name="rk-firewall-and-router-configuration"></a>

## lo bandu samtci e lo ke pluta cuxna minji

ti ve ctuca lo jitro be lo servero .i la'oi Raknetify2 cu nitcu lo drani UDP pluta be le servero a le midju poi te benji lo RakNet bakfu .i lo fadni parametre cu pilno lo mintu namcu le TCP vorme be la'oi Minecraft

va'o lo nu lo kelci cu pilno le mintu jibni samseltcana kei ko pilno le jibni judri be le servero gi'e curmi tu'a la'oi UDP bu'u le bandu samtci be le skami .i lo nu refmri fo le pluta cuxna minji cu sarcu va'o lo nu lo gubni benji cu bilga lo ka klama fo le ri IPv4 NAT

<a name="rk-firewall-and-router-configuration--choose-the-destination-and-port"></a>

### lo nu cuxna lo te benji e lo vorme

<a name="rk-firewall-and-router-configuration--direct-server"></a>

#### lo servero be fi'o kansa no midju

ko refmri lo gubni UDP bakfu le skami poi pilno la'oi Minecraft gi'e se ci'erse'a la'oi Raknetify2 .i lo te benji vorme cu du le RakNet UDP vorme be le servero .i ko curmi le vorme bu'u le bandu samtci be le skami .i ko ralte le TCP pluta mu'i lo fadni Minecraft nunjo'e

mu'a va'o lo nu la'oi Raknetify2 cu te benji bu'u lo UDP vorme `25570` kei ko refmri lo gubni UDP bakfu le jibni judri be le servero fo lo vorme `25570` .i le TCP vorme be le servero ka'e stali lo ka se namcu `25565` .i ko tcidu [lo ve ctuca be lo ke servero vorme parametre](#rk-installation--a-separate-udp-listener-port) mu'i lo nu cuxna lo frica UDP namcu

<a name="rk-firewall-and-router-configuration--velocity-or-bungeecord"></a>

#### la'oi Velocity a la'oi BungeeCord

ko refmri lo gubni UDP bakfu le skami poi pilno la'oi Velocity a la'oi BungeeCord gi'e ji'a pilno le Raknetify2 midju jmina .i le RakNet UDP vorme be le midju cu te benji .i ko ralte le gubni TCP pluta be le midju mu'i lo fadni Minecraft nunjo'e

le midju cu jongau fi le trixe Minecraft servero sepi'o la'oi TCP .i lo nu ci'erse'a la'oi Raknetify2 le midju na nitcu lo nu curmi lo nu le kelci cu nerkla le nunkei UDP vorme be le trixe

| lo nunjo'e | lo nu nerkla poi se curmi |
| --- | --- |
| lo kelci cu klama le midju | lo gubni UDP bakfu cu te benji bu'u le RakNet vorme .i le gubni TCP vorme poi pu zasti cu ji'a se curmi |
| le midju cu klama le trixe servero | lo Minecraft TCP vorme be le trixe poi le cuxna midju skami po'o ka'e klama ke'a |
| le kelci cu klama le nunkei vorme be le trixe fi'o kansa no midju | ko ranji lo nu fanta kei .i tu'a la'oi IPv6 ji'a |

va'o lo nu le midju e le trixe cu se skami pa se ponse skami poi do jitro ke'a kei le trixe ka'e pilno lo ke xruti samjudri pe le mintu skami .i ko tcimi'e le midju lo ka jorne ri bu'u le judri .i va'o lo nu le skami cu frica kei ko pilno lo bandu samtci a lo sepli sivni samseltcana mu'i lo nu le midju skami po'o ka'e pilno le trixe TCP .i lo vasru samru'e e lo se jitro skami cu nitcu lo mintu jimte poi mapti le ri samseltcana .i ko tcidu [lo Velocity ve ctuca be lo nu bandu le trixe](https://docs.papermc.io/velocity/security/) e [lo BungeeCord ve ctuca be lo bandu samtci](https://www.spigotmc.org/wiki/firewall-guide/)

lo nu refmri lo kelci datni e lo nu jimte sepi'o lo bandu samtci cu kansa .i va'o lo nu lo kelci cu jorne le trixe fi'o kansa no midju kei ri ka'e rivbi le ke jaspu cipra be le midju .i ko tcidu [lo papri be la'oi Velocity e la'oi BungeeCord](#rk-velocity-and-bungeecord) mu'i lo nu ci'erse'a le jmina ja tcimi'e le refmri ja galfi le UDP vorme

<a name="rk-firewall-and-router-configuration--public-and-local-port-numbers"></a>

#### lo gubni vorme namcu e lo jibni vorme namcu

va'o lo nu le pluta cuxna minji cu galfi le namcu kei le gubni namcu ka'e frica le vorme namcu be le te benji

| lo parametre | lo vorme poi bilga lo ka se pilno |
| --- | --- |
| le servero judri bu'u le se servero | lo gubni UDP vorme |
| le bartu vorme pe le refmri javni be le pluta cuxna minji | lo gubni UDP vorme |
| le nenri vorme pe le refmri javni be le pluta cuxna minji | le UDP vorme be le RakNet te benji |
| le jibni vorme pe le bandu samtci be le skami | le UDP vorme be le RakNet te benji |

<a name="rk-firewall-and-router-configuration--ipv4-port-forwarding"></a>

### lo nu refmri fo lo IPv4 vorme

va'o lo nu le servero cu trixe lo IPv4 pluta cuxna minji ko zukte di'e

1. ko facki le jibni IPv4 judri be le skami poi te benji ra'i la'oi RakNet .i ko pilno lo nu rai dunda le mintu DHCP judri a lo mapti stodi judri mu'i lo nu le refmri javni cu di'i te benji fi le mintu skami
2. ko jmina lo UDP refmri javni be le gubni vorme poi le kelci ba pilno ke'a
3. ko cuxna le skami jibni judri e le ke RakNet UDP te benji vorme fi lo nu te benji fi le refmri
4. ko curmi lo nu nerkla le UDP vorme kei bu'u le bandu samtci be le skami

mu'a le servero poi pilno lo UDP vorme `25565` ka'e pilno lo javni pe le gubni vorme `25565` e le te benji judri `192.168.1.100` e le te benji vorme `25565` .i ko basygau le jetnu jibni judri be le do servero le mupli judri

ko ralte le TCP javni mu'i lo fadni Minecraft nunjo'e .i lo TCP refmri javni po'o na refmri lo UDP bakfu

<a name="rk-firewall-and-router-configuration--when-forwarding-still-fails"></a>

#### lo nu refmri cu ca'o fliba

ko cipra lo du'u xu lo drata pluta cuxna minji a lo sabji be le kibro cu pilno la'oi NAT pu lo nu le bakfu cu klama le do minji .i va'o lo nu do jitro re minji kei ro le re minji cu bilga lo ka refmri .i va'o lo nu le sabji cu pilno lo ke sabji barda NAT kei ko retsku fi le sabji fe lo du'u xu ri kakne lo ka sabji lo gubni IPv4 judri .i do ji'a ka'e pilno lo se pleji servero a lo benji pluta poi ka'e te benji lo nerkla UDP bakfu .i le refmri javni be le do minji cu na kakne lo ka tcimi'e le NAT be le sabji .i [lo TP-Link ve ctuca be lo nu refmri](https://www.tp-link.com/us/support/faq/1379/) cu ciksi lo nu nitcu lo gubni WAN judri

<a name="rk-firewall-and-router-configuration--ipv6-firewall-rules"></a>

### lo IPv6 bandu javni

ko curmi lo nu nerkla le cuxna UDP vorme kei bu'u le IPv6 bandu samtci be le pluta cuxna minji e le bandu samtci be le skami .i le te benji judri cu bilga lo ka du le IPv6 judri be le skami poi te benji lo RakNet bakfu

ko cipra lo du'u le IPv6 judri poi le skami cmene cu sinxa ke'a cu judri le drani skami .i va'o lo nu le IPv6 judri cu galfi kei ko galfi le DNS vreji e ro bandu javni poi sinxa le judri

lo skami cmene poi sinxa lo IPv4 judri e lo IPv6 judri cu nitcu lo mapti pluta be ro le judri .i va'o lo nu pa kelci cu snada .ije pa drata kelci cu fliba kei ko lanli ro le re javni girzu

va'o lo nu le IPv4 refmri cu galfi le vorme namcu kei ko cipra lo du'u le namcu poi le kelci cu ciska ke'a cu ji'a se pilno fi lo nu jorne le IPv6 te benji .i lo nu galfi lo IPv4 namcu na tcimi'e lo IPv6 pluta

<a name="rk-firewall-and-router-configuration--hosting-providers-and-tunnels"></a>

### lo sabji be lo skami e lo bakfu benji pluta

le sabji a le benji pluta cu bilga lo ka curmi tu'a la'oi UDP bu'u le gubni te benji poi do dunda lo judri be ke'a le kelci .i ko lanli le se dunda vorme e le samseltcana bandu javni e le bandu samtci be le servero

va'o lo nu lo drata UDP midju cu refmri le se servero judri sepi'o la'o gy. PROXY v2 .gy. kei ko pilno [lo ve ctuca be lo UDP refmri e lo PROXY tadji](#rk-udp-forwarding-and-proxy-protocol) gi'e curmi lo nu le se lacri midju po'o cu nerkla le te benji UDP vorme

<a name="rk-firewall-and-router-configuration--check-the-connection"></a>

### lo nu cipra lo nu jorne

ko pilno lo cnino Raknetify2 se servero lo nu samjongau ra'i lo bartu be le jibni samseltcana .i lo mupli judri cu `raknet;play.example.com:25565` .i ko pilno le gubni UDP vorme le judri

ko cipra le pluta sepi'o lo jetnu RakNet nunjo'e .i lo UDP sisku samtci poi na te spuda ka'e na birti .i lo drani samtci ka'e tolci'e vimcu lo na se slabu cipra bakfu .i [lo Nmap ve ctuca be lo UDP sisku](https://nmap.org/book/scan-methods-udp-scan.html) cu ciksi ti

lo snada TCP nunjo'e cu cipra le TCP pluta po'o .i va'o lo nu la'oi RakNet cu denpa za'o le jimte kei ko lanli le te benji e le refmri te benji e le UDP vorme e le bandu javni ta'i [lo ve ctuca be lo nu cfikalte](#rk-troubleshooting)

<a name="rk-compatibility"></a>

## lo nu sarxe

ko cipra lo nu sarxe kei le versiio poi do kibycpa ke'a .i le jmina gunka jimca ka'e sabji lo cnino bangu a lo cnino se kakne poi na pu cmima lo gubni versiio

<a name="rk-compatibility--minecraft-and-java-versions"></a>

### lo Minecraft versiio e lo Java versiio

fi la'oi Fabric ko kibycpa `compatibility.json` le mintu gubni versiio be le JAR .i ko sisku le do Minecraft versiio fi `gameVersions` .i ba bo ko lanli `depends` pe le sarxe cmima be `runtimes` .i le JSON datnyvei cu ve tcidu .i na sarcu lo nu punji ri le `mods` datnyveiste

fi la'oi Forge e la'oi NeoForge e la'oi Spigot/Paper ko lanli le versiio nitcu poi le se zbasu e le kibycpa papri cu notci ke'a .i lo nu pa co'a samtci cu mapti na nibli lo nu lo drata co'a samtci cu mapti

le Java versiio poi la'oi Raknetify2 cu notci ke'a cu mleca jimte .i la'oi Minecraft a le co'a samtci ka'e nitcu lo cnino mau versiio .i ko cuxna le Java versiio poi mapti ro le ci nitcu

<a name="rk-compatibility--client-and-server-versions"></a>

### lo versiio be le se servero e le servero

ko zukte lo ka pilno le mintu gubni Raknetify2 versiio bu'u le se servero e le servero a le midju poi te benji .i ko lanli le versiio notci pu lo nu mixre .i lo mipri RakNet nunjo'e cu nitcu lo tadji be lo nu mipri gi'e cipra lo du'u xu da pu galfi le datni kei bu'u le re fanmo .i le krasi Raknetify e lo Raknetify2 versiio poi purci le cnino tadji na ka'e jorne le cnino samtci sepi'o le mipri tadji

la'oi Raknetify2 cu benji le datni be lo fadni Minecraft nunkei tadji .i lo nu jorne lo frica Minecraft versiio cu nitcu lo mapti samtci be lo nu fanva le tadji

<a name="rk-compatibility--other-mods"></a>

### lo drata nunkei jmina

[lo nu zbasu kei pluta](https://github.com/pjscruggs/raknetify2/blob/main/.github/workflows/build.yml) cu vasru lo cipra be lo nu sarxe la'oi Polymer e la'oi Krypton e la'oi PacketFixer e la'o gy. Fast IP Ping .gy. .i le cipra cu srana le se cuxna versiio e le se cuxna gunma .i mu'i lo nu lanli lo gunma kei ko cipra le zbasu te jalge be le ri gubni versiio

va'o lo nu lo barda jmina gunma cu spofu kei ko tcidu [lo ve ctuca be lo nu cfikalte](#rk-troubleshooting) .i ko jmina ro jmina versiio le notci

<a name="rk-ordered-mode"></a>

## lo se porsi pa pluta tadji

<a name="rk-ordered-mode--ordered-mode"></a>

### lo se porsi pa pluta tadji

lo fadni Raknetify2 tadji cu curmi lo nu lo frica bakfu pluta cu ranji ca lo nu pa pluta cu denpa lo canci datni .i le pa pluta tadji cu benji ro Minecraft bakfu fo pa pluta .i va'o lo nu pa bakfu cu canci kei ro balvi bakfu be le mintu farna cu denpa lo nu za'ure'u benji ri .i le porsi cu mapti lo se kanpe be su'o samtci be lo nu fanta lo nu daspo lo nunkei javni .i ku'i le na'e sarcu nunkei datni cu ji'a denpa

<a name="rk-ordered-mode--enabling-ordered-mode"></a>

### lo nu co'a pilno le pa pluta tadji

1. ko ci'erse'a lo Raknetify2 versiio poi kakne lo ka pilno le pa pluta tadji ku'o le servero a le midju poi te benji lo RakNet bakfu e ro RakNet se servero
2. ko zbasu `config/raknetify2-compatibility.json` ne'i le gunka datnyveiste be le servero a le midju .i va'o lo nu `config` na zasti kei ko zbasu le datnyveiste
3. ko jmina di'e

   ```json
   {"mode": "ordered"}
   ```

4. ko sisti gi'e za'ure'u cfagau le servero a le midju

le se servero cu zmiku pilno le parametre be le servero .i le kelci na nitcu lo nu zbasu lo parametre datnyvei ja galfi le RakNet servero judri

ro Minecraft bakfu cu pilno pa birti je porsi pluta fi ro farna .i loi bakfu gunma fanmo sinxa e loi munje nu basti cu ji'a pilno ri

<a name="rk-ordered-mode--proxy-setups"></a>

### lo midju parametre

va'o lo nu le kelci cu jorne fo la'oi Velocity a la'oi BungeeCord kei ko tcimi'e le pa pluta tadji bu'u le midju .i go'i ji'a va'o lo nu le samtci be lo nu fanta lo nu daspo lo nunkei javni cu se skami le trixe

le javni cu stali ca lo nu basti le trixe servero .i va'o le pa pluta tadji le midju cu refmri le trixe cpedu be lo nu jarco lo nu jmive kei le jetnu se servero .i le midju na spuda le cpedu vo'a

<a name="rk-ordered-mode--checking-the-setting"></a>

### lo nu cipra le parametre

ca le pa moi RakNet nunjo'e le jitro batke vasru cu notci di'e

```text
Raknetify2 compatibility: ordered (updated clients required, genuine acknowledgements)
```

lo snada sarxe nu casnu cu ji'a vreji zoi gy. `ordered compatibility negotiated` .gy. .i le judri be le drata fanmo cu lamji bu'u le trixe be le valsi

ko ralte lo nu pilno le samtci be lo nu fanta lo nu daspo lo nunkei javni kei gi'e cipra le do se tcimi'e

<a name="rk-ordered-mode--older-clients"></a>

### lo laldo se servero

lo RakNet se servero poi na kakne lo ka pilno le pa pluta tadji na kakne lo ka jorne lo servero poi nitcu ri .i ko cnino basygau la'oi Raknetify2 bu'u le se servero .a ko samjongau sepi'o le fadni TCP judri e le vorme be le servero a le midju .i le judri na se lidne `raknet;`

<a name="rk-ordered-mode--returning-to-multichannel-mode"></a>

### lo nu xruti fi le so'i pluta tadji

ko galfi le datnyvei fo di'e

```json
{"mode": "multichannel"}
```

ba bo ko za'ure'u cfagau le servero a le midju .i lo nu vimcu le datnyvei cu ji'a xruti fi le so'i pluta tadji ba le za'ure'u nu cfari

<a name="rk-ordered-mode--configuration-problems"></a>

### lo parametre cfila

le datnyvei cu bilga lo ka vasru pa parametre po'o poi se cmene `mode` .i le se cuxna cu bilga lo ka du `"ordered"` a `"multichannel"` .i lo barda lerfu cu frica lo cmalu lerfu

va'o lo nu le tcimi'e datnyvei cu na drani ja na ka'e se tcidu kei le RakNet nunjo'e na se curmi .i ko cikre le datnyvei gi'e za'ure'u cfagau le samru'e

va'o lo nu le batke vasru cu ca'o notci `multichannel` kei ko cipra lo du'u le datnyvei cu zvati le gunka datnyveiste be le servero a le midju poi te benji le RakNet nunjo'e .i ko za'ure'u cfagau le samru'e

<a name="rk-automatic-transfers"></a>

## lo zmiku ke kelci benji

lo Fabric ja Forge ja NeoForge servero ka'e cuxna la'oi RakNet ca lo nu benji lo se servero poi kakne le cnino tadji ku'o lo tcimi'e mokca .i ti pilno le fadni Minecraft kelci benji tadji poi co'a se sabji fi [la'o gy. Java Edition 1.20.5 .gy.](https://feedback.minecraft.net/hc/en-us/articles/26136167989005-Minecraft-Java-Edition-1-20-5-Armored-Paws) .i ko cipra lo du'u le Raknetify2 versiio cu mapti le Minecraft versiio e le co'a samtci be ro fanmo

ko ci'erse'a la'oi Raknetify2 le benji servero e le se servero .i le te benji cu bilga lo ka sabji lo sarxe RakNet vorme je curmi lo nu le kelci cu se benji fo le Minecraft tadji

ti poi tcimi'e cu srana lo ke kelci benji poi se krasi le ci co'a samtci pe le gapru .i lo Spigot/Paper jmina e lo Velocity jmina e lo BungeeCord jmina na tcidu le kelci benji datnyvei

<a name="rk-automatic-transfers--configure-the-sending-server"></a>

### lo nu tcimi'e le benji servero

ko zbasu `config/raknetify2-transfers.json` ne'i le datnyveiste be le benji servero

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

ko basygau le skami cmene e le vorme be le te benji le mupli .i ko za'ure'u cfagau le benji servero .i ko jmina ro drata te benji le mintu liste

| lo datni stuzi | lo smuni |
| --- | --- |
| `host` | le skami cmene a le IP judri be le te benji. na vasru lo benji tadji lidne sinxa a lo vorme |
| `tcpPort` | le te benji vorme ne'i le krasi kelci benji cpedu |
| `udpPort` | le gubni RakNet vorme poi le se benji se servero cu bilga lo ka jorne ke'a |

le TCP e le UDP vorme ka'e mintu fi le namcu .i va'o lo nu lo pluta cuxna minji cu galfi le UDP namcu kei ko pilno le gubni namcu ne'i le datnyvei .i ko ciska lo vorme namcu ci'e la'oi JSON fo lo namcu

ko benji le kelci le fadni skami cmene e le TCP vorme be le te benji .i la'oi Raknetify2 cu cipra lo du'u xu le se servero cu cusku lo du'u ri kakne lo ka se benji zmiku .i va'o lo nu le se servero cu kakne .ije le te benji cu mapti le liste kei ri cuxna le tcimi'e UDP vorme .i le drata se servero e le na mapti te benji cu pilno le krasi judri

le nu mapti cu se jicmu le skami cmene e le TCP vorme ne'i le benji cpedu .i lo barda ja cmalu lerfu e lo fanmo DNS denpa bu e lo frica selci'a be lo mintu IPv6 judri cu se galfi fi lo pa tadji .i le cipra na pilno la'oi DNS .i ja'e bo re frica cmene poi sinxa pa judri cu nitcu re liste cmima .i na curmi lo sinxa be lo so'i cmene

<a name="rk-automatic-transfers--destination-setup"></a>

### lo nu tcimi'e le te benji servero

va'o lo nu le te benji cu pilno le Minecraft `server.properties` kei ko ciska `accepts-transfers=true` gi'e za'ure'u cfagau ri .i lo te benji midju ka'e pilno lo drata parametre .i lo fadni Minecraft parametre cu na curmi lo nu te benji lo kelci .i go'i ji'a va'o lo nu le kelci ka'e fadni jorne

le RakNet vorme be le te benji e le gubni UDP refmri e le bandu samtci be le skami cu bilga lo ka pu se tcimi'e .i le datnyvei be le benji servero cu cuxna le judri poi se benji le se servero

va'o lo nu le skami cmene cu sinxa lo IPv4 judri e lo IPv6 judri kei ko cipra ro le re pluta .i ko cipra lo fadni RakNet nunjo'e be le te benji pu lo nu cfikalte le zmiku ke kelci benji

ko ralte le cipra be lo jaspu e le nerkla javni be le te benji .i ti poi parametre na curmi lo nu le kelci cu nerkla gi'e na basti le servero jaspu cipra

<a name="rk-automatic-transfers--configuration-errors-and-disabling"></a>

### lo tcimi'e cfila e lo nu sisti

lo claxu datni stuzi a lo na'e se djuno stuzi a lo tolcumki vorme a lo rapli te benji cu rinka lo tcimi'e cfila ca lo nu cfari .i ko pilno le servero vreji mu'i lo nu facki le cfila .i ko cikre le JSON gi'e za'ure'u cfagau

mu'i lo nu sisti lo nu zmiku cuxna kei ko vimcu le tcimi'e datnyvei ja pilno `{"destinations": []}` .i ko za'ure'u cfagau le benji servero .i le benji cpedu cu ralte le ri krasi judri

<a name="rk-udp-forwarding-and-proxy-protocol"></a>

## lo UDP refmri e lo PROXY tadji

lo UDP midju cu kakne lo ka refmri lo RakNet datni je ralte le krasi judri be le se servero sepi'o la'o gy. PROXY v2 .gy. .i ko curmi ti va'o lo nu le crane UDP midju cu benji lo cfari datni pe le tadji le do vorme .i lo fadni vorme refmri pe lo pluta cuxna minji na nitcu ri

bu'u le servero a le Minecraft midju poi te benji lo UDP datni pe le refmri ko zbasu `config/raknetify2-proxy-protocol.json`

```json
{
  "trustedProxies": ["192.0.2.10"]
}
```

ko basygau le jetnu krasi IP judri be le UDP midju a lo CIDR judri girzu poi do jitro ke'a le mupli .i le judri cu bilga lo ka mapti le judri poi le te benji cu viska ke'a ba ro midju NAT .i lo IPv4 judri e lo IPv6 judri cu se curmi .i lo DNS skami cmene na se curmi .i ko za'ure'u cfagau le te benji servero a le midju

ko tcimi'e le refmri midju lo nu benji lo PROXY v2 cfari datni mu'i tu'a la'oi UDP .i la'oi Raknetify2 cu lacri le se servero judri poi se refmri ra'i le se liste krasi po'o .i ca lo nu ti se pilno kei le sampu RakNet nunjo'e poi claxu le cfari datni na se curmi .i le TCP vorme cu ralte le slabu parametre

<a name="rk-udp-forwarding-and-proxy-protocol--trust-and-access"></a>

### lo nu lacri e lo nu curmi le nerkla

ro se liste midju cu se lacri fi lo nu sabji le se servero judri .i ko tcimi'e le bandu samtci be le trixe lo nu le cuxna midju po'o ka'e jorne le trixe UDP vorme .i ko zmadu lo ka jimte le se lacri judri girzu seci'e le do samseltcana

le datnyvei cu bilga lo ka vasru `trustedProxies` po'o .i le liste cu bilga lo ka vasru su'o pa cmima .i lo kunti liste cu cfila .i lo na drani datnyvei cu fanta lo nu le RakNet vorme cu cfari

mu'i lo nu xruti fi lo sampu UDP nunjo'e kei ko vimcu le datnyvei gi'e za'ure'u cfagau le te benji .i ca le mintu temci ko galfi le crane refmri tadji e le bandu javni mu'i lo nu mapti le cnino pluta

va'o lo nu le nunjo'e cu fliba ba lo nu cfagau ti kei ko lanli le jetnu krasi judri poi le trixe cu viska ke'a e le se lacri judri girzu e lo du'u xu le midju cu benji lo UDP PROXY v2 cfari datni

mu'i lo nu ci'erse'a lo Minecraft midju ja tcimi'e le trixe ko tcidu [lo papri be la'oi Velocity e la'oi BungeeCord](#rk-velocity-and-bungeecord)

<a name="rk-simple-voice-chat"></a>

## Simple Voice Chat

la'oi Raknetify2 e la'o gy. Simple Voice Chat .gy. cu kakne lo ka kansa pilno le servero UDP vorme bu'u la'oi Fabric e la'oi Forge e la'oi NeoForge e la'oi Spigot e la'oi Paper

ko ci'erse'a la'o gy. Simple Voice Chat .gy. le servero e ro se servero poi se pilno lo kelci poi djica lo nu voksa tavla .i ko tcidu [lo ri servero tcimi'e ve ctuca](https://modrepo.de/minecraft/voicechat/wiki/server_setup) mu'i lo drata parametre

ko pilno le `config` datnyveiste be le krasi datnyveiste be le servero fi le Raknetify2 datnyvei .i go'i ji'a bu'u la'oi Spigot/Paper .i le datnyvei be la'o gy. Simple Voice Chat .gy. cu stali bu'u le stuzi pe le skami ciste pe le cnita

<a name="rk-simple-voice-chat--share-the-gameplay-port"></a>

### lo nu kansa pilno le nunkei vorme

1. ko zbasu `config/raknetify2-voicechat.json` ne'i le servero datnyveiste gi'e ciska di'e ne'i ri

   ```json
   {"enabled": true}
   ```

2. ko ciska `port=-1` ne'i le servero tcimi'e datnyvei be la'o gy. Simple Voice Chat .gy. .i bu'u lo servero pe lo nunkei jmina ri du `config/voicechat/voicechat-server.properties` .i bu'u la'oi Spigot/Paper ri du `plugins/voicechat/voicechat-server.properties`
3. va'o lo nu pa RakNet te benji po'o cu mapti kei ko kunti gasnu tu'a `bind_address` .i va'o lo nu so'i te benji cu pilno le mintu UDP vorme namcu kei ko ciska le jibni judri be le te benji poi do djica lo nu kansa pilno ke'a
4. ko za'ure'u cfagau le servero gi'e pilno `/voicechat test <PLAYERNAME>` fi lo jorne kelci

va'o lo nu le RakNet vorme cu frica le Minecraft vorme kei ko ciska le jibni UDP namcu fi `port` pe le voksa samtci .i ko na pilno `-1` .i mu'a lo RakNet te benji pe le jibni UDP vorme `25570` cu nitcu `port=25570`

va'o lo nu le se servero cu nitcu lo frica gubni judri a namcu kei ko tcimi'e `voice_host` .i va'o lo nu le pluta cuxna minji cu refmri fi le jibni UDP vorme `25570` ra'i le gubni UDP vorme `25580` kei ko pilno `port=25570` e `voice_host=play.example.com:25580` .i le gubni judri cu se ciska ne'i `voice_host` .i `bind_address` cu cuxna le jibni te benji

la'oi Raknetify2 cu sabji le kansa UDP vorme sepi'o le API be la'o gy. Simple Voice Chat .gy. .i la'o gy. Simple Voice Chat .gy. cu cipra lo jaspu gi'e mipri lo voksa datni .i lo kelci ka'e voksa tavla fi'o nunkei nunjo'e la'oi TCP a la'oi RakNet

<a name="rk-simple-voice-chat--other-udp-services-and-proxies"></a>

### lo drata UDP samtci e lo midju

ko dunda lo frica UDP vorme la'oi Query e la'oi Geyser .i le kansa vorme tadji cu sarxe la'o gy. Simple Voice Chat .gy. po'o

le tadji na kansa pilno lo voksa midju vorme bu'u la'oi Velocity a la'oi BungeeCord .i ko tcidu [lo ve ctuca be lo voksa midju pe la'o gy. Simple Voice Chat .gy.](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup) gi'e dunda lo frica UDP vorme le voksa midju .i va'o lo nu do pilno le zanru voksa midju jmina kei ko ciska le gubni `voice_host` ne'i le voksa parametre be le midju .i le jmina na pilno `voice_host` pe le trixe servero

va'o lo nu do pilno lo fadni UDP benji pluta kei ko ciska le gubni skami cmene e le UDP vorme poi refmri le datni ti poi servero ku'o ne'i `voice_host`

<a name="rk-simple-voice-chat--disable-sharing-or-resolve-a-socket-conflict"></a>

### lo nu sisti lo nu kansa pilno a cikre lo vorme darlu

va'o lo nu le vreji cu notci `No RakNet listener matches the voice bind address and port` kei ko cipra lo du'u la'oi RakNet cu pu snada lo nu cfari kei .e lo du'u le voksa namcu e le jibni judri cu mapti le ri jibni te benji

va'o lo nu ri notci `Multiple RakNet listeners match the voice bind address` kei ko cuxna pa mapti jibni judri ne'i `bind_address` gi'e za'ure'u cfagau

pa jmina po'o pe la'o gy. Simple Voice Chat .gy. ka'e sabji le UDP vorme .i va'o lo nu ca lo nu cfari kei da notci lo du'u lo drata jmina ca'o sabji lo vorme kei ko cuxna pa sabji jmina poi ba se pilno

mu'i lo nu sisti lo nu Raknetify2 kansa pilno le vorme kei ko ciska `{"enabled": false}` ne'i le ri voksa parametre .a ko vimcu le datnyvei .i ko dunda lo frica UDP vorme la'o gy. Simple Voice Chat .gy. gi'e galfi le bandu ja refmri javni gi'e za'ure'u cfagau le servero

<a name="rk-troubleshooting"></a>

## lo nu cfikalte

<a name="rk-troubleshooting--tcp-works-but-raknet-times-out"></a>

### la'oi TCP cu snada .i ku'i la'oi RakNet cu denpa za'o le jimte

ko cipra di'e fo le porsi

1. le se servero cu se ci'erse'a le Raknetify2 jmina poi mapti le ri co'a samtci e le ri Minecraft versiio
2. le servero a le midju poi te benji le nunjo'e cu se ci'erse'a la'oi Raknetify2 gi'e pu cfari fi'o kansa no vorme cfila
3. le judri cu se lidne `raknet;` gi'e vasru le gubni UDP vorme
4. le sabji be le skami e le pluta cuxna minji e le bandu samtci be le skami cu curmi lo nu pilno le vorme ra'i la'oi UDP
5. le IPv4 judri e le IPv6 judri pe le skami cmene cu farna le se cuxna skami gi'e se bandu lo mapti javni

lo snada TCP nunjo'e cu cipra le TCP pluta po'o .i ko tcidu [lo ve ctuca be lo bandu samtci e lo ke pluta cuxna minji](#rk-firewall-and-router-configuration) mu'i lo nu cipra lo UDP refmri e lo IPv6 nerkla .i va'o lo nu le PROXY tadji cu se pilno kei le se servero cu bilga lo ka jorne le te benji fo lo midju poi se liste gi'e se lacri

<a name="rk-troubleshooting--address-already-in-use"></a>

### lo judri cu se pilno lo drata

ko sisku lo drata samru'e poi pilno le UDP vorme .i la'oi Query e la'oi Geyser e lo drata UDP samtci cu nitcu lo frica vorme .i la'o gy. Simple Voice Chat .gy. ka'e pilno [lo tadji be lo nu kansa pilno le vorme](#rk-simple-voice-chat)

ko cuxna lo drata jibni UDP vorme sepi'o [lo te benji parametre be lo servero](#rk-installation--a-separate-udp-listener-port) a [lo parametre be la'oi Velocity e la'oi BungeeCord](#rk-velocity-and-bungeecord) .i ko cipra le se nitcu versiio be la'oi Spigot/Paper .i lo nu galfi le gubni vorme be le pluta cuxna minji po'o na cikre le jibni vorme darlu

<a name="rk-troubleshooting--joining-works-but-transfers-fail"></a>

### lo nu jorne cu snada .i ku'i lo ke kelci benji cu fliba

ko jongau fi le te benji sepi'o le ri `raknet;` judri fi'o kansa no se benji kelci .i va'o lo nu ti fliba kei ko pamoi cikre le te benji vorme a le samseltcana pluta

va'o lo nu le sampu nunjo'e cu snada kei ko cipra lo du'u xu le te benji cu curmi lo ke kelci benji .i lo Minecraft servero poi pilno `server.properties` cu nitcu `accepts-transfers=true` .i lo sampu nunjo'e na cipra le parametre

ba bo ko karbi le skami cmene e le TCP namcu pe le benji cpedu tu'a `config/raknetify2-transfers.json` bu'u le benji servero .i ko cipra lo du'u le datnyvei pu se tcidu ba lo nu za'ure'u cfari kei .e lo du'u le se servero ka'e pilno lo zmiku RakNet kelci benji .i ko tcidu [lo ve ctuca be lo zmiku kelci benji](#rk-automatic-transfers)

<a name="rk-troubleshooting--encryption-or-protocol-errors"></a>

### lo cfila be lo mipri tadji a lo benji tadji

ko karbi le Raknetify2 versiio be ro le re fanmo .i va'o lo nu lo cnino gubni versiio cu galfi le mipri tadji kei ko kansa cnino basygau le se servero e le servero a le midju .i ko ralte le servero jaspu cipra parametre ca lo nu cfikalte

<a name="rk-troubleshooting--mod-specific-failures"></a>

### lo cfila be lo pa nunkei jmina

ko vreji le nu zukte poi rinka le fliba .i mu'a lo nu kalri lo se ponse liste a lo nu te benji lo ganvygunma a lo nu basti lo munje a lo nu zbasu lo nunkei dacti .i va'o lo nu cumki kei ko cipra le mintu nu zukte sepi'o la'oi TCP e la'oi RakNet bu'u lo sepli cipra ciste

su'o ke jmina datni bakfu cu nitcu tu'a le porsi be le fadni nunkei bakfu .i lo finti be le jmina ka'e jarco le nu nitcu sepi'o [lo bakfu porsi jorne](#rk-mod-integration)

<a name="rk-troubleshooting--report-a-bug"></a>

### lo nu notci lo samcfi

ko jmina lo notci [lo Raknetify2 samcfi vreji](https://github.com/pjscruggs/raknetify2/issues) .i ko jmina di'e le notci

- le versiio be la'oi Minecraft e la'oi Java e le co'a samtci e la'oi Raknetify2 bu'u le re fanmo
- le versiio be le servero samtci e le midju samtci e ro UDP refmri midju
- ro drata se ci'erse'a jmina e le ri versiio
- lo tadji be lo nu rapli le cfila e lo se kanpe be do
- lo du'u xu le mintu tadji cu snada sepi'o la'oi TCP
- lo srana pagbu be le vreji be le se servero e le servero e le midju noi se krasi pa mintu nu troci

pu lo nu kibdu'a le vreji kei ko vimcu ro nerkla ckiku e ro japyvla e ro drata sivni datni .i ko ralte le cfila notci e le samru'e pluta vreji poi sarcu lo nu cfikalte

<a name="rk-mod-integration"></a>

## lo nu jorne lo nunkei jmina

la'oi Raknetify2 cu curmi lo nu le nunkei jmina cu jarco lo du'u makau po'u lo Minecraft datni cu bilga lo ka porsi kansa le ri jmina bakfu .i ko pilno ti va'o lo nu le bakfu tadji cu nitcu lo nunkei dacti a lo tumla pagbu a lo se ponse liste a lo drata tcini poi lo purci bakfu pu zbasu ke'a

<a name="rk-mod-integration--ordering-groups"></a>

### lo porsi girzu

| lo girzu | lo srana datni |
| --- | --- |
| `ui` | lo cuxna liste e lo nu zukte poi na nitcu lo munje tcini |
| `entity` | lo nu zbasu a vimcu a muvdu lo nunkei dacti |
| `world_interaction` | lo se ponse liste e lo drata nu zukte poi nitcu lo munje tcini |
| `effects` | lo sance e lo cmalu viska dacti |
| `chunk` | lo nu galfi lo tumla a lo kubli a lo gusni |

ro girzu cu ralte lo nu le bakfu cu birti klama le te benji fi'o porsi le nu pu benji kei fo le ri pluta .i lo bakfu pe lo frica girzu ka'e klama fi'o porsi lo frica .i ko cuxna le girzu poi mapti le se nitcu be le jmina bakfu

<a name="rk-mod-integration--optional-fabric-integration"></a>

### lo nu jorne la'oi Fabric poi na sarcu

ko jmina lo sabji le `raknetify:packet_channels` cfari stuzi ne'i le `fabric.mod.json` be le jmina .i le sabji cu ciksi la'e `Consumer<BiConsumer<String, String>>` sepi'o lo JDK klesi .i ri te benji lo vreji samtci poi cpacu lo jmina bakfu cmene e lo porsi girzu

ko jmina di'e le datni be le do jmina gi'e basygau le mulno cmene be le sabji klesi le mupli klesi cmene

```json
{
  "entrypoints": {
    "raknetify:packet_channels": [
      "com.example.mod.OrderingProvider"
    ]
  }
}
```

ko ralte ro drata pagbu be le `fabric.mod.json` gi'e ji'a ralte ro ri cfari stuzi .i ti pagbu le datni datnyvei

mu'a lo jmina be lo nunkei dacti muvdu ka'e vreji `example:entity_path` ne'i le `entity` girzu .i [lo PacketOrdering API ve ctuca](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java) cu vasru le samselpla be le sabji

va'o lo nu la'oi Raknetify2 na zasti kei la'oi Fabric na cfagau le cfari stuzi .i le sabji cu bilga lo ka jarco le cmene e le girzu ca lo nu cfari kei je na lacri lo nu lo drata jmina pu mulno lo ka cfari

<a name="rk-mod-integration--registration-behavior"></a>

### lo javni be lo nu vreji

va'o lo nu la'oi Raknetify2 cu zasti kei lo Forge ja NeoForge nunkei jmina e lo servero ja midju jmina ka'e pilno `PacketOrdering.register(identifier, group)` ca lo nu cfari .i le klesi cu se cmene `com.ishland.raknetify.api.PacketOrdering` .i ko vreji pu lo nu curmi lo nu le kelci cu jorne .i va'o lo nu la'oi Raknetify2 na zasti kei ko fanta lo nu le na'e sarcu jorne samselpla cu co'a pilno lo Raknetify2 klesi

le se vreji cu se pilno fi lo cnino nunjo'e .i lo slabu nunjo'e cu ralte le javni poi pu te benji ke'a ca lo nu cfari .i lo nu rapli lo mintu jarco cu se curmi .i lo nu jarco lo frica girzu mu'u lo mintu cmene na se curmi

lo bakfu cmene cu bilga lo ka pilno lo drani jmina cmene girzu .i le `minecraft` cmene girzu cu se curmi fi la'oi Minecraft po'o .i le jimte bu'u pa fanmo cu 128 jarco .i le jimte cu kancu le se zbasu javni e le vreji be lo drata jmina .i lo cmene cu bilga lo ka mapti le API javni be lo cmene pe lo cmene girzu .i le nilcla na zmadu li 255 fi lo ka kancu lo ASCII lerfu

lo re cnino RakNet fanmo cu simxu lo nu benji le se jarco ca lo nu cfagau le nunjo'e .i va'o lo nu le servero a le midju na ponse lo jibni javni be le bakfu kei ri ka'e pilno le se jarco be le drata fanmo .i le jibni javni cu lidne .i le se jarco be le drata fanmo cu srana le nunjo'e po'o

<a name="rk-udp-proxies"></a>

## lo UDP midju

ko tcidu [lo ve ctuca be lo UDP refmri e lo PROXY tadji](#rk-udp-forwarding-and-proxy-protocol) mu'i lo nu djuno fi lo UDP refmri e lo se refmri judri be le se servero

mu'i lo nu tcimi'e lo Minecraft midju ko tcidu [lo papri be la'oi Velocity e la'oi BungeeCord](#rk-velocity-and-bungeecord)

[English (US)](https://github.com/pjscruggs/raknetify2/wiki/Home)
