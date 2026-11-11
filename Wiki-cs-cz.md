# Raknetify2 · Čeština (Česko)

[Jazyk](https://github.com/pjscruggs/raknetify2/wiki/Languages)

- [Domů](#rk-home)
- [Instalace](#rk-installation)
- [Velocity a BungeeCord](#rk-velocity-and-bungeecord)
- [Konfigurace firewalla a routeru](#rk-firewall-and-router-configuration)
- [Souhlasnost](#rk-compatibility)
- [Seřazený režim](#rk-ordered-mode)
- [Automatické převody](#rk-automatic-transfers)
- [Přesměrování UDP a PROXY protokol](#rk-udp-forwarding-and-proxy-protocol)
- [Simple Voice Chat](#rk-simple-voice-chat)
- [Řešení problémů](#rk-troubleshooting)
- [Integrace modů](#rk-mod-integration)
- [UDP proxyy](#rk-udp-proxies)

## Hra více hráčů

Síťová spojení přes RakNet pro klienty a servery Minecraftu.

[Stáhnout · GitHub](https://github.com/pjscruggs/raknetify2/releases)

| Minecraft | Raknetify2 | Klient / Server |
| --- | --- | --- |
| Fabric | `mods/raknetify2-fabric-*.jar` | Klient / Server |
| Forge | `mods/raknetify2-forge-*.jar` | Klient / Server |
| NeoForge | `mods/raknetify2-neoforge-*.jar` | Klient / Server |
| Spigot / Paper | `plugins/raknetify2-spigot-*.jar` | Server |
| Velocity | `plugins/raknetify2-velocity-*.jar` | Velocity |
| BungeeCord | `plugins/raknetify2-bungee-*.jar` | BungeeCord |

### Přidat server

1. **Hra více hráčů**
2. **Přidat server**
3. **Adresa serveru**

   | | Adresa serveru |
   | --- | --- |
   | RakNet · UDP | `raknet;play.example.com:25565` |
   | TCP | `play.example.com:25565` |

4. **Hotovo**
5. **Připojit se**

### F3 · Raknetify2

| | F3 |
| --- | --- |
| RakNet · UDP | Aktivní · MTU 1400 |
| TCP | Neaktivní |

### Velocity / BungeeCord

1. Klient · Raknetify2 → UDP → Velocity / BungeeCord · Raknetify2
2. Velocity / BungeeCord → TCP → Server

| | Číslo portu · UDP | Java |
| --- | --- | --- |
| Fabric / Forge / NeoForge | 1–65534 | `-Draknetify.fabric.portOverride=25570` |
| Spigot / Paper ≥ 0.1.0-beta.1.431 | 1–65535 | `-Draknetify.spigot.portOverride=25570` |
| Velocity | 1–65534 | `-Draknetify.velocity.portOverride=25570` |
| BungeeCord | 1–65534 | `-Draknetify.bungee.portOverride=25570` |

### Časový limit vypršel

| Adresa serveru | UDP |
| --- | --- |
| `raknet;play.example.com:25580` | `play.example.com:25580` → NAT → `192.0.2.10:25570` |
| Server · `192.0.2.10` | `25570/udp` |

### `config/raknetify2-compatibility.json`

Server / Velocity / BungeeCord

| | JSON |
| --- | --- |
| ① ② ③ | `{"mode":"ordered"}` |
| ① ∥ ② ∥ ③ | `{"mode":"multichannel"}` |

### Simple Voice Chat

| Server | Raknetify2 · UDP 25565 | Simple Voice Chat |
| --- | --- | --- |
| Fabric / Forge / NeoForge | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `config/voicechat/voicechat-server.properties` · `port=-1` |
| Spigot / Paper | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `plugins/voicechat/voicechat-server.properties` · `port=-1` |

[Simple Voice Chat · Velocity / BungeeCord](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup)

### PROXY protocol v2 · UDP

| Adresa serveru | `trustedProxies` | RakNet |
| --- | --- | --- |
| `192.0.2.10` · PROXY v2 / UDP | `["192.0.2.10"]` | ✓ |
| `192.0.2.11` · PROXY v2 / UDP | `["192.0.2.10"]` | ✗ |
| Klient → RakNet / UDP | `["192.0.2.10"]` | ✗ |

`config/raknetify2-proxy-protocol.json`

```json
{"trustedProxies":["192.0.2.10"]}
```

### Minecraft ≥ 1.20.5 · `/transfer`

1. Server A · Fabric / Forge / NeoForge · `config/raknetify2-transfers.json`

   ```json
   {"destinations":[{"host":"play.example.com","tcpPort":25565,"udpPort":25570}]}
   ```

2. Server B · `play.example.com` · `server.properties` → `accepts-transfers=true`
3. Server A · `/transfer play.example.com 25565 Alex` → Klient (Alex) → RakNet · `play.example.com:25570`

### `PacketOrdering`

| | Minecraft |
| --- | --- |
| `ui` | Možnosti |
| `entity` | kostlivec |
| `world_interaction` | Inventář |
| `effects` | Částice |
| `chunk` | Bloky |

[PacketOrdering.java](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java)

### Nekompatibilní verze!

- Fabric · [`compatibility.json`](https://github.com/pjscruggs/raknetify2/releases) · `gameVersions` / `runtimes` / `depends`
- Forge / NeoForge / Spigot / Paper · [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases)

[Nahlásit chyby](https://github.com/pjscruggs/raknetify2/issues)

<a name="rk-home"></a>

## Domů

<a name="rk-home--raknetify2"></a>

### Raknetify2

Raknetify2 používá pro hru více hráčů v Minecraftu protokol RakNet nad UDP. Provoz rozděluje do několika kanálů, z nichž každý zachovává vlastní pořadí paketů. Při ztrátě paketu v jednom kanálu mohou ostatní dál přenášet data. Hra tak může reagovat na akce hráče i při opětovném odesílání chybějících dat nebo přenosu chunků světa.

Raknetify2 je samostatně udržovaný fork modu [Raknetify](https://github.com/RelativityMC/raknetify), jehož původním autorem je ishland. Přidává podporu novějších verzí Minecraftu a udržuje přenosovou vrstvu, integrace s platformami a testy kompatibility.

<a name="rk-home--get-started"></a>

### Začněte

1. [Ověřte kompatibilitu Minecraftu a modů](#rk-compatibility).
2. [Vyberte si stažení a nainstalujte ho](#rk-installation).
3. Připojte se k adrese jako `raknet;play.example.com`.

<a name="rk-home--server-guides"></a>

### Serverové pokyny

- [Velocity a BungeeCord](#rk-velocity-and-bungeecord)
- [Konfigurace firewalla a routeru](#rk-firewall-and-router-configuration)
- [Automatické převody](#rk-automatic-transfers)
- [Přesměrování UDP a PROXY protokol](#rk-udp-forwarding-and-proxy-protocol)
- [Sdílení portu UDP se Simple Voice Chat](#rk-simple-voice-chat)
- [Řešení problémů a hlášení chyb](#rk-troubleshooting)

Autori modů mohou použít [rozhraní pro řazení paketů](#rk-mod-integration) k deklarování závislostí mezi vlastními náplněmi a provozem v Minecraftu.

<a name="rk-home--project-links"></a>

### Projektové odkazy

- [Stahování](https://github.com/pjscruggs/raknetify2/releases)
- [Zdrojový kód](https://github.com/pjscruggs/raknetify2)
- [Sledovací systém problémů](https://github.com/pjscruggs/raknetify2/issues)
- [Výstavba a kontroly kompatibility](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml)

Raknetify2 používá [licenci MIT](https://github.com/pjscruggs/raknetify2/blob/main/LICENSE) a zachovává původní oznámení o autorských právech. Jeho síťové provedení je založeno na Raknetify a [netty-raknet](https://github.com/RelativityMC/netty-raknet).

<a name="rk-installation"></a>

## Instalace

Stáhněte verzi z [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases). Před instalací zkontrolujte verzi Minecraftu a požadavky na loader na tuto verzi.

| Kde se instalujete | Soubor | Složka |
| --- | --- | --- |
| Fabric klient nebo server | `raknetify2-fabric-*.jar` | `mods` |
| Forge client nebo server | `raknetify2-forge-*.jar` | `mods` |
| NeoForge klient nebo server | `raknetify2-neoforge-*.jar` | `mods` |
| Spigot nebo Paper server | `raknetify2-spigot-*.jar` | `plugins` |
| Velocity proxy | `raknetify2-velocity-*.jar` | `plugins` |
| BungeeCord proxy | `raknetify2-bungee-*.jar` | `plugins` |

Zavřete klienta nebo zastavte server před nahrazením jeho JAR souboru. Odstraňte původní Raknetify JAR a jakýkoli starší Raknetify2 JAR soubor z téže instalace před přidáním nového souboru.

Klientovy složky patří k instance Minecraft nebo modpacku, který spouštíte. Serverové a proxy složky patří k instalaci serveru nebo proxy. Vytvořte odpovídající složku, pokud vám její vytvoření ještě nebylo zajištěno.

<a name="rk-installation--direct-server-connections"></a>

### Přímé serverové spojení

1. Nainstalujte klientský mod pro svůj loader.
2. Nainstalujte odpovídající serverový mod nebo plugin Spigot/Paper na kompatibilním serveru.
3. Postupujte podle [konfigurace firewalla a routeru](#rk-firewall-and-router-configuration), abyste povolili UDP spojení se serverem.
4. Znovu spusťte klienta i server.
5. Přidejte adresu serveru, například `raknet;play.example.com` nebo `raknet;play.example.com:25565`.

Adresy bez předpony `raknet;` používají TCP.

Samotné instalování klientového modu nepřidává podporu RakNetu na vzdálený server. Provozovatel serveru musí poskytnout RakNet endpoint. Hráči, kteří se připojují k serveru někoho jiného, obvykle nepotřebují pravidla pro přeposílání dat na vstupní straně.

<a name="rk-installation--velocity-and-bungeecord"></a>

### Velocity a BungeeCord

Nainstalujte odpovídající proxy plugin a klientní mod. Pro nastavení posluchačů, přesměrování backendu, omezení přístupu a adresy, kterou hráči by měli používat, postupujte podle pokynů [Velocity a BungeeCord](#rk-velocity-and-bungeecord).

<a name="rk-installation--a-separate-udp-listener-port"></a>

### Samostatná portová nabídka pro poslech UDP

Pro přímý Minecraft server nastavte níže odpovídající Java argument. Operátoři proxy by měli použít nastavení [Velocity a BungeeCord listener](#rk-velocity-and-bungeecord).

| Platforma | Java argument | Přijaté porty |
| --- | --- | --- |
| Server Fabric, Forge nebo NeoForge | `-Draknetify.fabric.portOverride=25570` | `1` až `65534` |
| Spigot nebo Paper server | `-Draknetify.spigot.portOverride=25570` | `1` až `65535` |

Forge a NeoForge používají sdílený kód naslouchání, takže jejich název vlastnosti také obsahuje `fabric`. Nahraďte `25570` požadovaným UDP portem.

Spigot / Paper ≥ [0.1.0-beta.1.431](https://github.com/pjscruggs/raknetify2/releases/tag/v0.1.0-beta.1.431)

Přidejte argument před `-jar` do Javského příkazu, nebo do pole argumentů JVM vašeho hostitele. Znovu spusťte server a povolte UDP na vybrané portu poslechu. Pokud je veřejný port také `25570`, připojte se pomocí `raknet;play.example.com:25570`. Pokud router port překládá, použijte jeho veřejný port v adrese klienta. TCP port zůstane na svém stávajícím hodnotě.

Na serverech Spigot/Paper používá RakNet pro UDP stejnou místní adresu jako Minecraft pro TCP. Neplatná hodnota nebo obsazený port UDP zabrání spuštění RakNetu. V protokolu při spuštění zkontrolujte skutečnou adresu a port UDP. Pokud chcete znovu použít číslo portu TCP, odeberte argument a server restartujte.

Router nebo UDP proxy může také použít jiný veřejný UDP port a přenášet daty na existující posluchač bez změny Java argumentů serveru.

<a name="rk-installation--development-builds"></a>

### Vývojové verze

Otevřete úspěšný spust `main` v [GitHub Actions](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml) a stáhněte jeho `Artifacts` archiv. GitHub vyžaduje účet pro stahování pracovních artefaktů. Použijte výše uvedenou tabulku s instalačními informacemi k výběru JAR souboru z archivu.

<a name="rk-velocity-and-bungeecord"></a>

## Velocity a BungeeCord

Velocity a BungeeCord stojí mezi hráči a backendovými Minecraft servery. Instalujte Raknetify2 na proxy a na každém klientovi, který se připojí přes RakNet.

```text
Raknetify2 klient --UDP--> Velocity nebo BungeeCord --TCP--> backend server
```

Backend servery pro tuto síťovou cestu nepotřebují Raknetify2. Stále potřebují mody, pluginy a podporu pro přeposílání, které vaše síť vyžaduje. Raknetify2 nepřekládá verze Minecraftu ani nezměňuje autentizaci účtu proxy serveru.

<a name="rk-velocity-and-bungeecord--install-the-proxy-plugin"></a>

### Nainstalujte plugin pro proxy.

1. Potvrďte, že běžné TCP spojení přes váš proxy fungují, včetně autentizace a přepínání mezi backendovými servery.
2. Zastavte proxy a stáhněte odpovídající plugin z [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases).
3. Položte `raknetify2-velocity-*-all.jar` nebo `raknetify2-bungee-*-all.jar` do složky `plugins` proxyho. Odstraňte z této složky jakékoli starší pluginy Raknetify nebo Raknetify2.
4. Nainstalujte odpovídající mod Raknetify2 klienta podle [návodu k instalaci](#rk-installation).
5. Zkontrolujte níže uvedená nastavení posluchače, restartujte proxy a prohlédněte si jeho log pro chyby posluchače RakNet.
6. Povolení veřejného UDP provozu na proxy a omezení portů pro zpracování hraní hry, jak je popsáno v [Konfiguraci firewalla a routeru](#rk-firewall-and-router-configuration--velocity-or-bungeecord).

Používejte kompatibilní verze Raknetify2 na klientovi a proxy. Před kombinací verzí zkontrolujte [kompatibilitu](#rk-compatibility).

<a name="rk-velocity-and-bungeecord--velocity"></a>

### Velocity

Nastavení `bind` v `velocity.toml` určuje adresu a TCP port pro naslouchání Minecraftu Velocity. Raknetify2 obvykle používá stejné číslo portu pro UDP. Položky `[servers]` identifikují backendové servery. Udržujte tyto položky směřující na backendové TCP adresy. Podívejte se na [konfigurační reference Velocity](https://docs.papermc.io/velocity/configuration/).

Chcete-li použít samostatný UDP port, přidejte tento argument JVM před `-jar` v startovacím příkazu Velocity:

```text
-Draknetify.velocity.portOverride=25570
```

Vyměňte `25570` za váš zvolený port. Tím se změní RakNet UDP port, přičemž zůstávají zachovány Velocity TCP port a adresy backendu. Po změně argumentu restartujte Velocity.

Nastavte přesměrování hráčů jak na Velocity, tak na jeho základní servery. Používejte moderní přesměrování, pokud základní software to podporuje, a udržujte toto přesměrování tajně. Dodržujte pokyny specifické pro základní servery v [průvodci přesměrováním informací o hráčích](https://docs.papermc.io/velocity/player-information-forwarding/) Velocity. Zároveň udržujte na místě omezení základního firewally.

<a name="rk-velocity-and-bungeecord--bungeecord"></a>

### BungeeCord

V konfiguračním souboru BungeeCord `config.yml` hodnota `host` pod každým polím `listeners` určuje adresu a TCP port pro naslouchání v Minecraftu. Raknetify2 obvykle na této portové číslo přidá UDP. Polí `servers` se nacházejí základní TCP adresy. Tato nastavení jsou popsána v [guárdě konfigurace BungeeCord](https://www.spigotmc.org/wiki/bungeecord-configuration-guide/).

Pro samostatný UDP port přidejte tento JVM argument před `-jar` v startovacím příkazu BungeeCord:

```text
-Draknetify.bungee.portOverride=25570
```

Přesun může ovlivnit celý proces delegování. U konfigurace s více posluchači pro Minecraft se ujistěte, že skutečné RakNet koncové body jsou uvedeny v startupové logování, než přidáte pravidla firewalla. Po změně argumentů restartujte BungeeCord.

Ověřování účtů na proxy serveru ponechte zapnuté. Pro backendové servery Spigot doporučuje [návod BungeeCord k předávání IP adres](https://www.spigotmc.org/wiki/bungeecord-ip-forwarding/) zapnout `ip_forward: true` na proxy a `settings.bungeecord: true` na backendu. Samotné předávání nezabrání přímému připojení k backendu. Přístup omezte podle [návodu k firewallu](#rk-firewall-and-router-configuration--velocity-or-bungeecord).

<a name="rk-velocity-and-bungeecord--choose-the-address-players-use"></a>

### Vyberte adresu, kterou hráči používají

Oba způsoby přepínání přijímají porty od `1` do `65534`. Neplatné hodnoty jsou ignorovány, proto se ujistěte, že je určen správný UDP port v startupové logování. Odstráňte daný argument a restartujte počítač, abyste se vrátili na pořadové číslo portu posluchače pro Minecraft.

Hráči se připojují k veřejnému hostovému názvu proxy a k UDP portu, například `raknet;play.example.com:25570`. Když router překládá porty, použijte jeho veřejný UDP port v adrese klienta. Adresy bez prefixu `raknet;` nadále používají TCP posluchač proxy.

Nechte Query, Geyser a další služby UDP na samostatných UDP portech. Jiný TCP port nevyřeší konflikt s UDP sockety.

<a name="rk-velocity-and-bungeecord--voice-chat-and-additional-udp-forwarding"></a>

### Hlasové chatování a dodatečné přesměrování UDP

Simple Voice Chat používá svůj vlastní proxy plugin a UDP port na platformách Velocity a BungeeCord. Pro nastavení tohoto prostředí sledujte pokyny pro použití proxy pro hlasovou komunikaci [zde](#rk-simple-voice-chat--other-udp-services-and-proxies).

Pokud se před vaším Minecraft proxy nachází samostatný UDP relay, který odesílá hlavičky protokolu PROXY v2, nakonfigurujte Raknetify2 pomocí [přesměrování UDP a protokolu PROXY](#rk-udp-forwarding-and-proxy-protocol). Instalace Velocity nebo BungeeCord samostatně nevyžaduje takovou konfiguraci.

<a name="rk-velocity-and-bungeecord--check-the-connection"></a>

### Zkontrolujte spojení

Testujte z vnější lokální sítě pomocí klienta Raknetify2. Připojte se prostřednictvím proxyho, přepněte mezi používanými backend servery a ujistěte se, že identita hráče a oprávnění zůstávají správné.

- Pokud funguje TCP přes proxy, ale RakNet dojde k timeoutu, zkontrolujte UDP posluchače proxy, veřejný port, trasy IPv4 a IPv6 a pravidla firewalla.
- Pokud se oba transporty selžou při připojení proxy k backendu, zkontrolujte TCP adresu backendu, pravidla přístupu a konfiguraci přesměrování hráčů.
- Pokud proxy hlásí obsazený UDP port, zkontrolujte, zda není obsazený procesem Query, Geyser, hlasovým proxym nebo jiným procesem, který k němu je připojen.

Pro hlášení zahrněte jak logy proxy, tak i logy backendu z téže pokusy o připojení. Informace o verzi zahrnout naleznete v [Řešení problémů](#rk-troubleshooting--report-a-bug).

<a name="rk-firewall-and-router-configuration"></a>

## Konfigurace firewalla a routeru

Tento průvodce je určen pro provozovatele serverů. Raknetify2 potřebuje funkční UDP směrování k serveru nebo proxyu, který přijímá RakNet spojení. Výchozí nastavení používá stejný port jako TCP posluchač Minecraftu.

Pro hráče ve stejné lokální síti použijte lokální adresu serveru a povolente UDP přes jeho firewall. Potřebujete přepisování portů routeru, pokud musí internetový provoz procházet IPv4 NAT vašeho routeru.

<a name="rk-firewall-and-router-configuration--choose-the-destination-and-port"></a>

### Vyberte cílové místo a port.

<a name="rk-firewall-and-router-configuration--direct-server"></a>

#### Přímý server

Odesílejte veřejný UDP provoz na stroj, který provozuje Minecraft server s Raknetify2. Cílová port je RakNet UDP posluchač tohoto serveru. Tento port musí být povolen ve firewallech hostitelského počítače. Zachovejte také stávající TCP směrování pro běžné Minecraft připojení.

Například, pokud Raknetify2 naslouchá na UDP portu `25570`, přenášejte veřejný UDP port na lokální adresu serveru na portu `25570`. TCP port serveru může zůstat na `25565`. Viz [nastavení posluchače na serveru](#rk-installation--a-separate-udp-listener-port), abyste si vybrali jiný UDP port.

<a name="rk-firewall-and-router-configuration--velocity-or-bungeecord"></a>

#### Velocity nebo BungeeCord

Odesílejte veřejný UDP provoz na stroj spuštěný s Velocity nebo BungeeCordem pomocí pluginu Raknetify2. Použijte posluchač UDP RakNet od proxy serveru jako cíl přenášení. Zachovejte stávající veřejnou TCP trasu proxy serveru pro běžné Minecraft připojení.

Proxy se připojuje k backendovým Minecraft serverem přes TCP. Přidání Raknetify2 do proxy nevyžaduje otevření UDP portů pro hraní hry pro hráče.

| Připojení | Přístup povolený |
| --- | --- |
| Hráči na proxy | Veřejný UDP připojení k posluchači RakNet, spolu s existujícím veřejným TCP posluchačem. |
| Proxy k backendovým serverem | Porty TCP backendových serverů Minecraftu dostupné pouze z určených proxy serverů |
| Hráči přesměrujte přímo na backendové porty pro hraní. | Zůstaňte uzavření, včetně prostřednictvím IPv6. |

Když proxy a backendové servery běží přímo na vyhrazeném počítači, který řídíte, mohou backendoví posluchači používat loopback adresy s proxy konfigurovaným tak, aby k nim mohli dosáhnout. Mezi počítači omezujte TCP přístup k proxy hostům pomocí firewalla nebo izolované privátní sítě. Kontejnery a spravované hosty potřebují odpovídající omezení pro své síťové uspořádání. Viz [Velocityův průvodce bezpečností backendů](https://docs.papermc.io/velocity/security/) a [BungeeCordův průvodce firewallem](https://www.spigotmc.org/wiki/firewall-guide/).

Převod hráčů a omezení firewallu fungují společně. Přímo přístup k backendu může obejít kontroly přihlášení proxy serveru. Pro instalaci pluginů, nastavení převodu a přepínání UDP portů se podívejte na [Velocity a BungeeCord](#rk-velocity-and-bungeecord).

<a name="rk-firewall-and-router-configuration--public-and-local-port-numbers"></a>

#### Veřejné a lokální portové čísla

Veřejná portová adresa a port posluchače se mohou lišit, když router mezi nimi překládá.

| Nastavení | Port k použití |
| --- | --- |
| Adresa klienta a serveru | Veřejný UDP port |
| Přepravní pravidlo routeru pro externí port | Veřejný UDP port |
| Vnitřní port pravidel přenášení routeru | UDP port posluchače RakNet |
| Lokální port firewallem hostitele | UDP port posluchače RakNet |

<a name="rk-firewall-and-router-configuration--ipv4-port-forwarding"></a>

### IPv4 portové přesměrování

Pro hostování za IPv4 routeru:

1. Najděte lokální IPv4 adresu stroje, který přijímá RakNet spojení. Použijte rezervaci DHCP nebo vhodnou statickou adresu, aby pravidlo přesměrování nadále cílilo na tento stroj.
2. Přidejte pravidlo přesměrování UDP pro veřejnou portovou adresu, kterou budou používat hráči.
3. Nastavte cíl pravidla na lokální adresu této mašiny a na UDP port posluchače RakNet.
4. Povolení vstupního UDP na portu posluchače ve firewalle hostitele.

Například server naslouchající na UDP portu `25565` může použít pravidlo s veřejným portem `25565`, cílovou adresou `192.168.1.100` a cílovým portem `25565`. Přepojujte příkladnou adresu na skutečnou lokální adresu vašeho serveru.

Zachovejte stávající pravidlo TCP pro běžné Minecraftové spojení. Pravidlo přesměrování TCP sám o sobě nepřenáší UDP.

<a name="rk-firewall-and-router-configuration--when-forwarding-still-fails"></a>

#### Když přenášení stále nefunguje

Zkontrolujte, zda jiný router nebo váš poskytovatel internetových služeb provádí NAT předtím, než se provoz dostane k vašemu routeru. S dvěma routery musíte ovládat přenosem pro oba. Pokud váš poskytovatel internetových služeb používá NAT na úrovni operátora, zeptejte se, zda může poskytnout veřejnou IPv4 adresu nebo použít hostovací službu nebo tunel, který podporuje vstupní UDP. Pravidla přenosu vašeho routeru nemohou konfigurovat NAT poskytovatele internetových služeb. Viz [pokyny TP-Linku pro portový přenos](https://www.tp-link.com/us/support/faq/1379/) ohledně požadavků na veřejnou WAN adresu.

<a name="rk-firewall-and-router-configuration--ipv6-firewall-rules"></a>

### Pravidla firewallu pro IPv6

Povolení vybranému UDP portu prostřednictvím firewallu routeru pro IPv6 a firewallu hostitele. Cílová adresa IPv6 počítače, který přijímá RakNet spojení.

Zkontrolujte, zda IPv6 adresa hostového názvu směřuje k této mašině. Pokud se její IPv6 adresa změní, aktualizujte záznam DNS a všechna pravidla firewalla specifická pro danou adresu.

Název hostitele, který publikuje jak adresy IPv4, tak IPv6, potřebuje funkční směrování pro každou publikovanou adresu. Zkontrolujte oba soubory pravidel, pokud jeden hráč může připojit, zatímco druhý ne.

Pokud změna směrování IPv4 změní číslo portu, ujistěte se, že port, který používají hráči, dosáhne také IPv6 posluchače. Překlad portu pro IPv4 nekonfiguruje trasu pro IPv6.

<a name="rk-firewall-and-router-configuration--hosting-providers-and-tunnels"></a>

### Hostingoví poskytovatelé a tunely

Provedovatel nebo tunel musí podporovat protokol UDP na veřejném koncovém bodu, který poskytnete hráčům. Zkontrolujte jeho alokace portů, pravidla síťového firewalla a také vlastní firewall serveru.

Pokud dodatečný UDP proxy přenáší adresy klientů pomocí protokolu PROXY v2, postupujte podle [UDP přesměrování a protokolu PROXY](#rk-udp-forwarding-and-proxy-protocol) a omezte přístup k přijímajícímu UDP posluchači pouze na důvěryhodný proxy.

<a name="rk-firewall-and-router-configuration--check-the-connection"></a>

### Zkontrolujte spojení

Připojte se z vnější lokální sítě serveru s aktualizovaným klientem Raknetify2, pomocí adresy např. `raknet;play.example.com:25565`. Použijte ve této adrese veřejný UDP port.

Použijte skutečné RakNet připojení k ověření směru. Scán UDP, který neobdrží žádnou odpověď, může uvést nezávazný výsledek, protože funkční služba může odmítnout neznámý průzkum. [Dokumentace Nmapu k UDP scánu](https://nmap.org/book/scan-methods-udp-scan.html) toto chování vysvětluje.

Úspěšné TCP spojení potvrzuje pouze TCP trasu. Pokud RakNet dojde k časovému limitu, zkontrolujte posluchač, směrovací cíl, UDP port a pravidla firewalla pomocí [návodu pro řešení problémů](#rk-troubleshooting).

<a name="rk-compatibility"></a>

## Souhlasnost

Zkontrolujte kompatibilitu s konkrétní verzí, kterou stáhnete. Vývojová větev může obsahovat podporu, která ještě nebyla zavedena v žádné verzi.

<a name="rk-compatibility--minecraft-and-java-versions"></a>

### Verze Minecraft a Java

Pro Fabric si stáhněte `compatibility.json` ze stejné verze jako JAR. Zkontrolujte svou verzi Minecraftu v `gameVersions`, poté zkontrolujte příslušnou položku v `runtimes` ohledně jejích požadavků na `depends`. Tento JSON soubor je referenční dokument a nemusí být umístěn do složky `mods`.

Pro Forge, NeoForge a Spigot/Paper se podívejte na požadavky na verze, které uvádí artefakt a jeho nabídka ke stažení. Podpora na jednom loaderu neznamená podporu na jiném.

Požadavek na Java, který stanovilo Raknetify2, je minimální. Minecraft nebo loader mohou vyžadovat novější runtime. Vyberte verzi Java, která splňuje všechny tři požadavky.

<a name="rk-compatibility--client-and-server-versions"></a>

### Verze pro klienty a servery

Používejte stejnou verzi Raknetify2 na klientovi i na serveru nebo proxy, který přijímá jeho spojení, pokud je to možné. Před kombinací verzí se podívejte na poznámky k verzi. Zakódovaná RakNet spojení vyžadují podporu autentizovaného šifrovacího protokolu na obou stranách. Původní verze Raknetify a Raknetify2 z doby před zavedením tohoto protokolu nemohou vytvořit tyto zakódované spojení s aktualizovanými protějšky.

Raknetify2 přenáší stávající herní protokol Minecraftu. Pro spojení různých verzí Minecraftu je potřeba kompatibilní nastavení překladu protokolu.

<a name="rk-compatibility--other-mods"></a>

### Další mody

[Proces výroby](https://github.com/pjscruggs/raknetify2/blob/main/.github/workflows/build.yml) zahrnuje kontroly kompatibility s nástroji Polymer, Krypton, PacketFixer a Fast IP Ping. Tyto kontroly se týkají verzí a kombinací vybraných pro tento proces. Při zkoumání konkrétní kombinace je nutné zkontrolovat výsledky výroby spojené s daným vydáním.

V případě selhání v rozsáhlejším modpacku sledujte [návod k řešení problémů](#rk-troubleshooting). Do své zprávy zahrněte kompletní verze modů.

<a name="rk-ordered-mode"></a>

## Seřazený režim

<a name="rk-ordered-mode--ordered-mode"></a>

### Seřazený režim

Raknetify2 obvykle umožňuje, aby ostatní kanály přenášely pakety i v době, kdy jeden kanál čeká na chybějící data. V režimu se zachováním pořadí procházejí všechny pakety Minecraftu jedním kanálem. Ztracený paket pak zdrží všechny další pakety v daném směru až do opětovného doručení. Některé nástroje proti podvádění toto pořadí vyžadují. Během čekání se v tomto režimu pozastaví i nesouvisející herní provoz.

<a name="rk-ordered-mode--enabling-ordered-mode"></a>

### Povolení režimu uspořádání

1. Nainstalujte na serveru nebo proxy, který přijímá RakNet spojení, verzi Raknetify2 podporující zpočátku režim, a také na každém RakNet klientovi.
2. Vytvořte soubor `config/raknetify2-compatibility.json` v adresáři toho serveru nebo proxy serveru. Pokud adresář `config` neexistuje, vytvořte ho.
3. Přidejte následující:

   ```json
   {"mode": "ordered"}
   ```

4. Znovu spusťte server nebo proxy.

Klienti automaticky následují nastavení serveru. Hráči nemusí vytvářet konfigurační soubor ani měnit adresu svého serveru RakNet.

Všechna Minecraftová pakety používají jeden spolehlivý, uspořádaný kanál v každém směru, včetně rozlišovačů balíčků a přechodů mezi světy.

<a name="rk-ordered-mode--proxy-setups"></a>

### Nastavení proxyů

Když hráči připojí prostřednictvím Velocity nebo BungeeCord, musíte na tom proxy nastavit režim pořadového připojení, i když anti-cheat funguje na backendovém serveru.

Tato politika platí pro všechny backend přepínače. V režimu pořadového přenosu proxy přenáší požadavky na udržování spojení na skutečného klienta místo toho, aby je zodpovídal lokálně.

<a name="rk-ordered-mode--checking-the-setting"></a>

### Kontrola nastavení

Při prvním spojení přes RakNet konzole hlásí:

```text
Raknetify2 compatibility: ordered (updated clients required, genuine acknowledgements)
```

Úspěšný výměna kompatibility také zaznamenává `ordered compatibility negotiated`, po kterém následuje adresa protějšku.

Udržujte kontroly proti cheatování aktivované a ověřujte své konkrétní nastavení.

<a name="rk-ordered-mode--older-clients"></a>

### Starší klienti

RakNet klienty, které nepodporují řazený režim, se nemohou připojit k serveru, který ho vyžaduje. Aktualizujte Raknetify2 na těchto klientech nebo se připojte pomocí normální TCP adresy a portu serveru nebo proxy bez prefixu `raknet;`.

<a name="rk-ordered-mode--returning-to-multichannel-mode"></a>

### Přejít zpět do režimu více kanálů

Změněte soubor na:

```json
{"mode": "multichannel"}
```

Poté restartujte server nebo proxy. Odstranění souboru také obnoví režim více kanálů po restartu.

<a name="rk-ordered-mode--configuration-problems"></a>

### Konfigurační problémy

Soubor musí obsahovat přesně jednu nastavení s názvem `mode`, jejíž hodnota musí být buď `"ordered"`, nebo `"multichannel"`. Hodnoty záleží na velikosti písmen.

Neplatná nebo nečitelná konfigurace odmítá RakNet spojení. Opravte soubor a znovu spusťte proces.

Pokud konzole stále hlásí `multichannel`, ověřte, zda je soubor v pracovním adresáři serveru nebo proxyu, který přijímá RakNet spojení, a poté restartujte tento proces.

<a name="rk-automatic-transfers"></a>

## Automatické převody

Seriály Fabric, Forge a NeoForge mohou při přenosu schopného klienta na konfigurovaný cíl použít RakNet. To využívá nativní podporu přenosu v Minecraftu, která byla zavedena v [Java Edition 1.20.5](https://feedback.minecraft.net/hc/en-us/articles/26136167989005-Minecraft-Java-Edition-1-20-5-Armored-Paws). Ujistěte se, že vaše verze Raknetify2 podporuje danou verzi a loader v Minecraftu na obou stranách.

Nainstalujte Raknetify2 na serveru odesílání a na klientovi. Cílový server musí mít kompatibilní službu pro přijímání dat typu RakNet a musí přijímat příchozí přenosy dat typu Minecraft.

Tato konfigurace se vztahuje na přenosy odesílané třemi výše uvedenými modovými načítateli. Pluginy Spigot/Paper, Velocity a BungeeCord tento soubor přenosů nečtou.

<a name="rk-automatic-transfers--configure-the-sending-server"></a>

### Nastavte server pro odesílání dat

Vytvořte soubor `config/raknetify2-transfers.json` v adresáři serveru, který odesílá data.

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

Vyměňte příkladný hostovací název a porty za hodnoty vašeho cílového zařízení, poté restartujte server. Další cílová zařízení se přidají do stejného pole.

| Pole | Význam |
| --- | --- |
| `host` | Cílová hostové jméno nebo IP adresa, bez předpony pro přenos nebo portu. |
| `tcpPort` | Cílová port v původní transakční žádosti |
| `udpPort` | Veřejný port RakNet, se kterým se přenáší klient, by měl kontaktovat |

Čísla portů TCP a UDP mohou být stejná. Pokud router překládá porty UDP, použijte veřejný port uvedený v tomto souboru. Čísla portů zapište jako čísla v formátu JSON.

Odesíláte přenosy na běžné hostové jméno a TCP port cílového počítače. Raknetify2 zkontroluje, zda klient propaguje podporu automatického přenosu. U schopného klienta a odpovídajícího cíle vybere konfigurovaný UDP port. Ostatní klienti a neodpovídající cíle zachovají původní adresu přenosu.

Vyhledávání používá název hostitele a TCP port z požadavku na přenos. Název hostitele je zvýrazněn velkými písmeny, koncový bod DNS je odstraněn a pravopis IPv6 je normalizován. Vyhledávání v DNS neúčinkuje při vyhledávání, takže dvě různé názvy hostitelů, které odpovídají stejné adrese, vyžadují samostatné záznamy. Záznamy s wildkardovými značkami nejsou podporovány.

<a name="rk-automatic-transfers--destination-setup"></a>

### Nastavení cíle

Pro cílový server s konfigurací v `server.properties` Minecraftu nastavte `accepts-transfers=true` a restartujte ho. Cílový proxy může mít svá vlastní nastavení přenosů. Standardně Minecraft odmítá příchozí přenosy, i když normální připojení funguje.

Cílový RakNet posluchač, veřejné přeposílání UDP a firewaj hostitele musí být již nakonfiguroveny. Soubor přenosů odesílajícího serveru vybírá adresu, která je odeslána klientovi.

Zkontrolujte jak IPv4, tak IPv6 směrovky cílového počítače, když je jeho název hostitele publikován pro oba typy adres. Před zkoumáním chování automatického přenosu proveďte běžné přímé spojení přes RakNet s cílovým počítačem.

Zachovejte všechna kontroly přihlášení nebo přístupu k cílovým místem. Tato konfigurace neumožňuje hráčům přístup ani nezastupuje autentizaci serveru.

<a name="rk-automatic-transfers--configuration-errors-and-disabling"></a>

### Konfigurační chyby a vypnutí

Chybějící pole, neznámá pole, neplatná porty a duplicitní cíle způsobují konfigurační chybu během inicializace. Použijte serverový log k identifikaci chyby, opravte JSON a restartujte server.

Chcete-li deaktivovat automatické výběr, odstraňte konfigurační soubor nebo použijte `{"destinations": []}`, poté restartujte server pro odesílání. Jeho přenosové požadavky si zachovají své původní adresy.

<a name="rk-udp-forwarding-and-proxy-protocol"></a>

## Přesměrování UDP a PROXY protokol

UDP proxy může přenášet RakNet provoz a zachovat původní adresu klienta pomocí protokolu PROXY v2. Tuto funkci povolte, když upstream UDP proxy odesílá tyto hlavičky vašemu posluchači. Běžné přeposílání portu routeru to nevyžaduje.

Na serveru nebo v Minecraft proxy, který přijímá přenesený UDP provoz, vytvořte soubor `config/raknetify2-proxy-protocol.json`:

```json
{
  "trustedProxies": ["192.0.2.10"]
}
```

Místo příkladu použijte skutečnou zdrojovou IP adresu UDP proxy nebo rozsah CIDR, který kontrolujete. Adresa musí odpovídat tomu, co přijímající server vidí po jakémkoli NAT přerušení. Přijímané jsou literály IPv4 a IPv6. Názevům DNS jsou odmítnuty. Znovu spusťte přijímající server nebo proxy.

Konfigurujte převodový proxy tak, aby odesílal hlavičky protokolu PROXY v2 pro UDP. Raknetify2 přijímá převzaté adresy klientů pouze z uvedených zdrojů. Přímé RakNet spojení bez těchto hlaviček jsou odmítnuty, když je tato konfigurace aktivována. TCP posluchač si zachovává svou stávající konfiguraci.

<a name="rk-udp-forwarding-and-proxy-protocol--trust-and-access"></a>

### Důvěra a přístup

Každý proxy server v seznamu může předávat adresy klientů. Na firewallu cílového serveru povolte přístup k jeho portu UDP pouze z určeného proxy serveru. Mezi důvěryhodné adresy zahrňte jen nejnutnější rozsahy.

Soubor musí obsahovat pouze `trustedProxies`, minimálně jednu položku. Prázdný pole je chybou. Neplatný soubor zabrání spuštění RakNet posluchače.

Aby se znovu vrátilo k přímým UDP spojením, odstraňte soubor a restartujte posluchač. Zároveň aktualizujte chování převodu dat z upstreamu a pravidla firewalla pro novou trasu.

Pokud se připojení po aktivování této funkce nezdaří, zkontrolujte skutečnou zdrojovou adresu proxy na backendu, konfigurovaný důvěryhodný rozsah a zda proxy vysílá hlavičky protokolu UDP PROXY verze 2.

Pro instalaci proxy pro Minecraft a konfiguraci backendu sledujte [Velocity a BungeeCord](#rk-velocity-and-bungeecord).

<a name="rk-simple-voice-chat"></a>

## Simple Voice Chat

Raknetify2 může sdílet svého serverového posluchače pro UDP s prostředím Simple Voice Chat v prostředcích Fabric, Forge, NeoForge, Spigot a Paper.

Nainstalujte Simple Voice Chat na serveru a na každém klientovi, který chce hlasový chat. Pro ostatní konfiguraci postupujte podle [průvodce serverovou instalací](https://modrepo.de/minecraft/voicechat/wiki/server_setup).

Použijte nadřazenou složku `config` serveru pro soubory Raknetify2, včetně souborů v prostředí Spigot/Paper. Soubory Simple Voice Chat zůstávají na ploše specifické pro danou platformu.

<a name="rk-simple-voice-chat--share-the-gameplay-port"></a>

### Sdílejte port hry

1. V adresáři serveru vytvořte soubor `config/raknetify2-voicechat.json` s následujícím obsahem:

   ```json
   {"enabled": true}
   ```

2. Nastavte `port=-1` v konfiguraci serveru Simple Voice Chat. Na modifikovaných serverech se nachází v `config/voicechat/voicechat-server.properties`. Na Spigot/Paper se nachází v `plugins/voicechat/voicechat-server.properties`.
3. Vypusťte `bind_address` prázdné, pokud existuje jeden odpovídající posluchač RakNet. Pokud server má na tomto UDP portu více posluchačů, nastavte ho na lokální adresu posluchače, kterou chcete sdílet.
4. Znovu spusťte server a spusťte `/voicechat test <PLAYERNAME>` pro připojeného hráče.

Pokud RakNet posluchač používá jiný port než Minecraft, nastavte hodnotu `port` explicitně na tento lokální UDP port místo použití `-1`. Například RakNet posluchač na lokálním UDP portu `25570` potřebuje `port=25570`.

Nastavte `voice_host`, pokud klienti potřebují jinou veřejnou adresu nebo port. Pro router, který přenáší veřejný UDP port `25580` na lokální UDP port `25570`, použijte `port=25570` a `voice_host=play.example.com:25580`. Veřejná adresa se uvede v `voice_host`. Nastavení `bind_address` vybírá lokální posluchač.

Raknetify2 poskytuje sdílený UDP socket prostřednictvím API Simple Voice Chat. Simple Voice Chat zajišťuje autentizaci a šifrování hlasového komunikátu. Hráči mohou používat hlasové chatování s připojením k hernímu prostředí přes TCP nebo RakNet.

<a name="rk-simple-voice-chat--other-udp-services-and-proxies"></a>

### Další služby UDP a proxy servery

Query a Geyser musí být na oddělených UDP portech. Integrace sdíleného soka podporuje pouze Simple Voice Chat.

Integrace nesdílí soket pro hlasový proxy na Velocity nebo BungeeCord. Postupujte podle [návodu k nastavení proxy pro Simple Voice Chat](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup) a přiřaďte hlasovému proxy samostatný UDP port. Pomocí oficiálního pluginu pro hlasový proxy nastavte jakékoli veřejné `voice_host` v konfiguraci proxy pro hlasové služby. Tento plugin ignoruje nastavení `voice_host` z backend serverů.

Pro obecný UDP tunel nastavte `voice_host` na veřejné hostové jméno a UDP port, který směruje na tento server.

<a name="rk-simple-voice-chat--disable-sharing-or-resolve-a-socket-conflict"></a>

### Vypněte sdílení nebo vyřešte konflikt s porty.

Pokud log uvádí `No RakNet listener matches the voice bind address and port`, potvrďte, že RakNet byl úspěšně spuštěn a že hlasový port a adresa pro připojení odpovídají lokálnímu posluchači.

Pokud uvádí `Multiple RakNet listeners match the voice bind address`, vyberte konkrétní lokální adresu v `bind_address` a znovu spusťte zařízení.

Pouze jeden plugin Simple Voice Chat může poskytnout své UDP socket. Pokud startup zjistí, že již jiný plugin poskytuje socket, vyberte, jakou integraci socketu použít.

Abychom zablokovali integraci Raknetify2, nastavte `{"enabled": false}` v jeho hlasové konfiguraci nebo odstraňte tento soubor. Dejte Simple Voice Chatu samostatný UDP port, aktualizujte jeho firewall nebo přepisovací pravidla a restartujte server.

<a name="rk-troubleshooting"></a>

## Řešení problémů

<a name="rk-troubleshooting--tcp-works-but-raknet-times-out"></a>

### TCP funguje, ale RakNet dojde k timeoutu.

Zkontrolujte je v pořadí:

1. Klient má správný mod Raknetify2 pro svůj loader a verzi Minecraftu.
2. Server nebo proxy, který přijímá spojení, má nainstalovaný Raknetify2 a byl spuštěn bez chyb s posluchačem.
3. Adresa začíná `raknet;` a používá veřejný UDP port.
4. Hosting provider, router a firewallem hostu povoleny jsou služby UDP na tomto portu.
5. Název hostitele, jeho adresy IPv4 a IPv6, vedou k zamýšlenému hostiteli a mají funkční pravidla firewallu.

Úspěšné TCP spojení potvrzuje pouze TCP trasu. Pro ověření UDP přenášení a přístupu k IPv6 sledujte [konfiguraci firewalla a routeru](#rk-firewall-and-router-configuration). Pokud je povolen protokol PROXY, musí klienti dosáhnout posluchače prostřednictvím konfigurovaného důvěryhodného proxy.

<a name="rk-troubleshooting--address-already-in-use"></a>

### Adresa již je používána.

Zkontrolujte, zda nepoužívá jiný proces UDP port. Služby Geyser a další UDP služby potřebují své vlastní porty. Simple Voice Chat může použít integraci s [sdíleným portem](#rk-simple-voice-chat).

Můžete si zvolit jiný lokální UDP port pomocí nastavení [direct-server listener](#rk-installation--a-separate-udp-listener-port) nebo nastavení [Velocity a BungeeCord](#rk-velocity-and-bungeecord). Zkontrolujte požadavky na verzi pro nastavení Spigot/Paper. Změna pouze veřejného portu routeru zanechává lokální socketový konflikt.

<a name="rk-troubleshooting--joining-works-but-transfers-fail"></a>

### Připojení funguje, ale přenosy selhávají.

Připojte se přímo k cílovému zařízení pomocí jeho adresy `raknet;`. Pokud to nevyjde, nejprve opravte posluchač cílového zařízení nebo síťovou trasu.

Pokud fungují přímé spojení, zkontrolujte, zda destinátus přijímá příchozí přenosy. Server Minecraftu používající `server.properties` musí mít nastavení `accepts-transfers=true`. Přímé připojení toto nastavení nezkouší.

Poté porovnejte název hostitele přenosu a TCP port s `config/raknetify2-transfers.json` na serveru odesílatele. Ujistěte se, že soubor byl načten po restartu a že klient podporuje automatické RakNet přenosy. Viz [Automatické přenosy](#rk-automatic-transfers).

<a name="rk-troubleshooting--encryption-or-protocol-errors"></a>

### Šifrování nebo chyby v protokolu

Zkontrolujte verze Raknetify2 na obou stranách spojení. Při změně šifovaného protokolu aktualizujte jak klient, tak server nebo proxy. Při vyšetřování zachovejte autentizační nastavení serveru.

<a name="rk-troubleshooting--mod-specific-failures"></a>

### Mod-specifické selhání

Zaznamenejte, která akce způsobí selhání, jako je otevření inventáře, přijetí zdrojového balíčku, změna světů nebo vytvoření entity. Porovnejte stejnou akci přes TCP a RakNet pomocí samostatné testovací instalace, pokud je to možné.

Některé speciální payloady závisí na pořadí standardních paketů. Autori modů mohou tyto závislosti deklarovat prostřednictvím [rozhraní pro pořadí paketů](#rk-mod-integration).

<a name="rk-troubleshooting--report-a-bug"></a>

### Oznamte chybu

Otevřete problém v [trackeru problémů Raknetify2](https://github.com/pjscruggs/raknetify2/issues) a zahrněte:

- Minecraft, verze Java, loader a Raknetify2 na obou stranách.
- Verze serverového a proxy softwaru, včetně jakéhokoli proxy pro přesměrování UDP.
- Další nainstalované mody a jejich verze.
- Kroky pro způsobení problému a to, co jste očekávali.
- Zda stejné kroky fungují i přes TCP.
- Výstupy z logů relevantních klientů, serverů a proxyů z téže pokusy.

Před nahráním logů odstraňte přístupové tokeny, hesla a další soukromé informace. Zachovejte zprávy o výjimkách a stavové stopy potřebné k diagnostice problému.

<a name="rk-mod-integration"></a>

## Integrace modů

Raknetify2 umožňuje modům deklarovat, který Minecraft provoz musí zůstat uspořádaný pomocí jejich vlastních payloadů. Používejte to, když zpracování payloadu vyžaduje entitu, částici, inventář nebo jiný stav stanovený dřívějšími pakety.

<a name="rk-mod-integration--ordering-groups"></a>

### Objednávání skupin

| Skupina | Přidělený provoz |
| --- | --- |
| `ui` | Světově nezávislé menu a interakce |
| `entity` | Vznik entit, jejich odstranění a pohyb |
| `world_interaction` | Zásoby a další interakce závislé na světě |
| `effects` | Zvuky a částice |
| `chunk` | Aktualizace terénu, bloků a osvětlení |

Všechny skupiny zajišťují spolehlivý a uspořádaný doručování v rámci svého kanálu. Pakety v různých skupinách mohou dorazit v odlišném relativním pořadí. Vyberte skupinu, která odpovídá závislosti payloadu.

<a name="rk-mod-integration--optional-fabric-integration"></a>

### Volitelné propojení s Fabricem

Přidejte poskytovatele pod položku `raknetify:packet_channels` v souboru `fabric.mod.json` vašeho modu. Tento poskytovatel implementuje třídu `Consumer<BiConsumer<String, String>>` s využitím typů JDK. Přijímá registrátora, který přijímá určitý identifikátor payloadu a skupinu pořadí.

Přidejte tuto položku do svých stávajících metadat a nahraďte název třídy plným kvalifikovaným názvem vašeho poskytovatele:

```json
{
  "entrypoints": {
    "raknetify:packet_channels": [
      "com.example.mod.OrderingProvider"
    ]
  }
}
```

Zachovejte zbytek vašeho `fabric.mod.json`, včetně jeho stávajících položek. Toto je úryvek z metadatové souboru.

Například rozšíření pohybu entit může zaregistrovat `example:entity_path` do skupiny `entity`. Dokumentace [API pro řazení paketů](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java) obsahuje implementaci tohoto poskytovatele.

Fabric nezapne tento vstupní bod, když Raknetify2 chybí. Prodejci by měli během inicializace deklarovat identifikátory a skupiny, aniž by se spoléhali na to, že jiný mod dokončí svou inicializaci.

<a name="rk-mod-integration--registration-behavior"></a>

### Chování registrace

Mody Forge a NeoForge, stejně jako servery nebo proxy pluginy, mohou během inicializace, kdy je Raknetify2 k dispozici, zavolat `PacketOrdering.register(identifier, group)`. Tato třída je `com.ishland.raknetify.api.PacketOrdering`. Registrované informace je potřeba zahrnout před přijetím spojení hráčů a zamezit tím nahrání tříd Raknetify2, pokud je závislost chybí.

Prohlášení platí pro nová spojení. Stávající spojení zachovávají pravidla, která přijala při nastavení. Je dovoleno opakovat identické prohlášení. Konfliktující skupiny pro stejný identifikátor jsou odmítnuty.

Identifikátory payloadu musí používat platný vlastní jmenný prostor. Jmenný prostor `minecraft` je vyhrazen. Limit pro celý endpoint je 128 deklarací, včetně vestavěných pravidel a registrací z jiných modů. Identifikátory mohou obsahovat až 255 ASCII znaků s použitím syntaxe jmenného prostoru API.

Aktualizovaní RakNet peerové hodnoty vyměňují deklarace během nastavení spojení. Server nebo proxy může použít deklaraci peeru, pokud nemá pro daný payload lokální pravidla. Lokální pravidla mají přednost a deklarace peeru zůstávají omezeny na toto spojení.

<a name="rk-udp-proxies"></a>

## UDP proxyy

Viz [Převod UDP a PROXY protokol](#rk-udp-forwarding-and-proxy-protocol) pro informace o UDP relacích a převzatých klientových adresách.

Pro nastavení proxy v Minecraftu viz [Velocity and BungeeCord](#rk-velocity-and-bungeecord).

[English (US)](https://github.com/pjscruggs/raknetify2/wiki/Home)
