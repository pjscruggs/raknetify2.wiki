# Raknetify2 · Davvisámegiella (Sápmi)

[Giella](https://github.com/pjscruggs/raknetify2/wiki/Languages)

- [Álgosiidu](#rk-home)
- [Sajáiduhttin](#rk-installation)
- [Velocity ja BungeeCord](#rk-velocity-and-bungeecord)
- [Buollinmuvrra ja reitara heivehusat](#rk-firewall-and-router-configuration)
- [Oktiiheiveapmi](#rk-compatibility)
- [Bistevaš ortnega doaibmanvuohki](#rk-ordered-mode)
- [Spealliid automáhtalaš sirdašeapmi](#rk-automatic-transfers)
- [UDP viidásádden ja PROXY-protokolla](#rk-udp-forwarding-and-proxy-protocol)
- [Simple Voice Chat](#rk-simple-voice-chat)
- [Meattáhusaid ohcan](#rk-troubleshooting)
- [Modaid čatnan](#rk-mod-integration)
- [UDP-gaskaserverat](#rk-udp-proxies)

## Máŋggaidspealli

Fierpmádatoktavuođat RakNet bokte Minecraft-geavaheddjiide ja -bálvváide.

[Viečča · GitHub](https://github.com/pjscruggs/raknetify2/releases)

| Minecraft | Raknetify2 | Geavaheaddji / Bálvá |
| --- | --- | --- |
| Fabric | `mods/raknetify2-fabric-*.jar` | Geavaheaddji / Bálvá |
| Forge | `mods/raknetify2-forge-*.jar` | Geavaheaddji / Bálvá |
| NeoForge | `mods/raknetify2-neoforge-*.jar` | Geavaheaddji / Bálvá |
| Spigot / Paper | `plugins/raknetify2-spigot-*.jar` | Bálvá |
| Velocity | `plugins/raknetify2-velocity-*.jar` | Velocity |
| BungeeCord | `plugins/raknetify2-bungee-*.jar` | BungeeCord |

### Lasit Servera

1. **Máŋggaidspealli**
2. **Lasit Servera**
3. **Server čujuhus**

   | | Server čujuhus |
   | --- | --- |
   | RakNet · UDP | `raknet;play.example.com:25565` |
   | TCP | `play.example.com:25565` |

4. **Geargan**
5. **Searvva serverii**

### F3 · Raknetify2

| | F3 |
| --- | --- |
| RakNet · UDP | Doaimmas · MTU 1400 |
| TCP | Ii doaimmas |

### Velocity / BungeeCord

1. Geavaheaddji · Raknetify2 → UDP → Velocity / BungeeCord · Raknetify2
2. Velocity / BungeeCord → TCP → Bálvá

| | Verrátlohku · UDP | Java |
| --- | --- | --- |
| Fabric / Forge / NeoForge | 1–65534 | `-Draknetify.fabric.portOverride=25570` |
| Spigot / Paper ≥ 0.1.0-beta.1.431 | 1–65535 | `-Draknetify.spigot.portOverride=25570` |
| Velocity | 1–65534 | `-Draknetify.velocity.portOverride=25570` |
| BungeeCord | 1–65534 | `-Draknetify.bungee.portOverride=25570` |

### Nogai áigi

| Server čujuhus | UDP |
| --- | --- |
| `raknet;play.example.com:25580` | `play.example.com:25580` → NAT → `192.0.2.10:25570` |
| Bálvá · `192.0.2.10` | `25570/udp` |

### `config/raknetify2-compatibility.json`

Bálvá / Velocity / BungeeCord

| | JSON |
| --- | --- |
| ① ② ③ | `{"mode":"ordered"}` |
| ① ∥ ② ∥ ③ | `{"mode":"multichannel"}` |

### Simple Voice Chat

| Bálvá | Raknetify2 · UDP 25565 | Simple Voice Chat |
| --- | --- | --- |
| Fabric / Forge / NeoForge | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `config/voicechat/voicechat-server.properties` · `port=-1` |
| Spigot / Paper | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `plugins/voicechat/voicechat-server.properties` · `port=-1` |

[Simple Voice Chat · Velocity / BungeeCord](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup)

### PROXY protocol v2 · UDP

| Server čujuhus | `trustedProxies` | RakNet |
| --- | --- | --- |
| `192.0.2.10` · PROXY v2 / UDP | `["192.0.2.10"]` | ✓ |
| `192.0.2.11` · PROXY v2 / UDP | `["192.0.2.10"]` | ✗ |
| Geavaheaddji → RakNet / UDP | `["192.0.2.10"]` | ✗ |

`config/raknetify2-proxy-protocol.json`

```json
{"trustedProxies":["192.0.2.10"]}
```

### Minecraft ≥ 1.20.5 · `/transfer`

1. Bálvá A · Fabric / Forge / NeoForge · `config/raknetify2-transfers.json`

   ```json
   {"destinations":[{"host":"play.example.com","tcpPort":25565,"udpPort":25570}]}
   ```

2. Bálvá B · `play.example.com` · `server.properties` → `accepts-transfers=true`
3. Bálvá A · `/transfer play.example.com 25565 Alex` → Geavaheaddji (Alex) → RakNet · `play.example.com:25570`

### `PacketOrdering`

| | Minecraft |
| --- | --- |
| `ui` | Heivehusat |
| `entity` | Dákteriggi |
| `world_interaction` | Dávvirvuorká |
| `effects` | Partihkkalat |
| `chunk` | Blohkat |

[PacketOrdering.java](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java)

### Veršuvdna ii heive!

- Fabric · [`compatibility.json`](https://github.com/pjscruggs/raknetify2/releases) · `gameVersions` / `runtimes` / `depends`
- Forge / NeoForge / Spigot / Paper · [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases)

[Dieđit bugsaid](https://github.com/pjscruggs/raknetify2/issues)

<a name="rk-home"></a>

## Álgosiidu

<a name="rk-home--raknetify2"></a>

### Raknetify2

Raknetify2 geavaha RakNet-protokolla UDP bokte go máŋga spealli speallet Minecraft ovttas. Dat juohká diehtojohtolaga kanálaide. Juohke kanálas lea iežas páhkaid ortnet. Jus okta páhkka láhppá ovtta kanálas, sáhttet eará kanálaid páhkat johtit viidáseappot. Speallu sáhttá dasto vástidit du daguide maiddái dalle go váilevaš dieđut sáddejuvvojit ođđasit dahje máilmmi oasit sirdáset.

Raknetify2 lea sierra suorgi [Raknetify:s](https://github.com/RelativityMC/raknetify), maid ishland álggos ovdánahtii. Suorgi doalahuvvo sierra. Dat doarju Minecraft ođđaseappot veršuvnnaid, ja dan ovdánahttit bajásdoalahit fierpmádatsirdima, oktavuođaid iešguđetge vuogádagain ja buohtalasdoaibmama geahččaleami.

<a name="rk-home--get-started"></a>

### Álggat dás

1. [Dárkkis makkár Minecraft-veršuvnnat ja modat doibmet ovttas](#rk-compatibility).
2. [Vállje veršuvnna, viečča ja sajáiduhtte dan](#rk-installation).
3. Čana oktavuođa čujuhusain nugo `raknet;play.example.com`.

<a name="rk-home--server-guides"></a>

### Bagadusat servera hálddašeaddjái

- [Velocity ja BungeeCord](#rk-velocity-and-bungeecord)
- [Buollinmuvrra ja reitara heivehusat](#rk-firewall-and-router-configuration)
- [Spealliid automáhtalaš sirdašeapmi](#rk-automatic-transfers)
- [UDP viidásádden ja PROXY-protokolla](#rk-udp-forwarding-and-proxy-protocol)
- [Juoge UDP-verráha Simple Voice Chat:in](#rk-simple-voice-chat)
- [Oza ja dieđit meattáhusaid](#rk-troubleshooting)

Modaid ráhkadeaddjit sáhttet [páhkaid ortnega prográmmaráji](#rk-mod-integration) bokte almmuhit makkár Minecraft-páhkat fertejit joatkit seamma ortnegis sin iežaset heivehuvvon páhkaiguin.

<a name="rk-home--project-links"></a>

### Prošeavtta leankkat

- [Viečča](https://github.com/pjscruggs/raknetify2/releases)
- [Gáldokoda](https://github.com/pjscruggs/raknetify2)
- [Meattáhusdieđáhusat](https://github.com/pjscruggs/raknetify2/issues)
- [Huksen ja buohtalasdoaibmama iskkadeapmi](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml)

Raknetify2 geavaha [MIT-liseanssa](https://github.com/pjscruggs/raknetify2/blob/main/LICENSE) ja seailluha álgoálgosaš dahkkivuoigatvuođadieđuid. Fierpmádatkoda lea huksejuvvon Raknetify ja [netty-raknet](https://github.com/RelativityMC/netty-raknet) vuođul.

<a name="rk-installation"></a>

## Sajáiduhttin

Viečča veršuvnna [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases) siiddus. Dárkkis makkár Minecraft-veršuvnna ja modaid ládjejeaddji dat gáibida ovdal go sajáiduhtát dan.

| Gosa sajáiduhtát? | Fiila | Máhppa |
| --- | --- | --- |
| Fabric-klieanta dahje -server | `raknetify2-fabric-*.jar` | `mods` |
| Forge-klieanta dahje -server | `raknetify2-forge-*.jar` | `mods` |
| NeoForge-klieanta dahje -server | `raknetify2-neoforge-*.jar` | `mods` |
| Spigot- dahje Paper-server | `raknetify2-spigot-*.jar` | `plugins` |
| Velocity-gaskaserver | `raknetify2-velocity-*.jar` | `plugins` |
| BungeeCord-gaskaserver | `raknetify2-bungee-*.jar` | `plugins` |

Gidde klieantta dahje orusta servera ovdal go molssut dan JAR-fiilla. Váldde eret álgoálgosaš Raknetify-JAR-fiilla ja buot boarrásat Raknetify2-JAR-fiillaid seamma sajáiduhtimis ovdal go lasihat ođđa fiilla.

Klieantta máhpat gullet dan Minecraft-ovttadahkii dahje modapáhkii maid álggahat. Servera ja gaskaservera máhpat gullet aiddo dan serverii dahje gaskaserverii. Ráhkat heivvolaš máhpa jus modaid ládjejeaddji ii vel leat dan ráhkadan.

<a name="rk-installation--direct-server-connections"></a>

### Njuolga oktavuohta serverii

1. Sajáiduhtte klieantamoda mii heive du modaid ládjejeaddjái.
2. Sajáiduhtte vástideaddji servermoda, dahje Spigot/Paper-lassiprográmma serverii mii doarju dan.
3. Čuovo [Buollinmuvrra ja reitara heivehusat](#rk-firewall-and-router-configuration), vai UDP-oktavuođat bessejit serverii.
4. Álggat klieantta ja servera ođđasit.
5. Lasit serverčujuhusa nugo `raknet;play.example.com` dahje `raknet;play.example.com:25565`.

Čujuhusat main ii leat `raknet;` álggus geavahit TCP.

Jus sajáiduhtát dušše klieantamoda, de dat ii atte RakNet-doarjaga gáiddus serverii. Servera hálddašeaddji ferte fállat čatnanbáikki RakNet:a várás. Spealli guhte čatná eará olbmo serverii ii dábálaččat dárbbaš bidjat sisa boahtti johtolaga viidásáddennjuolggadusaid iežas reitarii.

<a name="rk-installation--velocity-and-bungeecord"></a>

### Velocity ja BungeeCord

Sajáiduhtte heivvolaš gaskaserverlassiprográmma ja klieantamoda. [Velocity ja BungeeCord](#rk-velocity-and-bungeecord) čilge guđet gullanheivehusat leat, mo dieđut sáddejuvvojit duogášserveriidda, gii beassá daidda ja makkár čujuhusa speallit galget geavahit.

<a name="rk-installation--a-separate-udp-listener-port"></a>

### Sierra UDP-gullanverrát

Njuolga Minecraft-serverii bijat heivvolaš Java-argumeantta dás vuolábealde. Gaskaservera hálddašeaddji geavaha [Velocity ja BungeeCord gullanheivehusaid](#rk-velocity-and-bungeecord).

| Vuogádat | Java-argumeanta | Dohkkehuvvon verráhat |
| --- | --- | --- |
| Fabric-, Forge- dahje NeoForge-server | `-Draknetify.fabric.portOverride=25570` | `1` rájes `65534` rádjái, goappašagat mielde |
| Spigot- dahje Paper-server | `-Draknetify.spigot.portOverride=25570` | `1` rájes `65535` rádjái, goappašagat mielde |

Forge ja NeoForge geavaheaba seamma gullankoda. Danin lea maiddái `fabric` sudno heivehusa nama oassin. Bija dan UDP-verráha maid háliidat `25570` sadjái.

Spigot / Paper ≥ [0.1.0-beta.1.431](https://github.com/pjscruggs/raknetify2/releases/tag/v0.1.0-beta.1.431)

Bija argumeantta ovdal `-jar` Java-gohččumis dahje bálvalanaddi JVM-argumeanttaid giettái. Álggat servera ođđasit ja atte UDP:ii lobi válljejuvvon gullanverráhas. Jus almmolaš verrát lea maiddái `25570`, čana oktavuođa čujuhusain `raknet;play.example.com:25570`. Jus reitar rievdada verráha nummara, geavat dan almmolaš verráha klieantta čujuhusas. TCP-verrát bissá seammá.

Spigot/Paperis doalaha UDP-guldaleaddji Minecraft:a TCP-guldaleaddji báikkálaš čatnančujuhusa. Dohkketmeahttun heivehus dahje anus leahkki UDP-verrát hehtte RakNet:a álggiheamis. Geahča álggahanloggas makkár čujuhussii ja verráhii UDP čatnui. Váldde argumeantta eret ja álggat ođđasit vai geavahat fas TCP-guldaleaddji verráha nummara.

Reitar dahje UDP-gaskaserver sáhttá maiddái fállat eará almmolaš UDP-verráha ja sáddet dan viidáseappot dálá guldaleaddjái nu ahte servera Java-argumeanttaid ii dárbbaš rievdadit.

<a name="rk-installation--development-builds"></a>

### Ovdánahttinveršuvnnat

Raba lihkostuvvan `main`-vuojáhusa [GitHub Actions](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml) bálvalusas ja viečča dan `Artifacts`-arkiiva. Dárbbašat GitHub-konttu vai sáhtát viežžat vuojáhusa fiillaid. Vállje JAR-fiilla arkiivvas bajábeale tabealla mielde.

<a name="rk-velocity-and-bungeecord"></a>

## Velocity ja BungeeCord

Velocity ja BungeeCord leat spealliid ja duogášserveriid gaskkas. Sajáiduhtte Raknetify2 gaskaserverii ja juohke klieantii mii áigu čatnat oktavuođa RakNet bokte.

```text
Raknetify2-klieanta --UDP--> Velocity dahje BungeeCord --TCP--> duogášserver
```

Duogášserverat eai dárbbaš Raknetify2 dán oktavuođageainnus. Dat dárbbašit ain daid modaid, lassiprográmmaid ja viidásáddendoarjaga maid du fierpmádat gáibida. Raknetify2 ii jorgal Minecraft-veršuvnnaid iige rievdat gaskaservera geavaheaddjikonttuid duođašteami.

<a name="rk-velocity-and-bungeecord--install-the-proxy-plugin"></a>

### Sajáiduhtte gaskaservera lassiprográmma

1. Dárkkis ahte dábálaš TCP-oktavuohta gaskaservera bokte doaibmá, maiddái duođašteapmi ja sirdáseapmi duogášserveris nubbái.
2. Orusta gaskaservera ja viečča heivvolaš lassiprográmma [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases) siiddus.
3. Bija `raknetify2-velocity-*-all.jar` dahje `raknetify2-bungee-*-all.jar` gaskaservera `plugins`-máhppii. Váldde boarrásat Raknetify- dahje Raknetify2-lassiprográmmaid dan máhpas eret.
4. Sajáiduhtte heivvolaš Raknetify2-klieantamoda [sajáiduhttinbagadusa](#rk-installation) mielde.
5. Dárkkis vuolábeale gullanheivehusaid, álggat gaskaservera ođđasit ja geahča loggas jus RakNet-guldaleaddji dieđiha meattáhusaid.
6. Atte almmolaš UDP-johtolahkii lobi čatnat gaskaserverii ja ráddje beasama duogášserveriid speallanverráhiidda nu go čilgejuvvo [buollinmuvrra ja reitara heivehusain](#rk-firewall-and-router-configuration--velocity-or-bungeecord).

Geavat klieanttas ja gaskaserveris Raknetify2-veršuvnnaid mat heivejit oktii. Geahča [Oktiiheiveapmi](#rk-compatibility) ovdal go lakta iešguđetge veršuvnnaid.

<a name="rk-velocity-and-bungeecord--velocity"></a>

### Velocity

Heivehus `bind` fiillas `velocity.toml` vállje Minecraft:a gullančujuhusa ja TCP-verráha Velocity várás. Raknetify2 geavaha dábálaččat seamma verráhanummara UDP:ii. Merkošat `[servers]` vuolde namahit duogášserveriid. Divtte daid čujuhit duogášserveriid TCP-čujuhusaide. Geahča [Velocity:a heivehusaid čilgehusa](https://docs.papermc.io/velocity/configuration/).

Sierra UDP-verráha várás lasit dán JVM-argumeantta Velocity álggahangohččumii ovdal `-jar`:

```text
-Draknetify.velocity.portOverride=25570
```

Bija válljejuvvon verráha `25570` sadjái. Dat rievdada RakNet:a UDP-verráha ja doalaha Velocity:a TCP-verráha ja duogášserveriid čujuhusaid. Álggat Velocity ođđasit rievdadeami maŋŋá.

Heivet speallidieđuid viidásáddema sihke Velocity:ii ja dan duogášserveriidda. Geavat ođđa viidásáddenvuogi jus duogášservera prográmma doarju dan, ja doala suollemas čoavdaga čiegus. Čuovo duogášservera iežas bagadusa [Velocity:a speallidieđuid viidásáddenbagadusas](https://docs.papermc.io/velocity/player-information-forwarding/). Doala duogášservera buollinmuvrra ráddjehusaid anus seammás.

<a name="rk-velocity-and-bungeecord--bungeecord"></a>

### BungeeCord

BungeeCord:a `config.yml`-fiillas muitala `host` juohke `listeners`-merkoša vuolde makkár Minecraft-čujuhusas ja TCP-verráhas guldaluvvo. Raknetify2 lasiha dábálaččat UDP seamma nummarii. `servers`-merkošat sisttisdollet duogášserveriid TCP-čujuhusaid. Geahča [BungeeCord:a heivehusbagadusa](https://www.spigotmc.org/wiki/bungeecord-configuration-guide/).

Sierra UDP-verráha várás lasit dán JVM-argumeantta BungeeCord:a álggahangohččumii ovdal `-jar`:

```text
-Draknetify.bungee.portOverride=25570
```

Heivehus lea oktasaš olles gaskaserverprosessii. Jus máŋga Minecraft-guldaleaddji leat, dárkkis álggahanloggas gosa RakNet duođaid čatná ovdal go lasihat buollinmuvrra njuolggadusaid. Álggat BungeeCord ođđasit rievdadeami maŋŋá.

Doala konttuid duođašteami anus gaskaserveris. Spigot-duogášserveriid várás [BungeeCord:a IP-viidásáddenbagadus](https://www.spigotmc.org/wiki/bungeecord-ip-forwarding/) čilge ahte `ip_forward: true` bidjojuvvo gaskaserverii ja `settings.bungeecord: true` duogášserverii. Dušše viidásádden ii hehtte olbmo čatnamis njuolga duogášserverii. Ráddje beasama [buollinmuvrrabagadusa](#rk-firewall-and-router-configuration--velocity-or-bungeecord) mielde.

<a name="rk-velocity-and-bungeecord--choose-the-address-players-use"></a>

### Vállje čujuhusa maid speallit geavahit

Goappašat gaskaserverheivehusat dohkkehit verráhiid `1` rájes `65534` rádjái. Dohkketmeahttun árvvut hilgojuvvojit, nappo dárkkis álggahanloggas man UDP-verráhii čatnui. Váldde argumeantta eret ja álggat ođđasit vai geavahat fas Minecraft-guldaleaddji verráhanummara.

Speallit čatnet oktavuođa gaskaservera almmolaš DNS-nammii ja UDP-verráhii, ovdamearkka dihte `raknet;play.example.com:25570`. Jus reitar rievdada verráhanummariid, geavat dan almmolaš UDP-verráha klieantta čujuhusas. Čujuhusat main ii leat `raknet;` álggus joatket gaskaservera TCP-guldaleaddji geavaheami.

Doala Query:a, Geyser:a ja eará UDP-bálvalusaid iežaset sierra UDP-verráhiin. Eará TCP-verrát ii čoavdde guovtti UDP-socket:a riiddu.

<a name="rk-velocity-and-bungeecord--voice-chat-and-additional-udp-forwarding"></a>

### Jietnachátta ja UDP viidásádden

Simple Voice Chat geavaha iežas gaskaserverlassiprográmma ja UDP-verráha Velocity:s ja BungeeCordas. Čuovo [Voice Chat:a gaskaserverbagadusa](#rk-simple-voice-chat--other-udp-services-and-proxies).

Jus sierra UDP-gaskabálvalus lea du Minecraft-gaskaservera ovddabealde ja sádde PROXY-protokolla v2 oaivvegiid guldaleaddjái, heivet Raknetify2 [UDP viidásáddema ja PROXY-protokolla](#rk-udp-forwarding-and-proxy-protocol) mielde. Velocity dahje BungeeCord sajáiduhttin okto ii gáibit dán heivehusa.

<a name="rk-velocity-and-bungeecord--check-the-connection"></a>

### Geahččal oktavuođa

Geahččal Raknetify2-klieanttain báikkálaš fierpmádaga olggobealde. Čana oktavuođa gaskaservera bokte, molsso duogášservera ja dárkkis ahte spealli identitehta ja vuoigatvuođat leat ain rievttes.

- Jus TCP doaibmá gaskaservera bokte muhto RakNet:a vuordináigi nohká, dárkkis gaskaservera UDP-guldaleaddji, almmolaš verráha, IPv4- ja IPv6-geainnuid ja buollinmuvrra njuolggadusaid.
- Jus oktage sirdinvuohki ii doaimma go gaskaserver čatná oktavuođa duogášserverii, dárkkis duogášservera TCP-čujuhusa, beassannjuolggadusaid ja speallidieđuid viidásáddema heivehusaid.
- Jus gaskaserver dieđiha ahte UDP-verrát lea anus, iskkat lea go Query, Geyser, jietnagaskaserver dahje muhtun eará proseassa juo čadnon dasa.

Dieđáhussii galget mielde sihke gaskaservera ja duogášservera loggat seamma čatnangeahččaleamis. [Meattáhusaid ohcan](#rk-troubleshooting--report-a-bug) čilge makkár veršuvdnadieđuid galggat lasihit.

<a name="rk-firewall-and-router-configuration"></a>

## Buollinmuvrra ja reitara heivehusat

Dát bagadus lea servera hálddašeaddjái. Raknetify2 dárbbaša doaimmalaš UDP-geainnu dan serverii dahje gaskaserverii mii vuostáiváldá RakNet-oktavuođaid. Dábálaččat geavahuvvo seamma verráhanummar go Minecraft:a TCP-guldaleaddjis.

Jus speallit leat seamma báikkálaš fierpmádagas, geavat servera báikkálaš čujuhusa ja atte UDP:ii lobi mannat dihtora buollinmuvrra čađa. Reitar ferte sáddet verráha viidáseappot jus Interneahta johtolat ferte mannat du reitara IPv4-NAT:a čađa.

<a name="rk-firewall-and-router-configuration--choose-the-destination-and-port"></a>

### Vállje ulbmila ja verráha

<a name="rk-firewall-and-router-configuration--direct-server"></a>

#### Njuolga server

Sádde almmolaš UDP-johtolaga dan dihtorii mas Minecraft-server Raknetify2:in doaibmá. Ulbmilverrát lea servera RakNet-guldaleaddji UDP-verrát. Atte verráhii lobi dihtora iežas buollinmuvrras. Doala dálá TCP-geainnu dábálaš Minecraft-oktavuođaid várás.

Jus Raknetify2 guldala ovdamearkka dihte UDP-verráhas `25570`, sádde almmolaš UDP-verráha johtolaga viidáseappot servera báikkálaš čujuhussii verráhii `25570`. Servera TCP-verrát sáhttá bissut nummaris `25565`. Geahča [njuolga servera gullanheivehusaid](#rk-installation--a-separate-udp-listener-port) jus háliidat eará UDP-verráha.

<a name="rk-firewall-and-router-configuration--velocity-or-bungeecord"></a>

#### Velocity dahje BungeeCord

Sádde almmolaš UDP-johtolaga dan dihtorii mas Velocity dahje BungeeCord doaibmá Raknetify2-gaskaserverlassiprográmmain. Vállje ulbmilii gaskaservera RakNet-UDP-guldaleaddji. Doala gaskaservera almmolaš TCP-geainnu dábálaš Minecraft-oktavuođaid várás.

Gaskaserver čatná duogášserveriidda TCP bokte. Raknetify2 sajáiduhttin gaskaserverii ii gáibit duogášserveriid UDP-speallanverráhiid rahpama spealliide.

| Oktavuohta | Beassan maid galgá lobihit |
| --- | --- |
| Speallis gaskaserverii | Almmolaš UDP RakNet-guldaleaddjái ja almmolaš TCP-guldaleaddji mii juo doaibmá |
| Gaskaserveris duogášserveriidda | Duogášserveriid Minecraft-TCP-verráhat, dušše válljejuvvon gaskaserverdihtoriid olámuttus |
| Speallis njuolga duogášservera speallanverráhiidda | Doala giddon, maiddái IPv6 bokte |

Jus gaskaserver ja duogášserverat doibmet njuolga ovtta dihtoris maid don hálddašat, sáhttet duogášserveriid guldaleaddjit geavahit loopback-čujuhusaid. Heivet gaskaservera olahit daid doppe. Jus leat máŋggat dihtorat, geavat buollinmuvrra dahje earuhuvvon priváhta fierpmádaga nu ahte dušše gaskaserverdihtorat besset TCP bokte duogášserveriidda. Kontenarat ja olggobeale hálddašuvvon dihtorat dárbbašit vástideaddji ráddjehusaid iežaset fierpmádagas. Geahča [Velocity:a duogášserveriid sihkarvuođabagadusa](https://docs.papermc.io/velocity/security/) ja [BungeeCord:a buollinmuvrrabagadusa](https://www.spigotmc.org/wiki/firewall-guide/).

Speallidieđuid viidásádden ja buollinmuvrra ráddjehusat doibmet ovttas. Njuolga oktavuohta duogášserverii sáhttá garvit gaskaservera sisačálihandárkkistusa. Lassiprográmma, viidásáddenheivehusaid ja sierra UDP-verráha birra čuovo [Velocity ja BungeeCord](#rk-velocity-and-bungeecord).

<a name="rk-firewall-and-router-configuration--public-and-local-port-numbers"></a>

#### Almmolaš ja báikkálaš verráhanummarat

Almmolaš verráhas ja gullanverráhas sáhttá leat iešguđet nummar jus reitar molsu nummara daid gaskkas:

| Heivehus | Verrát maid galgá geavahit |
| --- | --- |
| Serverčujuhus klieanttas | Almmolaš UDP-verrát |
| Reitara viidásáddennjuolggadusa olgguldas verrát | Almmolaš UDP-verrát |
| Reitara viidásáddennjuolggadusa siskkáldas verrát | RakNet-guldaleaddji UDP-verrát |
| Dihtora buollinmuvrra báikkálaš verrát | RakNet-guldaleaddji UDP-verrát |

<a name="rk-firewall-and-router-configuration--ipv4-port-forwarding"></a>

### IPv4-verráhiid viidásádden

Jus server lea IPv4-reitara duohken:

1. Oza dan dihtora báikkálaš IPv4-čujuhusa mii vuostáiváldá RakNet-oktavuođaid. Geavat DHCP-várrema dahje heivvolaš fásta čujuhusa vai viidásáddennjuolggadus ain čujuha seamma dihtorii.
2. Lasit UDP-viidásáddennjuolggadusa dan almmolaš verráhii maid speallit áigot geavahit.
3. Bija ulbmilii dan dihtora báikkálaš čujuhusa ja RakNet-guldaleaddji UDP-verráha.
4. Atte sisa boahtti UDP:ii lobi gullanverráhas dihtora buollinmuvrras.

Server mii guldala UDP-verráhas `25565` sáhttá ovdamearkka dihte geavahit njuolggadusa mas almmolaš verrát lea `25565`, ulbmilčujuhus `192.168.1.100` ja ulbmilverrát `25565`. Bija iežat servera duohta báikkálaš čujuhusa ovdamearkka čujuhusa sadjái.

Doala dálá TCP-njuolggadusa dábálaš Minecraft-oktavuođaid várás. Njuolggadus dušše TCP:ii ii sádde UDP viidáseappot.

<a name="rk-firewall-and-router-configuration--when-forwarding-still-fails"></a>

#### Jus viidásádden ain ii doaimma

Dárkkis geavaha go eará reitar dahje du interneahttafálaldahkki NAT ovdal go johtolat olle du reitarii. Jus hálddašat guokte reitara, fertet heivehit goappašiid. Jus fálaldahkki geavaha carrier-grade NAT, jeara sáhtášii go son fállat almmolaš IPv4-čujuhusa dahje geavat bálvalusa dahje tunnealla mii doarju sisa boahtti UDP. Du iežat reitara njuolggadus ii sáhte heivehit fálaldahkki NAT:a. [TP-Link:a bagadus verráhiid viidásáddema birra](https://www.tp-link.com/us/support/faq/1379/) čilge almmolaš WAN-čujuhusa gáibádusa.

<a name="rk-firewall-and-router-configuration--ipv6-firewall-rules"></a>

### IPv6-buollinmuvrra njuolggadusat

Atte válljejuvvon UDP-verráhii lobi sihke reitara IPv6-buollinmuvrras ja dihtora buollinmuvrras. Geavat ulbmilii dan dihtora IPv6-čujuhusa mii vuostáiváldá RakNet-oktavuođaid.

Dárkkis ahte DNS-nama IPv6-čujuhus čujuha dan dihtorii. Jus IPv6-čujuhus rievdá, ođasmahte DNS-merkoša ja buot buollinmuvrranjuolggadusaid mat namahit dan čujuhusa.

DNS-namma mii almmuha sihke IPv4- ja IPv6-čujuhusa dárbbaša doibmi geainnu juohke almmuhuvvon čujuhussii. Dárkkis goappašiid njuolggadusjoavkkuid jus okta spealli beassá oktavuhtii muhto nubbi ii beasa.

Jus IPv4-viidásádden rievdada verráhanummara, dárkkis ahte verrát maid speallit čállet olaha maiddái IPv6-guldaleaddji. IPv4-verráha molsun ii heivet IPv6-geainnu.

<a name="rk-firewall-and-router-configuration--hosting-providers-and-tunnels"></a>

### Serverbálvalusat ja tunneallat

Bálvalanaddi dahje tunnealla ferte doarjut UDP dan almmolaš čujuhusas ja verráhas maid attát spealliide. Dárkkis juhkkojuvvon verráhiid ja fierpmádaga buollinmuvrra njuolggadusaid ja maiddái servera iežas buollinmuvrra.

Jus liige UDP-gaskaserver sádde klieanttaid čujuhusaid viidáseappot PROXY-protokolla v2 bokte, čuovo [UDP viidásáddema ja PROXY-protokolla](#rk-udp-forwarding-and-proxy-protocol). Dušše luohttevaš gaskaserver galgá beassat dan UDP-guldaleaddjái mii vuostáiváldá dieđuid.

<a name="rk-firewall-and-router-configuration--check-the-connection"></a>

### Geahččal oktavuođa

Čana oktavuođa servera báikkálaš fierpmádaga olggobealde ođasmahttojuvvon Raknetify2-klieanttain. Geavat čujuhusa nugo `raknet;play.example.com:25565` ja bija dasa almmolaš UDP-verráha.

Geahččal geainnu duohta RakNet-oktavuođain. Jus UDP-skánnen ii oaččo vástádusa, de boađus ii leat álo čielggas. Doibmi bálvalus sáhttá hilgut testapáhka maid dat ii dovdda. [Nmap:a UDP-skánnenbagadus](https://nmap.org/book/scan-methods-udp-scan.html) čilge dán.

Lihkostuvvan TCP-oktavuohta duođašta dušše TCP-geainnu. Jus RakNet:a vuordináigi nohká, dárkkis guldaleaddji, viidásáddema ulbmila, UDP-verráha ja buollinmuvrra njuolggadusaid [meattáhusaid ohcanbagadusa](#rk-troubleshooting) mielde.

<a name="rk-compatibility"></a>

## Oktiiheiveapmi

Dárkkis aiddo dan veršuvnna oktiiheiveami maid viežžat. Ovdánahttinsuorggis sáhttá leat doarjja mii ii leat vel almmuhuvvon veršuvnnas.

<a name="rk-compatibility--minecraft-and-java-versions"></a>

### Minecraft- ja Java-veršuvnnat

Fabric várás viečča `compatibility.json` seamma almmuheamis go JAR-fiilla. Oza du Minecraft-veršuvnna `gameVersions` namahusas. Dárkkis dan maŋŋá `depends`-gáibádusaid heivvolaš merkošis `runtimes` vuolde. JSON-fiila lea geahččama várás. Dan ii dárbbaš bidjat `mods`-máhppii.

Forge, NeoForge ja Spigot/Paper: dárkkis veršuvdnagáibádusaid fiillas ja dan viežžansiiddus. Doarjja ovtta modaid ládjejeaddjái ii duođaš ahte dat doaibmá maiddái eará ládjejeaddjiin.

Raknetify2 nammaduvvon Java-veršuvdna lea vuolimuš lohpejuvvon veršuvdna. Minecraft dahje modaid ládjejeaddji sáhttá gáibidit ođđaseappo veršuvnna. Vállje Java-veršuvnna mii deavdá buot golbma gáibádusa.

<a name="rk-compatibility--client-and-server-versions"></a>

### Klieantta ja servera veršuvnnat

Geavat jus vejolaš seamma Raknetify2-veršuvnna klieanttas ja serveris dahje gaskaserveris mii vuostáiváldá oktavuođa. Loga veršuvdnadieđáhusa ovdal go seaguhat iešguđet veršuvnnaid. Krypterejuvvon RakNet-oktavuođat gáibidit doarjaga duođaštuvvon krypterenprotokollii goappašiin gežiin. Álgoálgosaš Raknetify ja dan protokolla ovdalaš Raknetify2-veršuvnnat eai sáhte dahkat dákkár krypterejuvvon oktavuođaid ođasmahttojuvvon nuppi beallái.

Raknetify2 sirdá Minecraft:a dálá speallanprotokolla. Iešguđet Minecraft-veršuvnnaid čatnamii dárbbašat heivvolaš protokollajorgaleaddji.

<a name="rk-compatibility--other-mods"></a>

### Eará modat

[Huksenbargu](https://github.com/pjscruggs/raknetify2/blob/main/.github/workflows/build.yml) geahččala Raknetify2 ovttas Polymer, Krypton, PacketFixer ja Fast IP Ping:in. Geahččaleamit gusket daidda veršuvnnaide ja buohtalastimiidda mat leat das válljejuvvon. Dárkkis veršuvnna huksenbohtosiid go dutkat dihto ovttastahttima.

Jus meattáhus lea stuorát modapáhkas, čuovo [meattáhusaid ohcanbagadusa](#rk-troubleshooting). Merke buot modaid olles veršuvdnanummariid du dieđáhussii.

<a name="rk-ordered-mode"></a>

## Bistevaš ortnega doaibmanvuohki

<a name="rk-ordered-mode--ordered-mode"></a>

### Bistevaš ortnega doaibmanvuohki

Dábálaččat sáhttet sorjjasmeahttun páhkakanálat joatkit go okta kanála vuordá váilevaš dieđuid. Bistevaš ortnega doaibmanvuogis buot Minecraft-páhkat mannet ovtta kanála bokte. Jus okta páhkka váilu, buot maŋit páhkat seamma guvlui vurdet dassážii go dat sáddejuvvo ođđasit. Nu báhcá ortnet maid muhtun boasttuspeallama eastadeaddji prográmmat vurdet. Eará speallanjohtolat ferte maiddái vuordit dan áigge.

<a name="rk-ordered-mode--enabling-ordered-mode"></a>

### Bija bistevaš ortnega doaibmanvuogi atnui

1. Sajáiduhtte Raknetify2-veršuvnna mii doarju dán doaibmanvuogi serverii dahje gaskaserverii mii vuostáiváldá RakNet-oktavuođaid ja juohke RakNet-klientii.
2. Ráhkat `config/raknetify2-compatibility.json` dan servera dahje gaskaservera bargomáhpa vuođul. Ráhkat `config`-máhpa jus dat ii gávdno.
3. Lasit dán:

   ```json
   {"mode": "ordered"}
   ```

4. Álggat servera dahje gaskaservera ođđasit.

Klieanttat čuvvot servera heivehusa automáhtalaččat. Speallit eai dárbbaš ráhkadit iežaset heivehusfiilla dahje rievdadit sin RakNet-serverčujuhusa.

Buot Minecraft-páhkat geavahit ovtta luohtehahtti kanála bistevaš ortnegis juohke guvlui. Maiddái páhkajoavkkuid rádjemearkkat ja máilmmi lonuheapmi mannet seamma kanálas.

<a name="rk-ordered-mode--proxy-setups"></a>

### Gaskaserverheivehusat

Go speallit čatnet oktavuođa Velocity dahje BungeeCord bokte, de heivet bistevaš ortnega gaskaserverii, vaikko boasttuspeallama eastadeaddji prográmma doaibmá duogášserveris.

Heivehus gusto maiddái go duogášserver molsojuvvo. Dán doaibmanvuogis gaskaserver sádde duogášservera keepalive-jearaldagaid duohta klieantii dan sadjái go vástidivččii ieš.

<a name="rk-ordered-mode--checking-the-setting"></a>

### Dárkkis heivehusa

Vuosttaš RakNet-oktavuođa áigge konsolla dieđiha:

```text
Raknetify2 compatibility: ordered (updated clients required, genuine acknowledgements)
```

Jus goappašat bealit leat soahpan doaibmanvuogi birra, loggii čállojuvvo maiddái `ordered compatibility negotiated` ja dan maŋŋá nuppi beali čujuhus.

Doala boasttuspeallama eastadeaddji dárkkistusaid anus ja geahččal iežat heivehusaid.

<a name="rk-ordered-mode--older-clients"></a>

### Boarrásat klieanttat

RakNet-klieanttat mat eai doarjjo bistevaš ortnega doaibmanvuogi eai sáhte čatnat oktavuođa serverii mii gáibida dan. Ođasmahte Raknetify2 daid klieanttaid alde, dahje čana oktavuođa servera dahje gaskaservera dábálaš TCP-čujuhussii ja verráhii almmá `raknet;`-álggu haga.

<a name="rk-ordered-mode--returning-to-multichannel-mode"></a>

### Máhca máŋggakanálii

Rievdat fiilla siskkobeali ná:

```json
{"mode": "multichannel"}
```

Álggat das maŋŋá servera dahje gaskaservera ođđasit. Jus válddát fiilla eret ja álggahat ođđasit, geavahuvvo fas máŋggakanálavuohki.

<a name="rk-ordered-mode--configuration-problems"></a>

### Heivehusmeattáhusat

Fiillas galgá leat juste okta heivehus, man namma lea `mode`. Dan árvu lea `"ordered"` dahje `"multichannel"`. Stuora ja smávva bustávat leat iešguđet árvvus.

Jus fiila ii dohke dahje dan ii sáhte lohkat, RakNet-oktavuođat hilgojuvvojit. Divo fiilla ja álggat proseassa ođđasit.

Jus konsolla ain dieđiha `multichannel`, dárkkis ahte fiila lea dan servera dahje gaskaservera bargomáhpas mii vuostáiváldá RakNet-oktavuođa. Álggat aiddo dan proseassa ođđasit.

<a name="rk-automatic-transfers"></a>

## Spealliid automáhtalaš sirdašeapmi

Fabric-, Forge- ja NeoForge-serverat sáhttet válljet RakNet:a go dat sirdet klieantta mii doarju sirdašumi heivehuvvon ulbmilii. Dat geavahit Minecraft:a iežas sirdinčoavdosa mii bođii [Java Edition 1.20.5:s](https://feedback.minecraft.net/hc/en-us/articles/26136167989005-Minecraft-Java-Edition-1-20-5-Armored-Paws). Dárkkis ahte du Raknetify2-veršuvdna doarju Minecraft-veršuvnna ja modaid ládjejeaddji goappašiin gežiin.

Sajáiduhtte Raknetify2 sáddi serverii ja klieantii. Ulbmil ferte fállat heivvolaš RakNet-guldaleaddji ja váldit vuostá sisa boahtti Minecraft-sirdašumiid.

Dát heivehusat gusket sirdašumiide maid golbma bajábealde namuhuvvon modaid ládjejeaddji sáddejit. Spigot/Paper-, Velocity- ja BungeeCord-lassiprográmmat eai loga dán sirdinfiilla.

<a name="rk-automatic-transfers--configure-the-sending-server"></a>

### Heivet sáddi servera

Ráhkat `config/raknetify2-transfers.json` sáddi servera máhppii:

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

Bija iežat ulbmila DNS-nama ja verráhiid ovdamearkka sadjái, ja álggat sáddi servera ođđasit. Lasit eará ulbmiliid seamma listui.

| Gieddi | Mearkkašupmi |
| --- | --- |
| `host` | Ulbmila DNS-namma dahje IP-čujuhus, almmá sirdinprotokolla álggumerkka ja verráha haga |
| `tcpPort` | Ulbmilverrát álgoálgosaš sirdinjearaldagas |
| `udpPort` | Almmolaš RakNet-verrát masa sirdojuvvon klieanta galgá čatnat oktavuođa |

TCP- ja UDP-verráha nummarat sáhttet leat seammát. Jus reitar molsu UDP-verráha, geavat almmolaš verráha dán fiillas. Čále verráhiid JSON-loguid hámis.

Sádde sirdašumiid ulbmila dábálaš DNS-nammii ja TCP-verráhii. Raknetify2 dárkkista dieđiha go klieanta ahte dat doarju automáhtalaš sirdašumiid. Jus klieanta doarju daid ja ulbmil heive, vállje Raknetify2 heivehuvvon UDP-verráha. Eará klieanttat ja ulbmilat mat eai heive dollet álgoálgosaš sirdinčujuhusa.

Oktiiheiveami dárkkistus geavaha sirdinjearaldaga DNS-nama ja TCP-verráha. Stuora ja smávva bustávat, čuokkis DNS-nama loahpas ja seamma IPv6-čujuhusa vástideaddji čállinvuogit gieđahallojuvvojit seamma ládje. DNS-ohcan ii geavahuvvo. Guokte sierra nama mat čujuheaba seamma čujuhussii dárbbašeaba goabbáge iežas merkoša. Buotmearkkat (wildcards) eai dohkke.

<a name="rk-automatic-transfers--destination-setup"></a>

### Heivet ulbmila

Jus ulbmil geavaha Minecraft:a `server.properties`-fiilla, bija `accepts-transfers=true` ja álggat dan ođđasit. Ulbmila gaskaserveris sáhttá leat iežas sirdinheivehus. Dábálaččat hilgu Minecraft sisa boahtti sirdašumiid, maiddái go njuolga čatnan doaibmá.

Ulbmila RakNet-guldaleaddji, almmolaš UDP-viidásádden ja dihtora buollinmuvra galget juo leat heivehuvvon. Sáddi servera sirdinfiila vállje čujuhusa mii sáddejuvvo klieantii.

Dárkkis sihke ulbmila IPv4- ja IPv6-geainnu jus DNS-namma almmuha goappašat čujuhusšlájaid. Geahččal dábálaš njuolga RakNet-oktavuođa ulbmilii ovdal go guorahalat automáhtalaš sirdašumiid.

Doala ulbmila sisačálihan- ja beassandárkkistusaid anus. Dát heivehus ii atte spealliide beassanvuoigatvuođa iige buhtte servera duođašteami.

<a name="rk-automatic-transfers--configuration-errors-and-disabling"></a>

### Heivehusmeattáhusat ja jáddadeapmi

Váilevaš gieddi, amas gieddi, dohkketmeahttun verrát dahje guovtte geardde merkojuvvon ulbmil daguha heivehusmeattáhusa álggahanáigge. Oza meattáhusa servera loggas, divo JSON-fiilla ja álggat ođđasit.

Jus háliidat jáddadit automáhtalaš válljema, váldde heivehusfiilla eret dahje geavat `{"destinations": []}` ja álggat sáddi servera ođđasit. Sirdinjearaldagat dollet álgoálgosaš čujuhusaid.

<a name="rk-udp-forwarding-and-proxy-protocol"></a>

## UDP viidásádden ja PROXY-protokolla

UDP-gaskaserver sáhttá sáddet RakNet-johtolaga viidáseappot ja doalahit klieantta álgoálgosaš čujuhusa PROXY-protokolla v2 bokte. Bija dán atnui go du guldaleaddji ovddabeale UDP-gaskaserver sádde daid oaivvegiid. Reitara dábálaš verráhiid viidásádden ii dárbbaš dan.

Serveris dahje Minecraft-gaskaserveris mii vuostáiváldá viidásáddejuvvon UDP-johtolaga, ráhkat `config/raknetify2-proxy-protocol.json`:

```json
{
  "trustedProxies": ["192.0.2.10"]
}
```

Bija UDP-gaskaservera duohta gáldo-IP-čujuhusa dahje CIDR-guovllu maid ieš hálddašat ovdamearkka sadjái. Čujuhus ferte seammá go dat maid vuostáiváldi guldaleaddji oaidná vejolaš NAT:a maŋŋá. IPv4- ja IPv6-čujuhusat dohkkehuvvojit njuolga čállojuvvon. DNS-namat hilgojuvvojit. Álggat vuostáiváldi servera dahje gaskaservera ođđasit.

Heivet sáddi gaskaservera sáddet PROXY-protokolla v2 oaivvegiid UDP-páhkaiguin. Raknetify2 váldá vuostá viidásáddejuvvon klieanttaid čujuhusaid dušše listui merkojuvvon gálduin. Go heivehus lea anus, njuolga RakNet-oktavuođat almmá dakkár oaivvegiid haga hilgojuvvojit. TCP-guldaleaddji doalaha dálá heivehusaid.

<a name="rk-udp-forwarding-and-proxy-protocol--trust-and-access"></a>

### Luohttámuš ja beassan

Juohke listui merkojuvvon gaskaserverii luohttejuvvo klieanttaid čujuhusaid almmuheapmái. Ráddje beasama duogášservera UDP-verráhii buollinmuvrras vai dušše dihto gaskaserver beassá dasa. Doala luohttevaš čujuhusguovlluid nu gáržžisin go du fierpmádat diktá.

Fiillas oažžu leat dušše `trustedProxies`, ja das galgá leat unnimusat okta merkoš. Guorus listu lea meattáhus. Jus fiila ii dohke, RakNet-guldaleaddji ii álgge.

Váldde fiilla eret ja álggat guldaleaddji ođđasit de beasat fas geavahit njuolga UDP-oktavuođaid. Ođasmahte gaskaservera viidásáddenheivehusaid ja buollinmuvrra njuolggadusaid ođđa geainnu mielde seamma áigge.

Jus oktavuođat eai doaimma maŋŋá go bidjet heivehusa atnui, dárkkis gaskaservera duohta gáldočujuhusa duogášserveris ja heivehuvvon luohttevaš čujuhusguovllu. Dárkkis maiddái sádde go gaskaserver PROXY-protokolla v2 oaivvegiid UDP-páhkaiguin.

Minecraft-gaskaservera sajáiduhttima ja duogášserveriid heivehusaid várás čuovo [Velocity ja BungeeCord](#rk-velocity-and-bungeecord).

<a name="rk-simple-voice-chat"></a>

## Simple Voice Chat

Raknetify2 sáhttá juogadit servera UDP-guldaleaddji Simple Voice Chat:in Fabricas, Forges, NeoForges, Spigotis ja Paperis.

Sajáiduhtte Simple Voice Chat serverii ja juohke klieantii mii háliida geavahit jietnachátta. Čuovo [dan serverbagadusa](https://modrepo.de/minecraft/voicechat/wiki/server_setup) eará heivehusaid várás.

Geavat Raknetify2-fiilii servera bajimus dási `config`-máhpa, maiddái Spigot/Paperis. Simple Voice Chat:a iežas fiila bissá vuolábealde namuhuvvon vuogádatguovdasaš báikkis.

<a name="rk-simple-voice-chat--share-the-gameplay-port"></a>

### Juoge speallanverráha

1. Ráhkat `config/raknetify2-voicechat.json` servera máhppii ja čále dán fiilii:

   ```json
   {"enabled": true}
   ```

2. Bija `port=-1` Simple Voice Chat:a serverheivehusaide. Serveris mas leat modat fiila lea `config/voicechat/voicechat-server.properties`. Spigot/Paperis dat lea `plugins/voicechat/voicechat-server.properties`.
3. Divtte `bind_address` báhcit guorusin jus okta heivvolaš RakNet-guldaleaddji gávdno. Jus serveris leat máŋga guldaleaddji seamma UDP-verráhas, bija dan guldaleaddji báikkálaš čujuhusa maid háliidat juogadit.
4. Álggat servera ođđasit ja čađat `/voicechat test <PLAYERNAME>` spealli várás gii lea juo oktavuođas.

Jus RakNet-guldaleaddji geavaha eará verráha go Minecraft, bija jietnacháhta `port` njuolga dan báikkálaš UDP-verráhii `-1` sadjái. Ovdamearkka dihte RakNet-guldaleaddji báikkálaš UDP-verráhas `25570` dárbbaša `port=25570`.

Heivet `voice_host` go klieanttat dárbbašit eará almmolaš čujuhusa dahje verráha. Jus reitar sádde almmolaš UDP `25580` viidáseappot báikkálaš UDP-verráhii `25570`, geavat `port=25570` ja `voice_host=play.example.com:25580`. Almmolaš čujuhus gullá `voice_host`-heivehussii. `bind_address` vállje báikkálaš guldaleaddji.

Raknetify2 fállá juogaduvvon UDP-socket:a Simple Voice Chat:a API bokte. Simple Voice Chat gieđahallá jietnacháhta duođašteami ja krypterema. Speallit sáhttet geavahit jietnachátta vaikko speallanoktavuohta geavaha TCP dahje RakNet.

<a name="rk-simple-voice-chat--other-udp-services-and-proxies"></a>

### Eará UDP-bálvalusat ja gaskaserverat

Doala Query ja Geyser sierra UDP-verráhiin. Socket:a juogadanoktavuohta doarju dušše Simple Voice Chat:a.

Oktavuohta ii juoge jietnagaskaservera socket:a Velocity:s iige BungeeCordas. Čuovo [Simple Voice Chat:a gaskaserverbagadusa](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup) ja atte jietnagaskaserverii sierra UDP-verráha. Go geavahat almmolaš jietnagaskaserverlassiprográmma, bija vejolaš almmolaš `voice_host` gaskaservera jietnaheivehusaide. Lassiprográmma ii vuhtii válde duogášserveriid `voice_host`-heivehusaid.

Dábálaš UDP-tunnealla várás bija `voice_host` dan almmolaš DNS-nammii ja UDP-verráhii mat sáddejit viidáseappot dán serverii.

<a name="rk-simple-voice-chat--disable-sharing-or-resolve-a-socket-conflict"></a>

### Jáddat juogadeami dahje čoavdde socket-riiddu

Jus loggas čuožžu `No RakNet listener matches the voice bind address and port`, dárkkis ahte RakNet álggahuvvui riekta ja ahte jietnaverrát ja čatnančujuhus heiveba báikkálaš guldaleaddjái.

Jus loggas čuožžu `Multiple RakNet listeners match the voice bind address`, vállje ovtta dihto heivvolaš báikkálaš čujuhusa `bind_address`-heivehussii ja álggat ođđasit.

Dušše okta Simple Voice Chat-lassiprográmma sáhttá fállat dan UDP-socket:a. Jus álggahanáigge dieđihuvvo ahte eará lassiprográmma juo fállá socket:a, vállje makkár socket-čatnama háliidat geavahit.

Jáddat Raknetify2-čatnama bidjamiin `{"enabled": false}` dan jietnaheivehusaide dahje váldde dan fiilla eret. Atte Simple Voice Chat:ii sierra UDP-verráha, ođasmahte buollinmuvrra dahje viidásáddema njuolggadusaid ja álggat servera ođđasit.

<a name="rk-troubleshooting"></a>

## Meattáhusaid ohcan

<a name="rk-troubleshooting--tcp-works-but-raknet-times-out"></a>

### TCP doaibmá muhto RakNet ii oaččo vástádusa

Dárkkis dáid dán ortnegis:

1. Klieanttas lea Raknetify2-moda mii heive dan modaid ládjejeaddjái ja Minecraft-veršuvdnii.
2. Serveris dahje gaskaserveris mii vuostáiváldá oktavuođa lea Raknetify2 sajáiduhttojuvvon ja álggahuvvon almmá gullanmeattáhusa haga.
3. Čujuhus álgá `raknet;`-merkkain ja geavaha almmolaš UDP-verráha.
4. Serverbálvalusa fálli, reitar ja dihtora buollinmuvra buohkat diktet UDP:ii mannat dan verráha čađa.
5. DNS-nama IPv4- ja IPv6-čujuhusat jođihit rievttes dihtorii ja daid buollinmuvrranjuolggadusat doibmet.

Lihkostuvvan TCP-oktavuohta duođašta dušše TCP-geainnu. Čuovo [buollinmuvrra ja reitara heivehusaid](#rk-firewall-and-router-configuration) ja dárkkis UDP viidásáddema ja IPv6-beasama. Jus PROXY-protokolla lea anus, klieanttat fertejit olahit guldaleaddji ovdalgihtii heivehuvvon luohttevaš gaskaservera bokte.

<a name="rk-troubleshooting--address-already-in-use"></a>

### Čujuhus lea juo anus

Dárkkis geavaha go eará proseassa UDP-verráha. Query, Geyser ja eará UDP-bálvalusat dárbbašit iežaset verráhiid. Simple Voice Chat sáhttá geavahit [juogaduvvon verráha](#rk-simple-voice-chat).

Sáhtát válljet eará báikkálaš UDP-verráha [njuolga servera gullanheivehusain](#rk-installation--a-separate-udp-listener-port) dahje [Velocity ja BungeeCord heivehusain](#rk-velocity-and-bungeecord). Dárkkis Spigot/Paper-heivehusa veršuvdnagáibádusa. Jus rievdadat dušše reitara almmolaš verráha, báhcá báikkálaš socket-riidu.

<a name="rk-troubleshooting--joining-works-but-transfers-fail"></a>

### Čatnan doaibmá muhto sirdašeapmi ii lihkostuva

Čana oktavuođa njuolga ulbmilii dan `raknet;`-čujuhusain. Jus dat ii lihkostuva, divo vuos ulbmila guldaleaddji dahje fierpmádatgeainnu.

Jus njuolga oktavuođat doibmet, dárkkis váldá go ulbmil vuostá sisa boahtti sirdašumiid. Minecraft-server mii geavaha `server.properties`-fiilla dárbbaša `accepts-transfers=true`. Njuolga čatnan ii iskkat dán heivehusa.

Buohtastahtte dalle sirdinjearaldaga DNS-nama ja TCP-verráha sáddi servera `config/raknetify2-transfers.json`-fiillain. Dárkkis ahte fiila lohkkojuvvui ođđasit álggiheami maŋŋá ja ahte klieanta doarju automáhtalaš RakNet-sirdašumiid. Geahča [Spealliid automáhtalaš sirdašeapmi](#rk-automatic-transfers).

<a name="rk-troubleshooting--encryption-or-protocol-errors"></a>

### Krypteren- dahje protokollameattáhusat

Dárkkis Raknetify2-veršuvnnaid oktavuođa goappáge geahčen. Ođasmahte klieantta ja servera dahje gaskaservera seamma áigge jus veršuvdna rievdada krypterejuvvon protokolla. Doala servera duođaštanheivehusaid seammán go dutkat meattáhusa.

<a name="rk-troubleshooting--mod-specific-failures"></a>

### Dihto modas boahtti meattáhusat

Čále makkár doaibma daguha meattáhusa, ovdamearkka dihte dávvirlisttu rahpan, resursapáhka vuostáiváldin, máilmmi lonuheapmi dahje entitehta ihtin. Geahččal seamma doaimma TCP ja RakNet bokte sierra testasajáiduhtimis jus vejolaš.

Muhtun heivehuvvon páhkat sorjájit dábálaš Minecraft-páhkaid ortnegis. Modaid ráhkadeaddjit sáhttet almmuhit dáid oktavuođaid [páhkaid ortnega prográmmaráji](#rk-mod-integration) bokte.

<a name="rk-troubleshooting--report-a-bug"></a>

### Dieđit meattáhusa

Raba ášši [Raknetify2 meattáhuslisttus](https://github.com/pjscruggs/raknetify2/issues) ja čále mielde:

- Minecraft:a, Java:a, modaid ládjejeaddji ja Raknetify2 veršuvnnat goappašiin gežiin.
- Servera ja gaskaservera prográmmaveršuvnnat, maiddái vejolaš UDP-viidásáddigaskaservera veršuvdna.
- Eará sajáiduhttojuvvon modat ja daid veršuvnnat.
- Lávkkit maiguin meattáhus boahtá ođđasit oidnosii ja maid don vuordet dáhpáhuvvat.
- Doibmet go seamma lávkkit TCP bokte.
- Áššáigullevaš oasit klieantta, servera ja gaskaservera loggain seamma geahččaleamis.

Váldde eret beassančuovdagiid, beassansániid ja eará priváhta dieđuid ovdal go sáddet loggaid. Doala meattáhusdieđáhusaid ja gohččunluottaid (stack traces) mat dárbbašuvvojit váttisvuođa siva gávdnamii.

<a name="rk-mod-integration"></a>

## Modaid čatnan

Raknetify2 diktá modaid almmuhit makkár Minecraft-johtolat ferte čuovvut seamma ortnega go daid iežaset heivehuvvon páhkat. Geavat dán go páhka gieđahallan dárbbaša entitehta, máilmmi oasi, dávvirlisttu dahje eará dili maid ovddit páhkat leat ráhkadan.

<a name="rk-mod-integration--ordering-groups"></a>

### Ortnetjoavkkut

| Joavku | Áššáigullevaš johtolat |
| --- | --- |
| `ui` | Fálut ja siskkáldas doaimmat mat eai sorjjat máilmmis |
| `entity` | Entitehtaid ihtin, sihkkun ja lihkadeapmi |
| `world_interaction` | Dávvirlisttut ja eará doaimmat mat sorjájit máilmmis |
| `effects` | Jienat ja smávva oasit |
| `chunk` | Eatnama, blohkaid ja čuovgga ođasmahttimat |

Juohke joavkkus mannet páhkat luohtehahtti láhkai ortnegis iežaset kanálas. Iešguđet joavkkuid páhkat sáhttet boahtit eará ortnegis nubbi nuppi ektui. Vállje joavkku dan mielde mas páhkka sorjá.

<a name="rk-mod-integration--optional-fabric-integration"></a>

### Válljenvejolaš Fabric-čatnan

Lasit fálli `raknetify:packet_channels`-álggahansadjái du moda `fabric.mod.json`-fiillas. Fálli ollašuhttá `Consumer<BiConsumer<String, String>>` JDK-šlájaiguin. Dat vuostáiváldá registrerejeaddji mii dohkkeha heivehuvvon páhka dovddaldaga ja ortnetjoavkku.

Lasit dán merkoša du dálá metadieđuide ja bija klassanama sadjái fálli olles nama:

```json
{
  "entrypoints": {
    "raknetify:packet_channels": [
      "com.example.mod.OrderingProvider"
    ]
  }
}
```

Doala eará oasi fiillas `fabric.mod.json` rievdatkeahttá, maiddái dálá álggahansajiid. Dát lea dušše oassi metadiehtofiillas.

Entitehta lihkadeami lassioassi sáhttá ovdamearkka dihte registreret `example:entity_path` joavkui `entity`. [PacketOrdering API:a dokumentašuvdna](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java) čájeha mo fálli ollašuhttojuvvo.

Jus Raknetify2 ii leat sajáiduhttojuvvon, Fabric ii gohčo dán álggahansaji. Fállit galget almmuhit dovddaldagaid ja joavkkuid álggahanáigge, almmá dasa luohttikeahttá ahte eará moda lea juo geargan iežas álggihemiin.

<a name="rk-mod-integration--registration-behavior"></a>

### Mo registreren doaibmá

Forge- ja NeoForge-modat ja servera dahje gaskaservera lassiprográmmat sáhttet álggahanáigge gohččut `PacketOrdering.register(identifier, group)` jos Raknetify2 lea olámuttus. Klassa namma lea `com.ishland.raknetify.api.PacketOrdering`. Registrere ovdal go vuostáiválddát spealliid oktavuođaid. Hehtte válljenvejolaš čatnankoda láddemis Raknetify2-klassaid jus Raknetify2 váilu.

Almmuhusat gusket ođđa oktavuođaide. Dálá oktavuođat dollet daid njuolggadusaid maid ožžo álggus. Seamma almmuhusa oažžu dahkat ođđasit. Iešguđet joavkkut seamma dovddaldahkii hilgojuvvojit.

Páhkaid dovddaldagain galgá leat gustojeaddji iežas nammagierdu. Nammagierdu `minecraft` lea várrejuvvon. Juohke oktavuođageažis sáhttet leat eanemustá 128 almmuhusa, mielde sisahuksejuvvon njuolggadusat ja eará modaid registreremat. Dovddaldagas sáhttet leat eanemustá 255 ASCII-mearkka API:a nammagierdočállinvuogi mielde.

Ođasmahttojuvvon RakNet-bealit lonuhallet almmuhusaid oktavuođa čatnama áigge. Server dahje gaskaserver sáhttá geavahit nuppi beali almmuhusa jus das ii leat báikkálaš njuolggadus dan páhkii. Báikkálaš njuolggadusat mannet ovdalii. Nuppi beali almmuhusat gusket dušše dan oktavuhtii.

<a name="rk-udp-proxies"></a>

## UDP-gaskaserverat

[UDP viidásádden ja PROXY-protokolla](#rk-udp-forwarding-and-proxy-protocol) čilge UDP-gaskabálvalusaid ja viidásáddejuvvon klieanttaid čujuhusaid.

Minecraft-gaskaservera heivehusaid birra geahča [Velocity ja BungeeCord](#rk-velocity-and-bungeecord).

[English (US)](https://github.com/pjscruggs/raknetify2/wiki/Home)
