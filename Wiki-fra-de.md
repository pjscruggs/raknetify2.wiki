# Raknetify2 · Fränggisch (Franggn)

[Language](https://github.com/pjscruggs/raknetify2/wiki/Languages)

- [Schdardseidn](#rk-home)
- [Insdalladion](#rk-installation)
- [Velocity und BungeeCord](#rk-velocity-and-bungeecord)
- [Firewall und Router eirichdn](#rk-firewall-and-router-configuration)
- [Kombadibilidäd](#rk-compatibility)
- [Moddus mid fesder Bagedreihnfolch](#rk-ordered-mode)
- [Automaddisch den Seava wegsln](#rk-automatic-transfers)
- [UDP-Weiderleiding und PROXY-Brodokoll](#rk-udp-forwarding-and-proxy-protocol)
- [Simple Voice Chat](#rk-simple-voice-chat)
- [Fehler suchn](#rk-troubleshooting)
- [Eigna Mods obindn](#rk-mod-integration)
- [UDP-Proxys](#rk-udp-proxies)

## Measchbiela

Nedzwerkverbindungen iber RakNet fer Minecraft-Clients un -Seava.

[Rundaladn · GitHub](https://github.com/pjscruggs/raknetify2/releases)

| Minecraft | Raknetify2 | Client / Seava |
| --- | --- | --- |
| Fabric | `mods/raknetify2-fabric-*.jar` | Client / Seava |
| Forge | `mods/raknetify2-forge-*.jar` | Client / Seava |
| NeoForge | `mods/raknetify2-neoforge-*.jar` | Client / Seava |
| Spigot / Paper | `plugins/raknetify2-spigot-*.jar` | Seava |
| Velocity | `plugins/raknetify2-velocity-*.jar` | Velocity |
| BungeeCord | `plugins/raknetify2-bungee-*.jar` | BungeeCord |

### Seava hinzufüchn

1. **Measchbiela**
2. **Seava hinzufüchn**
3. **Seavaadresse**

   | | Seavaadresse |
   | --- | --- |
   | RakNet · UDP | `raknet;play.example.com:25565` |
   | TCP | `play.example.com:25565` |

4. **Passd**
5. **Aufn Seava gehe**

### F3 · Raknetify2

| | F3 |
| --- | --- |
| RakNet · UDP | Agdiv · MTU 1400 |
| TCP | Ned agdiv |

### Velocity / BungeeCord

1. Client · Raknetify2 → UDP → Velocity / BungeeCord · Raknetify2
2. Velocity / BungeeCord → TCP → Seava

| | Port Number · UDP | Java |
| --- | --- | --- |
| Fabric / Forge / NeoForge | 1–65534 | `-Draknetify.fabric.portOverride=25570` |
| Spigot / Paper ≥ 0.1.0-beta.1.431 | 1–65535 | `-Draknetify.spigot.portOverride=25570` |
| Velocity | 1–65534 | `-Draknetify.velocity.portOverride=25570` |
| BungeeCord | 1–65534 | `-Draknetify.bungee.portOverride=25570` |

### Zeidübeschreidung

| Seavaadresse | UDP |
| --- | --- |
| `raknet;play.example.com:25580` | `play.example.com:25580` → NAT → `192.0.2.10:25570` |
| Seava · `192.0.2.10` | `25570/udp` |

### `config/raknetify2-compatibility.json`

Seava / Velocity / BungeeCord

| | JSON |
| --- | --- |
| ① ② ③ | `{"mode":"ordered"}` |
| ① ∥ ② ∥ ③ | `{"mode":"multichannel"}` |

### Simple Voice Chat

| Seava | Raknetify2 · UDP 25565 | Simple Voice Chat |
| --- | --- | --- |
| Fabric / Forge / NeoForge | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `config/voicechat/voicechat-server.properties` · `port=-1` |
| Spigot / Paper | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `plugins/voicechat/voicechat-server.properties` · `port=-1` |

[Simple Voice Chat · Velocity / BungeeCord](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup)

### PROXY protocol v2 · UDP

| Seavaadresse | `trustedProxies` | RakNet |
| --- | --- | --- |
| `192.0.2.10` · PROXY v2 / UDP | `["192.0.2.10"]` | ✓ |
| `192.0.2.11` · PROXY v2 / UDP | `["192.0.2.10"]` | ✗ |
| Client → RakNet / UDP | `["192.0.2.10"]` | ✗ |

`config/raknetify2-proxy-protocol.json`

```json
{"trustedProxies":["192.0.2.10"]}
```

### Minecraft ≥ 1.20.5 · `/transfer`

1. Seava A · Fabric / Forge / NeoForge · `config/raknetify2-transfers.json`

   ```json
   {"destinations":[{"host":"play.example.com","tcpPort":25565,"udpPort":25570}]}
   ```

2. Seava B · `play.example.com` · `server.properties` → `accepts-transfers=true`
3. Seava A · `/transfer play.example.com 25565 Alex` → Client (Alex) → RakNet · `play.example.com:25570`

### `PacketOrdering`

| | Minecraft |
| --- | --- |
| `ui` | Obzione |
| `entity` | Sgeledd |
| `world_interaction` | Inventory |
| `effects` | Badiggl |
| `chunk` | Blögge |

[PacketOrdering.java](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java)

### Inkombadieble Veasion!

- Fabric · [`compatibility.json`](https://github.com/pjscruggs/raknetify2/releases) · `gameVersions` / `runtimes` / `depends`
- Forge / NeoForge / Spigot / Paper · [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases)

[Fehler meldn](https://github.com/pjscruggs/raknetify2/issues)

<a name="rk-home"></a>

## Schdardseidn

<a name="rk-home--raknetify2"></a>

### Raknetify2

Raknetify2 nimmt RakNet üba UDP fiern Measchbielamoddus vo Minecraft. Die Doudn gehn üba verschiedne Kanäl. Gehd auf am Kanal a Baged verloern, kenna die annern weiderschiggn. So ko des Schbiel no auf deine Eingabn reagiern, während fählende Doudn nochgeliefert odder Chunks übedrochn wern.

Raknetify2 is a eigenständich gepflegda Fork vo [Raknetify](https://github.com/RelativityMC/raknetify). Des Original hod der ishland endwiggeld. Der Fork ondersdützd neiere Minecraft-Veasiona. A die Doudnübedrochung, die Anbindung an die Bladdformen und die Kombadibilidädstests wern do weidergepflegd.

<a name="rk-home--get-started"></a>

### Die erschdn Schridde

1. [Schau, welche Minecraft-Veasiona und Mods zamm bassn](#rk-compatibility).
2. [Lad die bassende Dadei runner und installier se](#rk-installation).
3. Vebind di mid anera Adresse wie `raknet;play.example.com`.

<a name="rk-home--server-guides"></a>

### Anleidunga fier Seavabedraiber

- [Velocity und BungeeCord](#rk-velocity-and-bungeecord)
- [Firewall und Router eirichdn](#rk-firewall-and-router-configuration)
- [Automaddisch den Seava wegsln](#rk-automatic-transfers)
- [UDP-Weiderleiding und PROXY-Brodokoll](#rk-udp-forwarding-and-proxy-protocol)
- [An UDP-Port mid Simple Voice Chat deiln](#rk-simple-voice-chat)
- [Fehler suchn und meldn](#rk-troubleshooting)

Wer Mods endwiggeld, ko üba die [Schniddschdell fier die Bagedreihnfolch](#rk-mod-integration) ogebn, welche Minecraft-Bagede vor odder nach die eigna Nuddzdoudn vearbeidd wern müssn.

<a name="rk-home--project-links"></a>

### Links zum Brojegd

- [Downloads](https://github.com/pjscruggs/raknetify2/releases)
- [Quellcode](https://github.com/pjscruggs/raknetify2)
- [Fehler meldn](https://github.com/pjscruggs/raknetify2/issues)
- [Builds und Kombadibilidädstests](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml)

Raknetify2 schdehd under der [MIT-Lizenz](https://github.com/pjscruggs/raknetify2/blob/main/LICENSE) und behäld die oaschbrünglichen Urheberrechtshinweis. Die Nedzwerktechnik baut auf Raknetify und [netty-raknet](https://github.com/RelativityMC/netty-raknet) auf.

<a name="rk-installation"></a>

## Insdalladion

Lad a veröffendlichde Veasion vo [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases) runner. Schau vor der Insdalladion, welche Minecraft-Veasion und welchen Modloader die Dadei braucht.

| Wu du insdallierst | Dadei | Ordner |
| --- | --- | --- |
| Fabric-Client odder -Seava | `raknetify2-fabric-*.jar` | `mods` |
| Forge-Client odder -Seava | `raknetify2-forge-*.jar` | `mods` |
| NeoForge-Client odder -Seava | `raknetify2-neoforge-*.jar` | `mods` |
| Spigot- odder Paper-Seava | `raknetify2-spigot-*.jar` | `plugins` |
| Velocity-Proxy | `raknetify2-velocity-*.jar` | `plugins` |
| BungeeCord-Proxy | `raknetify2-bungee-*.jar` | `plugins` |

Mach den Client zu odder hald den Seava o, bevor du die JAR ausdauschsd. Nimm die alde Raknetify-JAR und alle äldern Raknetify2-JARs aus der Insdalladion raus, bevor du die neie Dadei neileechsd.

Beim Client ghörn die Ordner zu der Minecraft-Instanz odder dem Modpack, des du schdardsd. Bei Seava und Proxy liegn se im jeweiligen Insdalladionsverzeichnis. Hod der Loader den Ordner no ned oglegd, leech en selber o.

<a name="rk-installation--direct-server-connections"></a>

### Direggd zum Seava vebindn

1. Insdallier die Client-Mod fier dein Loader.
2. Insdallier die bassende Seava-Mod odder auf am kombadiblen Seava des Plugin fier Spigot/Paper.
3. Gib UDP-Vebindunga zum Seava frei, wie under [Firewall und Router eirichdn](#rk-firewall-and-router-configuration) beschriebn.
4. Schdard Client und Seava nei.
5. Füüg a Seavaadresse wie `raknet;play.example.com` odder `raknet;play.example.com:25565` hinzu.

Adressn ohne des Präfix `raknet;` nuddzn TCP.

Die Client-Mod allaa langt ned, damid mer an fremdn Seava üba RakNet erreicht. Der Bedraiber muß an RakNet-Endpungd obiedn. Wennst bloß auf am fremdn Seava midschbielsd, brauchsd am eigna Router normal kaa Portweiderleiding.

<a name="rk-installation--velocity-and-bungeecord"></a>

### Velocity und BungeeCord

Insdallier des bassende Proxy-Plugin und die Client-Mod. Under [Velocity und BungeeCord](#rk-velocity-and-bungeecord) findsd die Einschdellunga fier Listener, Weiderleiding an die Backend-Seava, Zugriffsbeschränkunga und die Adresse fier die Schbiela.

<a name="rk-installation--a-separate-udp-listener-port"></a>

### An eigna UDP-Port nuddzn

Bei am direggd erreichbaren Minecraft-Seava nimm des bassende Java-Argument aus der Dabelle undn. Fier Proxys gelldn die [Listener-Einschdellunga fier Velocity und BungeeCord](#rk-velocity-and-bungeecord).

| Bladdform | Java-Argument | Zuelässiche Ports |
| --- | --- | --- |
| Fabric-, Forge- odder NeoForge-Seava | `-Draknetify.fabric.portOverride=25570` | `1` bis `65534` |
| Spigot- odder Paper-Seava | `-Draknetify.spigot.portOverride=25570` | `1` bis `65535` |

Forge und NeoForge nuddzn denselbn Listener-Code wie Fabric. Drum schdehd a bei dene `fabric` im Nome vo der Einschdellung. Erseddz `25570` durch dein UDP-Port.

Spigot / Paper ≥ [0.1.0-beta.1.431](https://github.com/pjscruggs/raknetify2/releases/tag/v0.1.0-beta.1.431)

Draach des Argument im Java-Schdardbefehl vor `-jar` ei odder beim Hoster im Feld fier JVM-Argumente. Schdard den Seava nei und gib UDP auf dem Port frei. Is der öffendlich Port a `25570`, vebind di mid `raknet;play.example.com:25570`. Wenn der Router die Portnummer umseddzd, nimm im Client den öffendlichn Port. Der bisheriche TCP-Port bleibd gleich.

Bei Spigot/Paper horchd der UDP-Listener auf der selbn lokaln Adresse wie der TCP-Listener vo Minecraft. Bei am ungüldichen Werd odder am belegdn UDP-Port ko RakNet ned schdardn. Im Schdardbrodokoll siehsd die Adresse und den Port vom UDP-Listener. Nimm des Argument raus und schdard den Seava nei, dann nimmt er widder die Portnummer vom TCP-Listener.

Du kosd a am Router odder UDP-Proxy an annern öffendlichn UDP-Port freigebn und an den vorhandnen Listener weiderleidn. Die Java-Argumente vom Seava brauchsd dafir ned zum Ändern.

<a name="rk-installation--development-builds"></a>

### Endwigglungsveasiona

Mach under [GitHub Actions](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml) an erfolgreichen Lauf fier `main` auf und lad des Archiv under `Artifacts` runner. Dafier brauchsd a GitHub-Kondo. Welche JAR ausm Archiv du brauchsd, schdehd obm in der Insdalladionsdabelle.

<a name="rk-velocity-and-bungeecord"></a>

## Velocity und BungeeCord

Velocity und BungeeCord vermittln zwischn die Schbiela und die eigendlichn Minecraft-Seava. Insdallier Raknetify2 aufm Proxy und auf jedm Client, der si üba RakNet vebindn soll.

```text
Raknetify2-Client --UDP--> Velocity odder BungeeCord --TCP--> Backend-Seava
```

Fier den Weg brauchn die Backend-Seava kaa Raknetify2. Die Mods, Plugins und die Weiderleiding, die dei Nedzwerk braucht, müssn se weider hobn. Raknetify2 übaseddzd kaa Minecraft-Veasiona und ändert nix an der Kondobrüfung vom Proxy.

<a name="rk-velocity-and-bungeecord--install-the-proxy-plugin"></a>

### Des Proxy-Plugin insdalliern

1. Schau zeerschd, ob normale TCP-Vebindunga üban Proxy gehn, a beim Anmeldn und beim Wegsl zwischn Backend-Seava.
2. Hald den Proxy o und lad des bassende Plugin vo [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases) runner.
3. Leech `raknetify2-velocity-*-all.jar` odder `raknetify2-bungee-*-all.jar` in den Ordner `plugins` vom Proxy. Nimm äldere Raknetify- odder Raknetify2-Plugins aus dem Ordner raus.
4. Insdallier die bassende Raknetify2-Client-Mod so, wies in der [Insdalladionsanleitung](#rk-installation) schdehd.
5. Brüf die volgende Listener-Einschdellunga, schdard den Proxy nei und such im Brodokoll noch Fehler vom RakNet-Listener.
6. Loß öffendlichn UDP-Verkehr zum Proxy durch und beschränk den Zugriff auf die Schbielports von de Backends wie under [Firewall und Router eirichdn](#rk-firewall-and-router-configuration--velocity-or-bungeecord) beschriebn.

Nimm aufm Client und aufm Proxy Raknetify2-Veasiona, die zamm bassn. Lies under [Kombadibilidäd](#rk-compatibility) noch, bevor du Veasiona mischsd.

<a name="rk-velocity-and-bungeecord--velocity"></a>

### Velocity

In der `velocity.toml` gibt `bind` die Minecraft-Adresse und den TCP-Port vo Velocity vor. Raknetify2 nimmt normal dieselbe Portnummer fier UDP. Die Eindräch under `[servers]` müssn weider auf die TCP-Adressn von de Backends zoign. Mehr schdehd in der [Konfiguradionsreferenz vo Velocity](https://docs.papermc.io/velocity/configuration/).

Fier an extra UDP-Port seddz des JVM-Argument im Schdardbefehl vo Velocity vor `-jar` ei:

```text
-Draknetify.velocity.portOverride=25570
```

Erseddz `25570` durch dein Port. Des ändert den RakNet-UDP-Port, der TCP-Port vo Velocity und die Backend-Adressn bleibn gleich. Schdard Velocity noch der Änderung nei.

Richd die Weiderleiding von de Schbieladoudn auf Velocity und auf de Backends ei. Ondersdützd des Backend die moderne Weiderleiding, nimm die und hald den gmeinsamen Schlüssel geheim. Folch der Anleitung fier dei Backend in [Velocity seiner Doku zur Weiderleiding vo Schbieladoudn](https://docs.papermc.io/velocity/player-information-forwarding/). Loß die Firewall-Beschränkunga fier des Backend aktiv.

<a name="rk-velocity-and-bungeecord--bungeecord"></a>

### BungeeCord

In der `config.yml` vo BungeeCord gibt `host` fier jedm Eindrach under `listeners` die Minecraft-Adresse und den TCP-Port o. Raknetify2 nimmt normal dieselbe Portnummer fier UDP. Under `servers` schdehn die TCP-Adressn von de Backends. Mehr schdehd in der [Anleitung vo BungeeCord](https://www.spigotmc.org/wiki/bungeecord-configuration-guide/).

Fier an extra UDP-Port seddz des JVM-Argument im Schdardbefehl vo BungeeCord vor `-jar` ei:

```text
-Draknetify.bungee.portOverride=25570
```

Die Einschdellung gild fier den ganzn Proxy-Prozess. Wennst mehrere Minecraft-Listener hosd, schau im Schdardbrodokoll, welche RakNet-Endpungde wirglich vohanden san, bevor du Firewall-Recheln anleechsd. Schdard BungeeCord noch der Änderung nei.

Loß die Kondobrüfung am Proxy eigschaldd. Fier Spigot-Backends beschreibt BungeeCord sei [Anleitung zur IP-Weiderleiding](https://www.spigotmc.org/wiki/bungeecord-ip-forwarding/) die Kombinadion vo `ip_forward: true` am Proxy mid `settings.bungeecord: true` am Backend. Die Weiderleiding allaa verhindert kaa direggdn Vebindunga zum Backend. Beschränk den Zugriff noch der [Firewall-Anleitung](#rk-firewall-and-router-configuration--velocity-or-bungeecord).

<a name="rk-velocity-and-bungeecord--choose-the-address-players-use"></a>

### Die Adresse fier die Schbiela aussuchn

Bei beede Proxys kosd Ports vo `1` bis `65534` einschdelln. Ungüldiche Werde wern ignorierd. Schau drum im Schdardbrodokoll, welcher UDP-Port wirglich gebundn is. Nimm des Argument raus und schdard den Proxy nei, damit er widder die Portnummer vom Minecraft-Listener nimmt.

Die Schbiela vebindn si midm öffendlichn Hostnome und UDP-Port vom Proxy, etwa üba `raknet;play.example.com:25570`. Seddzd der Router Ports um, gherd der öffendlich UDP-Port in die Client-Adresse. Ohne `raknet;` geht die Vebindung weider üban TCP-Listener vom Proxy.

Gib Query, Geyser und annern UDP-Diensdn je an eigna UDP-Port. An Konfligd um an UDP-Socket löst kaa annerer TCP-Port.

<a name="rk-velocity-and-bungeecord--voice-chat-and-additional-udp-forwarding"></a>

### Schbroochchat und weidere UDP-Weiderleiding

Auf Velocity und BungeeCord brauchd Simple Voice Chat a eignes Proxy-Plugin und an eigna UDP-Port. Folch der [Anleitung fier Schbroochchat-Proxys](#rk-simple-voice-chat--other-udp-services-and-proxies).

Schdehd vor deim Minecraft-Proxy a eignes UDP-Relay, des Header vom PROXY-Brodokoll v2 schiggd, richd Raknetify2 wie under [UDP-Weiderleiding und PROXY-Brodokoll](#rk-udp-forwarding-and-proxy-protocol) beschriebn ei. Fier Velocity odder BungeeCord allaa brauchsd des ned.

<a name="rk-velocity-and-bungeecord--check-the-connection"></a>

### Die Vebindung brüfn

Brobier mid am Raknetify2-Client vo außerhalb vo deim lokalen Nedz. Geh üban Proxy nei, wegsle zwischn deine Backend-Seava und schau, ob Schbielaidentidäd und Rechde no schdimma.

- Wenn TCP üban Proxy gehd, bei RakNet obber a Zeidübeschreidung kummd, brüf den UDP-Listener vom Proxy, den öffendlichn Port, die IPv4- und IPv6-Routn und die Firewall-Recheln.
- Wenn beede Vebindungsardn scheidern, sobald der Proxy des Backend ansbrichd, brüf dessen TCP-Adresse, Zugriffsrecheln und die Weiderleiding von de Schbieladoudn.
- Meld der Proxy an belegdn UDP-Port, schau, ob Query, Geyser, a Schbroochchat-Proxy odder a annerer Prozess den Port nuddzd.

Gib bei anera Fehlermeldung die Brodokolle vom Proxy und vom Backend vom selbn Vebindungsversuch mid. Under [Fehler suchn](#rk-troubleshooting--report-a-bug) schdehd, welche Veasionsangabn dazu ghern.

<a name="rk-firewall-and-router-configuration"></a>

## Firewall und Router eirichdn

Die Anleitung is fier Seavabedraiber. Raknetify2 brauchd an funktionierndn UDP-Weg zum Seava odder Proxy, der die RakNet-Vebindunga onimmt. Der Listener nuddzd normal dieselbe Portnummer wie der TCP-Listener vo Minecraft.

Im selbn lokalen Nedz nimm die lokale Seavaadresse und gib UDP in der Firewall vom Rechner frei. A Portweiderleiding am Router brauchsd, wenn Vebindunga ausm Internet durch sei IPv4-NAT müssn.

<a name="rk-firewall-and-router-configuration--choose-the-destination-and-port"></a>

### Ziel und Port aussuchn

<a name="rk-firewall-and-router-configuration--direct-server"></a>

#### Direggder Seava

Leid den öffendlichn UDP-Verkehr an den Rechner weider, auf dem der Minecraft-Seava mid Raknetify2 läffd. Ziel is der UDP-Port vom RakNet-Listener. Gib den Port in der Firewall vom Rechner frei. Loß den bisherigen TCP-Zugang fier normale Minecraft-Vebindunga beschdehn.

Horchd Raknetify2 zum Beispill auf UDP-Port `25570`, leid den öffendlichn UDP-Port an die lokale Seavaadresse und Port `25570` weider. Der TCP-Port vo dem Seava ko bei `25565` bleibn. An annern UDP-Port schdellsd in de [Listener-Einschdellunga fier direggde Seavavebindunga](#rk-installation--a-separate-udp-listener-port) ei.

<a name="rk-firewall-and-router-configuration--velocity-or-bungeecord"></a>

#### Velocity odder BungeeCord

Leid den öffendlichn UDP-Verkehr an den Rechner mid Velocity odder BungeeCord und dem Raknetify2-Plugin weider. Ziel is der RakNet-UDP-Listener vom Proxy. Loß den öffendlichn TCP-Zugang zum Proxy fier normale Minecraft-Vebindunga beschdehn.

Vom Proxy zu de Minecraft-Backends läffd die Vebindung üba TCP. Wecha Raknetify2 aufm Proxy brauchsd auf de Backends kaa UDP-Schbielports fier die Schbiela aufmachn.

| Vebindung | Welcher Zugriff nötig is |
| --- | --- |
| Schbiela zum Proxy | Öffendlicher UDP-Zugriff aufn RakNet-Listener und der vorhandne öffendlich TCP-Listener |
| Proxy zu de Backend-Seava | Minecraft-TCP-Ports von de Backends, bloß von de vorgesehne Proxy-Rechner aus erreichbor |
| Schbiela direggd zu de Schbielports von de Backends | Gschberrd lossn, a üba IPv6 |

Laffn Proxy und Backends direggd auf am eigna dedizierdn Rechner, kenna die Backend-Listener Loopback-Adressn nuddzn. Draach die im Proxy ei. Bei gtrennde Rechner beschränksd den TCP-Zugriff auf die Backends per Firewall odder mid am abgtrenndn privadn Nedz auf die Proxy-Rechner. Bei Containern und verwaldede Hosts brauchds die gleicha Beschränkunga bassend zum jeweiligen Nedz. Siehe [Velocity-Backends absichern](https://docs.papermc.io/velocity/security/) und die [Firewall-Anleitung fier BungeeCord](https://www.spigotmc.org/wiki/firewall-guide/).

Die Weiderleiding von de Schbieladoudn und die Firewall-Recheln ergänzn si. Wer direggd ins Backend kummd, ko die Anmeldebrüfung vom Proxy umgehn. Die Insdalladion vom Plugin, Weiderleiding und obweichende UDP-Ports beschreibd [Velocity und BungeeCord](#rk-velocity-and-bungeecord).

<a name="rk-firewall-and-router-configuration--public-and-local-port-numbers"></a>

#### Öffendliche und lokale Portnummern

Seddzd a Router die Portnummer um, kenna der öffendlich Port und der Listener-Port verschieden sei:

| Einschdellung | Welcher Port ghörd nei? |
| --- | --- |
| Seavaadresse im Client | Öffendlicher UDP-Port |
| Äußerer Port vo der Weiderleidungsrechel im Router | Öffendlicher UDP-Port |
| Innerer Port vo der Weiderleidungsrechel im Router | UDP-Port vom RakNet-Listener |
| Lokaler Port in der Firewall vom Rechner | UDP-Port vom RakNet-Listener |

<a name="rk-firewall-and-router-configuration--ipv4-port-forwarding"></a>

### IPv4-Portweiderleiding

Wenn dei Seava hinner am IPv4-Router schdehd:

1. Such die lokale IPv4-Adresse von dem Rechner, der RakNet-Vebindunga onimmt. Richd a DHCP-Reservierung ei odder nimm a bassende fesde Adresse, damid die Weiderleiding a schbeder no auf den Rechner zeigd.
2. Leech a UDP-Weiderleiding fier den öffendlichn Port o, den die Schbiela nuddzn.
3. Draach als Ziel die lokale Adresse vom Rechner und den UDP-Port vom RakNet-Listener ei.
4. Erlaub in der Firewall vom Rechner eigehenden UDP-Verkehr zum Listener-Port.

Horchd der Seava auf UDP-Port `25565`, ko die Rechel zum Beispill den öffendlichn Port `25565`, die Zieladresse `192.168.1.100` und den Zielport `25565` hobn. Erseddz die Beispilladresse durch die wirglich lokale Adresse vo deim Seava.

Loß die vorhandne TCP-Rechel fier normale Minecraft-Vebindunga drin. Die allein leidd kan UDP-Verkehr weider.

<a name="rk-firewall-and-router-configuration--when-forwarding-still-fails"></a>

#### Wenn die Weiderleiding drodzdem ned gehd

Schau, ob vor deim Router no a annerer Router odder dei Internetanbieda NAT nuddzd. Bei zwa eigna Roudern mußd auf beede weiderleidn. Nuddzd der Anbieda Carrier-Grade NAT, froch nach anera öffendlichn IPv4-Adresse odder nimm an Hoster odder Tunnel, der eigehends UDP ondersdützd. Dei Weiderleidungsrechel ko sei NAT ned eischdelln. [TP-Link erklärt die Vorausseddzunga fier die öffendliche WAN-Adresse](https://www.tp-link.com/us/support/faq/1379/).

<a name="rk-firewall-and-router-configuration--ipv6-firewall-rules"></a>

### Firewall-Recheln fier IPv6

Gib den gwähldn UDP-Port in der IPv6-Firewall vom Router und in der Firewall vom Rechner frei. Ziel is die IPv6-Adresse von dem Rechner, der RakNet-Vebindunga onimmt.

Schau, ob die IPv6-Adresse vom Hostnome auf den Rechner zeigd. Änderd si sei IPv6-Adresse, bass den DNS-Eindrach und alle Firewall-Recheln o, die genau die Adresse nuddzn.

Gibt a Hostnome IPv4- und IPv6-Adressn o, muß jede vo dene erreichbor sei. Brüf beede Rechelsätz, wenn a Schbiela neikummd und a annerer ned.

Änderd die IPv4-Weiderleiding die Portnummer, muß der Port, den die Schbiela eigebn, a den IPv6-Listener erreichn. A Portumseddzung fier IPv4 richded kan IPv6-Weg ei.

<a name="rk-firewall-and-router-configuration--hosting-providers-and-tunnels"></a>

### Hoster und Tunnels

Der Anbieda odder Tunnel muß UDP auf dem öffendlichn Endpungd ondersdüddzn, den du de Schbiela gibsd. Brüf sei zugewiesne Ports und Nedz-Firewall-Recheln genausu wie die Firewall vom Seava.

Leidd a zusedzlicher UDP-Proxy die Client-Adressn midm PROXY-Brodokoll v2 weider, folch [UDP-Weiderleiding und PROXY-Brodokoll](#rk-udp-forwarding-and-proxy-protocol). Loß am embfangenden UDP-Listener bloß den vertrauenswürdichen Proxy zu.

<a name="rk-firewall-and-router-configuration--check-the-connection"></a>

### Die Vebindung brüfn

Vebind di vo außerhalb vom lokalen Seavanedz mid am aktuellen Raknetify2-Client, zum Beispill üba `raknet;play.example.com:25565`. Nimm do den öffendlichn UDP-Port.

Brüf den Weg mid anera echten RakNet-Vebindung. A UDP-Scan ohne Antwort is ned eindeutig: A funktionierender Dienst ko a fremdes Brobierbaged verwerfn. Die [Doku zu UDP-Scans mid Nmap](https://nmap.org/book/scan-methods-udp-scan.html) erklärt des.

A erfolgreiche TCP-Vebindung beschtätigd bloß den TCP-Weg. Kummd bei RakNet a Zeidübeschreidung, brüf Listener, Weiderleidungsziel, UDP-Port und Firewall-Recheln anhand der [Anleitung zur Fehlersuche](#rk-troubleshooting).

<a name="rk-compatibility"></a>

## Kombadibilidäd

Brüf die Kombadibilidäd fier genau die Veasion, die du runnerlädsd. Im Endwigglungszweig ko scho was ondersdützd sei, was in kana veröffendlichdn Veasion drin is.

<a name="rk-compatibility--minecraft-and-java-versions"></a>

### Minecraft- und Java-Veasiona

Lad fier Fabric die `compatibility.json` aus der selbn Veröffentlichung wie die JAR runner. Such dei Minecraft-Veasion under `gameVersions` und schau im bassenden Eindrach under `runtimes`, was under `depends` verlangd werd. Die JSON-Dadei is zum Nochschaugn und muß ned in den Ordner `mods`.

Brüf bei Forge, NeoForge und Spigot/Paper die Veasionsanforderunga vo der jeweiligen Dadei und ihrer Downloadseidn. Wenn ebbes auf am Loader läffd, heißd des ned, daß des a aufm annern gehd.

Raknetify2 gibt die mindesdn nötige Java-Veasion o. Minecraft odder der Loader kenna a neiere Laufzeitumgebung verlangn. Nimm a Java-Veasion, die alle drei Anforderungen erfülld.

<a name="rk-compatibility--client-and-server-versions"></a>

### Veasiona auf Client und Seava

Nimm wenns gehd die selbe Raknetify2-Veasion aufm Client und aufm Seava odder Proxy, der sei Vebindung onimmt. Lies die Veasionshinweis, bevor du vaschiedene Veasiona mischsd. Fier verschlüsselde RakNet-Vebindunga müssn beede Seidn des Brodokoll fier authentifizierde Verschlüsselung ondersdüddzn. Des oaschbrüngliche Raknetify und äldere Raknetify2-Veasiona vor dem Brodokoll kenna kaa so verschlüsselde Vebindung zu aktualisierde Gegenschdelln herstelln.

Raknetify2 übedrächd des vorhandne Schbielbrodokoll vo Minecraft. Fier vaschiedene Minecraft-Veasiona brauchsd zusedzlich a bassende Brodokollübeseddzung.

<a name="rk-compatibility--other-mods"></a>

### Annere Mods

Der [Build-Workflow](https://github.com/pjscruggs/raknetify2/blob/main/.github/workflows/build.yml) brüfd die Kombadibilidäd under annerem mid Polymer, Krypton, PacketFixer und Fast IP Ping. Die Desds gelldn fier die Veasiona und Kombinadiona, die im Workflow ausgewähld san. Schau fier a beschdimmde Kombinadion die Build-Ergebnisse vo der jeweiligen Veröffentlichung o.

Bei am Fehler in am größern Modpack folch der [Anleitung zur Fehlersuche](#rk-troubleshooting). Gib in der Meldung die genaue Veasiona vo alle Mods o.

<a name="rk-ordered-mode"></a>

## Moddus mid fesder Bagedreihnfolch

<a name="rk-ordered-mode--ordered-mode"></a>

### Moddus mid fesder Bagedreihnfolch

Normal kenna die Kanäl vo Raknetify2 unabhängig weidermachn, wenn aaner auf fählende Doudn wardd. Bei fesder Reihnfolch gehn alle Minecraft-Bagede bro Richtung üba an aanzign Kanal. Fähld a Baged, müssn alle schbedern in der Richtung wardn, bis des fählende Baged nomal okummd. So bleibd die Reihnfolch erhaldn, die manche Anti-Cheat-Brogramme erwartn. Währenddesn schdehd obber a der übriche Schbielverkehr in der Richtung.

<a name="rk-ordered-mode--enabling-ordered-mode"></a>

### Fesde Bagedreihnfolch eischaldn

1. Insdallier a Raknetify2-Veasion mid dem Moddus aufm Seava odder Proxy, der RakNet-Vebindunga onimmt, und auf alle RakNet-Clients.
2. Leech im Arbeidsverzeichnis vo dem Seava odder Proxy die Dadei `config/raknetify2-compatibility.json` o. Fehld der Ordner `config`, leech en zeerschd o.
3. Draach des ei:

   ```json
   {"mode": "ordered"}
   ```

4. Schdard den Seava odder Proxy nei.

Die Clients übernehma die Einschdellung vom Seava automaddisch. Die Schbiela brauchn weder a eigna Konfiguradionsdadei no a annere RakNet-Seavaadresse.

Alle Minecraft-Bagede gehn bro Richtung üba an zuverlässigen Kanal mid fesder Reihnfolch. Des gild a fier die Begrenzunga vo Bagedbündln und fier Weldwegsl.

<a name="rk-ordered-mode--proxy-setups"></a>

### Bedrieb mid Proxy

Vebindn si die Schbiela üba Velocity odder BungeeCord, richd die fesde Reihnfolch auf dem Proxy ei, a wenn des Anti-Cheat-Brogramm auf am Backend-Seava läffd.

Die Einschdellung bleibd beim Backend-Wegsl wirksam. Bei fesder Reihnfolch leidd der Proxy Keepalive-Anfrochn vom Backend an den wirglichn Client weider, schdadd die selber zu beantwordn.

<a name="rk-ordered-mode--checking-the-setting"></a>

### Die Einschdellung brüfn

Bei der erschdn RakNet-Vebindung meld die Konsole:

```text
Raknetify2 compatibility: ordered (updated clients required, genuine acknowledgements)
```

Nach erfolgreicher Aushandlung schdehd a `ordered compatibility negotiated` im Brodokoll, derno kummd die Adresse vo der Gegenschdell.

Loß die Anti-Cheat-Brüfunga eigschaldd und desd dei eigna Konfiguradion.

<a name="rk-ordered-mode--older-clients"></a>

### Äldere Clients

RakNet-Clients ohne Ondersdüddzung fier die fesde Reihnfolch kenna ned auf an Seava, der se verlangd. Aktualisier Raknetify2 auf dene Clients odder nimm die normale TCP-Adresse und den Port vom Seava odder Proxy. Loß do `raknet;` wech.

<a name="rk-ordered-mode--returning-to-multichannel-mode"></a>

### Zurügg zum Mehrkanalbedrieb

Änder den Dadeiinhald so:

```json
{"mode": "multichannel"}
```

Schdard den Seava odder Proxy derno nei. Du kosd die Dadei a löschn. Noch am Neischdard is der Mehrkanalbedrieb dann a widder aktiv.

<a name="rk-ordered-mode--configuration-problems"></a>

### Brobleme mid der Konfiguradion

Die Dadei muß genau aa Einschdellung midm Nome `mode` enthaldn, midm Werd `"ordered"` odder `"multichannel"`. Baß auf Groß- und Kleinschreibung auf.

Is die Konfiguradion ungüldich odder ned lesbor, wern RakNet-Vebindunga abgwiesn. Besser die Dadei aus und schdard den Prozess nei.

Meld die Konsole immer no `multichannel`, schau, ob die Dadei im Arbeidsverzeichnis vo genau dem Seava odder Proxy liegd, der die RakNet-Vebindung onimmt. Schdard den Prozess nei.

<a name="rk-automatic-transfers"></a>

## Automaddisch den Seava wegsln

Fabric-, Forge- und NeoForge-Seava kenna RakNet aussuchn, wenn se an bassenden Client zu am eigdrochnen Ziel schiggn. Dafier nuddzn se den Seavatransfer vo Minecraft, den es seit [Java Edition 1.20.5](https://feedback.minecraft.net/hc/en-us/articles/26136167989005-Minecraft-Java-Edition-1-20-5-Armored-Paws) gibd. Brüf fier beede Seidn, ob dei Raknetify2-Veasion die jeweilige Minecraft-Veasion und den Loader ondersdützd.

Insdallier Raknetify2 aufm sendenden Seava und aufm Client. Des Ziel muß an kombadiblen RakNet-Listener obiedn und eigehende Minecraft-Transfers annehma.

Die Konfiguradion gild fier Transfers, die vo Seava mid die drei Modloader obm weggschiggd wern. Die Plugins fier Spigot/Paper, Velocity und BungeeCord lesn die Transferdadei ned.

<a name="rk-automatic-transfers--configure-the-sending-server"></a>

### Den sendenden Seava eirichdn

Leech im Verzeichnis vom sendenden Seava die Dadei `config/raknetify2-transfers.json` o:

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

Erseddz Hostnome und Ports im Beispill durch die Werde vo deim Ziel. Schdard den sendenden Seava derno nei. Weidere Ziele drechsd ins selbe Array ei.

| Feld | Bedeidung |
| --- | --- |
| `host` | Hostnome odder IP-Adresse vom Ziel, ohne Transportpräfix und ohne Port |
| `tcpPort` | Zielport in der oaschbrünglichen Transferanfrooch |
| `udpPort` | Öffendlicher RakNet-Port, zu dem si der weidergleidede Client vebindn soll |

TCP und UDP derfn die selbe Portnummer nuddzn. Seddzd der Router den UDP-Port um, draach do den öffendlichn Port ei. Schreib Ports als JSON-Zahln.

Schigg Transfers zum normalen Hostnome und TCP-Port vom Ziel. Raknetify2 schaut, ob der Client Ondersdüddzung fier automaddische Transfers meld. Ko er's und bassd des Ziel zu am Eindrach, werd der eigschdellde UDP-Port gnumma. Fier annere Clients und ned eigdrochne Ziele bleibd die oaschbrüngliche Transferadresse bestehe.

Fiern Vergleig zähln Hostnome und TCP-Port aus der Transferanfrooch. Groß- und Kleinschreibung, a DNS-Pungd am End und gleichwerdige IPv6-Schreibweisn wern vereiheitlichd. Es gibd kaa DNS-Abfrooch. Zwa vaschiedne Hostnoma brauchn also eigna Eindräch, a wenn se auf die selbe Adresse zeign. Bladzhaller san ned ondersdützd.

<a name="rk-automatic-transfers--destination-setup"></a>

### Des Ziel eirichdn

Nuddzd des Ziel die Minecraft-Dadei `server.properties`, seddz dor `accepts-transfers=true` und schdard den Seava nei. A Ziel-Proxy ko a eigna Transfereinschdellung hobn. Minecraft lehnd eigehende Transfers normal ob, a wenn mer direggd beidredn ko.

Der RakNet-Listener vom Ziel, die öffendliche UDP-Weiderleiding und die Firewall vom Rechner müssn scho eigrichdd sei. Die Transferdadei aufm sendenden Seava bestimmd, welche Adresse der Client krichd.

Brüf bei am Hostnome mid IPv4- und IPv6-Adresse beede Wech zum Ziel. Desd zeerschd a normale direggde RakNet-Vebindung, bevor du automaddische Transfers untersuchsd.

Loß Anmelde- und Zugangsprüfung am Ziel eigschaldd. Die Konfiguradion gibd kan Schbiela Zugang und erseddzd die Authentifizierung vom Seava ned.

<a name="rk-automatic-transfers--configuration-errors-and-disabling"></a>

### Konfiguradionsfehler und Ausschaldn

Fählende odder unbekannte Felder, ungüldiche Ports und dobbelde Ziele führn beim Schdard zu am Konfiguradionsfehler. Such den Fehler im Seavabrodokoll, besser die JSON-Dadei aus und schdard den Seava nei.

Zum Abschaldn vo der automaddischn Auswahl nimm die Konfiguradionsdadei raus odder draach `{"destinations": []}` ei. Schdard derno den sendenden Seava nei. Seine Transferanfrochn behaldn die oaschbrünglichen Adressn.

<a name="rk-udp-forwarding-and-proxy-protocol"></a>

## UDP-Weiderleiding und PROXY-Brodokoll

A UDP-Proxy ko RakNet-Verkehr weiderleidn und die oaschbrüngliche Client-Adresse midm PROXY-Brodokoll v2 midgebn. Schald des ei, wenn a vorgschalddeder UDP-Proxy solche Header an dein Listener schiggd. Fier normale Portweiderleiding am Router brauchsd des ned.

Leech auf dem Seava odder Minecraft-Proxy, der den weidergleidedn UDP-Verkehr embfängd, die Dadei `config/raknetify2-proxy-protocol.json` o:

```json
{
  "trustedProxies": ["192.0.2.10"]
}
```

Erseddz des Beispill durch die wirglich Quell-IP vom UDP-Proxy odder an CIDR-Bereich, den du kondrolliersd. Entschedend is die Adresse, die der embfangende Listener noch am möglichen NAT siehd. IPv4- und IPv6-Adressn in Zahlenschreibweis san erlaubd. DNS-Noma san ned zulässig. Schdard den embfangenden Seava odder Proxy nei.

Richd den weiderleidenden Proxy so ei, daß er fier UDP Header vom PROXY-Brodokoll v2 schiggd. Raknetify2 nimmt weidergleidede Client-Adressn bloß aus de eigdrochne Quelln o. Solang des eigschaldd is, wern direggde RakNet-Vebindunga ohne solche Header abgwiesn. Der TCP-Listener behäld sei Einschdellunga.

<a name="rk-udp-forwarding-and-proxy-protocol--trust-and-access"></a>

### Verdaun und Zugriff

Jeder eigdrochne Proxy derf Client-Adressn ogebn. Beschränk drum in der Firewall vom Backend den Zugriff auf sein UDP-Port auf die vorgesehne Proxys. Hald die freigebne Adressbereiche so eng, wie dei Nedz des zuläßt.

Die Dadei derf bloß `trustedProxies` enthaldn und brauchd mindesdens aan Eindrach. A leers Array is a Fehler. Bei anera ungüldichen Dadei schdard der RakNet-Listener ned.

Nimm die Dadei raus und schdard den Listener nei, damit direggde UDP-Vebindunga widder gehn. Baß gleichzeidich die Weiderleiding vorm Proxy und die Firewall-Recheln an den neien Weg o.

Wenn Vebindunga nochm Eischaldn scheidern, brüf die wirglich Quelladresse vom Proxy am Backend, den freigebnen Adressbereich und ob der Proxy fier UDP Header vom PROXY-Brodokoll v2 schiggd.

Wie mer an Minecraft-Proxy insdallierd und die Backends eirichded, schdehd under [Velocity und BungeeCord](#rk-velocity-and-bungeecord).

<a name="rk-simple-voice-chat"></a>

## Simple Voice Chat

Auf Fabric, Forge, NeoForge, Spigot und Paper ko Raknetify2 den UDP-Listener vom Seava mid Simple Voice Chat deiln.

Insdallier Simple Voice Chat aufm Seava und auf alle Clients, die Schbroochchat nuddzn wolln. Fier die übrichn Einschdellunga folch der [Seavaanleitung vo Simple Voice Chat](https://modrepo.de/minecraft/voicechat/wiki/server_setup).

Die Dadei vo Raknetify2 ghörd a bei Spigot/Paper in den obersdn `config`-Ordner vom Seava. Die Dadei vo Simple Voice Chat selber bleibd im bladdformsbezognen Ordner, der undn schdehd.

<a name="rk-simple-voice-chat--share-the-gameplay-port"></a>

### Den Schbielport zamm nuddzn

1. Leech im Seavaverzeichnis die Dadei `config/raknetify2-voicechat.json` mid dem Inhald o:

   ```json
   {"enabled": true}
   ```

2. Seddz in der Seavakonfiguradion vo Simple Voice Chat `port=-1`. Auf am Seava mid Modloader is des `config/voicechat/voicechat-server.properties`, bei Spigot/Paper `plugins/voicechat/voicechat-server.properties`.
3. Loß `bind_address` leer, wenns genau an bassenden RakNet-Listener gibd. Horchn mehrere auf dem UDP-Port, gib die lokale Adresse von dem Listener o, den du deiln willsd.
4. Schdard den Seava nei und führ fier an verbundenen Schbiela `/voicechat test <PLAYERNAME>` aus.

Nuddzd der RakNet-Listener an annern Port wie Minecraft, seddz `port` fier den Schbroochchat ausdrügglich auf den lokalen UDP-Port und ned auf `-1`. Horchd RakNet aufm lokalen UDP-Port `25570`, brauchds `port=25570`.

Seddz `voice_host`, wenn die Clients a annere öffendliche Adresse odder Portnummer brauchn. Leidd a Router den öffendlichn UDP-Port `25580` zum lokalen UDP-Port `25570` weider, nimm `port=25570` und `voice_host=play.example.com:25580`. Die öffendliche Adresse ghörd in `voice_host`. Mid `bind_address` suchsd an lokalen Listener aus.

Raknetify2 schdelld den gmeinsamen UDP-Socket üba die API vo Simple Voice Chat bereid. Simple Voice Chat übernimmd die Authentifizierung und die Verschlüsselung fiern Schbroochchat. Die Schbiela kenna en nuddzn, egal ob ihre Schbielvebindung üba TCP odder RakNet läffd.

<a name="rk-simple-voice-chat--other-udp-services-and-proxies"></a>

### Annere UDP-Diensde und Proxys

Gib Query und Geyser je an eigna UDP-Port. Des Deiln vom Socket gehd bloß fier Simple Voice Chat.

Auf Velocity odder BungeeCord deild die Indegration kan Socket midm Schbroochchat-Proxy. Folch der [Proxy-Anleitung fier Simple Voice Chat](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup) und gib dem Schbroochchat-Proxy an eigna UDP-Port. Beim offiziellen Proxy-Plugin ghörd a obweichende öffendliche Adresse fier `voice_host` in die Schbroochchat-Konfiguradion vom Proxy. Des Plugin ignorierd die `voice_host`-Einschdellunga von de Backends.

Bei am gwöhnlichen UDP-Tunnel seddz `voice_host` auf den öffendlichn Hostnome und den UDP-Port, der zu dem Seava weiderleidd.

<a name="rk-simple-voice-chat--disable-sharing-or-resolve-a-socket-conflict"></a>

### Des Deiln abschaldn odder an Socket-Konfligd lösn

Schdehd im Brodokoll `No RakNet listener matches the voice bind address and port`, schau, ob RakNet richdich gschdarded is. Der Schbroochchat-Port und die lokale Bindeadresse müssn zum Listener bassn.

Bei der Meldung `Multiple RakNet listeners match the voice bind address` gib under `bind_address` a beschdimmde bassende lokale Adresse o und schdard den Seava nei.

Bloß aa Plugin ko Simple Voice Chat sein UDP-Socket liefern. Meld der Seava beim Schdard, daß scho a anners Plugin an Socket lieferd, endschied di fier aane vo dene Indegradiona.

Zum Abschaldn vo der Raknetify2-Indegradion seddz in ihrer Schbroochchat-Konfiguradion `{"enabled": false}` odder nimm die Dadei raus. Gib Simple Voice Chat an eigna UDP-Port, baß Firewall- odder Weiderleidungsrecheln o und schdard den Seava nei.

<a name="rk-troubleshooting"></a>

## Fehler suchn

<a name="rk-troubleshooting--tcp-works-but-raknet-times-out"></a>

### TCP gehd, obber bei RakNet kummd a Zeidübeschreidung

Geh die Pungde der Reih noch durch:

1. Aufm Client is die zu seim Loader und seiner Minecraft-Veasion bassende Raknetify2-Mod insdallierd.
2. Aufm Seava odder Proxy, der die Vebindung onimmt, is Raknetify2 insdallierd. Der Listener is ohne Fehler gschdarded.
3. Die Adresse fängd mid `raknet;` o und nuddzd den öffendlichn UDP-Port.
4. Der Hoster, der Router und die Firewall vom Rechner lossn UDP auf dem Port durch.
5. Die IPv4- und IPv6-Adressn vom Hostnome zoign auf den richdichen Rechner. Die Firewall-Recheln lossn beede Wech zu.

A erfolgreiche TCP-Vebindung beschtätigd bloß den TCP-Weg. Brüf UDP-Weiderleiding und IPv6-Zugang wie under [Firewall und Router eirichdn](#rk-firewall-and-router-configuration) beschriebn. Is des PROXY-Brodokoll eigschaldd, müssn die Clients üba an eigdrochnen vertrauenswürdichen Proxy zum Listener kumma.

<a name="rk-troubleshooting--address-already-in-use"></a>

### Adresse scho belegd

Schau, ob a annerer Prozess den UDP-Port nuddzd. Query, Geyser und annere UDP-Diensde brauchn eigna Ports. Mid Simple Voice Chat kosd den [Port zamm nuddzn](#rk-simple-voice-chat).

An annern lokalen UDP-Port kosd in de [Listener-Einschdellunga fier direggde Seavavebindunga](#rk-installation--a-separate-udp-listener-port) odder de [Einschdellunga fier Velocity und BungeeCord](#rk-velocity-and-bungeecord) fessdlegn. Baß auf die benötigde Veasion fier Spigot/Paper auf. Bloß den öffendlichn Port am Router zu ändern lösd den lokalen Socket-Konfligd ned.

<a name="rk-troubleshooting--joining-works-but-transfers-fail"></a>

### Direggd beidredn gehd, Seavawegsl scheidern

Vebind di direggd mid der `raknet;`-Adresse vom Ziel. Scheiderd scho des, bring zeerschd den Ziel-Listener odder den Nedzwerkweg in Ordnung.

Geht die direggde Vebindung, schau, ob des Ziel eigehende Transfers onimmt. A Minecraft-Seava mid `server.properties` brauchd `accepts-transfers=true`. Beim direggdn Beidritt wird die Einschdellung ned brüfd.

Vergleich derno Hostnome und TCP-Port aus der Transferanfrooch mid `config/raknetify2-transfers.json` aufm sendenden Seava. Brüf, ob die Dadei noch am Neischdard glodn wordn is und ob der Client automaddische RakNet-Transfers ondersdützd. Siehe [Automaddisch den Seava wegsln](#rk-automatic-transfers).

<a name="rk-troubleshooting--encryption-or-protocol-errors"></a>

### Verschlüsselungs- odder Brodokollfehler

Brüf die Raknetify2-Veasiona auf beede Seidn. Änderd a Veasion des verschlüsselde Brodokoll, aktualisier Client und Seava odder Proxy zamm. Loß bei der Fehlersuche die Authentifizierungseinschdellunga vom Seava so, wie se san.

<a name="rk-troubleshooting--mod-specific-failures"></a>

### Fehler mid beschdimmde Mods

Schreib auf, was den Fehler auslösd, zum Beispill a Inventar aufmachn, a Ressourcnbaged embfangn, die Weld wegsln odder a Objekd erzeugn. Vergleich denselbn Vorgang üba TCP und RakNet, wenns gehd in anera eigna Desdinsdalladion.

Bei manche eigna Nuddzdoudn kummds drauf o, in welcher Reihnfolch se relativ zu de Vanilla-Bagede eidreffn. Mod-Endwiggler kenna des üba die [Schniddschdell fier die Bagedreihnfolch](#rk-mod-integration) ogebn.

<a name="rk-troubleshooting--report-a-bug"></a>

### An Fehler meldn

Mach im [Issue-Tracker vo Raknetify2](https://github.com/pjscruggs/raknetify2/issues) a Meldung auf und gib des o:

- Minecraft-, Java-, Loader- und Raknetify2-Veasiona auf beede Seidn.
- Veasiona vo der Seava- und Proxy-Software, a vo vorgschalddede UDP-Proxys.
- Alle annern insdallierdn Mods mid ihre Veasiona.
- Die Schridde, mid dene mer den Fehler nochschdelln ko, und was du erward hosd.
- Ob die selbn Schridde üba TCP gehn.
- Bassende Ausschniide aus de Brodokolle vom Client, Seava und Proxy vom selbn Vebindungsversuch.

Nimm Zugriffstoken, Basswördr und annere privade Angabn raus, bevor du Brodokolle hochlädsd. Loß die fier die Diagnose nödigen Fehlermeldunga und Stacktraces drin.

<a name="rk-mod-integration"></a>

## Eigna Mods obindn

Mid Raknetify2 kenna Mods ogebn, bei welchen Minecraft-Bagedn die Reihnfolch gegeniwa ihre eigna Nuddzdoudn erhaldn bleibn muß. Des brauchds, wenn die Verarbeitung a Objekd, an Chunk, a Inventar odder an annern Zuschdand voraussedsd, den erschd a friheres Baged hergschdelld hod.

<a name="rk-mod-integration--ordering-groups"></a>

### Gruppn fier die Bagedreihnfolch

| Grubbm | Zugehöriger Doudnverkehr |
| --- | --- |
| `ui` | Weldunabhängiche Menüs und Interakdiona |
| `entity` | Erzeign, Endferna und Bewegn vo Objegdn |
| `world_interaction` | Inventare und annere weldabhängiche Interakdiona |
| `effects` | Gereische und Bardikl |
| `chunk` | Änderunga an Gelände, Blögge und Beleuchdung |

Innerhalb vo jedem Kanal kumma die Bagede zuverlässig in der richdichen Reihnfolch o. Bagede aus vaschiedne Gruppn kenna in anera annern Reihnfolch zueinander kumma. Nimm die Grubbm, die zur Abhängichkeid vo deine Nuddzdoudn bassd.

<a name="rk-mod-integration--optional-fabric-integration"></a>

### Obdionale Obindung fier Fabric

Draach in der `fabric.mod.json` vo deiner Mod an Provider fiern Eischdiegsbungd `raknetify:packet_channels` ei. Der Provider implemendierd `Consumer<BiConsumer<String, String>>` mid Typn ausm JDK. Er krichd a Registrierfunkdion, die a Kennung fier eigna Nuddzdoudn und die zugehörige Grubbm onimmt.

Ergänz deine vorhandne Metadoudn um den Eindrach. Erseddz den Klassennome durch den vollständich qualifizierdn Nome vo deim Provider:

```json
{
  "entrypoints": {
    "raknetify:packet_channels": [
      "com.example.mod.OrderingProvider"
    ]
  }
}
```

Des Beispill zeigd bloß an Ausschniid. Behald den Resd vo deiner `fabric.mod.json` mid alle vorhandne Eischdiegsbungde bei.

A Mod fier Objegdbewechunga ko zum Beispill `example:entity_path` in der Grubbm `entity` registriern. Die [Doku zur PacketOrdering-API](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java) zeigd die Implemendierung vom Provider.

Fehld Raknetify2, ruft Fabric den Eischdiegsbungd ned auf. Registrier Kennunga und Gruppn während der Inidialisierung, ohne drauf zu baun, daß a annere Mod mid ihrer eign Inidialisierung scho ferdich is.

<a name="rk-mod-integration--registration-behavior"></a>

### Wie die Registriering obläffd

Wenn Raknetify2 verfügbar is, kenna Forge- und NeoForge-Mods und Seava- odder Proxy-Plugins bei der Inidialisierung `PacketOrdering.register(identifier, group)` aufrufn. Die Klass heißd `com.ishland.raknetify.api.PacketOrdering`. Registrier die Recheln, bevor der Seava Schbielavebindunga onimmt. Bei obdionaler Obindung derf dei Code kaa Raknetify2-Klassn lodn, wenn die Abhängichkeid fehld.

Die Recheln gelldn fier neie Vebindunga. Vorhandne Vebindunga behaldn die Recheln vom Vebindungsuffbau. Die selbe Rechel mehrmals zu registriern is erlaubd. Widersprüchlige Gruppn fier die selbe Kennung wern abgwiesn.

Nuddzdoudn-Kennunga brauchn an güldichen eigna Namensraum. Der Namensraum `minecraft` is reservierd. Bro Endpungd san zamm höchsdns 128 Recheln zulässich, mid die eibbaude Recheln und Registrierunga vo annern Mods. Kennunga derfn bis zu 255 ASCII-Zeichn lang sei und müssn der Namensraum-Syntax vo der API endschbrechn.

Aktualisierde RakNet-Gegenschdelln dauschn beim Vebindungsuffbau ihre Recheln aus. A Seava odder Proxy ko die Rechel vo der Gegenschdell nuddzn, wenn er fier die Nuddzdoudn kaa eigna hod. Lokale Recheln hobn Vorrang. Die Recheln vo der Gegenschdell gelldn bloß fier die eine Vebindung.

<a name="rk-udp-proxies"></a>

## UDP-Proxys

Infos zu UDP-Relays und weidergleidede Client-Adressn findsd under [UDP-Weiderleiding und PROXY-Brodokoll](#rk-udp-forwarding-and-proxy-protocol).

Wie mer an Minecraft-Proxy eirichded, schdehd under [Velocity und BungeeCord](#rk-velocity-and-bungeecord).

[English (US)](https://github.com/pjscruggs/raknetify2/wiki/Home)
