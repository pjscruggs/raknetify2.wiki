# Raknetify2 · Magyar (Magyarország)

[Nyelv](https://github.com/pjscruggs/raknetify2/wiki/Languages)

- [Főoldal](#rk-home)
- [Telepítés](#rk-installation)
- [Velocity és BungeeCord](#rk-velocity-and-bungeecord)
- [Tűzfal és router konfiguráció](#rk-firewall-and-router-configuration)
- [Kompatibilitás](#rk-compatibility)
- [Rendezett mód](#rk-ordered-mode)
- [Automata átvitel](#rk-automatic-transfers)
- [UDP továbbítás és PROXY protokoll](#rk-udp-forwarding-and-proxy-protocol)
- [Simple Voice Chat](#rk-simple-voice-chat)
- [Hibaelhárítás](#rk-troubleshooting)
- [Mod integráció](#rk-mod-integration)
- [UDP proxyk](#rk-udp-proxies)

## Többjátékos mód

RakNet hálózati kapcsolatok Minecraft-kliensek és -szerverek számára.

[Letöltés · GitHub](https://github.com/pjscruggs/raknetify2/releases)

| Minecraft | Raknetify2 | Kliens / Szerver |
| --- | --- | --- |
| Fabric | `mods/raknetify2-fabric-*.jar` | Kliens / Szerver |
| Forge | `mods/raknetify2-forge-*.jar` | Kliens / Szerver |
| NeoForge | `mods/raknetify2-neoforge-*.jar` | Kliens / Szerver |
| Spigot / Paper | `plugins/raknetify2-spigot-*.jar` | Szerver |
| Velocity | `plugins/raknetify2-velocity-*.jar` | Velocity |
| BungeeCord | `plugins/raknetify2-bungee-*.jar` | BungeeCord |

### Szerver felvétele

1. **Többjátékos mód**
2. **Szerver felvétele**
3. **Szerver címe**

   | | Szerver címe |
   | --- | --- |
   | RakNet · UDP | `raknet;play.example.com:25565` |
   | TCP | `play.example.com:25565` |

4. **Kész**
5. **Csatlakozás**

### F3 · Raknetify2

| | F3 |
| --- | --- |
| RakNet · UDP | Aktív · MTU 1400 |
| TCP | Inaktív |

### Velocity / BungeeCord

1. Kliens · Raknetify2 → UDP → Velocity / BungeeCord · Raknetify2
2. Velocity / BungeeCord → TCP → Szerver

| | Port száma · UDP | Java |
| --- | --- | --- |
| Fabric / Forge / NeoForge | 1–65534 | `-Draknetify.fabric.portOverride=25570` |
| Spigot / Paper ≥ 0.1.0-beta.1.431 | 1–65535 | `-Draknetify.spigot.portOverride=25570` |
| Velocity | 1–65534 | `-Draknetify.velocity.portOverride=25570` |
| BungeeCord | 1–65534 | `-Draknetify.bungee.portOverride=25570` |

### Időtúllépés

| Szerver címe | UDP |
| --- | --- |
| `raknet;play.example.com:25580` | `play.example.com:25580` → NAT → `192.0.2.10:25570` |
| Szerver · `192.0.2.10` | `25570/udp` |

### `config/raknetify2-compatibility.json`

Szerver / Velocity / BungeeCord

| | JSON |
| --- | --- |
| ① ② ③ | `{"mode":"ordered"}` |
| ① ∥ ② ∥ ③ | `{"mode":"multichannel"}` |

### Simple Voice Chat

| Szerver | Raknetify2 · UDP 25565 | Simple Voice Chat |
| --- | --- | --- |
| Fabric / Forge / NeoForge | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `config/voicechat/voicechat-server.properties` · `port=-1` |
| Spigot / Paper | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `plugins/voicechat/voicechat-server.properties` · `port=-1` |

[Simple Voice Chat · Velocity / BungeeCord](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup)

### PROXY protocol v2 · UDP

| Szerver címe | `trustedProxies` | RakNet |
| --- | --- | --- |
| `192.0.2.10` · PROXY v2 / UDP | `["192.0.2.10"]` | ✓ |
| `192.0.2.11` · PROXY v2 / UDP | `["192.0.2.10"]` | ✗ |
| Kliens → RakNet / UDP | `["192.0.2.10"]` | ✗ |

`config/raknetify2-proxy-protocol.json`

```json
{"trustedProxies":["192.0.2.10"]}
```

### Minecraft ≥ 1.20.5 · `/transfer`

1. Szerver A · Fabric / Forge / NeoForge · `config/raknetify2-transfers.json`

   ```json
   {"destinations":[{"host":"play.example.com","tcpPort":25565,"udpPort":25570}]}
   ```

2. Szerver B · `play.example.com` · `server.properties` → `accepts-transfers=true`
3. Szerver A · `/transfer play.example.com 25565 Alex` → Kliens (Alex) → RakNet · `play.example.com:25570`

### `PacketOrdering`

| | Minecraft |
| --- | --- |
| `ui` | Beállítások |
| `entity` | Csontváz |
| `world_interaction` | Felszerelés |
| `effects` | Részecskék |
| `chunk` | Blokkok |

[PacketOrdering.java](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java)

### Nem kompatibilis verzió!

- Fabric · [`compatibility.json`](https://github.com/pjscruggs/raknetify2/releases) · `gameVersions` / `runtimes` / `depends`
- Forge / NeoForge / Spigot / Paper · [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases)

[Hibajelentés](https://github.com/pjscruggs/raknetify2/issues)

<a name="rk-home"></a>

## Főoldal

<a name="rk-home--raknetify2"></a>

### Raknetify2

A Raknetify2 UDP-n keresztül, a RakNet protokollal továbbítja a Minecraft többjátékos módjának adatait. A forgalmat csatornákra osztja, és mindegyiken megőrzi a csomagok sorrendjét. Ha az egyik csatornán elvész egy csomag, a többi csatornán tovább haladhatnak az adatok. Így a játék akkor is reagálhat a műveleteidre, amikor a rendszer újraküldi a hiányzó adatokat, vagy a világ egyes részeit továbbítja.

Raknetify2 egy függetlenül karbantartott fork a [Raknetify](https://github.com/RelativityMC/raknetify) másolata, eredetileg ishland fejlesztette. A fork támogatást ad hozzá újabb Minecraft verziókhoz, és fenntartja a szállítási, platform integrációkat és kompatibilitási teszteket.

<a name="rk-home--get-started"></a>

### Kezdés

1. [Ellenőrizze a Minecraft és mod kompatibilitását](#rk-compatibility).
2. [Válasszon letöltést és telepítse](#rk-installation).
3. Csatlakozzon egy olyan címmel, mint `raknet;play.example.com`.

<a name="rk-home--server-guides"></a>

### Szerver útmutatók

- [Velocity és BungeeCord](#rk-velocity-and-bungeecord)
- [Függvényfal és router konfiguráció](#rk-firewall-and-router-configuration)
- [Automata átvitel](#rk-automatic-transfers)
- [UDP továbbítás és PROXY protokoll](#rk-udp-forwarding-and-proxy-protocol)
- [UDP port megosztása Simple Voice Chat-el](#rk-simple-voice-chat)
- [Hibaelhárítás és bug jelentések](#rk-troubleshooting)

A mod alkotói használhatják a [csomagrendezési felületet](#rk-mod-integration) a benutzerdefini payload-ok és a Minecraft forgalom közötti függőségek kijelöléséhez.

<a name="rk-home--project-links"></a>

### Projekt linkek

- [Letöltések](https://github.com/pjscruggs/raknetify2/releases)
- [Forráskód](https://github.com/pjscruggs/raknetify2)
- [Problémakövető](https://github.com/pjscruggs/raknetify2/issues)
- [Építési és kompatibilitási ellenőrzések](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml)

Raknetify2 az [MIT licencet](https://github.com/pjscruggs/raknetify2/blob/main/LICENSE) használja és megőrzi az eredeti szerzői jogi megjegyzéseket. Hálózati implementációja a Raknetify-en és a [netty-raknet](https://github.com/RelativityMC/netty-raknet)-en épül.

<a name="rk-installation"></a>

## Telepítés

Töltse le egy kiadást a [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases)-ről. Ellenőrizze a Minecraft verzió és a loader követelményeket a telepítés előtt.

| Hol telepíti | Fájl | Mapp |
| --- | --- | --- |
| Fabric kliens vagy szerver | `raknetify2-fabric-*.jar` | `mods` |
| Forge kliens vagy szerver | `raknetify2-forge-*.jar` | `mods` |
| NeoForge kliens vagy szerver | `raknetify2-neoforge-*.jar` | `mods` |
| Spigot vagy Paper szerver | `raknetify2-spigot-*.jar` | `plugins` |
| Velocity proxy | `raknetify2-velocity-*.jar` | `plugins` |
| BungeeCord proxy | `raknetify2-bungee-*.jar` | `plugins` |

Zárja a kliént vagy állítsa le a szervert, mielőtt lecseréli a JAR-t. Távolítsa el az eredeti Raknetify JAR-t és bármilyen régebbi Raknetify2 JAR-t ugyanazon az telepítésből, mielőtt hozzáadná a új fájlt.

A kliens mappák a Minecraft példányhoz vagy modpackhez tartoznak, amit indít. A szerver és proxy mappák a szerverhez vagy proxyhez tartoznak. Létrehozsa a megfelelő mappát, ha a loaderja még nem hozta létre.

<a name="rk-installation--direct-server-connections"></a>

### Direkt szerverkapcsolatok

1. Telepítsd ki a kliens modot a loaderedhez.
2. Telepítsd ki a megfelelő szerver modot, vagy a Spigot/Paper plugin-et egy kompatibilis szerverre.
3. Kövesd a [Firewall és router konfigurációt](#rk-firewall-and-router-configuration), hogy engedélyezd a UDP kapcsolatokat a szerverhez.
4. Újraindítsd a kliént és a szervert.
5. Adjon meg egy szerver címét, például `raknet;play.example.com` vagy `raknet;play.example.com:25565`.

A `raknet;` előtag nélküli címek TCP-t használnak.

Csak a kliens mod telepítése nem ad RakNet támogatást a távoli szerverhez. A szerver üzemeltetőjenek kell biztosítania egy RakNet végpontot. A mások szerveréhez csatlakozó játékosok általában nem igényelnek bemeneti router továbbítási szabályokat.

<a name="rk-installation--velocity-and-bungeecord"></a>

### Velocity és BungeeCord

Telepítse a megfelelő proxy pluginet és a kliens modot. Kövesse az [Velocity és BungeeCord](#rk-velocity-and-bungeecord) útmutatót a hallgató beállításaihoz, a háttér továbbításához, az hozzáférés korlátozásához és az álacímhez, amelyet a játékosok használnak.

<a name="rk-installation--a-separate-udp-listener-port"></a>

### Egy külön UDP meghallgató port

Egy közvetlen Minecraft szerverhez, állítsa be az alábbi megfelelő Java argumentumot. A proxy operatívok a [Velocity és BungeeCord meghallgató beállításokat](#rk-velocity-and-bungeecord) használják.

| Platform | Java argument | Elfogadott portok |
| --- | --- | --- |
| Fabric, Forge vagy NeoForge szerver | `-Draknetify.fabric.portOverride=25570` | `1` és `65534` között |
| Spigot vagy Paper szerver | `-Draknetify.spigot.portOverride=25570` | `1` és `65535` között |

A Forge és NeoForge megosztott hallgató kódot használják, ezért a tulajdonságuk neve is tartalmazza a `fabric`-et. Cseréld ki a `25570`-et a kívánt UDP port számmal.

Spigot / Paper ≥ [0.1.0-beta.1.431](https://github.com/pjscruggs/raknetify2/releases/tag/v0.1.0-beta.1.431)

Adja meg az argumentumot a `-jar` elé a Java parancsban, vagy a host JVM argumentumok mezőjében. Indítsa újra a szervert, és engedélyezze a választott UDP portot. Ha a nyilvános port is `25570`, csatlakozzon a `raknet;play.example.com:25570` segítségével. Ha egy router fordítja a portot, használja a nyilvános portját a kliens címben. A TCP port változatlan marad.

Spigot/Paper-en az UDP meghallgató a Minecraft TCP meghallgató helyi kötési címét tartja. Egy érvénytelen átírás vagy elfoglalt UDP port megakadályozza a RakNet elindítását. Ellenőrizze a beindítási logot a kötött UDP cím és port számára. Távolítsa el az argumentumot, és indítsa újra, hogy visszatérjen a TCP meghallgató portjához.

Egy router vagy UDP proxy is eltérő nyilvános UDP portot hozhat előtérbe, és továbbíthatja azt a meglévő meghallgatóhoz anélkül, hogy megváltoztatná a szerver Java argumentumait.

<a name="rk-installation--development-builds"></a>

### Fejlesztési buildek

Nyissa meg egy sikeres `main` futást a [GitHub Actions](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml)-ben, és töltse le annak `Artifacts` archivumát. GitHub egy fiókot igényel a munkafolyamat artefaktumainak letöltéséhez. Használja a fent lévő telepítési táblázatot a múltból kiválasztott JAR-típushoz.

<a name="rk-velocity-and-bungeecord"></a>

## Velocity és BungeeCord

A Velocity és BungeeCord a játékosok és a háttér Minecraft szerverek között helyezkednek el. Telepíts Raknetify2-t a proxy-n és minden olyan kliensre, amely RakNet-en keresztül csatlakozik.

```text
Raknetify2 kliens --UDP--> Velocity vagy BungeeCord --TCP--> háttér szerver
```

A háttér szervereknek nem kell Raknetify2-nak ehhez a kapcsolat útvonalhoz. Meg kell tartaniuk a modokat, plugineket és a továbbítási támogatást, amelyet a hálózata igényel. Raknetify2 nem fordítja le a Minecraft verziókat és nem változtatja meg a proxy fiókautentikációját.

<a name="rk-velocity-and-bungeecord--install-the-proxy-plugin"></a>

### Telepítsd a proxy pluginet

1. Ellenőrizd, hogy a proxy-n keresztül történő szokásos TCP kapcsolatok működnek-e, beleértve az autentikációt és a háttér szerverek közötti váltást.
2. Állítsa le a proxyt, és töltse le a megfelelő pluginet a [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases) oldalról.
3. Helyezze a `raknetify2-velocity-*-all.jar` vagy `raknetify2-bungee-*-all.jar` fájlt a proxy `plugins` mappájába. Távolítsa el minden régebbi Raknetify vagy Raknetify2 pluginet ebből a mappából.
4. Telepítse be az alkalmas Raknetify2 kliens modot a [telepítési útmutató](#rk-installation) segítségével.
5. Ellenőrizze az alábbi figyelő beállításokat, újraindítsa a proxyt, és vizsgálja meg a logját a RakNet figyelő hibaüzenetek keresése céljából.
6. Engedélyezze a nyilvános UDP forgalmat a proxyhoz, és korlátozza a háttér játékportokat, ahogy a [Firewall és router konfiguráció](#rk-firewall-and-router-configuration--velocity-or-bungeecord) részletezi.

Használjon kompatibilis Raknetify2 verziót a kliensön és a proxy-n. Ellenőrizze a [Kompatibilitás](#rk-compatibility) megkeverés előtt.

<a name="rk-velocity-and-bungeecord--velocity"></a>

### Velocity

A `velocity.toml` fájl `bind` beállítása adja meg, hogy a Velocity milyen címen és TCP-porton fogad Minecraft-kapcsolatokat. A Raknetify2 alapértelmezés szerint ugyanezt a portszámot használja UDP-hez. A `[servers]` bejegyzések a háttérkiszolgálók TCP-címeire mutassanak. További részletek a [Velocity beállításainak leírásában](https://docs.papermc.io/velocity/configuration/).

Ha külön UDP portot szeretnél használni, adj ezt a JVM argumentet a Velocity indítási parancs előtt: `-jar`

```text
-Draknetify.velocity.portOverride=25570
```

Cserélje ki a `25570`-et a kiválasztott portjával. Ez megváltoztatja a RakNet UDP portját, miközben megőrzi a Velocity TCP portját és a backend címeket. Indítsa újra a Velocityt az argumentum megváltoztatás után.

Konfigurálja a játékos továbbítását a Velocityen és annak háttérrendszerein. Használja a modern továbbítást, ha a háttérszoftver támogatja, és tartsa a továbbítás titkát magánként. Kövesse a háttérszoftverhez specifikus utasításokat a Velocity [játékos információ továbbítási útmutatójában](https://docs.papermc.io/velocity/player-information-forwarding/). Tartsa fenn a háttérszoftver tűzfal korlátozásait a továbbítás mellett.

<a name="rk-velocity-and-bungeecord--bungeecord"></a>

### BungeeCord

BungeeCord'ban a `config.yml` fájlban az egyes `listeners` bejegyzések alatti `host` értéke egy Minecraft figyelő címet és TCP portot azonosít. A Raknetify2 általában UDP-t ad hozzá ehhez a port számhoz. A `servers` bejegyzések tartalmazzák a háttér TCP címeket. Ezeket a beállításokat a [BungeeCord konfigurációs útmutatóban](https://www.spigotmc.org/wiki/bungeecord-configuration-guide/) találja le.

Egy külön UDP porthoz adja hozzá ezt a JVM argumentet a BungeeCord indítási parancs előtt: `-jar`

```text
-Draknetify.bungee.portOverride=25570
```

A felülírás a teljes proxy folyamatra vonatkozik. Több Minecraft figyelővel rendelkező konfiguráció esetén ellenőrizzük a tényleges RakNet végpontokat az indítási naplóban, mielőtt tűzfalszabályokat adnánk hozzá. Indítsuk újra a BungeeCord-at az argumentum módosítása után.

Tartsa meg az account hitelesítést a proxynál. Spigot háttérrendszerek esetén BungeeCord [IP továbbítási útmutatója](https://www.spigotmc.org/wiki/bungeecord-ip-forwarding/) párosítja az `ip_forward: true`-t a proxynál az `settings.bungeecord: true`-val a háttérrendszeren. A továbbítás mag alone nem akadályozza meg, hogy valaki közvetlenül a háttérrendszerhez csatlakozzon. Korlátozza a háttérrendszer hozzáférését a [firewall utasításokkal](#rk-firewall-and-router-configuration--velocity-or-bungeecord).

<a name="rk-velocity-and-bungeecord--choose-the-address-players-use"></a>

### Válassza ki az általa használt címet

Mindkét proxy átírás elfogadja a `1`-től `65534`-ig terjedő portokat. Érvénytelen értékek figyelmen kívül maradnak, ezért ellenőrizze a beindítási naplózásban megadott UDP portot. Távolítsa el az argumentumot, és indítsa újra, hogy visszatérjen a Minecraft meghallgató portjához.

A játékosok a proxy nyilvános hostnévéhez és UDP portjához csatlakoznak, például `raknet;play.example.com:25570`. Ha egy router portot fordít, használja annak nyilvános UDP portját a kliens címben. Azok a címek, amelyek nem tartalmaznak `raknet;` előfixet, továbbra is használják a proxy TCP meghallgatóját.

Hagyja a Query, Geyser és más UDP szolgáltatásokat külön UDP portokon. Egy másik TCP port nem oldja meg a UDP soket konfliktust.

<a name="rk-velocity-and-bungeecord--voice-chat-and-additional-udp-forwarding"></a>

### Hangcsatlakozás és további UDP továbbítás

A Simple Voice Chat saját proxy pluginjét és UDP portját használja a Velocity-n és BungeeCord-on. Kövesse a [Hangcsatlakozási proxy útmutatót](#rk-simple-voice-chat--other-udp-services-and-proxies) erre a beállításra.

Ha külön UDP relay áll a Minecraft proxy előtt és küld PROXY protokoll v2 fejléceket, kövesse beállítást a Raknetify2-ben a [UDP továbbítás és PROXY protokoll](#rk-udp-forwarding-and-proxy-protocol) használatával. A Velocity vagy BungeeCord egyedül telepítése nem igényel ezt a konfigurációt.

<a name="rk-velocity-and-bungeecord--check-the-connection"></a>

### Ellenőrizze a kapcsolatot

Tesztelje külső hálózaton egy Raknetify2 klienssel. Csatlakozzon a proxy-n keresztül, váltson a használt háttér szerverek között, és erősítse meg, hogy a játékos azonosítója és engedélyei helyesek maradnak.

- Ha a TCP a proxyn keresztül működik, de a RakNet időtúllépséget jelez, ellenőrizze a proxy UDP meghallgatóját, a nyilvános portot, az IPv4 és IPv6 útvonalakat és a tűzfal szabályait.
- Ha mindkét távközlés sikertelen, amikor a proxy egy backendhez csatlakozik, ellenőrizze a backend TCP címét, az hozzáférési szabályokat és a játékos továbbítási konfigurációt.
- Ha a proxy foglalt UDP portot jelent, ellenőrizze a Query, Geyser, egy hang proxy, vagy más folyamat, amely hozzá van kötve.

Hibajelentéshez mellékelje a proxy és a háttérkiszolgáló ugyanahhoz a csatlakozási kísérlethez tartozó naplóját. A szükséges verzióadatokat a [Hibaelhárítás](#rk-troubleshooting--report-a-bug) sorolja fel.

<a name="rk-firewall-and-router-configuration"></a>

## Tűzfal és router konfiguráció

Ez az útmutató a szerver üzemeltetőknek szól. A Raknetify2 működő UDP útvonalra van szüksége a szerverhez vagy a RakNet kapcsolatokat elfogadó proxyerhez. Az alapértelmezett beállítás ugyanazt a port számot használja, mint a Minecraft TCP meghallogatója.

Ha a játékosok ugyanazon a helyi hálózaton vannak, használja a szerver helyi címét, és engedélyezze az UDP-t a host tűzfalán. A router port forwarding szükséges, ha az internetforgalomnak át kell haladnia a router IPv4 NAT-ján.

<a name="rk-firewall-and-router-configuration--choose-the-destination-and-port"></a>

### Válassza ki a célpontot és a portot

<a name="rk-firewall-and-router-configuration--direct-server"></a>

#### Direkt szerver

Küldje a nyilvános UDP forgalmat a Minecraft szerverhez, amelyen a Raknetify2 fut. A célport a szerver RakNet UDP meghallogatója. Engedélyezze ezt a portot a szerver gép host tűzfalán. Tartsa meg a meglévő TCP útvonalát a szokásos Minecraft kapcsolatokhoz.

Ha például a Raknetify2 a `25570` UDP-porton figyel, a nyilvános UDP-port forgalmát a kiszolgáló helyi címére, a `25570` portra továbbítsa. A kiszolgáló TCP-portja maradhat `25565`. Másik UDP-port kiválasztásához lásd a [közvetlen kiszolgálókapcsolat beállításait](#rk-installation--a-separate-udp-listener-port).

<a name="rk-firewall-and-router-configuration--velocity-or-bungeecord"></a>

#### Velocity vagy BungeeCord

Küldje a nyilvános UDP forgalmat a Velocity vagy BungeeCord futtatott gépre a Raknetify2 proxy plugin segítségével. Használja a proxy RakNet UDP figyelőjét a továbbítás célpontként. Tartsa meg a proxy meglévő nyilvános TCP útvonalát a szokásos Minecraft kapcsolatokhoz.

A proxy TCP-n kapcsolódik a háttér Minecraft szerverekhez. A Raknetify2 hozzáadása a proxyhoz nem igényel a háttér játékos UDP portjainak megnyitását.

| Kapcsolat | Hozzáférés engedélyezése |
| --- | --- |
| Játékosok a proxynál | Köznyilanos UDP a RakNet hallgatóhoz, plusz a meglévő köznyilanos TCP hallgató |
| Proxy a háttér szerverekhez | Háttér Minecraft TCP portok, csak a tervezett proxy hostokból elérhető |
| Játékosok közvetlenül a backend játékportokra | Blokkálva, IPv6-on keresztül is |

Ha a proxy és a backend közvetlenül egy dedikált, általad irányított gépen fut, a backend figyelők a loopback címeket használhatják, ha a proxy úgy van konfigurálva, hogy elérje őket ott. Más gépek között korlátozza a backend TCP hozzáférést a proxy hostokhoz egy tűzfal segítségével vagy egy elszigetelt magánhálózattal. A konténerek és a menedzselt hostoknak ekvivalens korlátozást kell alkalmazniuk a hálózati elrendezésükhez. Látogasson el a [Velocity backend biztonsági útmutatójához](https://docs.papermc.io/velocity/security/) és a [BungeeCord tűzfal útmutatójához](https://www.spigotmc.org/wiki/firewall-guide/).

A játékos továbbítása és a tűzfal korlátozásai együtt működnek. A közvetlen backend hozzáférés elkerülheti a proxy bejelentkezési ellenőrzéseit. A plugin telepítéséhez, a továbbítási beállításokhoz és a UDP port átírásához kövesse a [Velocity és BungeeCord](#rk-velocity-and-bungeecord).

<a name="rk-firewall-and-router-configuration--public-and-local-port-numbers"></a>

#### Közös és helyi port számok

A nyilvános port és a hallgató port eltérhet, ha egy router fordít át közöttük:

| Beállítás | Használt port |
| --- | --- |
| Ügyfél szerver címe | Nyilvános UDP port |
| A router továbbítási szabályának külső portja | Nyilvános UDP port |
| A router továbbítási szabályának belső portja | A RakNet meghallgató UDP portja |
| A host tűzfalának helyi portja | A RakNet meghallgató UDP portja |

<a name="rk-firewall-and-router-configuration--ipv4-port-forwarding"></a>

### IPv4 port továbbítás

IPv4 router mögött hostinghez:

1. Keresse meg a RakNet kapcsolatokat elfogadó gép helyi IPv4 címét. Használjon DHCP tartalékot vagy megfelelő statikus címet, hogy a továbbítási szabály továbbra is erre a gépre irányuljon.
2. Adjon hozzá egy UDP továbbítási szabályt a játékosok által használt nyilvános port számára.
3. Állítsa a szabály célpontját erre a gép helyi címére és a RakNet meghallgató UDP portjára.
4. Engedélyezze a bemeneti UDP-t a meghallgató porton a host tűzfalban.

Például egy UDP porton, a `25565`-en figyelő szerver használhat egy szabályt, amelynek nyilvános portja `25565`, célcíme `192.168.1.100` és célportja `25565`. Cseréld ki a példa címet a szervered aktuális helyi címmel.

Tartsd meg az eredeti TCP szabályt a szokásos Minecraft kapcsolatokhoz. Egy TCP továbbítási szabály egyedül nem hordoz UDP-t.

<a name="rk-firewall-and-router-configuration--when-forwarding-still-fails"></a>

#### Ha a továbbítás még mindig nem működik

Ellenőrizd, hogy más router vagy az ISP-d végzi-e NAT-ot a forgalom elérése előtt a routeredig. Ha két routert irányítasz, a továbbításnak mindkettőt kell lefednie. Ha az ISP-d hordozó-szintű NAT-ot használ, kérdezz meg, hogy biztosíthat-e nyilvános IPv4 címet, vagy használj hosting szolgáltatást vagy csatornát, amely támogatja a bemeneti UDP-t. A routered továbbítási szabálya nem konfigurálhatja az ISP-d NAT-ját. Lásd meg a [TP-Link port forwarding útmutatót](https://www.tp-link.com/us/support/faq/1379/) a nyilvános WAN cím követelménye miatt.

<a name="rk-firewall-and-router-configuration--ipv6-firewall-rules"></a>

### IPv6 tűzfal szabályok

Engedélyezze a kiválasztott UDP portot a router IPv6 tűzfalán és a host tűzfalán is. Célként tűzze ki a RakNet kapcsolatokat elfogadó gép IPv6 címét.

Ellenőrizze, hogy a hostname IPv6 címe arra a gépre mutat. Ha az IPv6 címe megváltozik, frissítse a DNS rekordot és az adresához kapcsolódó tűzfal szabályokat.

Egy hostname, amely IPv4 és IPv6 címeket is publikál, minden hirdetett címhez működő útvonalat igényel. Ellenőrizze mindkét szabálykört, ha egy játékos csatlakozhat, de egy másik nem.

Ha az IPv4 továbbítás megváltoztatja a port számát, győződjön meg róla, hogy a játékosok által megadott port elérje az IPv6 hallgatót. Az IPv4 port transzláció nem konfigurálja az IPv6 útvonalat.

<a name="rk-firewall-and-router-configuration--hosting-providers-and-tunnels"></a>

### Hosting szolgáltatók és tunnelek

A szolgáltató vagy a tunnellapnak támogatnia kell a nyilvános végponton a UDP-t, amelyet a játékosoknak adsz. Ellenőrizd a port-eloszlásait és a hálózati tűzfal szabályait, valamint a szerver saját tűzfalát is.

Ha egy további UDP proxy továbbítja a kliens címeket PROXY protokoll v2 segítségével, kövesd a [UDP továbbítás és PROXY protokoll](#rk-udp-forwarding-and-proxy-protocol)-t, és korlátozd a beérkező UDP hallgatóját a megbízható proxy-re.

<a name="rk-firewall-and-router-configuration--check-the-connection"></a>

### Ellenőrizze a kapcsolatot

Csatlakozz a szerver helyi hálózataon kívül egy frissített Raknetify2 klienssel, olyan címet használva, mint `raknet;play.example.com:25565`. Használd ezt a címen a nyilvános UDP portot.

Használj valódi RakNet kapcsolatot a útvonal ellenőrzéséhez. Egy UDP szkennelés, amely nem kap választ, nem döntő eredményt jelenthet, mivel egy működő szolgáltatás elutasíthat egy ismeretlen próbatetést. [Nmap UDP szkennelés dokumentációja](https://nmap.org/book/scan-methods-udp-scan.html) elmagyarázza ezt a viselkedést.

Egy sikeres TCP kapcsolat csak a TCP útvonalát erősíti meg. Ha a RakNet időtúllépedés mengalami, ellenőrizd a hallgatót, a továbbítási célpontot, az UDP portot és a tűzfal szabályait a [hibaelhárítási útmutató](#rk-troubleshooting) segítségével.

<a name="rk-compatibility"></a>

## Kompatibilitás

Ellenőrizze a letöltött konkrét kiadás kompatibilitását. A fejlesztői ág olyan támogatást tartalmazhat, amely még nem jelent meg egy kiadásban.

<a name="rk-compatibility--minecraft-and-java-versions"></a>

### Minecraft és Java verziók

Fabric esetén töltse le a `compatibility.json`-t ugyanazon a kiadásból, mint a JAR. Ellenőrizze a Minecraft verzióját a `gameVersions`-ben, majd ellenőrizze a `runtimes` alatt a megfelelő bejegyzést a `depends` követelményei szempontjából. Ez a JSON fájl hivatkozási dokumentum és nem kell a `mods` mappába helyezni.

Forge, NeoForge és Spigot/Paper esetén ellenőrizze az artefaktus és letöltési lista által kijelölt verziókövetelményeket. Az egyik betöltőn való támogatás nem jelenti azt, hogy más betöltőn is van támogatás.

Raknetify2 által megjelölt Java követelménye a minimum. Minecraft vagy a betöltő újabb futási környezetet igényelhet. Válasszon olyan Java verziót, amely megfelel mindháromnak.

<a name="rk-compatibility--client-and-server-versions"></a>

### Ügyfél és szerver verziók

Amikor lehetséges, használjon ugyanazt a Raknetify2 kiadását a kliensön és a szerveren vagy a proxy-n, amely elfogadja a csatlakozását. Ellenőrizze a kiadási jegyzeteket a kiadások keverése előtt. Az enyhített RakNet kapcsolatok támogatást igényelnek az hitelesített enyhítési protokollat mind mindkét végén. Az eredeti Raknetify és Raknetify2 build-ek, amelyek ezt a protokollot megelőzően irodalmaztak, nem tudnak ilyen enyhített kapcsolatokat létrehozni frissített párokhoz.

Raknetify2 hordozza Minecraft meglévő játékprotokollját. Más Minecraft verziókhoz való csatlakozás kompatibilis protokollfordítási beállítási igényel.

<a name="rk-compatibility--other-mods"></a>

### Egyéb modok

A [build folyamat](https://github.com/pjscruggs/raknetify2/blob/main/.github/workflows/build.yml) kompatibilitási ellenőrzéseket tartalmaz Polymer, Krypton, PacketFixer és Fast IP Ping segítségével. Ezek az ellenőrzések magukban foglalják az által a folyamat által kiválasztott verziókat és kombinációkat. Ellenőrizze egy kiadás hozzá tartozó build eredményeit, ha egy adott kombinációt vizsgál.

Ha egy nagyobb modpack sikertelen, kövesse a [hibaelhárítási útmutatót](#rk-troubleshooting). Vegye figyelembe a teljes mod verziókat jelentésében.

<a name="rk-ordered-mode"></a>

## Rendezett mód

<a name="rk-ordered-mode--ordered-mode"></a>

### Rendezett mód

Általában a Raknetify2 lehetővé teszi, hogy független csomagküldő csatornák folytatódjanak, miközben egy csatorna hiányzó adatot vár. A rendezett mód minden Minecraft csomagot egy csatornára helyez, így egy hiányzó csomag megállítja minden későbbi csomagot ebben az irányban, amíg újra küldés nem történik. Ez megőrzi azt az rendet, amit egyes anti-cheat szoftverek várnak, de feladja a Raknetify2 képességét, hogy a kapcsolódó játékforgalmat tovább haladjon a várakozás alatt.

<a name="rk-ordered-mode--enabling-ordered-mode"></a>

### A rendezett mód aktiválása

1. Telepítsen be egy Raknetify2 buildet, amely támogatja az utasított módot a RakNet kapcsolatokat elfogadó szerveren vagy proxynál, és minden RakNet kliensnél.
2. Létrehozzon `config/raknetify2-compatibility.json` fájlt a szerver vagy proxy működési könyvtárához viszonyítva. Létrehozsa a `config` könyvtárat, ha nem létezik.
3. Adja hozzá a következőket:

   ```json
   {"mode": "ordered"}
   ```

4. Újraindítsa a szervert vagy a proxyt.

A kliensek automatikusan követik a szerver beállításait. A játékosoknak nem kell konfigurációs fájlt létrehozniuk vagy megváltoztatniuk a RakNet szerver címüket.

Minden Minecraft csomag egy megbízható, sorrendet követő csatornát használ minden irányban, beleértve a csomag-szélesítőket és a világváltásokat.

<a name="rk-ordered-mode--proxy-setups"></a>

### Proxy beállítások

Ha a játékosok Velocity vagy BungeeCord-on keresztül csatlakoznak, állítsa be a sorrendet módját e proxy-n, még akkor is, ha az anti-cheat egy háttérszerveren fut.

A szabály minden háttérkapcsoláson érvényesül. A sorrendet módban a proxy továbbítja a háttér-tartóélő kéréseket a valódi klienshez, helyett hogy helyileg válaszolna rá.

<a name="rk-ordered-mode--checking-the-setting"></a>

### A beállítás ellenőrzése

Az első RakNet kapcsolatkor a konzol a következőket jelzi:

```text
Raknetify2 compatibility: ordered (updated clients required, genuine acknowledgements)
```

Sikeres kompatibilitási csere után a `ordered compatibility negotiated` üzenet logolódik, amelyet a párt információs címe követ.

Érdemes bekapcsolni az anti-cheat ellenőrzéseket és ellenőrizni saját beállításaidat.

<a name="rk-ordered-mode--older-clients"></a>

### Régebbi kliensek

A RakNet kliensek, amelyek nem támogatják az utasított módot, nem tudnak csatlakozni egy ilyen módot igénylő szerverhez. Frissítsd a Raknetify2-t ezeken a klienseken, vagy csatlakozz a szerver vagy proxy normál TCP címére és portjára, anélkül, hogy a `raknet;` előfixet használnád.

<a name="rk-ordered-mode--returning-to-multichannel-mode"></a>

### Visszatérés a multicanal módba

Cservesse a fájlt:

```json
{"mode": "multichannel"}
```

Ezután indítsa újra a szervert vagy a proxyt. A fájl törlése is visszaállítja a multicanal módot újraindítás után.

<a name="rk-ordered-mode--configuration-problems"></a>

### Konfigurációs problémák

A fájl pontosan egy `mode` nevű beállítást kell tartalmaznia, amelynek értéke vagy `"ordered"`, vagy `"multichannel"` lehet. Az értékek érzékenyek a nagybetűkre.

Érvénytelen vagy olvasatlan konfiguráció elutasítja a RakNet kapcsolatokat. Javítsa a fájlt és indítsa újra a folyamatot.

Ha a konzol továbbra is `multichannel`-t jelent, ellenőrizze, hogy a fájl a RakNet kapcsolatot elfogadó szerver vagy proxy munkaterületében található-e, majd indítsa újra azt a folyamatot.

<a name="rk-automatic-transfers"></a>

## Automata átvitel

A Fabric, Forge és NeoForge szerverek kiválaszthatják a RakNet-et, amikor egy képes ügyfelet egy konfigurált célpontra viszik át. Ez használja Minecraft natív átviteli támogatását, amelyet a [Java Edition 1.20.5](https://feedback.minecraft.net/hc/en-us/articles/26136167989005-Minecraft-Java-Edition-1-20-5-Armored-Paws) vezette be. Ellenőrizze, hogy a Raknetify2 verziója támogatja-e a Minecraft verziót és a betöltőt mindkét végén.

Telepítse be a Raknetify2-t küldő szerveren és ügyfélön. A célpontnak kompatibilis RakNet hallgatót kell biztosítania és elfogadnia a beérkező Minecraft átviteleket.

Ez a konfiguráció a fent említett három mod loader által küldött átvitelre vonatkozik. A Spigot/Paper, Velocity és BungeeCord pluginek nem olvasják ezt az átviteli fájlt.

<a name="rk-automatic-transfers--configure-the-sending-server"></a>

### Konfigurálja a küldő szervert

Létrehozzon a `config/raknetify2-transfers.json` fájlt a küldő szerver könyvtárában:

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

Cserélje ki az példa hostnévét és portjait a céljának értekeivel, majd indítsa újra a küldő szervert. További célpontok ugyanabba az array-be kerülnek.

| Szám | Szemantika |
| --- | --- |
| `host` | Célneév vagy IP-cím, transzport előfixus vagy port nélkül |
| `tcpPort` | Célport az eredeti átviteli kérésben |
| `udpPort` | Köznyilanos RakNet port, amire a továbbított kliensnek kell csatlakoznia |

A TCP és UDP port számai együttes lehetnek. Ha egy router fordítja a UDP portot, használja a köznyilanos portot ebben a fájlban. Írja a portokat JSON számokként.

Küldje át a továbbításokat a célordinál címének és TCP portjának általános címére. A Raknetify2 ellenőrzi, hogy a kliens igazolja-e az automatikus továbbítás támogatását. Egy képességes kliens és egy megfelelő cél esetén a konfigurált UDP portot választja. Más kliensek és nem megfelelő célok az eredeti továbbítás címét tartják meg.

A megfelelő használat a továbbítási kérésből származó hostnév és TCP portot használja. A hostnév nagybetűssége, egy végleges DNS pontja és az egyenértékű IPv6 írásmód normálizálása. A DNS keresések nem vesznek részt a megfelelősségben, így két különböző hostnév, amelyek ugyanarra a címre oldódnak, külön bejegyzéseket igényelnek. A joker bejegyzések nem támogatottak.

<a name="rk-automatic-transfers--destination-setup"></a>

### Cél beállítás

Ha egy cél Minecraft `server.properties`-t használ, állítsa be az `accepts-transfers=true` értéket és indítsa újra. Egy cél proxy saját továbbítási beállításait tartalmazhatja. Minecraft alapértelmezett értéke elutasítja a beérkező továbbításokat, még akkor is, ha normál közvetlen csatlakozás működik.

A cél RakNet figyelőpontja, a nyilvános UDP továbbítása és a host tűzfalának már be kell állítva. A küldő szerver továbbítási fájlja választja ki az a címet, amelyet a klienshez küld.

Ellenőrizze a cél IPv4 és IPv6 útvonalait, ha a hostnév mindkét cím típust publikál. Tesztelje egy egyszerű, közvetlen RakNet kapcsolatot a célhoz, mielőtt megvizsgálná az automatikus átvitel viselkedését.

Tartsa fenn a cél bejelentkezési vagy belépési ellenőrzéseket. Ez a konfiguráció nem biztosítja a játékosok hozzáférését és nem helyettesíti a szerver hitelesítését.

<a name="rk-automatic-transfers--configuration-errors-and-disabling"></a>

### Konfigurációs hibák és kikapcsolás

A hiányzó mezők, ismeretlen mezők, érvénytelen portok és a duplikat célok konfigurációs hibát okoznak a inicializáció során. Használja a szerver naplóját a hiba azonosításához, javítsa meg a JSON-t és indítsa újra.

Az automatikus kiválasztás kikapcsolásához törölje a konfigurációs fájlt, vagy használja `{"destinations": []}`-t, majd indítsa újra a küldő szervert. Átviteli kérései megőrzik eredeti címeket.

<a name="rk-udp-forwarding-and-proxy-protocol"></a>

## UDP továbbítás és PROXY protokoll

Egy UDP proxy továbbíthat RakNet forgalmat és megőrizheti az eredeti kliens címet a PROXY protokoll v2 használatával. Aktiválja ezt a funkciót, ha egy felső UDP proxy küldi ezeket a fejléceket a figyelőpontjához. A szokásos router port továbbításához nem szükséges.

A továbbított UDP forgalmat kapó szerveren vagy Minecraft proxy-n hozzon létre: `config/raknetify2-proxy-protocol.json`:

```json
{
  "trustedProxies": ["192.0.2.10"]
}
```

Cserélje ki a példát a UDP proxy valódi forrás IP címével vagy egy általuk irányított CIDR tartományával. Az címnek megegyeznie kell azzal, amit a kapó figyelőpont lát bármilyen beavatkozó NAT után. Elfogadja az IPv4 és IPv6 literálok. Elutasítja a DNS hostnéveket. Indítsa újra a kapó szervert vagy proxy-t.

Konfigurálja a továbbító proxy-t, hogy küldjön PROXY protokoll v2 fejléceket UDP-hez. A Raknetify2 csak a felsorolt forrásoktól kapott kliens címeket fogad el. A közvetlen RakNet kapcsolatokat, amelyek nem tartalmaznak ezeket a fejléceket, elutasítja, ha ez a konfiguráció aktiválva van. A TCP figyelőpont megőrzi a meglévő konfigurációját.

<a name="rk-udp-forwarding-and-proxy-protocol--trust-and-access"></a>

### Bizalom és hozzáférés

A listán szereplő proxyk megadhatják a kliens címét. A háttérkiszolgáló tűzfalát úgy állítsa be, hogy az UDP-portját csak a kijelölt proxy érhesse el. A megbízható címtartományokat szűkítse a hálózat működéséhez szükséges méretre.

A fájl csak `trustedProxies`-t tartalmazhat, legalább egy bejegyzéssel. Üres tömb hiba. Egy érvénytelen fájl megakadályozza a RakNet meghallogató indítását.

A közvetlen UDP kapcsolatokhoz visszatéréshez törlésse a fájlt, és újraindítsa a meghallogatót. Frissítse az upstream továbbítási viselkedést és a tűzfal szabályait a új útvonalhoz egy időben.

Ha a kapcsolatok sikertelenek ehhez a funkció bekapcsolása után, ellenőrizze a proxy tényleges forrás címét a backend-en, a konfigurált bizalmú tartományt, és azt, hogy a proxy kibocsát-e UDP PROXY protokoll v2 fejléceket.

A Minecraft proxy telepítéséhez és a backend konfigurációjához kövesse a [Velocity és BungeeCord](#rk-velocity-and-bungeecord) útmutatót.

<a name="rk-simple-voice-chat"></a>

## Simple Voice Chat

Raknetify2 megoszthatja szerverének UDP meghallgatóját a Simple Voice Chat-kel a Fabric-, Forge-, NeoForge-, Spigot- és Paper-platformokon.

Telepítse be a Simple Voice Chat-et a szerverre és minden olyan kliensre, amely hangsópédiát szeretne. Kövesse az [összeállítási útmutatóját](https://modrepo.de/minecraft/voicechat/wiki/server_setup) a konfiguráció többi lépéséhez.

Használja a szerver felső szintű `config` könyvtárát Raknetify2 fájlja számára, beleértve a Spigot/Paper esetében is. A Simple Voice Chat saját fájlja a platform-specifikus helyen marad.

<a name="rk-simple-voice-chat--share-the-gameplay-port"></a>

### Megosztás a játékportot

1. Létrehozás a `config/raknetify2-voicechat.json` fájl a szerver könyvtárában a következő tartalommal:

   ```json
   {"enabled": true}
   ```

2. A Simple Voice Chat szerverkonfigurációjában állítsa be a `port=-1`-et. Modolt szervereken ez a `config/voicechat/voicechat-server.properties` fájl. Spigot/Paper esetén ez a `plugins/voicechat/voicechat-server.properties`.
3. Üresen hagyja a `bind_address`-et, ha van egy RakNet hallgató, ami illeszkedik. Ha a szerver több hallgatót futtat ezen a UDP porton, állítsa be a kívánt hallgató helyi címét.
4. Indítsuk újra a szervert és futassuk a `/voicechat test <PLAYERNAME>`-et egy csatlakoztatott lejátszóra.

Ha a RakNet meghallogatója más portot használ a Minecraft-nál, állítsa be a hang `port`-ját kifejezetten erre a helyi UDP portra, ne használja a `-1`-et. Például egy RakNet meghallogatója a helyi UDP porton `25570`-en `port=25570`-t igényel.

Állítsa be a `voice_host`-ot, ha a kliensek más nyilvános címet vagy portot igényelnek. Egy router, amely a nyilvános UDP `25580`-t helyi UDP `25570`-re továbbít, használja `port=25570` és `voice_host=play.example.com:25580`-t. A nyilvános cím a `voice_host`-ban található. A `bind_address` beállítás egy helyi meghallogatót választ.

A Raknetify2 biztosítja a megosztott UDP csatlakozást a Simple Voice Chat API-n keresztül. A Simple Voice Chat kezelésíti a hangos autentikációt és az encriptálást. A játékosok hangos chattet használhatnak TCP vagy RakNet játékbeli kapcsolatokon keresztül.

<a name="rk-simple-voice-chat--other-udp-services-and-proxies"></a>

### Egyéb UDP szolgáltatások és proxyk

Tartsa a Query-t és a Geyser-et külön UDP portokon, a megosztott socket integráció csak a Simple Voice Chat-at támogatja.

Az integráció nem oszt meg hang-proxy soketot Velocity-n vagy BungeeCord-on. Kövesse a [Simple Voice Chat proxy beállítási útmutatóját](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup) és adja a hang-proxy-nek saját UDP portot. Az hivatalos hang-proxy pluginnel állítsa be bármilyen nyilvános `voice_host` átírását a proxy hangkonfigurációjában. Ez a plugin figyelmen kívül hagyja a háttér szerverek `voice_host` beállításait.

Egy általános UDP tunnellához állítsa be a `voice_host`-ot a nyilvános hostname-re és UDP portra, amely továbbít ehhez a szerverhez.

<a name="rk-simple-voice-chat--disable-sharing-or-resolve-a-socket-conflict"></a>

### Engedélyezze a megosztást, vagy oldja meg a soket konfliktust

Ha a napló jelent meg `No RakNet listener matches the voice bind address and port`, erősítse meg, hogy a RakNet sikeresen indult, és hogy a hangport és a kötési cím megegyezik a helyi figyelőjével.

Ha jelent meg `Multiple RakNet listeners match the voice bind address`, válasszon ki egy konkrét illeszkedő helyi címet a `bind_address`-ben, és indítsa újra.

Csak egy Simple Voice Chat plugin biztosíthat UDP csatlakozást. Ha a beindítás jelzi, hogy egy másik plugin már biztosít csatlakozást, válassza ki, melyik csatlakozási integrációt használja.

A Raknetify2 integráció kikapcsolásához állítsa be `{"enabled": false}`-t a hang konfigurációjában, vagy törlje ezt a fájlt. Adjon külön UDP portot a Simple Voice Chat-nek, frissítse a tűzfal vagy továbbítási szabályait, és újraindítsa a szervert.

<a name="rk-troubleshooting"></a>

## Hibaelhárítás

<a name="rk-troubleshooting--tcp-works-but-raknet-times-out"></a>

### A TCP működik, de a RakNet időtúllépedés

Ellenőrizze ezeket a sorrendben:

1. A kliens rendelkezik a megfelelő Raknetify2 moddel a loaderének és a Minecraft verziójának.
2. A csatlakozást elfogadó szerver vagy proxy telepítve és futtatva van Raknetify2-vel, és nincs figyelő (listener) hiba.
3. A cím `raknet;` -el kezdődik és használja a nyilvános UDP portot.
4. A hosting szolgáltató, router és a host firewall mind engedi a UDP-t ezen a porton.
5. A hostname IPv4 és IPv6 címei a kívánt hostra mutatnak, és működő firewall szabályai vannak.

Sikeres TCP kapcsolat csak a TCP útvonalat erősíti meg. Kérem, nézze át a [Firewall és router konfigurációt](#rk-firewall-and-router-configuration) a UDP továbbítás és IPv6 hozzáférés ellenőrzéséhez. Ha bekapcsolják a PROXY protokollot, a klienseknek egy konfigurált megbízható proxyon keresztül kell elérniük a meghallgatót.

<a name="rk-troubleshooting--address-already-in-use"></a>

### Cím már használatban van

Ellenőrizze, hogy más folyamat használja-e a UDP portot. A Query, Geyser és más UDP szolgáltatásoknak saját portjuk kell, hogy legyen. A Simple Voice Chat használhatja a [shared-port integrációt](#rk-simple-voice-chat).

Más helyi UDP portot választhat egy [közvetlen szerver meghallgató beállítás segítségével](#rk-installation--a-separate-udp-listener-port) vagy a [Velocity és BungeeCord beállítás segítségével](#rk-velocity-and-bungeecord). Ellenőrizze a Spigot/Paper beállítás verziókövetelményét. Csak egy router nyilvános portjának megváltoztatása helyi soket konfliktust hagyja fenn.

<a name="rk-troubleshooting--joining-works-but-transfers-fail"></a>

### A csatlakozás működik, de a továbbítások sikertelenek

Csatlakozzon közvetlenül a célhoz a `raknet;` címét használva. Ha ez nem sikerül, javítsa először a cél meghallgatóját vagy a hálózati útvonalat.

Ha a közvetlen csatlakozások működnek, ellenőrizze, hogy a cél elfogadja-e a beérkező átvételt. Egy `server.properties`-t használó Minecraft szervernek `accepts-transfers=true` beállításra van szüksége. A közvetlen csatlakozások nem tesztelik ezt a beállítást.

Ezután vesse össze az átirányításban szereplő gépnevet és TCP-portot a küldő kiszolgáló `config/raknetify2-transfers.json` fájljával. Ellenőrizze, hogy a fájl az újraindítás után betöltődött-e, és hogy a kliens támogatja-e az automatikus RakNet-átirányítást. Lásd az [automatikus átirányításokról szóló útmutatót](#rk-automatic-transfers).

<a name="rk-troubleshooting--encryption-or-protocol-errors"></a>

### Titkosítási vagy protokoll hibák

Ellenőrizze a Raknetify2 verziókat a kapcsolat mindkét végén. Frissítse a kliént és a szervert vagy proxyt együtt, amikor egy kiadás megváltoztatja az eltitkolt protokollot. Tartsa meg a szerver hitelesítési beállításait a vizsgálat során.

<a name="rk-troubleshooting--mod-specific-failures"></a>

### Mod-specifikus hibák

Jegyezze fel, melyik művelet okozza a hibát, például készlet megnyitása, erőforrás csomag fogadása, világok váltása vagy entitás generálása. Ha lehetséges, hasonlítsa össze ugyanazt a műveletet TCP és RakNet között külön teszt telepítéssel.

Néhány özel adatcsomag a vanilla csomagok sorrendjétől függ. A mod szerzők e függőségeket a [csomagok sorrendi felületen](#rk-mod-integration) deklarálhatják.

<a name="rk-troubleshooting--report-a-bug"></a>

### Hibajelentés

Nyissa meg egy hibát a [Raknetify2 hibajelentőkönyvben](https://github.com/pjscruggs/raknetify2/issues) és mellékelje:

- Minecraft, Java, loader és Raknetify2 verziók mindkét oldalon.
- Szerver- és proxy szoftver verziók, beleértve bármilyen UDP továbbító proxyt.
- Egyéb telepített modok és azok verzióinak száma.
- Lépések a probléma reprodukálására és az, amit várttál.
- Az, hogy ugyanaz a lépés működik-e TCP-n.
- Releváns kliens, szerver és proxy log kivonatok ugyanazon kísérletből.

Távolítsa el az hozzáférési tokeneket, jelszavakat és más magáninformációkat a logok feltöltése előtt. Megőrizze a kivételi üzeneteket és a stack trace-eket a probléma diagnosztizálásához szükségesek.

<a name="rk-mod-integration"></a>

## Mod integráció

Raknetify2 lehetővé teszi a modok számára, hogy megjelöljék, mely Minecraft forgalomnak kell maradnia rendezett a saját adatösszegeikkel. Használja ezt, ha egy adatösszege kezelése egy entitást, chunkot, inventárt vagy más állapotot igényel, amelyet korábbi csomagok hoztak létre.

<a name="rk-mod-integration--ordering-groups"></a>

### Rendezési csoportok

| Csoport | Kapcsolódó forgalom |
| --- | --- |
| `ui` | Világfüggetlen menük és interakciók |
| `entity` | Entitás generálása, eltávolítása és mozgása |
| `world_interaction` | Inventárok és más világhoz kötött interakciók |
| `effects` | Hangok és részecskék |
| `chunk` | Terület, blokk és világítási frissítések |

Minden csoport megőrzi a megbízható, sorrendet követő kézbesítést a csatornáján belül. A különböző csoportok közötti csomagok eltérő relatív sorrendben érkezhetnek. Válassza ki a payload függőségéhez megfelelő csoportot.

<a name="rk-mod-integration--optional-fabric-integration"></a>

### Opcionális Fabric integráció

Adjon hozzá egy szolgáltatót a `raknetify:packet_channels` bemenetpont alatt a mod fájlban (`fabric.mod.json`). A szolgáltató a JDK típusokat használva implementálja a `Consumer<BiConsumer<String, String>>`-t. Egy regisztrátort kap, amely egy özel payload azonosítót és egy sorrendi csoportot fogad el.

Összeegleştirje ezt az egységet az aktuális metadátájával, helyettesítve a osztálynevet a szolgáltató teljes minősített nevével:

```json
{
  "entrypoints": {
    "raknetify:packet_channels": [
      "com.example.mod.OrderingProvider"
    ]
  }
}
```

Tartsa meg a `fabric.mod.json` többi részét, beleértve az aktuális bemeneti pontokat. Ez a metadátamáj egy részlete.

Például egy entitás mozgás bővítése regisztrálhatja a `example:entity_path`-et az `entity` csoporttal. Az [Adatcsomag Rendelési API dokumentáció](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java) tartalmazza a szolgáltató implementációt.

A Fabric nem hívja el ezt az bemeneti pontot, ha hiányzik a Raknetify2. A szolgáltatóknek deklarálniuk kell azonosítókat és csoportokat az inicializálás során anélkül, hogy más mod befejezte volna saját inicializációját.

<a name="rk-mod-integration--registration-behavior"></a>

### Regisztrációs viselkedés

A Forge és NeoForge modok, valamint a szerver vagy proxy pluginek, inicializáció során, ha elérhető a Raknetify2, hívhatják meg a `PacketOrdering.register(identifier, group)`-ot. A osztály: `com.ishland.raknetify.api.PacketOrdering`. Regisztráljon a játékos csatlakozásának elfogadása előtt, és tartsa az opcionális integrációs kódot, amely a Raknetify2 osztályainak betöltését halogatja, ha az függőség hiányzik.

A deklarációk az új csatlakozásokra vonatkoznak. A meglévő csatlakozások megőrzik azokat a szabályokat, amelyeket beállításkor kaptak. Azonos deklaráció megismétlése engedélyezett. Konfliktusos csoportok ugyanazon az azonosítóhoz elutasítva.

A payload azonosítóknak érvényes, saját névtérnek kell használniuk. A `minecraft` névtér tartalékolt. A teljes végpont-szintű korlát 128 deklaráció, beleértve a beépített szabályokat és más modok regisztrációit. Azonosítóknak tartalmazhatnak akár 255 ASCII karaktert az API névtér-azonosító szintaxisát használva.

Az aktualizált RakNet párok cserezzek deklarációkat a csatlakozási beállítás során. Egy szerver vagy proxy használhatja egy párt deklarációját, ha nincs helyi szabálya az adott payloadra. A helyi szabályok előnyben részesülnek, és egy párt deklarációi csak az adott csatlakozásra korlátozódnak.

<a name="rk-udp-proxies"></a>

## UDP proxyk

Lásd a [UDP továbbítást és PROXY protokollot](#rk-udp-forwarding-and-proxy-protocol) a UDP relák és továbbított kliens címekről.

A Minecraft proxy beállításához lásd a [Velocity és BungeeCord](#rk-velocity-and-bungeecord).

[English (US)](https://github.com/pjscruggs/raknetify2/wiki/Home)
