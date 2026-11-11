# Raknetify2 · Furlan (Friûl)

[Lenghe](https://github.com/pjscruggs/raknetify2/wiki/Languages)

- [Pagjine principâl](#rk-home)
- [Instalazion](#rk-installation)
- [Velocity e BungeeCord](#rk-velocity-and-bungeecord)
- [Configurazion dal firewall e dal router](#rk-firewall-and-router-configuration)
- [Compatibilitât](#rk-compatibility)
- [Modalitât ordenade](#rk-ordered-mode)
- [Trasferiments automatics](#rk-automatic-transfers)
- [Inoltri UDP e protocol PROXY](#rk-udp-forwarding-and-proxy-protocol)
- [Simple Voice Chat](#rk-simple-voice-chat)
- [Risoluzion dai problemis](#rk-troubleshooting)
- [Integrazion cun altris mods](#rk-mod-integration)
- [Proxy UDP](#rk-udp-proxies)

## Plui zuiadôrs

Conessions di rêt cun RakNet pai clients e pai servidôrs di Minecraft.

[Discjame · GitHub](https://github.com/pjscruggs/raknetify2/releases)

| Minecraft | Raknetify2 | Client / Servidôr |
| --- | --- | --- |
| Fabric | `mods/raknetify2-fabric-*.jar` | Client / Servidôr |
| Forge | `mods/raknetify2-forge-*.jar` | Client / Servidôr |
| NeoForge | `mods/raknetify2-neoforge-*.jar` | Client / Servidôr |
| Spigot / Paper | `plugins/raknetify2-spigot-*.jar` | Servidôr |
| Velocity | `plugins/raknetify2-velocity-*.jar` | Velocity |
| BungeeCord | `plugins/raknetify2-bungee-*.jar` | BungeeCord |

### Zonte un servidôr

1. **Plui zuiadôrs**
2. **Zonte un servidôr**
3. **Direzion dal servidôr**

   | | Direzion dal servidôr |
   | --- | --- |
   | RakNet · UDP | `raknet;play.example.com:25565` |
   | TCP | `play.example.com:25565` |

4. **Fat**
5. **Jentre tal servidôr**

### F3 · Raknetify2

| | F3 |
| --- | --- |
| RakNet · UDP | Atîf · MTU 1400 |
| TCP | Inatîf |

### Velocity / BungeeCord

1. Client · Raknetify2 → UDP → Velocity / BungeeCord · Raknetify2
2. Velocity / BungeeCord → TCP → Servidôr

| | Numar de puarte · UDP | Java |
| --- | --- | --- |
| Fabric / Forge / NeoForge | 1–65534 | `-Draknetify.fabric.portOverride=25570` |
| Spigot / Paper ≥ 0.1.0-beta.1.431 | 1–65535 | `-Draknetify.spigot.portOverride=25570` |
| Velocity | 1–65534 | `-Draknetify.velocity.portOverride=25570` |
| BungeeCord | 1–65534 | `-Draknetify.bungee.portOverride=25570` |

### Conession scjadude

| Direzion dal servidôr | UDP |
| --- | --- |
| `raknet;play.example.com:25580` | `play.example.com:25580` → NAT → `192.0.2.10:25570` |
| Servidôr · `192.0.2.10` | `25570/udp` |

### `config/raknetify2-compatibility.json`

Servidôr / Velocity / BungeeCord

| | JSON |
| --- | --- |
| ① ② ③ | `{"mode":"ordered"}` |
| ① ∥ ② ∥ ③ | `{"mode":"multichannel"}` |

### Simple Voice Chat

| Servidôr | Raknetify2 · UDP 25565 | Simple Voice Chat |
| --- | --- | --- |
| Fabric / Forge / NeoForge | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `config/voicechat/voicechat-server.properties` · `port=-1` |
| Spigot / Paper | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `plugins/voicechat/voicechat-server.properties` · `port=-1` |

[Simple Voice Chat · Velocity / BungeeCord](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup)

### PROXY protocol v2 · UDP

| Direzion dal servidôr | `trustedProxies` | RakNet |
| --- | --- | --- |
| `192.0.2.10` · PROXY v2 / UDP | `["192.0.2.10"]` | ✓ |
| `192.0.2.11` · PROXY v2 / UDP | `["192.0.2.10"]` | ✗ |
| Client → RakNet / UDP | `["192.0.2.10"]` | ✗ |

`config/raknetify2-proxy-protocol.json`

```json
{"trustedProxies":["192.0.2.10"]}
```

### Minecraft ≥ 1.20.5 · `/transfer`

1. Servidôr A · Fabric / Forge / NeoForge · `config/raknetify2-transfers.json`

   ```json
   {"destinations":[{"host":"play.example.com","tcpPort":25565,"udpPort":25570}]}
   ```

2. Servidôr B · `play.example.com` · `server.properties` → `accepts-transfers=true`
3. Servidôr A · `/transfer play.example.com 25565 Alex` → Client (Alex) → RakNet · `play.example.com:25570`

### `PacketOrdering`

| | Minecraft |
| --- | --- |
| `ui` | Opzions |
| `entity` | Scheletri |
| `world_interaction` | Inventari |
| `effects` | Particelis |
| `chunk` | Blocs |

[PacketOrdering.java](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java)

### Version incompatibile!

- Fabric · [`compatibility.json`](https://github.com/pjscruggs/raknetify2/releases) · `gameVersions` / `runtimes` / `depends`
- Forge / NeoForge / Spigot / Paper · [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases)

[Segnale erôrs](https://github.com/pjscruggs/raknetify2/issues)

<a name="rk-home"></a>

## Pagjine principâl

<a name="rk-home--raknetify2"></a>

### Raknetify2

Raknetify2 al dopre RakNet su UDP par zuiâ in plui personis in Minecraft. Al divît il trafic in canâi che a consegnin i pachets ognidun tal so ordin. Se un pachet si piert, chei altris canâi a puedin continuâ a trasmeti. Il zûc cussì al pues continuâ a rispuindi intant che si torne a mandâ i dâts pierdûts o si trasferìs i tocs dal mont.

Raknetify2 al derive di [Raknetify](https://github.com/RelativityMC/raknetify), creât di ishland. Chest ram al ven mantignût par cont so. Al zonte il supuart pes versions plui gnovis di Minecraft e al manten il traspuart di rêt, la integrazion cu lis plataformis e lis provis di compatibilitât.

<a name="rk-home--get-started"></a>

### Prims pas

1. [Controle la compatibilitât di Minecraft e des mod](#rk-compatibility).
2. [Sielç il file just e instalilu](#rk-installation).
3. Conetiti cuntune direzion tant che `raknet;play.example.com`.

<a name="rk-home--server-guides"></a>

### Guidis pai servidôrs

- [Velocity e BungeeCord](#rk-velocity-and-bungeecord)
- [Configurazion dal firewall e dal router](#rk-firewall-and-router-configuration)
- [Trasferiments automatics](#rk-automatic-transfers)
- [Inoltri UDP e protocol PROXY](#rk-udp-forwarding-and-proxy-protocol)
- [Condividi une puarte UDP cun Simple Voice Chat](#rk-simple-voice-chat)
- [Risoluzion dai problemis e segnalazions di erôrs](#rk-troubleshooting)

I autôrs di mod a puedin doprâ la [interface pal ordenament dai pachets](#rk-mod-integration) par declarâ lis dipendencis tra i lôr messaçs personalizâts e il trafic di Minecraft.

<a name="rk-home--project-links"></a>

### Leams dal progjet

- [Discjamadis](https://github.com/pjscruggs/raknetify2/releases)
- [Codiç sorzint](https://github.com/pjscruggs/raknetify2)
- [Regjistri dai problemis](https://github.com/pjscruggs/raknetify2/issues)
- [Controi di compilazion e di compatibilitât](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml)

Raknetify2 al è distribuît cu la [licence MIT](https://github.com/pjscruggs/raknetify2/blob/main/LICENSE) e al manten i avîs origjinâi sui dirits di autôr. La part di rêt si base su Raknetify e su [netty-raknet](https://github.com/RelativityMC/netty-raknet).

<a name="rk-installation"></a>

## Instalazion

Discjame une version de [pagjine des versions su GitHub](https://github.com/pjscruggs/raknetify2/releases). Prime di instalâle, controle la version di Minecraft e il gjestôr des mod che a coventin.

| Tip di instalazion | File | Cartele |
| --- | --- | --- |
| Client o servidôr Fabric | `raknetify2-fabric-*.jar` | `mods` |
| Client o servidôr Forge | `raknetify2-forge-*.jar` | `mods` |
| Client o servidôr NeoForge | `raknetify2-neoforge-*.jar` | `mods` |
| Servidôr Spigot o Paper | `raknetify2-spigot-*.jar` | `plugins` |
| Proxy Velocity | `raknetify2-velocity-*.jar` | `plugins` |
| Proxy BungeeCord | `raknetify2-bungee-*.jar` | `plugins` |

Siere il client o ferme il servidôr prime di rimplaçâ il so JAR. Gjave di chê instalazion il JAR dal Raknetify origjinâl e cualsisei JAR plui vieri di Raknetify2 prime di zontâ chel gnûf.

Pal client, dopre lis cartelis de istance di Minecraft o dal pachet di mod che tu inviïs. Pal servidôr o pal proxy, dopre lis cartelis de sô instalazion. Se il gjestôr des mod nol à ancjemò creât la cartele che ti covente, creile.

<a name="rk-installation--direct-server-connections"></a>

### Conession direte al servidôr

1. Instale sul client la mod juste pal to gjestôr des mod.
2. Instale la mod corispondente sul servidôr o, se il servidôr al è compatibil, il plugin di Spigot/Paper.
3. Par permeti lis conessions UDP al servidôr, seguìs la [guide pe configurazion dal firewall e dal router](#rk-firewall-and-router-configuration).
4. Torne a inviâ il client e il servidôr.
5. Sielç «Zonte un servidôr» e scrîf une direzion tant che `raknet;play.example.com` o `raknet;play.example.com:25565`.

Lis direzions cence il prefìs `raknet;` a doprin TCP.

Instalâ la mod sul client nol baste par zontâ il supuart RakNet a un servidôr lontan. L'aministradôr al à di meti a disposizion un pont di conession RakNet sul servidôr. Par jentrâ tal servidôr di cualchidun altri, di solit ai zuiadôrs no ur coventin regulis di inoltri des puartis in jentrade sul lôr router.

<a name="rk-installation--velocity-and-bungeecord"></a>

### Velocity e BungeeCord

Instale il plugin just sul proxy e la mod sul client. Cjale [Velocity e BungeeCord](#rk-velocity-and-bungeecord) pes impostazions di scolte, pal inoltri des informazions ai servidôrs di zûc, pes limitazions di acès e pe direzion di dâ ai zuiadôrs.

<a name="rk-installation--a-separate-udp-listener-port"></a>

### Une puarte separade pe scolte UDP

Se i zuiadôrs si conetin dret al servidôr Minecraft, dopre l'argoment Java corispondent de tabele. Se tu gjestissis un proxy, cjale lis [impostazions di scolte di Velocity e BungeeCord](#rk-velocity-and-bungeecord).

| Plateforme | Argoment Java | Puartis acetadis |
| --- | --- | --- |
| Servidôr Fabric, Forge o NeoForge | `-Draknetify.fabric.portOverride=25570` | Di `1` a `65534` |
| Servidôr Spigot o Paper | `-Draknetify.spigot.portOverride=25570` | Di `1` a `65535` |

Forge e NeoForge a condividin il codiç di scolte cun Fabric, par chel il non de proprietât al conten ancje `fabric`. Rimplaçe `25570` cu la puarte UDP che tu vuelis doprâ.

Spigot / Paper ≥ [0.1.0-beta.1.431](https://github.com/pjscruggs/raknetify2/releases/tag/v0.1.0-beta.1.431)

Zonte l'argoment prime di `-jar` tal comant Java o tal cjamp dai argoments de JVM dal servizi di hosting. Torne a inviâ il servidôr e permet UDP su la puarte sielte. Se ancje la puarte publiche e je `25570`, conetiti a `raknet;play.example.com:25570`. Se il router al cambie il numar di puarte, te direzion dal client dopre la puarte publiche. La puarte TCP e manten il so numar.

Su Spigot/Paper, RakNet al scolte in UDP su la stesse direzion locâl che Minecraft al dopre par TCP. Une impostazion no valide o une puarte UDP ocupade e impedìs l'inviament di RakNet. Controle tal regjistri di inviament la direzion e la puarte UDP di scolte. Par tornâ al numar de puarte TCP, gjave l'argoment e torne a inviâ il servidôr.

Ancje un router o un proxy UDP al pues esponi une puarte UDP publiche diferente e indreçâ i pachets ae puarte di scolte esistente cence cambiâ i argoments Java dal servidôr.

<a name="rk-installation--development-builds"></a>

### Versions di svilup

In [GitHub Actions](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml), vierç une esecuzion dal ram `main` che si sedi sierade ben e discjame l'archivi sot di `Artifacts`. Par discjamâ chescj files al covente un account GitHub. Dopre la tabele di instalazion parsore par sielzi il JAR che ti covente.

<a name="rk-velocity-and-bungeecord"></a>

## Velocity e BungeeCord

Velocity e BungeeCord a stan tra i zuiadôrs e i servidôrs di zûc di Minecraft. Instale Raknetify2 sul proxy e su ogni client che al à di conetisi cun RakNet.

```text
Client Raknetify2 --UDP--> Velocity o BungeeCord --TCP--> servidôr di zûc
```

Par cheste vie i servidôrs di zûc no àn bisugne di Raknetify2. A àn dut câs di vê lis mods, i plugins e il supuart pal inoltri che ur coventin pe tô rêt. Raknetify2 nol tradûs tra versions di Minecraft e nol cambie la autenticazion dai accounts dal proxy.

<a name="rk-velocity-and-bungeecord--install-the-proxy-plugin"></a>

### Instalâ il plugin sul proxy

1. Controle che lis conessions TCP normâls a funzionin a traviers dal proxy, ancje par autenticâsi e par passâ di un servidôr di zûc a un altri.
2. Ferme il proxy e discjame il plugin corispondent de [pagjine des versions su GitHub](https://github.com/pjscruggs/raknetify2/releases).
3. Met `raknetify2-velocity-*-all.jar` o `raknetify2-bungee-*-all.jar` te cartele `plugins` dal proxy. Gjave di chê cartele ogni vecje version dal plugin Raknetify o Raknetify2.
4. Seguìs la [guide di instalazion](#rk-installation) par instalâ la mod Raknetify2 adate al client.
5. Controle lis impostazions di scolte chi sot, torne a inviâ il proxy e cjale tal so regjistri se RakNet al à vût erôrs tal vierzi la puarte di scolte.
6. Permet il trafic UDP public viers il proxy e limite l'acès aes puartis dai servidôrs di zûc come indicât te [guide pal firewall e pal router](#rk-firewall-and-router-configuration--velocity-or-bungeecord).

Dopre versions compatibilis di Raknetify2 sul client e sul proxy. Prime di miscliâ versions diferentis, cjale [Compatibilitât](#rk-compatibility).

<a name="rk-velocity-and-bungeecord--velocity"></a>

### Velocity

In `velocity.toml`, la impostazion `bind` e stabilìs la direzion e la puarte TCP dulà che Velocity al scolte lis conessions Minecraft. Raknetify2 di solit al dopre il stes numar di puarte par UDP. Lis vôs di `[servers]` a identifichin i servidôrs di zûc. Lasse intes vôs lis direzions TCP di chei servidôrs. Cjale la [reference di configurazion di Velocity](https://docs.papermc.io/velocity/configuration/).

Par doprâ une puarte UDP diferente, zonte chest argoment de JVM prime di `-jar` tal comant di inviament di Velocity:

```text
-Draknetify.velocity.portOverride=25570
```

Rimplaçe `25570` cu la puarte sielte. Al cambie dome il numar UDP di RakNet. La puarte TCP di Velocity e lis direzions dai servidôrs di zûc a restin chelis di prime. Torne a inviâ Velocity dopo vê cambiât l'argoment.

Configure l'inoltri des informazions dai zuiadôrs sedi su Velocity sedi sui servidôrs di zûc. Se il program dal servidôr di zûc al supuarte l'inoltri moderni, doprilu e ten segrete la clâf di inoltri. Seguìs i pas pal to program te [guide di Velocity pal inoltri des informazions dai zuiadôrs](https://docs.papermc.io/velocity/player-information-forwarding/). Sul firewall dai servidôrs di zûc, ten ativis ancje lis restrizions di acès.

<a name="rk-velocity-and-bungeecord--bungeecord"></a>

### BungeeCord

Tal file `config.yml` di BungeeCord, il valôr di `host` in ogni vôs di `listeners` al indiche une direzion e une puarte TCP di scolte par Minecraft. Di solit Raknetify2 al zonte UDP sul stes numar di puarte. In `servers` a van lis direzions TCP dai servidôrs di zûc. Cjale la [guide di configurazion di BungeeCord](https://www.spigotmc.org/wiki/bungeecord-configuration-guide/).

Par doprâ une puarte UDP diferente, zonte chest argoment de JVM prime di `-jar` tal comant di inviament di BungeeCord:

```text
-Draknetify.bungee.portOverride=25570
```

La impostazion e vâl par dut il procès dal proxy. Se Minecraft al scolte su plui direzions, prime di zontâ regulis al firewall controle tal regjistri di inviament lis direzions e lis puartis che RakNet al à viert pardabon. Torne a inviâ BungeeCord dopo vê cambiât l'argoment.

Ten ative la autenticazion dai accounts sul proxy. Pai servidôrs di zûc Spigot, la [guide di BungeeCord pal inoltri des direzions IP](https://www.spigotmc.org/wiki/bungeecord-ip-forwarding/) e combine `ip_forward: true` sul proxy cun `settings.bungeecord: true` sul servidôr di zûc. L'inoltri par cont so nol impedìs a une persone di conetisi dret al servidôr di zûc. Limite l'acès lant daûr des [istruzions pal firewall](#rk-firewall-and-router-configuration--velocity-or-bungeecord).

<a name="rk-velocity-and-bungeecord--choose-the-address-players-use"></a>

### Sielzi la direzion che a dopraran i zuiadôrs

Su ducj i doi i proxy la puarte sielte e pues lâ di `1` a `65534`. I valôrs no valits a vegnin ignorâts, par chest controle te liste dal inviament la puarte UDP vierte pardabon. Gjave l'argoment e torne a inviâ par tornâ al numar de puarte di scolte di Minecraft.

I zuiadôrs si conetin al non public de machine dal proxy e ae sô puarte UDP, par esempli `raknet;play.example.com:25570`. Se un router al cambie i numars di puarte, met la puarte UDP publiche te direzion dal client. Lis direzions cence il prefìs `raknet;` a continuin a doprâ la puarte TCP dal proxy.

Ten Query, Geyser e chei altris servizis UDP su puartis UDP separadis. Cambiâ dome une puarte TCP nol risolf un conflit tra sockets UDP.

<a name="rk-velocity-and-bungeecord--voice-chat-and-additional-udp-forwarding"></a>

### Simple Voice Chat e altris relés UDP

Su Velocity e BungeeCord, Simple Voice Chat al dopre il so plugin di proxy e la sô puarte UDP. Seguìs lis [istruzions di Simple Voice Chat pal proxy](#rk-simple-voice-chat--other-udp-services-and-proxies) par configurâju.

Se un relé UDP devant dal proxy Minecraft al mande intestazions dal protocol PROXY v2, configure Raknetify2 seont la guide [Inoltri UDP e protocol PROXY](#rk-udp-forwarding-and-proxy-protocol). Instalâ Velocity o BungeeCord cence chel relé nol domande cheste configurazion.

<a name="rk-velocity-and-bungeecord--check-the-connection"></a>

### Controlâ la conession

Fâs une prove di difûr de tô rêt locâl cuntun client Raknetify2. Jentre a traviers dal proxy, passe di un dai tiei servidôrs di zûc a un altri e controle che la identitât e i permès dal zuiadôr a restin juscj.

- Se TCP al funzione a traviers dal proxy ma al scjât il timp di spiete di RakNet, controle la puarte UDP di scolte dal proxy, la puarte publiche, lis rotis IPv4 e IPv6 e lis regulis dal firewall.
- Se ducj i doi i traspuarts a falissin cuant che il proxy si conet a un servidôr di zûc, controle la direzion TCP, lis regulis di acès e la configurazion di inoltri des informazions dai zuiadôrs su chel servidôr.
- Se il proxy al dîs che la puarte UDP e je ocupade, controle se le dopre Query, Geyser, un proxy pe vôs o un altri procès.

Se tu segnalis un probleme, inclût i regjistris dal proxy e dal servidôr di zûc pe stesse tentative di conession. [Risoluzion dai problemis](#rk-troubleshooting--report-a-bug) al indiche cuâls versions specificâ.

<a name="rk-firewall-and-router-configuration"></a>

## Configurazion dal firewall e dal router

Cheste guide e je pai aministradôrs di servidôrs. Raknetify2 al à bisugne di une rote UDP che e rive al servidôr o al proxy che al acete lis conessions RakNet. La configurazion iniziâl e dopre il stes numar di puarte che Minecraft al dopre par TCP.

Se i zuiadôrs a son te stesse rêt locâl, dopre la direzion locâl dal servidôr e permet UDP tal firewall de machine. Il router al à di indreçâ la puarte se il trafic che al ven di internet al à di passâ pal so NAT IPv4.

<a name="rk-firewall-and-router-configuration--choose-the-destination-and-port"></a>

### Sielzi la destinazion e la puarte

<a name="rk-firewall-and-router-configuration--direct-server"></a>

#### Servidôr diret

Mande il trafic UDP public ae machine che e fâs funzionâ il servidôr Minecraft cun Raknetify2. La puarte di destinazion e je la puarte UDP di scolte di RakNet su chel servidôr. Vierç chê puarte tal firewall de machine. Ten la rote TCP esistente pes conessions normâls di Minecraft.

Par esempli, se Raknetify2 al scolte su la puarte UDP `25570`, dreçe la puarte UDP publiche ae direzion locâl dal servidôr su la puarte `25570`. La puarte TCP dal servidôr e pues restâ `25565`. Cjale lis [impostazions di scolte dal servidôr diret](#rk-installation--a-separate-udp-listener-port) par sielzi une altre puarte UDP.

<a name="rk-firewall-and-router-configuration--velocity-or-bungeecord"></a>

#### Velocity o BungeeCord

Mande il trafic UDP public ae machine che e fâs funzionâ Velocity o BungeeCord cul plugin Raknetify2. La destinazion e je la puarte UDP di scolte dal proxy. Ten la rote TCP publiche dal proxy pes conessions normâls di Minecraft.

Il proxy si conet ai servidôrs di zûc di Minecraft in TCP. Zontâ Raknetify2 al proxy nol domande di vierzi ai zuiadôrs lis puartis UDP di zûc dai servidôrs.

| Conession | Acès di permeti |
| --- | --- |
| Dai zuiadôrs al proxy | UDP public ae puarte di scolte RakNet, in plui de puarte TCP publiche esistente |
| Dal proxy ai servidôrs di zûc | Puartis TCP di Minecraft dai servidôrs di zûc, accessibilis dome des machinis dai proxy previodûts |
| Dai zuiadôrs diretementri aes puartis dai servidôrs di zûc | Ten blocât chest acès, ancje su IPv6 |

Se il proxy e i servidôrs di zûc a lavorin diretementri suntune machine dedicade che tu ministris, i servidôrs di zûc a puedin scoltâ su lis direzions di loopback cul proxy configurât par conetisi li. Su machinis diferentis, limite l'acès TCP aes machinis dai proxy cuntun firewall o cuntune rêt privade isolade. Tai contignidôrs e tal hosting gjestît a coventin limitazions equivalentis pe lôr rêt. Cjale la [guide di Velocity pe sigurece dai servidôrs di zûc](https://docs.papermc.io/velocity/security/) e la [guide pal firewall di BungeeCord](https://www.spigotmc.org/wiki/firewall-guide/).

L'inoltri des informazions dai zuiadôrs e lis regulis dal firewall a lavorin adun. Un acès diret al servidôr di zûc al pues superâ i controi di autenticazion dal proxy. Par instalâ il plugin, configurâ l'inoltri o cambiâ la puarte UDP, cjale [Velocity e BungeeCord](#rk-velocity-and-bungeecord).

<a name="rk-firewall-and-router-configuration--public-and-local-port-numbers"></a>

#### Numars di puarte publics e locâi

Se il router al cambie il numar di puarte, la puarte publiche e pues jessi diferente di chê di scolte:

| Impostazion | Puarte di doprâ |
| --- | --- |
| Direzion dal servidôr scrite tal client | Puarte UDP publiche |
| Puarte esterne de regule di inoltri dal router | Puarte UDP publiche |
| Puarte interne de regule di inoltri dal router | Puarte UDP di scolte di RakNet |
| Puarte locâl tal firewall de machine | Puarte UDP di scolte di RakNet |

<a name="rk-firewall-and-router-configuration--ipv4-port-forwarding"></a>

### Inoltri di puartis IPv4

Par ospitâ un servidôr daûr di un router IPv4:

1. Cjate la direzion IPv4 locâl de machine che e acete lis conessions RakNet. Dopre une prenotazion DHCP o une direzion statiche adate, di mût che la regule di inoltri e punti simpri a chê machine.
2. Zonte une regule di inoltri UDP pe puarte publiche doprade dai zuiadôrs.
3. Come destinazion de regule, met la direzion locâl de machine e la puarte UDP di scolte di RakNet.
4. Tal firewall de machine, permet il trafic UDP in jentrade su la puarte di scolte.

Par esempli, se il servidôr al scolte su la puarte UDP `25565`, la regule e pues vê puarte publiche `25565`, direzion di destinazion `192.168.1.100` e puarte di destinazion `25565`. Rimplaçe la direzion dal esempli cu la vere direzion locâl dal to servidôr.

Ten la regule TCP esistente pes conessions normâls di Minecraft. Une regule dome par TCP no trasmet UDP.

<a name="rk-firewall-and-router-configuration--when-forwarding-still-fails"></a>

#### Se l'inoltri nol funzione ancjemò

Controle se un altri router o il to fornidôr di internet al fâs NAT prime che il trafic al rivi al to router. Se tu aministris doi routers un daûr di chel altri, configure l'inoltri su ducj i doi. Se il fornidôr al dopre un NAT condividût tra abonâts (CGNAT), domandii une direzion IPv4 publiche o dopre un servizi di hosting o un tunel che al supuarti UDP in jentrade. La regule dal to router no pues configurâ il NAT dal fornidôr. La [guide di TP-Link pal inoltri des puartis](https://www.tp-link.com/us/support/faq/1379/) e spieghe parcè che e covente une direzion publiche su la WAN.

<a name="rk-firewall-and-router-configuration--ipv6-firewall-rules"></a>

### Regulis dal firewall IPv6

Permet la puarte UDP sielte sedi tal firewall IPv6 dal router sedi tal firewall de machine. La destinazion e je la direzion IPv6 de machine che e acete lis conessions RakNet.

Controle che il non de machine al puarti ae sô direzion IPv6. Se la direzion IPv6 e cambie, inzorne il record DNS e lis regulis dal firewall che a specifichin chê direzion.

Se un non al publiche sedi direzions IPv4 sedi IPv6, e covente une rote funzionante par ogni direzion publicade. Se un zuiadôr al pues jentrâ e un altri no, controle lis regulis di ducj i doi i protocoi.

Se l'inoltri IPv4 al cambie il numar di puarte, controle che la puarte scrite dai zuiadôrs e rivi ancje al servizi di scolte IPv6. La traduzion des puartis IPv4 no configure la rote IPv6.

<a name="rk-firewall-and-router-configuration--hosting-providers-and-tunnels"></a>

### Fornidôrs di hosting e tunei

Il fornidôr o il tunel al à di supuartâ UDP su la direzion e la puarte publichis che tu dâs ai zuiadôrs. Controle lis puartis assegnadis e lis regulis dal so firewall di rêt, in plui dal firewall dal servidôr.

Se un proxy UDP in plui al inoltre lis direzions dai clients cul protocol PROXY v2, seguìs [Inoltri UDP e protocol PROXY](#rk-udp-forwarding-and-proxy-protocol) e limite l'acès ae puarte UDP di destinazion al proxy fidât.

<a name="rk-firewall-and-router-configuration--check-the-connection"></a>

### Controlâ la conession

Conetiti di difûr de rêt locâl dal servidôr cuntun client Raknetify2 inzornât doprant une direzion tant che `raknet;play.example.com:25565`. Met la puarte UDP publiche te direzion.

Verifiche la rote cuntune vere conession RakNet. Une scansion UDP cence rispueste e pues dâ un risultât incert: ancje un servizi che al funzione al pues scartâ une domande che nol ricognòs. La [documentazion di Nmap su la scansion UDP](https://nmap.org/book/scan-methods-udp-scan.html) e spieghe chest compuartament.

Une conession TCP lade ben e conferme dome la rote TCP. Se al scjât il timp di spiete di RakNet, controle il servizi di scolte, la destinazion dal inoltri, la puarte UDP e lis regulis dal firewall cu la [guide pe risoluzion dai problemis](#rk-troubleshooting).

<a name="rk-compatibility"></a>

## Compatibilitât

Controle la compatibilitât de precise version che tu discjamis. Il ram di svilup al pues contignî supuart che nol è ancjemò jessût intune version publicade.

<a name="rk-compatibility--minecraft-and-java-versions"></a>

### Versions di Minecraft e di Java

Par Fabric, discjame `compatibility.json` de stesse version dal JAR. Cîr la tô version di Minecraft in `gameVersions`, po controle i requisîts di `depends` te vôs corispondente di `runtimes`. Chest file JSON al è un document di reference e nol è di meti te cartele `mods`.

Par Forge, NeoForge e Spigot/Paper, controle i requisîts di version declarâts dal file distribuît e de sô pagjine di discjamade. Il supuart suntun gjestôr di mods nol dimostre il supuart suntun altri.

La version di Java domandade di Raknetify2 e je il minim pe mod. Minecraft o il gjestôr des mods al pues domandâ une version plui gnove. Sielç une version di Java che e sodisfi ducj i trê requisîts.

<a name="rk-compatibility--client-and-server-versions"></a>

### Versions dal client e dal servidôr

Se pussibil, dopre la stesse version di Raknetify2 sul client e sul servidôr o proxy che al acete la conession. Prime di miscliâ versions cjale lis notis di publicazion. Par une conession RakNet cifrade, ducj i doi i cjâfs a àn di supuartâ il protocol di cifradure autenticade. Il Raknetify origjinâl e lis versions di Raknetify2 di prime di chel protocol no puedin stabilî chês conessions cifradis cun cjâfs inzornâts.

Raknetify2 al puarte il protocol di zûc esistent di Minecraft. Par coneti versions diferentis di Minecraft al covente un sisteme compatibil di traduzion dal protocol.

<a name="rk-compatibility--other-mods"></a>

### Altris mods

Il [procès di compilazion](https://github.com/pjscruggs/raknetify2/blob/main/.github/workflows/build.yml) al inclût provis di compatibilitât cun Polymer, Krypton, PacketFixer e Fast IP Ping. Lis provis a cuvierzin lis versions e lis cumbinazions sieltis in chel procès. Par studiâ une cumbinazion precise, cjale i risultâts di compilazion de version corispondente.

Par un probleme intun pachet di mods plui grant, seguìs la [guide pe risoluzion dai problemis](#rk-troubleshooting). Tal rapuart scrîf lis versions esatis di dutis lis mods.

<a name="rk-ordered-mode"></a>

## Modalitât ordenade

<a name="rk-ordered-mode--ordered-mode"></a>

### Modalitât ordenade

Par solit i canâi dai pachets di Raknetify2 a son indipendents. Se un canâl al spiete i dâts che a mancjin, chei altris a puedin continuâ a trasmeti. In modalitât ordenade ducj i pachets Minecraft a passin par un sôl canâl. Se un pachet si piert, ducj chei che a vegnin dopo tal stes sens a àn di spietâ che si torni a mandâlu. Cheste modalitât e manten l'orden che cierts programs cuintri i trucs a spietin. Intant, e à di spietâ ancje chê part dal trafic di zûc che no dipent dal pachet pierdût.

<a name="rk-ordered-mode--enabling-ordered-mode"></a>

### Ativâ la modalitât ordenade

1. Instale une version di Raknetify2 che e supuarti la modalitât ordenade sul servidôr o sul proxy che al acete lis conessions RakNet e su ogni client RakNet.
2. Te cartele di lavôr di chel servidôr o proxy, cree il file `config/raknetify2-compatibility.json`. Se la cartele `config` no esist, creile.
3. Zonte chest contignût:

   ```json
   {"mode": "ordered"}
   ```

4. Torne a inviâ il servidôr o il proxy.

I clients a cjapin in automatic la impostazion dal servidôr. Ai zuiadôrs no ur covente creâ un file di configurazion ni cambiâ la direzion RakNet dal servidôr.

In ogni direzion ducj i pachets Minecraft a doprin un unic canâl afidabil e ordenât, ancje i delimitadôrs dai grups di pachets e i pachets pal cambi di mont.

<a name="rk-ordered-mode--proxy-setups"></a>

### Instalazions cuntun proxy

Se i zuiadôrs si conetin cun Velocity o BungeeCord, configure la modalitât ordenade su chel proxy, ancje se il program cuintri i trucs al è in esecuzion suntun servidôr di zûc.

La impostazion e reste ative cuant che si passe di un servidôr di zûc a un altri. In modalitât ordenade, il proxy al inoltre al client dal zuiadôr lis richiestis dal servidôr di zûc che a mantegnin vive la conession, invezit di rispuindi par cont so.

<a name="rk-ordered-mode--checking-the-setting"></a>

### Controlâ la impostazion

Ae prime conession RakNet, la console e mostre:

```text
Raknetify2 compatibility: ordered (updated clients required, genuine acknowledgements)
```

Se i doi cjâfs si metin dacuardi su la modalitât, tal regjistri si viôt ancje `ordered compatibility negotiated`, cun daûr la direzion di chel altri cjâf.

Ten atîfs i controi cuintri i trucs e prove la tô instalazion.

<a name="rk-ordered-mode--older-clients"></a>

### Clients vieris

Un client RakNet che nol supuarte la modalitât ordenade nol pues jentrâ intun servidôr che la domande. Inzorne Raknetify2 su chei clients o conetiti cu la direzion e la puarte TCP normâls dal servidôr o dal proxy, cence il prefìs `raknet;`.

<a name="rk-ordered-mode--returning-to-multichannel-mode"></a>

### Tornâ ae modalitât cun plui canâi

Cambie il contignût dal file cussì:

```json
{"mode": "multichannel"}
```

Dopo torne a inviâ il servidôr o il proxy. Ancje gjavâ il file e tornâ a inviâ al ripristine la modalitât cun plui canâi.

<a name="rk-ordered-mode--configuration-problems"></a>

### Problemis di configurazion

Il file al à di contignî dome une impostazion di non `mode`, cul valôr `"ordered"` o `"multichannel"`. Lis letaris maiusculis e minusculis no si equivalin.

Se il file nol è valit o no si rive a leilu, lis conessions RakNet a vegnin refudadis. Coreç il file e torne a inviâ il procès.

Se la console e segne ancjemò `multichannel`, controle che il file al sedi sot de cartele di lavôr dal servidôr o dal proxy che al acete la conession RakNet e torne a inviâ chel procès.

<a name="rk-automatic-transfers"></a>

## Trasferiments automatics

I servidôrs Fabric, Forge e NeoForge a puedin sielzi RakNet tal trasferî un client compatibil a une destinazion configurade. A doprin il supuart nativ pai trasferiments di Minecraft, introdusût in [Java Edition 1.20.5](https://feedback.minecraft.net/hc/en-us/articles/26136167989005-Minecraft-Java-Edition-1-20-5-Armored-Paws). Controle che la version di Raknetify2 e supuarti la version di Minecraft e il gjestôr des mods a ogni cjâf.

Instale Raknetify2 sul servidôr che al mande il trasferiment e sul client. La destinazion e à di meti a disposizion un servizi di scolte RakNet compatibil e acetâ i trasferiments Minecraft in jentrade.

Cheste configurazion e vâl pai trasferiments mandâts dai trê gjestôrs di mod chi parsore. I plugins di Spigot/Paper, Velocity e BungeeCord no lein chest file di trasferiments.

<a name="rk-automatic-transfers--configure-the-sending-server"></a>

### Configurâ il servidôr di partence

Te cartele dal servidôr di partence, cree `config/raknetify2-transfers.json`:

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

Rimplaçe il non de machine e lis puartis dal esempli cun chei de tô destinazion, po torne a inviâ il servidôr di partence. Zonte altris destinazions te stesse liste.

| Cjamp | Significât |
| --- | --- |
| `host` | Non de machine o direzion IP di destinazion, cence prefìs di traspuart ni puarte |
| `tcpPort` | Puarte di destinazion te domande di trasferiment origjinâl |
| `udpPort` | Puarte RakNet publiche dulà che il client trasferît al à di conetisi |

TCP e UDP a puedin vê il stes numar di puarte. Se un router al cambie la puarte UDP, met in chest file il numar public. Scrîf lis puartis tant che numars JSON.

Mande lis domandis di trasferiment al non di machine e ae puarte TCP normâi de destinazion. Raknetify2 al verifice se il client al declare il supuart pal trasferiment automatic. Se il client lu supuarte e la destinazion e corispuint a une vôs, al sielç la puarte UDP configurade. Pai altris clients e pes destinazions cence corispondence si manten la direzion origjinâl.

Il confront al dopre il non de machine e la puarte TCP de domande di trasferiment. Nol ten cont de diference tra maiusculis e minusculis o di un pont DNS in fin dal non, e al ricognòs lis grafiis equivalentis di une direzion IPv6. Nol fâs ricercjis DNS. Doi nons che si risolvin te stesse direzion a àn dibisugne di vôs separadis. No si puedin doprâ caratars jolly.

<a name="rk-automatic-transfers--destination-setup"></a>

### Configurâ la destinazion

Se la destinazion e dopre il file `server.properties` di Minecraft, met `accepts-transfers=true` e torne a inviâle. Un proxy di destinazion al pues vê une sô impostazion pai trasferiments. Di origjin Minecraft al refude i trasferiments in jentrade ancje se si pues jentrâ in maniere direte tal servidôr.

La puarte di scolte RakNet de destinazion, l'inoltri UDP public e il firewall de machine a àn di jessi za configurâts. Il file di trasferiments dal servidôr di partence al sielç la direzion mandade al client.

Se il non de machine de destinazion al publiche direzions IPv4 e IPv6, controle dutis dôs lis rotis. Prime di studiâ un probleme di trasferiment automatic, prove une conession RakNet direte ae destinazion.

Manten i controi di autenticazion e di acès de destinazion. La configurazion no da dirits di acès ai zuiadôrs e no sostituìs la autenticazion dal servidôr.

<a name="rk-automatic-transfers--configuration-errors-and-disabling"></a>

### Erôrs di configurazion e disativazion

Un cjamp che al mancje, un cjamp no ricognossût, une puarte no valide o une destinazion doplade a causin un erôr di configurazion tal inviament. Cjale il regjistri dal servidôr par identificâ l'erôr, coreç il JSON e torne a inviâ.

Par disativâ la sielte automatiche, gjave il file di configurazion o dopre `{"destinations": []}`. Po torne a inviâ il servidôr di partence. Lis sôs domandis di trasferiment a conservaran lis direzions origjinâls.

<a name="rk-udp-forwarding-and-proxy-protocol"></a>

## Inoltri UDP e protocol PROXY

Un proxy UDP al pues inoltrâ il trafic RakNet e conservâ la direzion origjinâl dal client cul protocol PROXY v2. Ative cheste funzion se un proxy UDP devant dal to servidôr al mande chês intestazions ae puarte di scolte. L'inoltri normâl des puartis suntun router nol à bisugne di cheste funzion.

Sul servidôr o sul proxy Minecraft che al ricêf il trafic UDP inoltrât, cree `config/raknetify2-proxy-protocol.json`:

```json
{
  "trustedProxies": ["192.0.2.10"]
}
```

Rimplaçe l'esempli cu la vere direzion IP di origjin dal proxy UDP o cuntun interval CIDR che tu contrôlis. La direzion e à di corispuindi a chê viodude dal servizi in scolte dopo ogni NAT che al sedi tal mieç. Si acetin lis direzions IPv4 e IPv6 scritis diretementri. I nons DNS a vegnin refudâts. Torne a inviâ il servidôr o il proxy che al ricêf i pachets.

Configure il proxy di inoltri in mût che al mandi intestazions dal protocol PROXY v2 par UDP. Raknetify2 al acete lis direzions inoltradis dai clients dome des origjins te liste. Intant che cheste configurazion e je ative, lis conessions RakNet diretis cence chês intestazions a vegnin refudadis. La configurazion di scolte TCP e reste chê esistente.

<a name="rk-udp-forwarding-and-proxy-protocol--trust-and-access"></a>

### Fiducie e acès

Ogni proxy te liste al è autorizât a declarâ lis direzions dai clients. Tal firewall de destinazion, limite l'acès ae puarte UDP in mût che dome il proxy previodût al puedi rivâ. Ten i intervai di direzions fidadis plui piçui pussibil pe tô rêt.

Il file al à di vê dome `trustedProxies` cun almancul une vôs. Une liste vueide e je un erôr. Un file no valit al impedìs a RakNet di vierzi la puarte di scolte.

Par tornâ aes conessions UDP diretis, gjave il file e torne a inviâ il servizi di scolte. Tal stes timp, inzorne l'inoltri sul proxy a mont e lis regulis dal firewall pe gnove rote.

Se lis conessions a falissin dopo vê ativât cheste funzion, controle la vere direzion di origjin dal proxy viodude de destinazion, l'interval fidât configurât e se il proxy al mande intestazions PROXY v2 par UDP.

Par instalâ un proxy Minecraft e configurâ i servidôrs di zûc, cjale [Velocity e BungeeCord](#rk-velocity-and-bungeecord).

<a name="rk-simple-voice-chat"></a>

## Simple Voice Chat

Raknetify2 al pues condividi la sô puarte UDP di scolte cun Simple Voice Chat su servidôrs Fabric, Forge, NeoForge, Spigot e Paper.

Instale Simple Voice Chat sul servidôr e su ogni client che al vûl doprâ la chat vocâl. Pal rest de configurazion, seguìs la sô [guide di instalazion sul servidôr](https://modrepo.de/minecraft/voicechat/wiki/server_setup).

Pal file di Raknetify2, dopre la cartele `config` che si cjate te lidrîs dal servidôr, ancje su Spigot/Paper. Il file propri di Simple Voice Chat al reste te posizion specifiche de plateforme indicade chi sot.

<a name="rk-simple-voice-chat--share-the-gameplay-port"></a>

### Condividi la puarte di zûc

1. Te cartele dal servidôr, cree `config/raknetify2-voicechat.json` cun chest contignût:

   ```json
   {"enabled": true}
   ```

2. Met `port=-1` te configurazion dal servidôr Simple Voice Chat. Sui servidôrs cun mods il file al è `config/voicechat/voicechat-server.properties`. Su Spigot/Paper al è `plugins/voicechat/voicechat-server.properties`.
3. Lasse `bind_address` vueit se al è un sôl servizi di scolte RakNet che al corispuint. Se il servidôr al scolte su plui direzions su chê puarte UDP, met la direzion locâl dal servizi che tu vuelis condividi.
4. Torne a inviâ il servidôr e eseguìs `/voicechat test <PLAYERNAME>` par un zuiadôr conetût.

Se RakNet al scolte suntune puarte diferente di Minecraft, met in maniere esplicite chê puarte UDP locâl tal parametri vocâl `port` invezit di doprâ `-1`. Par esempli, par une puarte UDP locâl `25570` al covente `port=25570`.

Met `voice_host` se i clients a àn di doprâ une direzion o une puarte publiche diferente. Se un router al indrece la puarte UDP publiche `25580` ae puarte UDP locâl `25570`, dopre `port=25570` e `voice_host=play.example.com:25580`. La direzion publiche e va in `voice_host`. Il parametri `bind_address` al sielç la direzion locâl di scolte.

Raknetify2 al furnìs il socket UDP condividût midiant la API di Simple Voice Chat. Simple Voice Chat al gjestìs la autenticazion e la cifradure de vôs. I zuiadôrs a puedin doprâ la chat vocâl sedi cun conessions di zûc TCP sedi cun chês RakNet.

<a name="rk-simple-voice-chat--other-udp-services-and-proxies"></a>

### Altris servizis UDP e proxy

Dopre puartis UDP separadis par Query e Geyser. L'integrazion cul socket condividût e vâl dome par Simple Voice Chat.

L'integrazion no condivît il socket dal proxy vocâl su Velocity o BungeeCord. Seguìs la [guide di Simple Voice Chat pe configurazion dal proxy](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup) e assegne al proxy vocâl la sô puarte UDP. Cul plugin uficiâl dal proxy vocâl, met ogni valôr public di `voice_host` te configurazion vocâl dal proxy. Il plugin nol dopre lis impostazions `voice_host` dai servidôrs di zûc.

Par un tunel UDP gjeneric, met in `voice_host` il non public de machine e la puarte UDP che a indrecin i pachets a chest servidôr.

<a name="rk-simple-voice-chat--disable-sharing-or-resolve-a-socket-conflict"></a>

### Disativâ la condivision o risolvi un conflit di sockets

Se tal regjistri si viôt `No RakNet listener matches the voice bind address and port`, controle che RakNet si sedi inviât ben e che la puarte e la direzion di scolte de vôs a corispuindin a chês di RakNet su la machine.

Se si viôt `Multiple RakNet listeners match the voice bind address`, sielç une des direzions locâls corispondentis in `bind_address` e torne a inviâ.

Dome un plugin di Simple Voice Chat al pues furnî il socket UDP. Se tal inviament si viôt che un altri plugin al furnìs za un socket, sielç cuale integrazion doprâ.

Par disativâ l'integrazion di Raknetify2, met `{"enabled": false}` te sô configurazion vocâl o gjave il file. Assegne une puarte UDP separade a Simple Voice Chat, inzorne lis regulis dal firewall o di inoltri e torne a inviâ il servidôr.

<a name="rk-troubleshooting"></a>

## Risoluzion dai problemis

<a name="rk-troubleshooting--tcp-works-but-raknet-times-out"></a>

### TCP al funzione ma al scjât il timp di spiete di RakNet

Controle in chest ordin:

1. Il client al à la mod Raknetify2 adate al so gjestôr di mods e ae sô version di Minecraft.
2. Raknetify2 al è instalât sul servidôr o sul proxy che al acete la conession e si è inviât cence erôrs tal vierzi la puarte di scolte.
3. La direzion e tache cun `raknet;` e e dopre la puarte UDP publiche.
4. Il fornidôr di hosting, il router e il firewall de machine a permetin ducj il trafic UDP su chê puarte.
5. Lis direzions IPv4 e IPv6 dal non de machine a puartin ae machine previodude e lis regulis dal firewall a permetin l'acès.

Une conession TCP lade ben e conferme dome la rote TCP. Seguìs la [guide pal firewall e pal router](#rk-firewall-and-router-configuration) par controlâ l'inoltri UDP e l'acès IPv6. Se il protocol PROXY al è atîf, i clients a àn di passâ par un proxy configurât come fidât par rivâ ae puarte di scolte.

<a name="rk-troubleshooting--address-already-in-use"></a>

### Direzion za in ûs

Controle se un altri procès al dopre la puarte UDP. Query, Geyser e i altris servizis UDP a àn di vê puartis separadis. Simple Voice Chat al pues doprâ la [integrazion pe puarte condividude](#rk-simple-voice-chat).

Tu puedis sielzi une altre puarte UDP locâl tes [impostazions di scolte dal servidôr diret](#rk-installation--a-separate-udp-listener-port) o tes [impostazions di Velocity e BungeeCord](#rk-velocity-and-bungeecord). Controle la version domandade pe impostazion di Spigot/Paper. Cambiâ dome la puarte publiche dal router nol risolf il conflit di sockets locâl.

<a name="rk-troubleshooting--joining-works-but-transfers-fail"></a>

### Si pues jentrâ, ma i trasferiments a falissin

Conetiti diretementri ae destinazion cu la sô direzion cul prefìs `raknet;`. Se no si conet, comede prime il servizi di scolte de destinazion o la rote di rêt.

Se lis conessions diretis a funzionin, controle che la destinazion e aceti i trasferiments in jentrade. Un servidôr Minecraft che al dopre `server.properties` al à bisugne di `accepts-transfers=true`. Jentrâ diretementri nol met in prove cheste impostazion.

Po confronte il non de machine e la puarte TCP dal trasferiment cun chei di `config/raknetify2-transfers.json` sul servidôr di partence. Controle che il file al sedi stât cjariât dopo un gnûf inviament e che il client al supuarti i trasferiments RakNet automatics. Cjale [Trasferiments automatics](#rk-automatic-transfers).

<a name="rk-troubleshooting--encryption-or-protocol-errors"></a>

### Erôrs di cifradure o di protocol

Controle lis versions di Raknetify2 a ducj i doi i cjâfs de conession. Cuant che une version e cambie il protocol cifrât, inzorne adun il client e il servidôr o proxy. Mantien lis impostazions di autenticazion dal servidôr intant che tu studîs il probleme.

<a name="rk-troubleshooting--mod-specific-failures"></a>

### Problemis leâts a une mod specifiche

Note ce che al fâs saltâ fûr il probleme, par esempli vierzi un inventari, ricevi un pachet di risorsis, cambiâ mont o fâ comparî une entitât. Se pussibil, prove la stesse azion cuntune instalazion di prove separade e confronte TCP cun RakNet.

Cierts messaçs personalizâts a dipendin dal orden dai pachets di Minecraft. I autôrs des mods a puedin declarâ chestis dipendencis midiant la [interface pal ordenament dai pachets](#rk-mod-integration).

<a name="rk-troubleshooting--report-a-bug"></a>

### Segnale erôrs

Vierç une segnalazion tal [regjistri dai problemis di Raknetify2](https://github.com/pjscruggs/raknetify2/issues) e met:

- Lis versions di Minecraft, Java, dal gjestôr des mods e di Raknetify2 a ducj i doi i cjâfs.
- Lis versions dai programs sul servidôr e sul proxy, ancje di ogni proxy di inoltri UDP.
- Lis altris mods instaladis e lis lôr versions.
- I pas par tornâ a produsi il probleme e il risultât che tu spietavis.
- Se chei stes pas a funzionin cun TCP.
- I tocs pertinents dai regjistris dal client, dal servidôr e dal proxy pe stesse tentative.

Prime di publicâ i regjistris, gjave i token di acès, lis passwords e ogni altre informazion privade. Conserve i messaçs di ecezion e lis tracis des clamadis che a coventin par capî la cause.

<a name="rk-mod-integration"></a>

## Integrazion cun altris mods

Raknetify2 al permet aes mods di declarâ cualis parts dal trafic di Minecraft a àn di restâ tal ordin just rispiet ai lôr messaçs personalizâts. Dopre cheste pussibilitât se par elaborâ un messaç e covente une entitât, un toc dal mont, un inventari o un altri stât za stabilît di pachets precedents.

<a name="rk-mod-integration--ordering-groups"></a>

### Grups di ordenament

| Grup | Trafic corispondent |
| --- | --- |
| `ui` | Menûs e interazions indipendentis dal mont |
| `entity` | Creazion, rimozion e moviment des entitâts |
| `world_interaction` | Inventaris e altris interazions che a dipendin dal mont |
| `effects` | Suns e particulis |
| `chunk` | Inzornaments dal teren, dai blocs e de iluminazion |

Ogni grup al manten un inviament afidabil e ordenât tal so canâl. I pachets di grups diferents a puedin rivâ intun altri ordin relatîf. Sielç il grup che al corispuint ai dâts che a coventin al messaç.

<a name="rk-mod-integration--optional-fabric-integration"></a>

### Integrazion opzionâl cun Fabric

Declare un fornidôr tal pont di jentrade `raknetify:packet_channels` dal file `fabric.mod.json` de tô mod. Il fornidôr al implemente `Consumer<BiConsumer<String, String>>` cun tips dal JDK. Al ricêf une funzion di regjistrazion che e acete l'identificadôr di un messaç personalizât e un grup di ordenament.

Integre cheste vôs tai metadâts esistents. Rimplaçe il non de classe cul non complet de classe dal to fornidôr, pachet includût:

```json
{
  "entrypoints": {
    "raknetify:packet_channels": [
      "com.example.mod.OrderingProvider"
    ]
  }
}
```

Conserve il rest dal file `fabric.mod.json`, ancje i ponts di jentrade esistents. Chest esempli al mostre dome un toc dal file di metadâts.

Par esempli, une estension pal moviment des entitâts e pues regjistrâ `example:entity_path` tal grup `entity`. La [documentazion de API PacketOrdering](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java) e mostre la implementazion dal fornidôr.

Se Raknetify2 nol è instalât, Fabric nol clame chest pont di jentrade. I fornidôrs a àn di declarâ i identificadôrs e i grups te inizializazion cence fâ afidament sul fat che une altre mod e vedi za finît la sô.

<a name="rk-mod-integration--registration-behavior"></a>

### Cemût che e funzione la regjistrazion

Lis mods di Forge e NeoForge e i plugins di servidôr o di proxy a puedin clamâ `PacketOrdering.register(identifier, group)` te inizializazion se Raknetify2 al è disponibil. La classe e je `com.ishland.raknetify.api.PacketOrdering`. Regjistre lis declarazions prime di acetâ lis conessions dai zuiadôrs. Se la integrazion e je opzionâl, viôt che il so codiç nol cjari classis di Raknetify2 se la dipendence e mancje.

Lis declarazions a valin pes conessions gnovis. Chês za viertis a conservin lis regulis ricevudis al inviament. Si pues ripeti une declarazion identiche. Se il stes identificadôr al ven assegnât a grups diferents, la declarazion e ven refudade.

I identificadôrs dai messaçs a àn di doprâ un spazi di nons personalizât valit. Il spazi `minecraft` al è riservât. Il limit par ogni cjâf al è di 128 declarazions in dut, includint lis regulis integradis e lis regjistrazions di altris mods. I identificadôrs a puedin contignî fin a 255 caratars ASCII midiant la sintassi di identificadôrs cun spazi di nons de API.

I cjâfs RakNet inzornâts si scambiin lis declarazions cuant che si stabilìs la conession. Se un servidôr o un proxy nol à une regule locâl par un messaç, al pues doprâ la declarazion di chel altri cjâf. Lis regulis locâls a àn la precedence e lis declarazions ricevudis a valin dome par chê conession.

<a name="rk-udp-proxies"></a>

## Proxy UDP

Pai relés UDP e pal inoltri des direzions dai clients, cjale [Inoltri UDP e protocol PROXY](#rk-udp-forwarding-and-proxy-protocol).

Par configurâ un proxy di Minecraft, cjale [Velocity e BungeeCord](#rk-velocity-and-bungeecord).

[English (US)](https://github.com/pjscruggs/raknetify2/wiki/Home)
