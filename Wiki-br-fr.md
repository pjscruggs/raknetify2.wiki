# Raknetify2 · Brezhoneg (Breizh)

[Yezh](https://github.com/pjscruggs/raknetify2/wiki/Languages)

- [Degemer](#rk-home)
- [Staliañ](#rk-installation)
- [Velocity ha BungeeCord](#rk-velocity-and-bungeecord)
- [Kefluniañ ar maltouter hag an hentennour](#rk-firewall-and-router-configuration)
- [Kenglotañ](#rk-compatibility)
- [Mod gant urzh strizh](#rk-ordered-mode)
- [Treuzkas ar c'hoarierien ent emgefreek](#rk-automatic-transfers)
- [Adkas UDP ha komenad PROXY](#rk-udp-forwarding-and-proxy-protocol)
- [Simple Voice Chat](#rk-simple-voice-chat)
- [Kavout ar fazioù](#rk-troubleshooting)
- [Kevriañ ar modoù](#rk-mod-integration)
- [Proksioù UDP](#rk-udp-proxies)

## Liesc&#x27;hoarier

Kennaskoù rouedad dre RakNet evit arvalioù ha servijerioù Minecraft.

[Pellgargañ · GitHub](https://github.com/pjscruggs/raknetify2/releases)

| Minecraft | Raknetify2 | Arval / Servijer |
| --- | --- | --- |
| Fabric | `mods/raknetify2-fabric-*.jar` | Arval / Servijer |
| Forge | `mods/raknetify2-forge-*.jar` | Arval / Servijer |
| NeoForge | `mods/raknetify2-neoforge-*.jar` | Arval / Servijer |
| Spigot / Paper | `plugins/raknetify2-spigot-*.jar` | Servijer |
| Velocity | `plugins/raknetify2-velocity-*.jar` | Velocity |
| BungeeCord | `plugins/raknetify2-bungee-*.jar` | BungeeCord |

### Ouzhpennañ

1. **Liesc&#x27;hoarier**
2. **Ouzhpennañ**
3. **Chomlec&#x27;h ar servijer**

   | | Chomlec&#x27;h ar servijer |
   | --- | --- |
   | RakNet · UDP | `raknet;play.example.com:25565` |
   | TCP | `play.example.com:25565` |

4. **Graet**
5. **Kevreañ**

### F3 · Raknetify2

| | F3 |
| --- | --- |
| RakNet · UDP | Oberiant · MTU 1400 |
| TCP | Dizoberiant |

### Velocity / BungeeCord

1. Arval · Raknetify2 → UDP → Velocity / BungeeCord · Raknetify2
2. Velocity / BungeeCord → TCP → Servijer

| | Niverenn ar porzh · UDP | Java |
| --- | --- | --- |
| Fabric / Forge / NeoForge | 1–65534 | `-Draknetify.fabric.portOverride=25570` |
| Spigot / Paper ≥ 0.1.0-beta.1.431 | 1–65535 | `-Draknetify.spigot.portOverride=25570` |
| Velocity | 1–65534 | `-Draknetify.velocity.portOverride=25570` |
| BungeeCord | 1–65534 | `-Draknetify.bungee.portOverride=25570` |

### Diamzeret

| Chomlec&#x27;h ar servijer | UDP |
| --- | --- |
| `raknet;play.example.com:25580` | `play.example.com:25580` → NAT → `192.0.2.10:25570` |
| Servijer · `192.0.2.10` | `25570/udp` |

### `config/raknetify2-compatibility.json`

Servijer / Velocity / BungeeCord

| | JSON |
| --- | --- |
| ① ② ③ | `{"mode":"ordered"}` |
| ① ∥ ② ∥ ③ | `{"mode":"multichannel"}` |

### Simple Voice Chat

| Servijer | Raknetify2 · UDP 25565 | Simple Voice Chat |
| --- | --- | --- |
| Fabric / Forge / NeoForge | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `config/voicechat/voicechat-server.properties` · `port=-1` |
| Spigot / Paper | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `plugins/voicechat/voicechat-server.properties` · `port=-1` |

[Simple Voice Chat · Velocity / BungeeCord](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup)

### PROXY protocol v2 · UDP

| Chomlec&#x27;h ar servijer | `trustedProxies` | RakNet |
| --- | --- | --- |
| `192.0.2.10` · PROXY v2 / UDP | `["192.0.2.10"]` | ✓ |
| `192.0.2.11` · PROXY v2 / UDP | `["192.0.2.10"]` | ✗ |
| Arval → RakNet / UDP | `["192.0.2.10"]` | ✗ |

`config/raknetify2-proxy-protocol.json`

```json
{"trustedProxies":["192.0.2.10"]}
```

### Minecraft ≥ 1.20.5 · `/transfer`

1. Servijer A · Fabric / Forge / NeoForge · `config/raknetify2-transfers.json`

   ```json
   {"destinations":[{"host":"play.example.com","tcpPort":25565,"udpPort":25570}]}
   ```

2. Servijer B · `play.example.com` · `server.properties` → `accepts-transfers=true`
3. Servijer A · `/transfer play.example.com 25565 Alex` → Arval (Alex) → RakNet · `play.example.com:25570`

### `PacketOrdering`

| | Minecraft |
| --- | --- |
| `ui` | Dibarzhioù |
| `entity` | Skeledenn |
| `world_interaction` | Renabl |
| `effects` | Rannigoù |
| `chunk` | Bloc&#x27;hoù |

[PacketOrdering.java](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java)

### Version digendere!

- Fabric · [`compatibility.json`](https://github.com/pjscruggs/raknetify2/releases) · `gameVersions` / `runtimes` / `depends`
- Forge / NeoForge / Spigot / Paper · [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases)

[Disklêriañ ur fazi](https://github.com/pjscruggs/raknetify2/issues)

<a name="rk-home"></a>

## Degemer

<a name="rk-home--raknetify2"></a>

### Raknetify2

Implijout a ra Raknetify2 RakNet dre UDP evit c'hoari Minecraft asambles. Rannet eo an tremenerezh etre meur a ganol, ha pep hini a vir urzh e bakadoù. Ma vez kollet ur pakad en ur ganol e c'hall ar pakadoù dizalc'h tremen er c'hanolioù all. Evel-se e c'hall ar c'hoari respont d'ho taolioù pa vez adkaset ar roadennoù a vank pe treuzkaset tammoù eus ar bed.

Ur forc'h eus [Raknetify](https://github.com/RelativityMC/raknetify) eo Raknetify2. Krouet e oa bet Raknetify gant ishland ha dalc'het eo ar forc'h en he sav en un doare dizalc'h. Ouzhpennañ a ra skor evit stummoù nevesoc'h eus Minecraft ha kempenn a ra an treuzdougen, ar c'hevreadurioù gant ar savennoù hag an amprouadoù kenglotañ.

<a name="rk-home--get-started"></a>

### Evit kregiñ

1. [Gwiriit kenglotañ ar modoù hag ar stummoù Minecraft](#rk-compatibility).
2. [Dibabit ur stumm da bellgargañ ha staliit anezhañ](#rk-installation).
3. Kennaskit dre ur chomlec'h evel `raknet;play.example.com`.

<a name="rk-home--server-guides"></a>

### Heñcherezhioù evit ar verourien servijerioù

- [Velocity ha BungeeCord](#rk-velocity-and-bungeecord)
- [Kefluniañ ar maltouter hag an hentennour](#rk-firewall-and-router-configuration)
- [Treuzkas ar c'hoarierien ent emgefreek](#rk-automatic-transfers)
- [Adkas UDP ha komenad PROXY](#rk-udp-forwarding-and-proxy-protocol)
- [Rannañ ur porzh UDP gant Simple Voice Chat](#rk-simple-voice-chat)
- [Kavout ar fazioù ha danevelliñ anezho](#rk-troubleshooting)

Skridaozerien ar modoù a c'hall implijout ar [c'hetal evit urzh ar pakadoù](#rk-mod-integration) da ziskleriañ peseurt tremenerezh Minecraft a rank mirout an urzh gant o fakadoù personelaet.

<a name="rk-home--project-links"></a>

### Liammoù ar raktres

- [Pellgargañ](https://github.com/pjscruggs/raknetify2/releases)
- [Kod mammenn](https://github.com/pjscruggs/raknetify2)
- [Heuliañ ar fazioù](https://github.com/pjscruggs/raknetify2/issues)
- [Savadennoù hag amprouadoù kenglotañ](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml)

Implijout a ra Raknetify2 an [aotre-implij MIT](https://github.com/pjscruggs/raknetify2/blob/main/LICENSE) ha mirout a ra an evezhiadennoù orin diwar-benn ar gwirioù aozer. Diazezet eo e god rouedad war Raknetify ha [netty-raknet](https://github.com/RelativityMC/netty-raknet).

<a name="rk-installation"></a>

## Staliañ

Pellgargit ur stumm diwar [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases). Gwiriit ar stumm Minecraft hag ar c'harger modoù goulennet evit ar stumm-se a-raok e staliañ.

| Lec'h staliañ | Restr | Teuliad |
| --- | --- | --- |
| Arval pe servijer Fabric | `raknetify2-fabric-*.jar` | `mods` |
| Arval pe servijer Forge | `raknetify2-forge-*.jar` | `mods` |
| Arval pe servijer NeoForge | `raknetify2-neoforge-*.jar` | `mods` |
| Servijer Spigot pe Paper | `raknetify2-spigot-*.jar` | `plugins` |
| Proksi Velocity | `raknetify2-velocity-*.jar` | `plugins` |
| Proksi BungeeCord | `raknetify2-bungee-*.jar` | `plugins` |

Serrit an arval pe baouezit gant ar servijer a-raok erlec'hiañ e restr JAR. Tennit ar JAR Raknetify orin hag an holl JAR Raknetify2 koshoc'h eus an hevelep staliadur a-raok ouzhpennañ ar restr nevez.

Teuliadoù an arval a zo re ar skouerenn Minecraft pe ar pakad modoù a lañsit. Teuliadoù ar servijer hag ar proksi a denn da staliadur ar servijer pe ar proksi-se. Krouit an teuliad dereat ma n'eo ket bet krouet c'hoazh gant ar c'harger.

<a name="rk-installation--direct-server-connections"></a>

### Kennaskoù eeun ouzh ar servijer

1. Staliit ar mod evit an arval a glot gant ho karger modoù.
2. Staliit ar mod kenglotus war ar servijer, pe an enlugellad Spigot/Paper war ur servijer en degemer.
3. Heuilhit [Kefluniañ ar maltouter hag an hentennour](#rk-firewall-and-router-configuration) evit aotren ar c'hennaskoù UDP betek ar servijer.
4. Adlañsit an arval hag ar servijer.
5. Ouzhpennit ur chomlec'h servijer evel `raknet;play.example.com` pe `raknet;play.example.com:25565`.

Ar chomlec'hioù hep ar rakger `raknet;` a implij TCP.

Ne zegas ket staliañ ar mod war an arval e-unan skorañ RakNet d'ur servijer a-bell. Ret eo da verour ar servijer lakaat anezhañ hegerz dre RakNet. Peurliesañ n'o deus ket ar c'hoarierien a ya war servijer unan bennak all da gefluniañ reolennoù adkas war o hentennour dezho.

<a name="rk-installation--velocity-and-bungeecord"></a>

### Velocity ha BungeeCord

Staliit an enlugellad proksi kenglotus hag ar mod war an arval. Heuilhit [Velocity ha BungeeCord](#rk-velocity-and-bungeecord) evit arventennoù ar selaou, an adkas d'ar servijerioù a-dreñv, ar strishadurioù haeziñ hag ar chomlec'h da reiñ d'ar c'hoarierien.

<a name="rk-installation--a-separate-udp-listener-port"></a>

### Ur porzh selaou UDP a-ziforc'h

Evit ur servijer Minecraft war-eeun, dibabit an arguzenn Java a zere amañ dindan. Evit ur proksi, implijit [arventennoù selaou Velocity ha BungeeCord](#rk-velocity-and-bungeecord).

| Savenn | Arguzenn Java | Porzhioù aotreet |
| --- | --- | --- |
| Servijer Fabric, Forge pe NeoForge | `-Draknetify.fabric.portOverride=25570` | eus `1` da `65534` en o zouez |
| Servijer Spigot pe Paper | `-Draknetify.spigot.portOverride=25570` | eus `1` da `65535` en o zouez |

Implijout a ra Forge ha NeoForge an hevelep kod selaou. Setu perak e kaver `fabric` ivez en anv eus an arventenn en daou zegouezh. Lakait niverenn ar porzh UDP a fell deoc'h e-lec'h `25570`.

Spigot / Paper ≥ [0.1.0-beta.1.431](https://github.com/pjscruggs/raknetify2/releases/tag/v0.1.0-beta.1.431)

Lakait an arguzenn dirak `-jar` en arc'had Java, pe e maezienn arguzennoù ar JVM e ti ho herberc'hier. Adlañsit ar servijer hag aotrit UDP war ar porzh selaou dibabet. Mar deo `25570` ar porzh foran ivez, kennaskit dre `raknet;play.example.com:25570`. Ma vez troet niverenn ar porzh gant un hentennour, implijit e borzh foran e chomlec'h an arval. Chom a ra ar porzh TCP evel ma oa.

War Spigot/Paper e vir ar selaouer UDP chomlec'h ereiñ lec'hel selaouer TCP Minecraft. Un talvoud direizh pe ur porzh UDP dalc'het a vir ouzh RakNet da loc'hañ. Sellit e kerzhlevr al loc'hañ ouzh ar chomlec'h hag ar porzh ereet ouzh UDP. Tennit an arguzenn hag adlañsit evit adimplijout niverenn porzh ar selaouer TCP.

Ur porzh UDP foran disheñvel a c'hall un hentennour pe ur proksi UDP kinnig ivez hag adkas dezhi ar pakadoù betek ar selaouer a zo anezhañ, hep kemm arguzennoù Java ar servijer.

<a name="rk-installation--development-builds"></a>

### Stummoù diorren

Digorit ur sevenadur `main` deuet da benn vat e [GitHub Actions](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml) ha pellgargit e ziell `Artifacts`. Ur gont GitHub zo rekis da bellgargañ an elfennoù savet gant ar sevenadur. Dibabit ar JAR en diell gant skoazell taolenn ar staliañ a-us.

<a name="rk-velocity-and-bungeecord"></a>

## Velocity ha BungeeCord

Velocity ha BungeeCord a zo etre ar c'hoarierien hag ar servijerioù Minecraft a-dreñv. Staliit Raknetify2 war ar proksi ha war pep arval a gennasko dre RakNet.

```text
arval Raknetify2 --UDP--> Velocity pe BungeeCord --TCP--> servijer a-dreñv
```

N'o deus ket ar servijerioù a-dreñv ezhomm eus Raknetify2 evit an hent-mañ. Ezhomm o deus c'hoazh eus ar modoù, an enlugelladoù hag ar skor adkas rekis gant ho rouedad. Ne dro ket Raknetify2 ar c'homenadoù etre ar stummoù Minecraft ha ne gemm ket gwiriekaat ar c'hontoù gant ar proksi.

<a name="rk-velocity-and-bungeecord--install-the-proxy-plugin"></a>

### Staliañ an enlugellad proksi

1. Gwiriit ez a en-dro ar c'hennaskoù TCP boas dre ho proksi, en o zouez an dilesa ha mont eus ur servijer a-dreñv d'egile.
2. Harzit ar proksi ha pellgargit an enlugellad kenglotus diwar [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases).
3. Lakait `raknetify2-velocity-*-all.jar` pe `raknetify2-bungee-*-all.jar` e teuliad `plugins` ar proksi. Tennit an enlugelladoù Raknetify pe Raknetify2 koshoc'h eus an teuliad-se.
4. Staliit ar mod Raknetify2 a zere war an arval gant an [heñcher staliañ](#rk-installation).
5. Gwiriit an arventennoù selaou amañ dindan, adlañsit ar proksi ha sellit en e gerzhlevr da c'houzout ma'z eus fazioù gant ar selaouer RakNet.
6. Aotrit an tremenerezh UDP foran betek ar proksi ha strishait haeziñ porzhioù ar c'hoari a-dreñv evel displeget e [Kefluniañ ar maltouter hag an hentennour](#rk-firewall-and-router-configuration--velocity-or-bungeecord).

Implijit stummoù Raknetify2 kenglotus war an arval hag ar proksi. Lennit [Kenglotañ](#rk-compatibility) a-raok meskañ ar stummoù.

<a name="rk-velocity-and-bungeecord--velocity"></a>

### Velocity

An arventenn `bind` e `velocity.toml` a zibab chomlec'h selaou Minecraft ha porzh TCP Velocity. Peurliesañ e implij Raknetify2 an hevelep niverenn porzh evit UDP. Ar monedoù e `[servers]` a anavez ar servijerioù a-dreñv. Lezit anezho da zaveiñ da chomlec'hioù TCP ar servijerioù-se. Sellit ouzh [dave arventennoù Velocity](https://docs.papermc.io/velocity/configuration/).

Evit implijout ur porzh UDP a-ziforc'h, ouzhpennit an arguzenn JVM-mañ dirak `-jar` en arc'had lañsañ Velocity:

```text
-Draknetify.velocity.portOverride=25570
```

Lakait an niverenn dibabet e-lec'h `25570`. Kemmet e vo porzh UDP RakNet. Evel ma oant e chomo porzh TCP Velocity ha chomlec'hioù ar servijerioù a-dreñv. Adlañsit Velocity goude ar c'hemm.

Keflunit adkas roadennoù ar c'hoarierien war Velocity hag ar servijerioù a-dreñv. Implijit an doare modern ma'z eo skoret gant meziant ar servijer a-dreñv, ha mirit alc'hwez kuzh an adkas prevez. Heuilhit an titouroù evit ho servijer en [heñcher adkas titouroù ar c'hoarierien gant Velocity](https://docs.papermc.io/velocity/player-information-forwarding/). Mirit ivez strishadurioù ar maltouter.

<a name="rk-velocity-and-bungeecord--bungeecord"></a>

### BungeeCord

E `config.yml` BungeeCord e ro talvoud `host` e pep moned `listeners` ur chomlec'h selaou Minecraft hag ur porzh TCP. Peurliesañ ec'h ouzhpenn Raknetify2 UDP war an hevelep niverenn borzh. E `servers` emañ chomlec'hioù TCP ar servijerioù a-dreñv. Deskrivet eo an arventennoù en [heñcher kefluniañ BungeeCord](https://www.spigotmc.org/wiki/bungeecord-configuration-guide/).

Evit implijout ur porzh UDP a-ziforc'h, ouzhpennit an arguzenn JVM-mañ dirak `-jar` en arc'had lañsañ BungeeCord:

```text
-Draknetify.bungee.portOverride=25570
```

Talvezout a ra an arventenn evit argerzh a-bezh ar proksi. Ma 'z eus meur a selaouer Minecraft, gwiriit lec'hiadoù gwirion RakNet e kerzhlevr al loc'hañ a-raok ouzhpennañ reolennoù d'ar maltouter. Adlañsit BungeeCord goude ar c'hemm.

Lezit an dilesa ar c’hontoù war ar proksi. Gant servijerioù Spigot a-dreñv e liamm [heñcher adkas IP BungeeCord](https://www.spigotmc.org/wiki/bungeecord-ip-forwarding/) `ip_forward: true` war ar proksi ouzh `settings.bungeecord: true` war ar servijer a-dreñv. Ne vir ket an adkas e-unan ouzh unan bennak da gennaskañ war-eeun ouzh ur servijer a-dreñv. Strishait ar moned gant [titouroù ar maltouter](#rk-firewall-and-router-configuration--velocity-or-bungeecord).

<a name="rk-velocity-and-bungeecord--choose-the-address-players-use"></a>

### Dibab chomlec'h ar c'hoarierien

An div arventenn proksi a zegemer porzhioù eus `1` da `65534` en o zouez. Lezet e vez ar gwerzhioù direizh a-gostez. Gwiriit ar porzh UDP ereet e kerzhlevr al loc'hañ. Tennit an arguzenn hag adlañsit evit adimplijout niverenn porzh ar selaouer Minecraft.

Kennaskañ a ra ar c'hoarierien ouzh anv ostiz ha porzh UDP foran ar proksi, da skouer `raknet;play.example.com:25570`. Ma tro un hentennour niverennoù porzhioù, implijit e borzh UDP foran e chomlec'h an arval. Ar chomlec'hioù hep `raknet;` er penn a gendalc'h d'implijout selaouer TCP ar proksi.

Lezit pep hini eus Query, Geyser hag ar gwazerezhioù UDP all war e borzh UDP dezhañ. Ne ziskoulm ket ur porzh TCP disheñvel ur bec'h etre daou soket UDP.

<a name="rk-velocity-and-bungeecord--voice-chat-and-additional-udp-forwarding"></a>

### Flap dre vouezh hag adkas UDP ouzhpenn

Gant Velocity ha BungeeCord ec'h implij Simple Voice Chat e enlugellad proksi hag e borzh UDP dezhañ. Heuilhit [heñcher ar proksi evit Voice Chat](#rk-simple-voice-chat--other-udp-services-and-proxies).

Ma'z eus ur rele UDP a-ziforc'h dirak ho proksi Minecraft a gas talbennoù PROXY v2 d'ho selaouer, keflunit Raknetify2 gant [Adkas UDP ha komenad PROXY](#rk-udp-forwarding-and-proxy-protocol). Staliañ Velocity pe BungeeCord e-unan ne c'houlenn ket ar gefluniadur-se.

<a name="rk-velocity-and-bungeecord--check-the-connection"></a>

### Gwiriañ ar c'hennask

Grit un amprouad eus an diavaez d'ho rouedad lec'hel gant un arval Raknetify2. Kennaskit dre ar proksi, tremenit eus ur servijer a-dreñv d'egile ha gwiriit e chom reizh pivelezh ha gwirioù ar c'hoarier.

- Ma'z a TCP en-dro dre ar proksi met ma'z a RakNet en tu all d'an dale gortoz, gwiriit selaouer UDP ar proksi, ar porzh foran, an hentoù IPv4 hag IPv6 ha reolennoù ar maltouter.
- Ma faezh an daou zoare treuzdougen pa vez o kennaskañ ar proksi ouzh ur servijer a-dreñv, gwiriit chomlec'h TCP ar servijer-se, e reolennoù haeziñ hag arventennoù adkas roadennoù ar c'hoarierien.
- Ma lavar ar proksi emañ ar porzh UDP dalc'het, gwiriit ma 'z eo ereet Query, Geyser, ur proksi mouezh pe un argerzh all outañ.

Evit un danevell, roit kerzhlevr ar proksi ha hini ar servijer a-dreñv evit an hevelep taol-arnod kennaskañ. E [Kavout ar fazioù](#rk-troubleshooting--report-a-bug) e vo kavet an titouroù stumm da reiñ.

<a name="rk-firewall-and-router-configuration"></a>

## Kefluniañ ar maltouter hag an hentennour

Arveret e vo an heñcher-mañ gant merourien servijerioù. Ezhomm en deus Raknetify2 eus un hent UDP talvoudus betek ar servijer pe ar proksi a zegemer ar c'hennaskoù RakNet. Dre ziouer e vez implijet an hevelep niverenn borzh ha selaouer TCP Minecraft.

Evit c'hoarierien war an hevelep rouedad lec'hel, implijit chomlec'h lec'hel ar servijer hag aotrit UDP dre valtouter an urzhiataer ostiz. Ezhomm zo eus adkas porzhioù war an hentennour pa rank ar c'hasadennoù eus ar Genrouedad treuziñ NAT IPv4 an hentennour.

<a name="rk-firewall-and-router-configuration--choose-the-destination-and-port"></a>

### Dibab ar pal hag ar porzh

<a name="rk-firewall-and-router-configuration--direct-server"></a>

#### Servijer war-eeun

Kasit an tremenerezh UDP foran d'an urzhiataer ma'z a ar servijer Minecraft gant Raknetify2 en-dro. Ar porzh pal eo porzh selaouer UDP RakNet war ar servijer-se. Aotrit ar porzh e maltouter an urzhiataer. Mirit e hent TCP a zo anezhañ evit ar c'hennaskoù Minecraft boas.

Ma selaou Raknetify2 war UDP `25570`, da skouer, adkasit ar porzh UDP foran da chomlec'h lec'hel ar servijer war ar porzh `25570`. Gallout a ra porzh TCP ar servijer chom war `25565`. Sellit ouzh [arventennoù selaou ur servijer war-eeun](#rk-installation--a-separate-udp-listener-port) evit dibab ur porzh UDP all.

<a name="rk-firewall-and-router-configuration--velocity-or-bungeecord"></a>

#### Velocity pe BungeeCord

Kasit an tremenerezh UDP foran d'an urzhiataer ma'z a Velocity pe BungeeCord en-dro gant an enlugellad proksi Raknetify2. Dibabit selaouer UDP RakNet ar proksi da bal an adkas. Mirit an hent TCP foran a zo dija betek ar proksi evit ar c'hennaskoù Minecraft boas.

Kennaskañ a ra ar proksi ouzh ar servijerioù Minecraft a-dreñv dre TCP. Evit implijout Raknetify2 war ar proksi n'eus ket ezhomm da zigeriñ porzhioù c'hoari UDP ar servijerioù a-dreñv d'ar c'hoarierien.

| Kennask | Moned da aotren |
| --- | --- |
| Eus ar c'hoarierien d'ar proksi | UDP foran betek ar selaouer RakNet, ouzhpenn ar selaouer TCP foran a zo anezhañ |
| Eus ar proksi d'ar servijerioù a-dreñv | Porzhioù TCP ar servijerioù Minecraft a-dreñv, hegerz hepken diwar ostizoù ar proksioù dibabet |
| Eus ar c'hoarierien war-eeun da borzhioù ar c'hoari a-dreñv | Mirout stanket, dre IPv6 ivez |

Ma'z a ar proksi hag ar servijerioù a-dreñv en-dro war-eeun war un urzhiataer gouestlet dindan ho kontroll, e c'hall ar selaouerien a-dreñv implijout chomlec'hioù loopback. Keflunit ar proksi da gennaskañ outo eno. War urzhiataerioù disheñvel, aotrit hepken ostizoù ar proksi da dizhout ar porzhioù TCP a-dreñv gant ur maltouter pe ur rouedad prevez distroet. Endalc'herioù hag ostizoù meret o deus ezhomm eus strishadurioù heñvel hervez framm o rouedad. Sellit ouzh [heñcher surentez ar servijerioù a-dreñv gant Velocity](https://docs.papermc.io/velocity/security/) hag [heñcher ar maltouter gant BungeeCord](https://www.spigotmc.org/wiki/firewall-guide/).

Kenlabourat a ra adkas roadennoù ar c'hoarierien ha strishadurioù ar maltouter. Neb a c'hell kennaskañ war-eeun ouzh ur servijer a-dreñv a c'hell tremen hep gwiriañ an anaoudegezh war ar proksi. Evit staliañ an enlugellad, kefluniañ an adkas ha dibab ur porzh UDP a-ziforc'h, heuilhit [Velocity ha BungeeCord](#rk-velocity-and-bungeecord).

<a name="rk-firewall-and-router-configuration--public-and-local-port-numbers"></a>

#### Niverennoù porzh foran ha lec'hel

Gallout a ra niverenn ar porzh foran bezañ disheñvel diouzh hini ar porzh selaou ma tro an hentennour an eil d'eben:

| Arventenn | Porzh da implijout |
| --- | --- |
| Chomlec'h ar servijer en arval | Porzh UDP foran |
| Porzh diavaez reolenn adkas an hentennour | Porzh UDP foran |
| Porzh diabarzh reolenn adkas an hentennour | Porzh UDP ar selaouer RakNet |
| Porzh lec'hel maltouter an ostiz | Porzh UDP ar selaouer RakNet |

<a name="rk-firewall-and-router-configuration--ipv4-port-forwarding"></a>

### Adkas porzhioù IPv4

Evit herberc'hiañ ur servijer a-dreñv un hentennour IPv4:

1. Kavit chomlec'h IPv4 lec'hel an urzhiataer a zegemer ar c'hennaskoù RakNet. Implijit ur miradenn DHCP pe ur chomlec'h difiñv azas evit ma talc'hfe ar reolenn adkas da zaveiñ d'an urzhiataer-se.
2. Ouzhpennit ur reolenn adkas UDP evit ar porzh foran a implijo ar c'hoarierien.
3. Lakait da bal ar reolenn chomlec'h lec'hel an urzhiataer hag ar porzh UDP ma selaou RakNet.
4. Aotrit ar c'hasadennoù UDP o tont tre war ar porzh selaou e maltouter an ostiz.

Ur servijer o selaou war ar porzh UDP `25565` a c'hell implijout, da skouer, ur reolenn gant ar porzh foran `25565`, ar chomlec'h pal `192.168.1.100` hag ar porzh pal `25565`. Lakait gwir chomlec'h lec'hel ho servijer e-lec'h an hini er skouer.

Mirit ar reolenn TCP a zo anezhi evit ar c'hennaskoù Minecraft boas. Ur reolenn adkas TCP hepken ne zoug ket UDP.

<a name="rk-firewall-and-router-configuration--when-forwarding-still-fails"></a>

#### Ma c'hwit c'hoazh an adkas

Gwiriit ma ra un hentennour all pe ho pourchaser moned ouzh ar Genrouedad gant NAT a-raok ma tizhfe an tremenerezh hoc'h hentennour deoc'h. Mard hoc'h eus daou hentennour dindan ho kontroll, keflunit an adkas war an daou. Mard implij ar pourchaser NAT rannet (carrier-grade NAT), goulennit hag-eñ e c'hell pourchas ur chomlec'h IPv4 foran, pe implijit un herberc'hier pe un tunel a zegemer UDP en antre. Ne c'hall ket reolenn adkas hoc'h hentennour kefluniañ NAT ar pourchaser. Sellit ouzh [titouroù TP-Link diwar-benn adkas porzhioù](https://www.tp-link.com/us/support/faq/1379/) evit ar chomlec'h WAN foran rekis.

<a name="rk-firewall-and-router-configuration--ipv6-firewall-rules"></a>

### Reolennoù maltouter IPv6

Aotrit ar porzh UDP dibabet dre valtouter IPv6 an hentennour ha dre valtouter an ostiz. Kemirit da bal chomlec'h IPv6 an urzhiataer a zegemer ar c'hennaskoù RakNet.

Gwiriit e kas chomlec'h IPv6 an anv ostiz betek an urzhiataer-se. Ma kemm e chomlec'h IPv6, hizivait an enrolladenn DNS ha kement reolenn maltouter a ra gant ar chomlec'h kozh.

Ur chomlec'h ostiz a ginnig IPv4 hag IPv6 en deus ezhomm eus un hent a ya en-dro evit pep chomlec'h embannet. Gwiriit an div strollad reolennoù ma c'hell ur c'hoarier kennaskañ pa ne c'hell ket unan all.

Ma kemm an adkas IPv4 niverenn ar porzh, gwiriit e c'hell ar porzh lakaet gant ar c'hoarierien tizhout ar selaouer IPv6 ivez. Troiñ ur porzh war IPv4 ne gefluni ket an hent IPv6.

<a name="rk-firewall-and-router-configuration--hosting-providers-and-tunnels"></a>

### Herberc'hierien ha tuneloù

Rankout a ra an herberc'hier pe an tunel skorañ UDP war ar chomlec'h foran hag ar porzh a roit d'ar c'hoarierien. Gwiriit ar porzhioù deverket, reolennoù maltouter ar rouedad ha maltouter ar servijer e-unan.

Ma adkas ur proksi UDP ouzhpenn chomlec'hioù an arvalien gant ar c'homenad PROXY v2, heuilhit [Adkas UDP ha komenad PROXY](#rk-udp-forwarding-and-proxy-protocol). Strishait ar moned d'ar selaouer UDP degemerat d'ar proksi fiziet ennañ hepken.

<a name="rk-firewall-and-router-configuration--check-the-connection"></a>

### Gwiriañ ar c'hennask

Kennaskit eus an diavaez da rouedad lec'hel ar servijer gant un arval Raknetify2 hizivaet. Implijit ur chomlec'h evel `raknet;play.example.com:25565` ennañ ar porzh UDP foran.

Amprouit an hent gant ur gwir gennask RakNet. Un dezrann UDP hep respont ne c'hall ket degas un disoc'h diarvar. Ur gwazerezh a ya en-dro a c'hell dilezel ur pakad amprouiñ n'anavezo ket. Displeget eo e [teuliadur Nmap war dezrannañ UDP](https://nmap.org/book/scan-methods-udp-scan.html).

Ur c'hennask TCP deuet da benn vat a gadarna an hent TCP hepken. Mar deo diamzeret RakNet, gwiriit ar selaouer, pal an adkas, ar porzh UDP ha reolennoù ar maltouter gant an [heñcher evit kavout ar fazioù](#rk-troubleshooting).

<a name="rk-compatibility"></a>

## Kenglotañ

Gwiriit petra a genglot gant ar stumm resis a bellgargit. Gallout a ra ar skourr diorren skorañ traoù n'int ket bet embannet en ur stumm c'hoazh.

<a name="rk-compatibility--minecraft-and-java-versions"></a>

### Stummoù Minecraft ha Java

Evit Fabric, pellgargit `compatibility.json` eus an hevelep stumm hag ar JAR. Kavit ho stumm Minecraft e `gameVersions`, ha gwiriit ar rekizoù `depends` er moned dereat dindan `runtimes`. Evit bodañ titouroù eo ar restr JSON-se, ha n'eus ket ezhomm d'he lakaat en teuliad `mods`.

Evit Forge, NeoForge ha Spigot/Paper, gwiriit ar stummoù rekis meneget er restr ha war he fajenn bellgargañ. N'eo ket trawalc'h an degemer gant ur c'harger da brouiñ an degemer gant unan all.

Ar stumm Java meneget gant Raknetify2 eo an hini bihanañ a c'haller implijout. Gallout a ra Minecraft pe ar c'harger goulenn ur stumm nevesoc'h. Dibabit ur stumm Java a glot gant an tri rekiz.

<a name="rk-compatibility--client-and-server-versions"></a>

### Stummoù an arval hag ar servijer

Implijit, mar bez tu, an hevelep stumm eus Raknetify2 war an arval hag ar servijer pe ar proksi a zegemer e gennask. Lennit notennoù ar stumm a-raok meskañ stummoù. Rekis eo skorañ ar c'homenad enrinegañ gant dilesadur en daou benn evit ar c'hennaskoù RakNet enrineget. Ne c'hell ket ar Raknetify orin nag ar stummoù Raknetify2 kent ar c'homenad-se ober seurt kennaskoù enrineget ouzh ur par hizivaet.

Treuzdougen a ra Raknetify2 komenad c'hoari Minecraft evel m'emañ. Evit kennaskañ stummoù Minecraft disheñvel ez eus ezhomm eus ur reizhiad treiñ komenadoù kenglotus.

<a name="rk-compatibility--other-mods"></a>

### Modoù all

Er [proses sevel](https://github.com/pjscruggs/raknetify2/blob/main/.github/workflows/build.yml) e vez amprouet ar c'heñver gant Polymer, Krypton, PacketFixer ha Fast IP Ping. Ar stummoù hag ar c'henstrolladoù diuzet gant ar proses hepken a vez amprouet. Sellit ouzh disoc'hoù sevel ar stumm p'emaoc'h o klask diwar-benn ur c'henstrollad resis.

Ma vez ur fazi en ur pakad modoù brasoc'h, heuilhit an [heñcher evit kavout ar fazioù](#rk-troubleshooting). Roit stumm resis pep mod en ho tanevell.

<a name="rk-ordered-mode"></a>

## Mod gant urzh strizh

<a name="rk-ordered-mode--ordered-mode"></a>

### Mod gant urzh strizh

Peurliesañ e lez Raknetify2 ar c'hanolioù pakadoù dizalc'h da genderc'hel p'emañ ur ganol o c'hortoz roadennoù a vank. Er mod gant urzh strizh e vez lakaet holl bakadoù Minecraft war ur ganol hepken. Mar bez ur pakad o vankout e rank pep pakad da-heul en hevelep tu gortoz ma vo adkaset. Miret e vez evel-se an urzh gortozet gant meziantoù zo a stourm ouzh an tricherezh. An tremenerezh c'hoari dizalc'h a rank gortoz ivez.

<a name="rk-ordered-mode--enabling-ordered-mode"></a>

### Gweredekaat ar mod gant urzh strizh

1. Staliit ur stumm Raknetify2 a skor ar mod gant urzh strizh war ar servijer pe ar proksi a zegemer ar c'hennaskoù RakNet ha war pep arval RakNet.
2. Krouit `config/raknetify2-compatibility.json` diwar teuliad labour ar servijer pe ar proksi-se. Krouit an teuliad `config` ma n'eus ket anezhañ.
3. Ouzhpennit kement-mañ:

   ```json
   {"mode": "ordered"}
   ```

4. Adlañsit ar servijer pe ar proksi.

Heuliañ a ra an arvalien arventenn ar servijer ent emgefreek. N'eus ket ezhomm d'ar c'hoarierien da grouiñ ur restr kefluniañ na da gemm o chomlec'h servijer RakNet.

Implijout a ra holl bakadoù Minecraft ur ganol fizius gant urzh strizh e pep tu, en o zouez bevennerioù ar strobadadoù ha kemmoù bed.

<a name="rk-ordered-mode--proxy-setups"></a>

### Kefluniañ ur proksi

Ma kennask ar c'hoarierien dre Velocity pe BungeeCord, keflunit ar mod gant urzh strizh war ar proksi-se zoken ma'z a ar meziant enep tricherezh en-dro war ur servijer a-dreñv.

Chom a ra ar reolenn talvoudus pa gemmer ar servijer a-dreñv. Er mod gant urzh strizh e adkas ar proksi goulennoù keepalive ar servijer a-dreñv d'ar gwir arval e-lec'h respont dezho e-unan.

<a name="rk-ordered-mode--checking-the-setting"></a>

### Gwiriañ an arventenn

Er c'hennask RakNet kentañ e tiskouez ar penel:

```text
Raknetify2 compatibility: ordered (updated clients required, genuine acknowledgements)
```

Ma teu an div gostezenn a-benn da glevout war ar mod e kavor ivez `ordered compatibility negotiated` er c'herzhlevr, ha chomlec'h ar par da-heul.

Lezit gwiriadurioù an eneptricherezh gweredekaet hag amprouit ho kefluniadur resis.

<a name="rk-ordered-mode--older-clients"></a>

### Arvalien koshoc'h

Ne c'hell ket un arval RakNet na skor ket ar mod gant urzh strizh kennaskañ ouzh ur servijer ma'z eo ret ar mod-se. Hizivait Raknetify2 war an arvalien-se pe kennaskit gant chomlec'h TCP ha porzh boas ar servijer pe ar proksi, hep `raknet;` er penn.

<a name="rk-ordered-mode--returning-to-multichannel-mode"></a>

### Distreiñ d'ar mod lieskanol

Kemmit endalc'had ar restr e:

```json
{"mode": "multichannel"}
```

Adlañsit ar servijer pe ar proksi da c'houde. Gallout a ra an adlañsañ lakaat ar mod lieskanol en-dro ivez goude tennañ ar restr.

<a name="rk-ordered-mode--configuration-problems"></a>

### Kudennoù kefluniañ

Un arventenn rik a rank bezañ er restr, hec'h anv `mode`, ha `"ordered"` pe `"multichannel"` he gwerzh. Pouezus eo an diforc'h etre pennlizherennoù ha lizherennoù bihan.

Ma n'eo ket reizh an arventenn pe ma ne c'haller ket lenn ar restr e vo nac'het ar c'hennaskoù RakNet. Reizhit ar restr hag adlañsit an argerzh.

Ma kendalc'h ar penel da ziskouez `multichannel`, gwiriit emañ ar restr e teuliad labour ar servijer pe ar proksi a zegemer ar c'hennask RakNet. Adlañsit an argerzh-se neuze.

<a name="rk-automatic-transfers"></a>

## Treuzkas ar c'hoarierien ent emgefreek

Ar servijerioù Fabric, Forge ha NeoForge a c'hell dibab RakNet pa dreuzkasont un arval a skor ar perzh-se d'ur pal kefluniet. Implijet eo treuzkas genidik Minecraft, degaset e [Java Edition 1.20.5](https://feedback.minecraft.net/hc/en-us/articles/26136167989005-Minecraft-Java-Edition-1-20-5-Armored-Paws). Gwiriit e skor ho stumm Raknetify2 stumm Minecraft hag ar c'harger en daou benn.

Staliit Raknetify2 war ar servijer kas hag an arval. Ret eo d'ar pal kinnig ur selaouer RakNet kenglotus ha degemer treuzkasadurioù Minecraft o tont tre.

An arventennoù-mañ a dalvez evit an treuzkasadurioù kaset gant an tri c'harger modoù meneget a-us. Ne lenn ket enlugelladoù Spigot/Paper, Velocity na BungeeCord ar restr treuzkas-mañ.

<a name="rk-automatic-transfers--configure-the-sending-server"></a>

### Kefluniañ ar servijer kas

Krouit `config/raknetify2-transfers.json` e teuliad ar servijer kas:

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

Lakait anv ostiz ha porzhioù ho pal e-lec'h re ar skouer hag adlañsit ar servijer kas. Ouzhpennit palioù all en hevelep roll.

| Maezienn | Ster |
| --- | --- |
| `host` | Anv ostiz pe chomlec'h IP ar pal, hep rakger treuzdougen na porzh |
| `tcpPort` | Porzh pal er goulenn treuzkas orin |
| `udpPort` | Porzh RakNet foran a zle an arval treuzkaset tizhout |

Gallout a ra niverenn ar porzh TCP bezañ heñvel ouzh hini ar porzh UDP. Ma tro an hentennour ar porzh UDP, implijit ar porzh foran er restr-mañ. Skrivit niverennoù ar porzhioù evel niveroù JSON.

Kasit an treuzkasadurioù d'an anv ostiz ha d'ar porzh TCP boas. Gwiriañ a ra Raknetify2 hag-eñ e ro an arval da c'houzout e skor an treuzkasadurioù emgefreek. Ma skor anezho ha ma kenglot ar pal e vez dibabet ar porzh UDP kefluniet. Miret e vez ar chomlec'h treuzkas orin evit an arvalien all hag ar palioù na glotont ket.

Implijout a ra ar c'heñveriañ an anv ostiz hag ar porzh TCP er goulenn. Lizherennoù bras ha bihan, ur poent DNS dibenn ha doareoù kevatal da skrivañ IPv6 a vez unvanet. N'eus ket klask DNS er c'heñveriañ. Daou anv ostiz disheñvel o kas d'an hevelep chomlec'h o deus ezhomm pep hini eus e voned. Ne vez ket degemeret an arouezennoù erlec'hiañ (wildcards).

<a name="rk-automatic-transfers--destination-setup"></a>

### Kefluniañ ar pal

Ma 'z implij ar pal `server.properties` Minecraft, lakait `accepts-transfers=true` hag adlañsit anezhañ. Gallout a ra ur proksi-pal kaout e arventenn treuzkas dezhañ. Dre ziouer e vez nac'het an treuzkasadurioù o tont tre gant Minecraft, zoken pa'z a ur c'hennask eeun boas en-dro.

Rankout a ra selaouer RakNet ar pal, adkas UDP foran ha maltouter an ostiz bezañ kefluniet dija. Restr treuzkas ar servijer kas a zibab ar chomlec'h roet d'an arval.

Gwiriit hent IPv4 ha hini IPv6 ar pal ma kinnig e anv ostiz an daou seurt chomlec'h. Amprouit ur c'hennask RakNet boas war-eeun ouzh ar pal a-raok klask un abeg da fazioù an treuzkas emgefreek.

Mirit gwiriadurioù anaout ha haeziñ ar pal. Ne ro ket ar c'hefluniadur-mañ ur gwir moned d'ar c'hoarierien ha ne gemer ket lec'h dilesa ar servijer.

<a name="rk-automatic-transfers--configuration-errors-and-disabling"></a>

### Fazioù kefluniañ ha diweredekaat

Maeziennoù a vank, maeziennoù dianav, porzhioù direizh ha palioù meneget div wech a zegas ur fazi pa vez loc'het ar servijer. Kavit ar fazi er c'herzhlevr, reizhit ar JSON hag adlañsit.

Evit diweredekaat an dibab emgefreek, tennit ar restr kefluniañ pe implijit `{"destinations": []}` hag adlañsit ar servijer kas. Gant e c'houlennoù treuzkas e vo miret o chomlec'hioù orin.

<a name="rk-udp-forwarding-and-proxy-protocol"></a>

## Adkas UDP ha komenad PROXY

Ur proksi UDP a c'hell adkas tremenerezh RakNet ha mirout chomlec'h orin an arval dre gomenad PROXY v2. Gweredekait ar perzh-se pa gas ur proksi UDP dirak ho selaouer an talbennoù-se dezhañ. An adkas porzhioù boas war an hentennour n'en deus ket ezhomm anezhañ.

Krouit `config/raknetify2-proxy-protocol.json` war ar servijer pe ar proksi Minecraft a zegemer an tremenerezh UDP adkaset:

```json
{
  "trustedProxies": ["192.0.2.10"]
}
```

Lakait gwir chomlec'h IP mammenn ar proksi UDP pe un teskad chomlec'hioù CIDR dindan ho kontroll e-lec'h ar skouer. Ret eo d'ar chomlec'h klotañ gant an hini gwelet gant ar selaouer goude an treuzfurmadurioù NAT war an hent. Aotreet eo skrivañ chomlec'hioù IPv4 hag IPv6 war-eeun. Nac'het e vez an anvioù ostiz DNS. Adlañsit ar servijer pe ar proksi degemerat.

Keflunit ar proksi adkas da gas talbennoù PROXY v2 evit UDP. Ne zegemer Raknetify2 chomlec'hioù arvalien adkaset nemet a-berzh ar mammennoù meneget. Pa 'z eo gweredekaet an arventenn e vez nac'het ar c'hennaskoù RakNet eeun hep an talbennoù-se. Ar selaouer TCP a vir e gefluniadur a zo anezhañ.

<a name="rk-udp-forwarding-and-proxy-protocol--trust-and-access"></a>

### Fiziañs ha moned

Fiziet e vez e pep proksi er roll da bourchas chomlec'hioù an arvalien. Strishait ar moned da borzh UDP ar servijer a-dreñv en e valtouter evit ma c'hellfe ar proksi dibabet hepken e dizhout. Mirait an teskadoù chomlec'hioù a fizier enno ken strizh ha ma c'hell ho rouedad ober dioutañ.

Ar restr ne rank enderc'hel nemet `trustedProxies`, gant ur moned da nebeutañ. Ur fazi eo ur roll goullo. Ur restr direizh a vir ouzh ar selaouer RakNet da loc'hañ.

Evit distreiñ d'ar c'hennaskoù eeun dre UDP, tennit ar restr hag adlañsit ar selaouer. Kempennit da heul, war un dro, kefluniadur ar proksi a adkas hag ar reolennoù maltouter evit an hent nevez.

Ma c'hwit ar c'hennaskoù goude ar gweredekaat, gwiriit gwir chomlec'h mammenn ar proksi gwelet gant ar servijer a-dreñv hag an teskad chomlec'hioù fiziet ennañ. Gwiriit ivez hag-eñ e kas ar proksi talbennoù PROXY v2 evit UDP.

Evit staliañ ar proksi Minecraft ha kefluniañ ar servijerioù a-dreñv, heuilhit [Velocity ha BungeeCord](#rk-velocity-and-bungeecord).

<a name="rk-simple-voice-chat"></a>

## Simple Voice Chat

Gallout a ra Raknetify2 rannañ selaouer UDP e servijer gant Simple Voice Chat war Fabric, Forge, NeoForge, Spigot ha Paper.

Staliit Simple Voice Chat war ar servijer ha war pep arval a venn implijout flapañ dre vouezh. Heuilhit [e heñcher kefluniañ ar servijer](https://modrepo.de/minecraft/voicechat/wiki/server_setup) evit e arventennoù all.

Evit restr Raknetify2 implijit an teuliad `config` e gwrizienn ar servijer, war Spigot/Paper ivez. Chom a ra restr Simple Voice Chat el lec'h dibar d'ar savenn meneget amañ dindan.

<a name="rk-simple-voice-chat--share-the-gameplay-port"></a>

### Rannañ porzh ar c'hoari

1. Krouit `config/raknetify2-voicechat.json` e teuliad ar servijer gant an endalc'had-mañ:

   ```json
   {"enabled": true}
   ```

2. Lakait `port=-1` e kefluniadur servijer Simple Voice Chat. War ur servijer gant modoù e talvez `config/voicechat/voicechat-server.properties`. War Spigot/Paper eo `plugins/voicechat/voicechat-server.properties`.
3. Lezit `bind_address` goullo ma vez ur selaouer RakNet hepken o klotañ. M'en deus ar servijer meur a selaouer war ar porzh UDP-se, lakait chomlec'h lec'hel ar selaouer a fell deoc'h rannañ.
4. Adlañsit ar servijer ha kasit da benn `/voicechat test <PLAYERNAME>` evit ur c'hoarier kennasket.

Mard implij ar selaouer RakNet ur porzh disheñvel diouzh hini Minecraft, lakait `port` ar vouezh war ar porzh UDP lec'hel-se e-lec'h implijout `-1`. Da skouer, gant ur selaouer RakNet war ar porzh UDP lec'hel `25570` e ranker lakaat `port=25570`.

Keflunit `voice_host` pa vez ezhomm d'an arvalien eus ur chomlec'h foran pe ur porzh disheñvel. Gant un hentennour o adkas UDP foran `25580` da UDP lec'hel `25570`, implijit `port=25570` ha `voice_host=play.example.com:25580`. E `voice_host` e vez lakaet ar chomlec'h foran. Gant `bind_address` e vez diuzet ur selaouer lec'hel.

Raknetify2 a ginnig ar soket UDP rannet dre API Simple Voice Chat. Simple Voice Chat a ra gant dilesa hag enrinegañ ar vouezh. Gallout a ra ar c'hoarierien implijout ar flap dre vouezh gant ur c'hennask c'hoari TCP pe RakNet.

<a name="rk-simple-voice-chat--other-udp-services-and-proxies"></a>

### Gwazerezhioù UDP ha proksioù all

Lezit Query ha Geyser war borzhioù UDP disheñvel. Ar c'hevriadur rannañ soket a skor Simple Voice Chat hepken.

Ne vez ket rannet soket ur proksi mouezh gant ar c'hevriadur war Velocity pe BungeeCord. Heuilhit [heñcher Simple Voice Chat evit kefluniañ ar proksi](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup) ha roit d'ar proksi mouezh ur porzh UDP dezhañ e-unan. Gant enlugellad ofisiel ar proksi mouezh e lakait ar chomlec'h `voice_host` foran e kefluniadur mouezh ar proksi. Ne zalc'h ket an enlugellad-se kont eus arventennoù `voice_host` ar servijerioù a-dreñv.

Evit un tunel UDP hollek, lakait `voice_host` war an anv ostiz hag ar porzh UDP foran a adkas ar c'hasadennoù d'ar servijer-mañ.

<a name="rk-simple-voice-chat--disable-sharing-or-resolve-a-socket-conflict"></a>

### Diweredekaat ar rannañ pe diskoulmañ ur bec'h soket

Mar lennit `No RakNet listener matches the voice bind address and port` er c'herzhlevr, gwiriit eo kroget RakNet en un doare reizh hag e klot porzh ha chomlec'h ereiñ ar vouezh gant ar selaouer lec'hel.

Mar lennit `Multiple RakNet listeners match the voice bind address`, dibabit ur chomlec'h lec'hel resis a glot e `bind_address` hag adlañsit.

Ur soket UDP a c'hell bezañ pourchaset gant un enlugellad Simple Voice Chat hepken. Mar bez meneget el loc'hañ e pourchas un enlugellad all ur soket dija, dibabit peseurt kevriadur soket a vo implijet.

Evit diweredekaat kevriadur Raknetify2, lakait `{"enabled": false}` en e gefluniadur mouezh pe tennit ar restr-se. Roit ur porzh UDP a-ziforc'h da Simple Voice Chat, hizivait reolennoù ar maltouter pe an adkas hag adlañsit ar servijer.

<a name="rk-troubleshooting"></a>

## Kavout ar fazioù

<a name="rk-troubleshooting--tcp-works-but-raknet-times-out"></a>

### Mont a ra TCP en-dro met diamzeret eo RakNet

Gwiriit an traoù-mañ en urzh:

1. Gant an arval emañ ar mod Raknetify2 a glot gant e garger hag e stumm Minecraft.
2. Staliet eo Raknetify2 war ar servijer pe ar proksi a zegemer ar c'hennask ha lañset eo bet hep fazi selaou.
3. Kregiñ a ra ar chomlec'h gant `raknet;` hag ober a ra gant ar porzh UDP foran.
4. An herberc'hier, an hentennour ha maltouter an ostiz a aotre an treuzkas UDP war ar porzh-se.
5. Kas a ra chomlec'hioù IPv4 hag IPv6 an anv ostiz betek an urzhiataer dibabet, ha mont a ra ar reolennoù maltouter evito en-dro.

Ur c'hennask TCP deuet da benn vat a gadarna an hent TCP hepken. Heuilhit [Kefluniañ ar maltouter hag an hentennour](#rk-firewall-and-router-configuration) da wiriañ adkas UDP hag ar moned dre IPv6. Mard eo gweredekaet ar c'homenad PROXY e rank an arvalien tizhout ar selaouer dre ur proksi fiziet ennañ ha kefluniet a-raok.

<a name="rk-troubleshooting--address-already-in-use"></a>

### Chomlec'h implijet dija

Klaskit un argerzh all o terc'hel ar porzh UDP. Ret eo da Query, Geyser hag ar gwazerezhioù UDP all kaout pep hini e borzh dezhañ. Simple Voice Chat a c'hell implijout ar [c'hevriadur rannañ porzh](#rk-simple-voice-chat).

Gallout a rit dibab ur porzh UDP lec'hel all gant [arventennoù selaou ur servijer war-eeun](#rk-installation--a-separate-udp-listener-port) pe gant [arventennoù Velocity ha BungeeCord](#rk-velocity-and-bungeecord). Gwiriit ar stumm rekis evit an arventenn Spigot/Paper. Ne ziskoulm ket kemm porzh foran an hentennour hepken ar bec'h etre ar sokedoù lec'hel.

<a name="rk-troubleshooting--joining-works-but-transfers-fail"></a>

### Gallout a reer kennaskañ met c'hwitañ a ra an treuzkasadurioù

Kennaskit war-eeun ouzh ar pal gant e chomlec'h `raknet;`. Ma c'hwit, reizhit da gentañ selaouer ar pal pe hent ar rouedad.

Ma'z a ar c'hennaskoù eeun en-dro, gwiriit e tegemer ar pal an treuzkasadurioù o tont tre. Gant ur servijer Minecraft a ra gant `server.properties` ez eus ezhomm eus `accepts-transfers=true`. Ne vez ket amprouet an arventenn-mañ gant ur c'hennask eeun.

Keñveriit da c'houde anv ostiz ha porzh TCP an treuzkas gant `config/raknetify2-transfers.json` war ar servijer kas. Gwiriit eo bet karget ar restr goude an adlañsañ hag e skor an arval an treuzkasadurioù RakNet emgefreek. Sellit ouzh [Treuzkas ar c'hoarierien ent emgefreek](#rk-automatic-transfers).

<a name="rk-troubleshooting--encryption-or-protocol-errors"></a>

### Fazioù enrinegañ pe gomenad

Gwiriit stummoù Raknetify2 en daou benn eus ar c'hennask. Hizivait an arval hag ar servijer pe ar proksi war un dro pa gemm ur stumm ar c'homenad enrineget. Mirit arventennoù dilesa ar servijer e-pad hoc'h enklask.

<a name="rk-troubleshooting--mod-specific-failures"></a>

### Fazioù dibar d'ur mod

Notennit peseurt gwered a zegas ar fazi, da skouer digeriñ ur renabl, degemer ur pakad loazioù, kemm bed pe lakaat un hennad da zont war wel. Keñveriit an hevelep gwered dre TCP ha dre RakNet gant ur staliadur amprouiñ a-ziforc'h mar bez tu.

Pakadoù personelaet zo a zo diouzh urzh ar pakadoù Minecraft boas. Gallout a ra aozerien ar modoù disklêriañ an ereoù-se dre ar [c'hetal evit urzh ar pakadoù](#rk-mod-integration).

<a name="rk-troubleshooting--report-a-bug"></a>

### Danevelliñ ur fazi

Digorit ur fazi e [reizhiad heuliañ fazioù Raknetify2](https://github.com/pjscruggs/raknetify2/issues) ha roit:

- Stummoù Minecraft, Java, ar c'harger ha Raknetify2 en daou benn.
- Stummoù meziantoù ar servijer hag ar proksi, en o zouez pep proksi adkas UDP.
- Ar modoù all staliet hag o stummoù.
- Ar pazennoù evit adkavout ar gudenn ha petra a oa gortozet ganeoc'h.
- Hag-eñ ez a en-dro an hevelep pazennoù dre TCP.
- Arroudoù talvoudus eus kerzhlevrioù an arval, ar servijer hag ar proksi evit an hevelep taol-arnod.

Tennit an jedouerioù moned, ar gerioù-tremen hag an titouroù prevez all a-raok kas ar c'herzhlevrioù enlinenn. Mirit ar c'hemennoù fazi hag ar roudoù galvoù (stack traces) rekis evit kavout an abeg.

<a name="rk-mod-integration"></a>

## Kevriañ ar modoù

Raknetify2 a lez ar modoù da ziskleriañ peseurt tremenerezh Minecraft a rank mirout e urzh gant o fakadoù personelaet. Implijit kement-se pa vez ezhomm eus un hennad, ur rann eus ar bed, ur renabl pe ur stad all lakaet gant pakadoù kent a-raok gallout tretañ ur pakad.

<a name="rk-mod-integration--ordering-groups"></a>

### Strolladoù urzhiañ

| Strollad | Tremenerezh a denn dezhañ |
| --- | --- |
| `ui` | Lañserioù hag etregweredoù dizalc'h diouzh ar bed |
| `entity` | Dont war wel, dilemel ha fiñval an hennadoù |
| `world_interaction` | Renabloù hag etregweredoù all liammet ouzh ar bed |
| `effects` | Sonioù ha rannoùigoù |
| `chunk` | Hizivadennoù an dachenn, ar bloc'hoù hag ar sklaerañ |

Pep strollad a vir un treuzkas fizius hag en urzh en e ganol. Gallout a ra pakadoù eus strolladoù disheñvel erruout en un urzh all an eil e-keñver egile. Dibabit ar strollad a glot gant an dra a rank bezañ bet degemeret a-raok ar pakad.

<a name="rk-mod-integration--optional-fabric-integration"></a>

### Kevriadur direkiz gant Fabric

Ouzhpennit ur pourchaser d'ar poent enankañ `raknetify:packet_channels` e `fabric.mod.json` ho mod. Implijout a ra ar pourchaser seurtadoù JDK evit lakaat `Consumer<BiConsumer<String, String>>` da vont en-dro. Degemer a ra un enroller a zegemer naouder ur pakad personelaet hag ur strollad urzhiañ.

Enkorfit ar moned-mañ en ho metaroadennoù zo dija, hag erlec'hiit anv ar renkad gant anv klok ho pourchaser:

```json
{
  "entrypoints": {
    "raknetify:packet_channels": [
      "com.example.mod.OrderingProvider"
    ]
  }
}
```

Lezit peurrest ho `fabric.mod.json` en e lec'h, ha da gentañ-penn ar poentoù enankañ zo dija. Un tamm eus ar restr metaroadennoù hepken eo kement-mañ.

Da skouer e c'hell un astenn evit fiñvadennoù an hennadoù enrollañ `example:entity_path` er strollad `entity`. Gant an [teuliadur evit API PacketOrdering](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java) e vo kavet kod ar pourchaser.

Pa vank Raknetify2 ne c'halv ket Fabric ar poent enankañ-mañ. Rankout a ra ar bourchaserien disklêriañ an naouderioù hag ar strolladoù e-pad an deraouekaat, hep fiziañ war echuadur deraouekaat ur mod all.

<a name="rk-mod-integration--registration-behavior"></a>

### Mont en-dro an enrollañ

Ar modoù Forge ha NeoForge hag an enlugelladoù servijer pe proksi a c'hell gervel `PacketOrdering.register(identifier, group)` e-pad an deraouekaat ma 'z eus tu da implijout Raknetify2. Ar renkad eo `com.ishland.raknetify.api.PacketOrdering`. Enrollit a-raok degemer kennaskoù ar c'hoarierien. Ho kod kevriadur direkiz ne zle ket kargañ renkad Raknetify2 ebet ma vank an dalc'husted.

Gant ar c'hennaskoù nevez e talvez an disklêriadennoù. Miret e vez ar reolennoù resevet da gentañ gant ar c'hennaskoù a zo anezho dija. Gallout a reer reiñ ur wech all un disklêriadenn heñvel-rik. Nac'het e vez strolladoù disheñvel evit an hevelep naouder.

Rankout a ra naouderioù ar pakadoù implijout un esaouenn-anvioù personelaet talvoudek. Miret eo an esaouenn `minecraft`. Da bep penn ar c'hennask ez eus ur vevenn 128 disklêriadenn, ar reolennoù enframmet hag enrolladennoù ar modoù all en o zouez. Ur naouder a c'hell enderc'hel betek 255 arouezenn ASCII, o heuliañ ereadurezh naouderioù gant esaouenn-anvioù an API.

Eskemm a ra parioù RakNet hizivaet o disklêriadennoù pa vez savet ar c'hennask. Gallout a ra ur servijer pe ur proksi arverañ disklêriadenn ar par ma n'eus ket anezhañ ur reolenn lec'hel evit ar pakad-se. Ar reolennoù lec'hel o deus ar gounid. Ne dalvez disklêriadennoù ar par nemet evit ar c'hennask-se.

<a name="rk-udp-proxies"></a>

## Proksioù UDP

Sellit ouzh [Adkas UDP ha komenad PROXY](#rk-udp-forwarding-and-proxy-protocol) evit ar releoù UDP ha chomlec'hioù arvalien adkaset.

Evit kefluniañ ur proksi Minecraft, sellit ouzh [Velocity ha BungeeCord](#rk-velocity-and-bungeecord).

[English (US)](https://github.com/pjscruggs/raknetify2/wiki/Home)
