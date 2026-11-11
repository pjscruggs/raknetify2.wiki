# Raknetify2 · بهاس ملايو (مليسيا)

[بهاس](https://github.com/pjscruggs/raknetify2/wiki/Languages)

- [لامن اوتام](#rk-home)
- [ڤماسڠن](#rk-installation)
- [Velocity دان BungeeCord](#rk-velocity-and-bungeecord)
- [کونفيݢوراسي تمبوق اڤي دان ڤڠهالا](#rk-firewall-and-router-configuration)
- [کسراسين](#rk-compatibility)
- [مود تراتور](#rk-ordered-mode)
- [ڤيندهن اءوتوماتيک](#rk-automatic-transfers)
- [ڤميندهن UDP دان ڤروتوکول PROXY](#rk-udp-forwarding-and-proxy-protocol)
- [Simple Voice Chat](#rk-simple-voice-chat)
- [ڤڽلساين مسئله](#rk-troubleshooting)
- [ڤڽڤادوان مود](#rk-mod-integration)
- [Proxy UDP](#rk-udp-proxies)

## مولتيڤماٴين

سمبوڠن رڠکاين ملالوءي RakNet اونتوق ڤلڠݢن دان ڤلاين Minecraft.

[موات تورون · GitHub](https://github.com/pjscruggs/raknetify2/releases)

| Minecraft | Raknetify2 | ڤلڠݢن / ڤلاين |
| --- | --- | --- |
| Fabric | `mods/raknetify2-fabric-*.jar` | ڤلڠݢن / ڤلاين |
| Forge | `mods/raknetify2-forge-*.jar` | ڤلڠݢن / ڤلاين |
| NeoForge | `mods/raknetify2-neoforge-*.jar` | ڤلڠݢن / ڤلاين |
| Spigot / Paper | `plugins/raknetify2-spigot-*.jar` | ڤلاين |
| Velocity | `plugins/raknetify2-velocity-*.jar` | Velocity |
| BungeeCord | `plugins/raknetify2-bungee-*.jar` | BungeeCord |

### تمبه ڤلاين

1. **مولتيڤماٴين**
2. **تمبه ڤلاين**
3. **علامت ڤلاين**

   | | علامت ڤلاين |
   | --- | --- |
   | RakNet · UDP | `raknet;play.example.com:25565` |
   | TCP | `play.example.com:25565` |

4. **سلساي**
5. **سرتاٴي ڤلاين**

### F3 · Raknetify2

| | F3 |
| --- | --- |
| RakNet · UDP | اکتيف · MTU 1400 |
| TCP | تيدق اکتيف |

### Velocity / BungeeCord

1. ڤلڠݢن · Raknetify2 → UDP → Velocity / BungeeCord · Raknetify2
2. Velocity / BungeeCord → TCP → ڤلاين

| | نومبور ڤورت · UDP | Java |
| --- | --- | --- |
| Fabric / Forge / NeoForge | 1–65534 | `-Draknetify.fabric.portOverride=25570` |
| Spigot / Paper ≥ 0.1.0-beta.1.431 | 1–65535 | `-Draknetify.spigot.portOverride=25570` |
| Velocity | 1–65534 | `-Draknetify.velocity.portOverride=25570` |
| BungeeCord | 1–65534 | `-Draknetify.bungee.portOverride=25570` |

### تامت ماس

| علامت ڤلاين | UDP |
| --- | --- |
| `raknet;play.example.com:25580` | `play.example.com:25580` → NAT → `192.0.2.10:25570` |
| ڤلاين · `192.0.2.10` | `25570/udp` |

### `config/raknetify2-compatibility.json`

ڤلاين / Velocity / BungeeCord

| | JSON |
| --- | --- |
| ① ② ③ | `{"mode":"ordered"}` |
| ① ∥ ② ∥ ③ | `{"mode":"multichannel"}` |

### Simple Voice Chat

| ڤلاين | Raknetify2 · UDP 25565 | Simple Voice Chat |
| --- | --- | --- |
| Fabric / Forge / NeoForge | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `config/voicechat/voicechat-server.properties` · `port=-1` |
| Spigot / Paper | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `plugins/voicechat/voicechat-server.properties` · `port=-1` |

[Simple Voice Chat · Velocity / BungeeCord](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup)

### PROXY protocol v2 · UDP

| علامت ڤلاين | `trustedProxies` | RakNet |
| --- | --- | --- |
| `192.0.2.10` · PROXY v2 / UDP | `["192.0.2.10"]` | ✓ |
| `192.0.2.11` · PROXY v2 / UDP | `["192.0.2.10"]` | ✗ |
| ڤلڠݢن → RakNet / UDP | `["192.0.2.10"]` | ✗ |

`config/raknetify2-proxy-protocol.json`

```json
{"trustedProxies":["192.0.2.10"]}
```

### Minecraft ≥ 1.20.5 · `/transfer`

1. ڤلاين A · Fabric / Forge / NeoForge · `config/raknetify2-transfers.json`

   ```json
   {"destinations":[{"host":"play.example.com","tcpPort":25565,"udpPort":25570}]}
   ```

2. ڤلاين B · `play.example.com` · `server.properties` → `accepts-transfers=true`
3. ڤلاين A · `/transfer play.example.com 25565 Alex` → ڤلڠݢن (Alex) → RakNet · `play.example.com:25570`

### `PacketOrdering`

| | Minecraft |
| --- | --- |
| `ui` | تتڤن |
| `entity` | کرڠک |
| `world_interaction` | اينۏينتوري |
| `effects` | ڤرتيکل |
| `chunk` | بلوک |

[PacketOrdering.java](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java)

### ۏرسي تيدق سراسي!

- Fabric · [`compatibility.json`](https://github.com/pjscruggs/raknetify2/releases) · `gameVersions` / `runtimes` / `depends`
- Forge / NeoForge / Spigot / Paper · [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases)

[لاڤورکن ڤڤيجت](https://github.com/pjscruggs/raknetify2/issues)

<a name="rk-home"></a>

## لامن اوتام

<a name="rk-home--raknetify2"></a>

### Raknetify2

Raknetify2 مڠݢوناکن RakNet ملالوءي UDP اونتوق ڤرماءينن ماءين رماءي Minecraft. اي مميسهکن ترافيک کڤد سالورن-سالورن ترتنتو سوڤايا کهيلڠن ڤاکيت ڤد ساتو سالورن تيدق اکن مڠݢڠݢو ترافيک يڠ تيدق برکاءيتن. اين ممبوليهکن اينترکسي برجالن دڠن لنچر سماس سامبوڠن سدڠ ڤوليه اتاو مميندهکن چڠک.

Raknetify2 مروڤاکن ۏرسي يڠ دأوروسکن سچارا بيبس درڤد [Raknetify](https://github.com/RelativityMC/raknetify), يڠ اصلڽ دباڠونکن اوليه ishland. ۏرسي اين منمبه سوکوڠن اونتوق ۏرسي Minecraft يڠ لبيه بارو سرتا مڠکلکن اينتݢراسي ڤلتفوم دان اوجين کسراسين.

<a name="rk-home--get-started"></a>

### مولا سهاج.

1. [ڤريقسا کسراسين Minecraft دان مود](#rk-compatibility).
2. [ڤيليه فاءيل يڠ سسواي, موات تورون دان ڤاسڠ](#rk-installation).
3. سمبوڠکن دڠن علامت سڤرتي `raknet;play.example.com`.

<a name="rk-home--server-guides"></a>

### ڤندوان سرۏر

- [Velocity دان BungeeCord](#rk-velocity-and-bungeecord)
- [کونفيݢوراسي تمبوق اڤي دان ڤڠهالا](#rk-firewall-and-router-configuration)
- [ڤيندهن اءوتوماتيک](#rk-automatic-transfers)
- [ڤميندهن UDP دان ڤروتوکول PROXY](#rk-udp-forwarding-and-proxy-protocol)
- [مڠݢوناکن ڤورت UDP برسام Simple Voice Chat](#rk-simple-voice-chat)
- [ڤڽلساين مسئله دان لاڤورن ڤڤيجت](#rk-troubleshooting)

ڤارا ڤنچيڤتا مود بوليه مڠݢوناکن [انتارا موک ڤڠاتورن ڤاکيت](#rk-mod-integration) اونتوق مڠيشتيهارکن کترݢنتوڠن انتارا مواتن خاس دان ترافيک Minecraft.

<a name="rk-home--project-links"></a>

### لنجوتن دري مانوال رڠکاين Minecraft:

- [موات تورون](https://github.com/pjscruggs/raknetify2/releases)
- [کود سومبر](https://github.com/pjscruggs/raknetify2)
- [جالور ڤنتاوان ايسو](https://github.com/pjscruggs/raknetify2/issues)
- [بينا دان ڤمريقساءن کسراسين](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml)

Raknetify2 مڠݢوناکن [ليسين MIT](https://github.com/pjscruggs/raknetify2/blob/main/LICENSE) دان مڠکلکن نوتيس حق چيڤتا اصل. ڤلقساناءن رڠکاينڽ دبينا برداسرکن Raknetify دان [netty-raknet](https://github.com/RelativityMC/netty-raknet).

<a name="rk-installation"></a>

## ڤماسڠن

موات تورون ۏرسي بارو دري [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases). سمق ۏرسي Minecraft دان کڤرلوان ڤموات اونتوق ۏرسي ترسبوت سبلوم مماسڠڽ.

| د مان اندا سدڠ مماسڠڽ | فاءيل | فولدر |
| --- | --- | --- |
| کليئن اتاو ڤلاين Fabric | `raknetify2-fabric-*.jar` | `mods` |
| کليئن اتاو ڤلاين Forge | `raknetify2-forge-*.jar` | `mods` |
| کليئن اتاو ڤلاين NeoForge | `raknetify2-neoforge-*.jar` | `mods` |
| ڤلاين Spigot اتاو Paper | `raknetify2-spigot-*.jar` | `plugins` |
| Velocity proxy | `raknetify2-velocity-*.jar` | `plugins` |
| BungeeCord proxy | `raknetify2-bungee-*.jar` | `plugins` |

توتوڤ کليئن اتاو هنتيکن ڤلاين سبلوم مڠݢنتيکن فاءيل JARڽ. هاڤوس فاءيل Raknetify اصل دان فاءيل Raknetify2 يڠ لبيه لاما درڤد ڤماسڠن يڠ سام سبلوم منمبه فاءيل بارو.

فولدر کليئن ترلتق دالم سالينن Minecraft اتاو ڤيک مود يڠ اندا جالنکن. ݢوناکن فولدر ڤماسڠن ڤلاين اتاو ڤروکسي اونتوق فاءيل ڤلاين اتاو ڤروکسي ترسبوت. جک ڤموات مود بلوم مڽدياکن فولدر يڠ دڤرلوکن, چيڤتا فولدر ايت.

<a name="rk-installation--direct-server-connections"></a>

### سامبوڠن تروس ک ڤلاين

1. ڤاسڠ مود کليئن اونتوق ڤموات اندا.
2. ڤاسڠ مود ڤلاين يڠ سسواي, اتاو ڤلاݢين Spigot/Paper ڤد ڤلاين يڠ سراسي.
3. ايکوتي [کونفيݢوراسي تمبوق اڤي دان ڤڠهالا](#rk-firewall-and-router-configuration) اونتوق ممبنرکن سامبوڠن UDP ک ڤلاين.
4. تتڤکن سمولا کليئن دان ڤلاين.
5. تمبهکن علامت ڤلاين سڤرتي `raknet;play.example.com` اتاو `raknet;play.example.com:25565`.

علامت يڠ تيدق ممڤوڽاءي اولن `raknet;` مڠݢوناکن TCP.

مماسڠ مود ڤد کليئن سهاج تيدق منمبه سوکوڠن RakNet ڤد ڤلاين جاءوه. ڤڠندالي ڤلاين مستي مڽدياکن تيتيق اخير RakNet. ڤماءين يڠ مڽرتاءي ڤلاين اورڠ لاءين بياساڽ تيدق ڤرلو منتڤکن ڤماجوان ڤورت ماسوق ڤد ڤڠهالا مريک.

<a name="rk-installation--velocity-and-bungeecord"></a>

### Velocity دان BungeeCord

ڤاسڠ ڤلاݢين proxy يڠ سسواي سرتا مود کليئن. ايکوتي [Velocity دان BungeeCord](#rk-velocity-and-bungeecord) اونتوق تتڤن ڤندڠر, ڤڠهانترن ڤلادن بلاکڠ, سکتن اکسيس, دان علامت يڠ ڤرلو دݢوناکن اوليه ڤماءين.

<a name="rk-installation--a-separate-udp-listener-port"></a>

### ڤورت ڤندڠر UDP يڠ براسيڠن

اونتوق ڤلاين Minecraft سچارا لڠسوڠ, اتور ارݢومن Java يڠ سسواي د باوه اين. ڤڠندالي ڤروکسي هاروس مڠݢوناکن تتڤن ڤندڠر [Velocity دان BungeeCord](#rk-velocity-and-bungeecord).

| ڤلتفوم | ارݢومن Java | ڤورت يڠ دتريما |
| --- | --- | --- |
| سرۏر Fabric, Forge, اتاو NeoForge | `-Draknetify.fabric.portOverride=25570` | `1` هيڠݢ `65534` |
| ڤلاين Spigot اتاو Paper | `-Draknetify.spigot.portOverride=25570` | `1` هيڠݢ `65535` |

Forge دان NeoForge مڠݢوناکن کود ڤندڠر يڠ دکوڠسي, جادي نام صيفت مريک جوݢ مڠاندوڠي `fabric`. ݢنتيکن `25570` دڠن ڤورت UDP يڠ دأيڠينکن.

Spigot / Paper ≥ [0.1.0-beta.1.431](https://github.com/pjscruggs/raknetify2/releases/tag/v0.1.0-beta.1.431)

تمبهکن ارݢومن سبلوم `-jar` دالم ارهن Java, اتاو دالم ميدن ارݢومن JVM هوس اندا. کمبالي سمولا ڤلاين دان بنرکن UDP ڤد ڤورت ڤندڠر يڠ دڤيليه. جک ڤورت عوام جوݢ اداله `25570`, سمبوڠکن دڠن `raknet;play.example.com:25570`. جک ڤڠهالا منترجمهکن ڤورت ترسبوت, ݢوناکن ڤورت عوامڽ دالم علامت کليئن. ڤورت TCP ککل ڤد نيلاي سماس.

ڤد Spigot/Paper, ڤندڠر UDP مڠکلکن علامت ايکت تمڤتن ڤندڠر TCP Minecraft. ڤورت UDP يڠ تيدق صح اتاو ترايسي اکن مڠهالڠ RakNet درڤد دمولاکن. سمق لوݢ ڤرمولاءن اونتوق منچاري علامت دان ڤورت UDP يڠ ترايکت. هاڤوسکن ارݢومن ترسبوت دان چوبا سمولا اونتوق کمبالي ک نومبور ڤورت ڤندڠر TCP.

سبواه ڤڠهالا اتاو ڤروکسي UDP جوݢ بوليه مڠݢوناکن ڤورت UDP عوام يڠ بربيذا دان مڠهنترڽ ک ڤندڠر يڠ سديا اد تنڤا مڠوبه ارݢومن Java ڤلاين.

<a name="rk-installation--development-builds"></a>

### کومڤولن ڤمباڠونن (ڤمباڠونن بيناءن)

بوک سيسي `main` يڠ برجاي دالم [GitHub Actions](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml) دان موات تورون ارکيب `Artifacts`ڽا. GitHub ممرلوکن اکاءون اونتوق مموات تورون ارکيب اليرن کرجا. ݢوناکن جدوال ڤماسڠن د اتس اونتوق مميليه فاءيل JAR درڤد ارکيب ترسبوت.

<a name="rk-velocity-and-bungeecord"></a>

## Velocity دان BungeeCord

Velocity دان BungeeCord براد د انتارا ڤماءين دان ڤلاين Minecraft. ڤاسڠ Raknetify2 ڤد ڤروکسي دان ڤد ستياڤ کليئن يڠ اکن برهوبوڠ ملالوءي RakNet.

```text
Raknetify2 کلين --UDP--> Velocity اتاو BungeeCord --TCP--> ڤلادن بلاکڠ سرۏر
```

سرۏر بلاکڠ تيدق ممرلوکن Raknetify2 اونتوق لالوان سامبوڠن اين. مريک ماسيه ممرلوکن مود, ڤلاݢين, دان سوکوڠن ڤڠهانترن يڠ دڤرلوکن اوليه رڠکاين اندا. Raknetify2 تيدق منترجمهکن ۏرسي Minecraft اتاو مڠوبه ڤڠصحن اکاءون ڤروکسي.

<a name="rk-velocity-and-bungeecord--install-the-proxy-plugin"></a>

### ڤاسڠ ڤمالم ڤروکسي

1. ڤستيکن سامبوڠن TCP بياسا ملالوءي ڤروکسي اندا برفوڠسي دڠن باءيق, ترماسوق ڤروسيس ڤڠصحن دان ڤراليهن انتارا ڤلاين بلاکڠ.
2. هنتيکن proxy ترسبوت دان موات تورون ڤلاݢين يڠ سسواي دري [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases).
3. ليتقکن `raknetify2-velocity-*-all.jar` اتاو `raknetify2-bungee-*-all.jar` دالم فولدر `plugins` ڤد proxy. هاڤوسکن سبارڠ ڤلاݢين Raknetify اتاو Raknetify2 يڠ لبيه لاما درڤد فولدر ترسبوت.
4. ڤاسڠ مود Raknetify2 يڠ سسواي مڠݢوناکن [ڤندوان ڤماسڠن](#rk-installation).
5. سمق تتڤن ڤندڠر د باوه, مولاکن سمولا proxy, دان ڤريقسا لوݢڽ اونتوق منچاري رالت ڤندڠر RakNet.
6. بنرکن ترافيک UDP عوام ک ڤروکسي, دان کاول ڤورت ڤرماءينن ڤلادن بلاکڠ سڤرتي يڠ دترڠکن دالم [کونفيݢوراسي تمبوق اڤي دان ڤڠهالا](#rk-firewall-and-router-configuration--velocity-or-bungeecord).

ݢوناکن ۏرسي Raknetify2 يڠ سراسي ڤد کليئن دان ڤروکسي. سمق [کسراسين](#rk-compatibility) سبلوم منچمڤورکن ۏرسي يڠ بربيذا.

<a name="rk-velocity-and-bungeecord--velocity"></a>

### Velocity

سيتيڠ `bind` دالم `velocity.toml` مميليه علامت ڤندڠرن Minecraft دان ڤورت TCP مڠݢوناکن تيکنيک Velocity. Raknetify2 بياساڽ مڠݢوناکن نومبور ڤورت يڠ سام اونتوق UDP. اينتري `[servers]` مڠنل ڤستي ڤلاين بلاکڠ. اينتري ترسبوت هاروس دأرهکن ک علامت TCP ڤلاين بلاکڠ. سيلا روجوع [روجوعن کونفيݢوراسي Velocity](https://docs.papermc.io/velocity/configuration/).

اونتوق مڠݢوناکن ڤورت UDP يڠ براسيڠن, تمبهکن ارݢومن JVM اين سبلوم `-jar` دالم ارهن ڤرمولاءن Velocity:

```text
-Draknetify.velocity.portOverride=25570
```

ݢنتيکن `25570` دڠن ڤورت يڠ تله اندا ڤيليه. اين اکن مڠوبه ڤورت UDP RakNet, سمبيل مڠکلکن ڤورت TCP دان علامت ڤلادن بلاکڠ Velocity. سمق سمولا Velocity ستله مڠوبه ارݢومن ترسبوت.

تتڤکن ڤڠهانترن ڤماءين ڤد کدوا-دوا Velocity دان ڤلادن بلاکڠ-بلاکڠڽ. ݢوناکن ڤڠهانترن مودن اڤابيلا ڤرايسين ڤلادن بلاکڠ مڽوکوڠڽ, دان جاݢ اݢر ڤڠهانترن ترسبوت درهسياکن. ايکوتي ارهن خصوس ڤلادن بلاکڠ دالم [ݢاريس ڤندوان ڤڠهانترن معلومت ڤماءين](https://docs.papermc.io/velocity/player-information-forwarding/) Velocity. ککلکن سکتن تمبوق اڤي ڤلادن بلاکڠ برسام-سام دڠن ڤڠهانترن ترسبوت.

<a name="rk-velocity-and-bungeecord--bungeecord"></a>

### BungeeCord

دالم `config.yml` BungeeCord, نيلاي `host` د باوه ستياڤ اينتري `listeners` مننتوکن علامت ڤندڠر Minecraft دان ڤورت TCP. Raknetify2 بياساڽ منمبه UDP ڤد نومبور ڤورت ترسبوت. اينتري `servers` ڤولا مڽيمڤن علامت TCP ڤلادن بلاکڠ. تتڤن اين دترڠکن دالم [ ڤندوان کونفيݢوراسي BungeeCord](https://www.spigotmc.org/wiki/bungeecord-configuration-guide/).

اونتوق ڤورت UDP يڠ براسيڠن, تمبهکن ارݢومن JVM اين سبلوم `-jar` دالم ارهن ڤرمولاءن BungeeCord:

```text
-Draknetify.bungee.portOverride=25570
```

ڤروسيس ڤڠݢنتي اين مرڠکومي کسلوروهن ڤروسيس ڤروکسي. اونتوق کونفيݢوراسي يڠ مڠݢوناکن ببراڤ ڤندڠر Minecraft, سمق تيتيق اخير RakNet سبنر دالم لوݢ ڤرمولاءن سبلوم منمبه ڤراتورن تمبوق اڤي. کمبالي منجالنکن BungeeCord ستله مڠوبه ارݢومن.

ليندوڠي ڤڠصحن اکاءون د ڤروکسي. اونتوق ڤلادن بلاکڠ Spigot, [ڤندوان ڤڠهانترن IP BungeeCord](https://www.spigotmc.org/wiki/bungeecord-ip-forwarding/) مڠݢابوڠکن `ip_forward: true` ڤد ڤروکسي دڠن `settings.bungeecord: true` ڤد ڤلادن بلاکڠ. ڤڠهانترن سهاج تيدق داڤت مڠهالڠ سسأورڠ درڤد مڽامبوڠ تروس ک ڤلادن بلاکڠ. لارڠ اکسيس ڤلادن بلاکڠ مڠݢوناکن [اره تمبوق اڤي](#rk-firewall-and-router-configuration--velocity-or-bungeecord).

<a name="rk-velocity-and-bungeecord--choose-the-address-players-use"></a>

### ڤيليه علامت يڠ دݢوناکن اوليه ڤماءين.

کدوا-دوا ڤڠݢنتين ڤروکسي منريما ڤورت دري `1` هيڠݢ `65534`. نيلاي يڠ تيدق صح اکن دأبايکن, جادي سمق ڤورت UDP يڠ ترايکت دالم لوݢ ڤرمولاءن. هاڤوسکن ارݢومن دان چوبا سمولا اونتوق کمبالي ک نومبور ڤورت ڤندڠر Minecraft.

ڤماءين مڽامبوڠ ک نام هوس عوام دان ڤورت UDP ڤروکسي, چونتوهڽ `raknet;play.example.com:25570`. اڤابيلا سبواه ڤڠهالا منترجمهکن ڤورت, ݢوناکن ڤورت UDP عوامڽ دالم علامت کليئن. علامت يڠ تيدق ممڤوڽاءي اولن `raknet;` اکن تروس مڠݢوناکن ڤندڠر TCP ڤروکسي.

ݢوناکن ڤورت UDP يڠ براسيڠن اونتوق Query, Geyser دان ڤرخدمتن UDP يڠ لاءين. منوکر ڤورت TCP تيدق مڽلسايکن کونفليک سوکيت UDP.

<a name="rk-velocity-and-bungeecord--voice-chat-and-additional-udp-forwarding"></a>

### سيمبڠ سوارا دان ڤڠهانترن سمولا UDP تمبهن

ڤد Velocity دان BungeeCord, Simple Voice Chat مڠݢوناکن ڤمالم ڤروکسي دان ڤورت UDP ترسنديري. ايکوتي [ڤندوان ڤروکسي Simple Voice Chat](#rk-simple-voice-chat--other-udp-services-and-proxies) اونتوق منتڤکنڽ.

جک ترداڤت ݢنتي UDP براسيڠن يڠ براد د هادڤن proxy Minecraft اندا دان مڠهانتر ڤڠڤالا ڤروتوکول PROXY ۏرسي 2, تتڤکن Raknetify2 مڠݢوناکن [UDP ڤماجوان دان ڤروتوکول PROXY](#rk-udp-forwarding-and-proxy-protocol). ڤماسڠن Velocity اتاو BungeeCord سچارا سنديرين تيدق ممرلوکن کونفيݢوراسي ترسبوت.

<a name="rk-velocity-and-bungeecord--check-the-connection"></a>

### ڤريقسا سامبوڠن.

اوجي دري لوار رڠکاين تمڤتن اندا مڠݢوناکن کليئن Raknetify2. سرتاي ملالوءي ڤروکسي, توکر انتارا ڤلاين بلاکڠ يڠ دݢوناکن, دان ڤستيکن ايدينتيتي ڤماءين سرتا کبنرن چاڤاينڽ تتڤ بتول.

- جک TCP ملالوءي ڤروکسي برفوڠسي تتاڤي RakNet ݢاݢل, ڤريقسا ڤندڠر UDP ڤروکسي, ڤورت عوام, لالوان IPv4 دان IPv6, سرتا ڤراتورن تمبوق اڤي.
- جک کدوا-دوا جنيس سامبوڠن ݢاݢل اڤابيلا ڤروکسي چوبا مڽامبوڠ ک ڤلاين بلاکڠ, سمق علامت TCP ڤلاين ايت, ڤراتورن اکسيس دان تتڤن ڤماجوان معلومت ڤماءين.
- جک ڤروکسي ملاڤورکن بهاوا ڤورت UDP سدڠ دݢوناکن, ڤريقسا سام اد ترداڤت ڤروسيس Query, Geyser, ڤروکسي سوارا, اتاو ڤروسيس لاءين يڠ ترسمبوڠ ک ڤورت ترسبوت.

اونتوق لاڤورن, سرتاکن لوݢ proxy دان ڤلادن بلاکڠ درڤد ڤرچوباءن سامبوڠن يڠ سام. سيلا روجوع [ڤڽلساين مسئله](#rk-troubleshooting--report-a-bug) اونتوق معلومت ۏرسي يڠ ڤرلو دسرتاکن.

<a name="rk-firewall-and-router-configuration"></a>

## کونفيݢوراسي تمبوق اڤي دان ڤڠهالا

ڤندوان اين دتوجوکن اونتوق ڤڠندالي ڤلاين. Raknetify2 ممرلوکن لالوان UDP يڠ برفوڠسي ک ڤلاين اتاو ڤروکسي يڠ منريما سامبوڠن RakNet. ڤمبيناءن لالاي مڠݢوناکن نومبور ڤورت يڠ سام سڤرتي ڤندڠر TCP Minecraft.

باݢي ڤماءين يڠ براد دالم رڠکاين تمڤتن يڠ سام, ݢوناکن علامت تمڤتن سرۏر دان ايذينکن UDP ملالوءي تمبوق اڤي هوسڽ. ڤرلو مڠݢوناکن فوڠسي ڤماجوان ڤورت ڤڠهالا اڤابيلا ترافيک اينترنيت ڤرلو ملينتسي نت IPv4 ڤڠهالا اندا.

<a name="rk-firewall-and-router-configuration--choose-the-destination-and-port"></a>

### ڤيليه ديستيناسي دان ڤورت.

<a name="rk-firewall-and-router-configuration--direct-server"></a>

#### سامبوڠن تروس ک ڤلاين

هانتر لالوان UDP عوام ک ميسين يڠ منجالنکن ڤلاين Minecraft مڠݢوناکن Raknetify2. ڤورت ديستيناسي اياله ڤندڠر UDP RakNet باݢي ڤلاين ترسبوت. بنرکن ڤورت ترسبوت دالم تمبوق اڤي هوس ميسين ڤلاين. ککلکن لالوان TCP سديا اد اونتوق سامبوڠن Minecraft بياسا.

سباݢاي چونتوه, جک Raknetify2 مندڠر ڤد UDP `25570`, هانتر ڤورت UDP عوام ک علامت تمڤتن ڤلاين ڤد ڤورت `25570`. ڤورت TCP ڤلاين بوليه ککل ڤد `25565`. سيلا روجوع [ڤنتڤن ڤندڠر ڤلاين لڠسوڠ](#rk-installation--a-separate-udp-listener-port) اونتوق مميليه ڤورت UDP يڠ بربيذا.

<a name="rk-firewall-and-router-configuration--velocity-or-bungeecord"></a>

#### Velocity اتاو BungeeCord

هانتر ترافيک UDP عوام ک ميسين يڠ منجالنکن Velocity اتاو BungeeCord مڠݢوناکن ڤلاݢين Raknetify2. ݢوناکن ڤندڠر UDP RakNet ڤد ڤروکسي ترسبوت سباݢاي ديستيناسي ڤڠهانترن. ککلکن لالوان TCP عوام يڠ سديا اد ڤد ڤروکسي اونتوق سامبوڠن Minecraft بياسا.

ڤروکسي اين مڽامبوڠ ک ڤلاين Minecraft ڤلادن بلاکڠ ملالوءي TCP. منمبهکن Raknetify2 ک دالم ڤروکسي تيدق ممرلوکن ڤمبوکاءن ڤورت UDP اونتوق ڤرماءينن باݢي ڤماءين.

| سمبوڠن | اکسيس يڠ دبنرکن |
| --- | --- |
| ڤماءين يڠ مڠݢوناکن ڤروکسي | UDP عوام ک ڤندڠر RakNet, دتمبه دڠن ڤندڠر TCP عوام يڠ سديا اد. |
| ڤروکسي ک ڤلاين بلاکڠ (ڤلادن بلاکڠ ڤلادن) | ڤورت TCP ڤلاين Minecraft د بلاکڠ ڤروکسي. هاڽ ڤلاين ڤروکسي يڠ دتتقکن بوليه مڠکسيس ڤورت اين. |
| ڤماءين تروس ک ڤورت ڤرماءينن ڤلادن بلاکڠ. | تروسکن دلارڠ, ترماسوق ملالوءي IPv6. |

اڤابيلا ڤروکسي دان ڤلادن بلاکڠ برجالن سچارا لڠسوڠ ڤد ميسين خصوس يڠ دکاول اوليه اندا, ڤندڠر ڤلادن بلاکڠ بوليه مڠݢوناکن علامت ݢلوڠ باليق دڠن ڤروکسي يڠ دتتڤکن اونتوق منچاڤاي مريک د سان. د انتارا ميسين-ميسين ترسبوت, کاول اکسيس TCP ڤلادن بلاکڠ ک هوس ڤروکسي مڠݢوناکن تمبوق اڤي اتاو رڠکاين ڤريبادي يڠ تراسيڠ. کونتينا دان هوس يڠ دأوروسکن ڤرلو ممڤوڽاءي سکتن يڠ سام اونتوق سوسونن رڠکاين مريک. سيلا روجوع [ڤندوان کسلامتن ڤلادن بلاکڠ Velocity](https://docs.papermc.io/velocity/security/) دان [ڤندوان تمبوق اڤي BungeeCord](https://www.spigotmc.org/wiki/firewall-guide/).

ڤميندهن ڤماءين دان سکتن تمبوق اڤي برفوڠسي برسام-سام. اکسيس ڤلادن بلاکڠ سچارا لڠسوڠ داڤت مڠيلقکن ڤمريقساءن لوݢ-اين اوليه ڤروکسي. اونتوق ڤماسڠن ڤلاݢين, تتڤن ڤميندهن, دان ڤڠݢنتين ڤورت UDP, ايکوتي [Velocity دان BungeeCord](#rk-velocity-and-bungeecord).

<a name="rk-firewall-and-router-configuration--public-and-local-port-numbers"></a>

#### نومبور ڤورت عوام دان تمڤتن

ڤورت عوام دان ڤورت ڤندڠر بوليه بربيذا اڤابيلا ڤڠهالا منترجمهکن انتارا کدواڽ.

| منتڤکن | ڤورت يڠ ڤرلو دݢوناکن |
| --- | --- |
| علامت ڤلاين کليئن | ڤورت UDP عوام |
| ڤراتورن ڤڠهانترن ڤڠهالا ڤد ڤورت لوارن | ڤورت UDP عوام |
| ڤراتورن ڤڠهانترن ڤڠهالا يڠ برکاءيتن دڠن ڤورت دالمن | ڤورت UDP ڤندڠر RakNet |
| ڤورت تمڤتن تمبوق اڤي توان رومه | ڤورت UDP ڤندڠر RakNet |

<a name="rk-firewall-and-router-configuration--ipv4-port-forwarding"></a>

### ڤماجوان ڤورت IPv4

اونتوق ڤڽدياءن ڤرخدمتن د بلاکڠ ڤڠهالا IPv4:

1. چاري علامت IPv4 ستمڤت باݢي ميسين يڠ منريما سامبوڠن RakNet. ݢوناکن تمڤهن علامت DHCP اتاو علامت ستاتيک يڠ سسواي سوڤايا ڤراتورن ڤماجوان تروس مڠهالا ک ميسين ايت.
2. تمبهکن ڤراتورن اليهکن UDP اونتوق ڤورت عوام يڠ اکن دݢوناکن اوليه ڤماءين.
3. تتڤکن ديستيناسي ڤراتورن ترسبوت ک علامت تمڤتن ميسين ترسبوت دان ڤورت UDP ڤندڠر RakNet.
4. ايذينکن UDP ماسوق ک ڤورت ڤندڠر ڤد تمبوق اڤي هوس.

سباݢاي چونتوه, ڤلاين يڠ مندڠر ڤد ڤورت UDP `25565` بوليه مڠݢوناکن ڤراتورن دڠن ڤورت عوام `25565`, علامت ديستيناسي `192.168.1.100`, دان ڤورت ديستيناسي `25565`. ݢنتيکن علامت چونتوه دڠن علامت تمڤتن سبنر ڤلاين اندا.

ککلکن ڤراتورن TCP اونتوق سامبوڠن بياسا دالم Minecraft. ڤراتورن اليهکن TCP سهاج تيدق داڤت ممباوا UDP.

<a name="rk-firewall-and-router-configuration--when-forwarding-still-fails"></a>

#### جک ڤماجوان ڤورت ماسيه ݢاݢل

ڤريقسا سام اد ترداڤت ڤڠهالا لاءين اتاو ISP اندا يڠ ملاکوکن نت سبلوم ترافيک سمڤاي ک ڤڠهالا اندا. دڠن ادڽ دوا ڤڠهالا, فوڠسي ڤڠهانترن مستي مليڤوتي کدوا-دواڽ. جک ISP اندا مڠݢوناکن نت تاهڤ تيڠݢي, تاڽکن سام اد اي داڤت مڽدياکن علامت IPv4 عوام اتاو مڠݢوناکن ڤرخدمتن ڤڠهوسن اتاو تروووڠ يڠ مڽوکوڠ UDP ماسوق. ڤراتورن ڤڠهانترن ڤڠهالا اندا تيدق بوليه منتڤکن نت ISP. سيلا روجوع [ڤندوان ڤڠهانترن ڤورت TP-ليڠک](https://www.tp-link.com/us/support/faq/1379/) اونتوق معلومت مڠناءي کڤرلوان علامت وان عوام.

<a name="rk-firewall-and-router-configuration--ipv6-firewall-rules"></a>

### ڤراتورن تمبوق اڤي IPv6

ايذينکن ڤورت UDP يڠ دڤيليه ملالوءي تمبوق اڤي IPv6 ڤڠهالا دان تمبوق اڤي هوس. ساسرکن علامت IPv6 ميسين يڠ منريما سامبوڠن RakNet.

ڤريقسا سام اد علامت IPv6 نام هوس ترسبوت منونجوقکن ک ميسين ترسبوت. جک علامت IPv6ڽا بروبه, ڤربتولکن ريکود DNS دان سبارڠ ڤراتورن تمبوق اڤي يڠ برکاءيتن دڠن علامت ترسبوت.

نام هوس يڠ منربيتکن کدوا-دوا علامت IPv4 دان IPv6 ڤرلو ممڤوڽاءي لالوان يڠ برفوڠسي اونتوق ستياڤ علامت يڠ دتربيتکن. ڤريقسا کدوا-دوا سيت ڤراتورن اڤابيلا سأورڠ ڤماءين داڤت مڽامبوڠ, ماناکالا ڤماءين لاءين تيدق داڤت.

جک ڤڠهانترن IPv4 مڠوبه نومبور ڤورت, ڤستيکن ڤورت يڠ دماسوقکن اوليه ڤماءين جوݢ داڤت دتريما اوليه ڤندڠر IPv6. ترجمهن ڤورت IPv4 تيدق منتڤکن لالوان IPv6.

<a name="rk-firewall-and-router-configuration--hosting-providers-and-tunnels"></a>

### ڤڽديا ڤڠهوسن دان تروووڠ

ڤڽديا اتاو تروووڠ مستي مڽوکوڠ UDP ڤد تيتيق اخير عوام يڠ اندا برايکن کڤد ڤماءين. سمق ڤڠاݢيهن ڤورت دان ڤراتورن تمبوق اڤي رڠکاينڽ, سرتا تمبوق اڤي ڤرخدمتن ترسبوت.

جک سبواه ڤروکسي UDP تمبهن ممڤروسيس علامت کليئن مڠݢوناکن ڤروتوکول PROXY v2, ايکوتي [ڤمڤروسيسن UDP دان ڤروتوکول PROXY](#rk-udp-forwarding-and-proxy-protocol) دان بتسکن اکسيس کڤد ڤندڠر UDP کڤد ڤروکسي يڠ دڤرچاياءي.

<a name="rk-firewall-and-router-configuration--check-the-connection"></a>

### ڤريقسا سامبوڠن.

سامبوڠ دري لوار رڠکاين تمڤتن ڤلاين, مڠݢوناکن کليئن Raknetify2 يڠ تله دکمس کيني, دڠن علامت سڤرتي `raknet;play.example.com:25565`. ݢوناکن ڤورت UDP عوام دالم علامت اين.

ݢوناکن سامبوڠن RakNet سبنر اونتوق مڠصحکن لالوان. ڤنچارين UDP يڠ تيدق منداڤت سبارڠ ريسڤون‌س بوليه ملاڤورکن حاصيل يڠ تيدق ڤستي, کران ڤرخدمتن يڠ برفوڠسي موڠکين اکن منولق اوجين يڠ تيدق دکنلي. [دوکومنتاسي ڤنچارين UDP Nmap](https://nmap.org/book/scan-methods-udp-scan.html) منجلسکن تيڠکه لاکو اين.

سمبوڠن TCP يڠ برجاي هاڽ مڠصحکن لالوان TCP ترسبوت. جک RakNet ݢاݢل, ڤريقسا ڤمانچر, ديستيناسي ڤڠهانترن, ڤورت UDP, دان ڤراتورن تمبوق اڤي مڠݢوناکن [ݢاريس ڤندوان ڤڽلساين مسئله](#rk-troubleshooting).

<a name="rk-compatibility"></a>

## کسراسين

سمق کسراسين باݢي کلوارن يڠ اندا موات تورون. چابڠ ڤمباڠونن موڠکين سوده مڽوکوڠ ۏرسي يڠ بلوم دسرتاکن دالم کلوارن راسمي.

<a name="rk-compatibility--minecraft-and-java-versions"></a>

### ۏرسي Minecraft دان Java

اونتوق Fabric, موات تورون `compatibility.json` درڤد ۏرسي يڠ سام دڠن JAR ترسبوت. سمق ۏرسي Minecraft اندا دالم `gameVersions`, کمودين سمق اينتري يڠ برکاءيتن د باوه `runtimes` اونتوق کڤرلوان `depends`ڽا. فاءيل JSON اين مروڤاکن دوکومن روجوعن دان تيدق ڤرلو دليتقکن دالم فولدر `mods`.

اونتوق Forge, NeoForge, دان Spigot/Paper, سمق کڤرلوان ۏرسي يڠ دڽاتاکن اوليه ارتيفک دان سناراي ڤمواتنڽ. سوکوڠن ڤد ساتو ڤموات تيدق برمعنا سوکوڠن ڤد ڤموات يڠ لاءين.

کڤرلوان Java يڠ دڽاتاکن اوليه Raknetify2 مروڤاکن کڤرلوان مينيموم. Minecraft اتاو ڤرايسين ڤموات موڠکين ممرلوکن ۏرسي Java يڠ لبيه بارو. ڤيليه ۏرسي Java يڠ ممنوهي کتيݢ-تيݢ کڤرلوان ترسبوت.

<a name="rk-compatibility--client-and-server-versions"></a>

### ۏرسي کليئن دان ڤلاين

ݢوناکن ۏرسي Raknetify2 يڠ سام ڤد کليئن دان ڤلاين, اتاو ڤروکسي يڠ منريما سامبوڠنڽ جک مموڠکينکن. سمق نوتا کلوارن سبلوم منچمڤورکن ۏرسي يڠ بربيذا. سامبوڠن RakNet يڠ دسوليتکن ممرلوکن سوکوڠن اونتوق ڤروتوکول ڤڽوليتن يڠ دصحيحکن د کدوا-دوا هوجوڠ. ۏرسي Raknetify دان Raknetify2 يڠ اصل سبلوم ڤروتوکول ترسبوت دڤرکنلکن تيدق داڤت ممبوات سامبوڠن ڤڽوليتن دڠن راکن-راکن يڠ تله دکمس کيني.

Raknetify2 ممباوا ڤروتوکول ڤرماءينن Minecraft يڠ سديا اد. اونتوق مڽامبوڠکن ۏرسي Minecraft يڠ بربيذا, ڤرلو اد ڤڽسواين ترجمهن ڤروتوکول يڠ سراسي.

<a name="rk-compatibility--other-mods"></a>

### مود-مود لاءين

[اليرن کرجا ڤمبيناءن](https://github.com/pjscruggs/raknetify2/blob/main/.github/workflows/build.yml) ترماسوق ڤمريقساءن کسراسين يڠ مليبتکن Polymer, Krypton, PacketFixer, دان Fast IP ڤيڠ. ڤمريقساءن ترسبوت مليڤوتي ۏرسي دان کومبيناسي يڠ دڤيليه اوليه اليرن کرجا ترسبوت. سمق حاصيل ڤمبيناءن يڠ برکاءيتن دڠن کلوارن ترتنتو سماس مڽياست کومبيناسي ترتنتو.

اونتوق مسئله يڠ برلاکو دالم ڤيکيڠن مود يڠ لبيه بسر, ايکوتي [ݢاريس ڤندوان ڤڽلساين مسئله](#rk-troubleshooting). سرتاکن ۏرسي مود يڠ لڠکڤ دالم لاڤورن اندا.

<a name="rk-ordered-mode"></a>

## مود تراتور

<a name="rk-ordered-mode--ordered-mode"></a>

### مود تراتور

بياساڽ, Raknetify2 ممبنرکن سالورن ڤاکيت بيبس برتروسن سمبيل ساتو سالورن منوڠݢو داتا يڠ هيلڠ. مود تراتور ملتقکن سموا ڤاکيت Minecraft ڤد ساتو سالورن, جادي ڤاکيت يڠ هيلڠ اکن مڠهالڠ سموا ڤاکيت لاءين دالم اره يڠ سام سهيڠݢ اي دتروسکن سمولا. اين ممليهارا سوسونن يڠ دجڠک اوليه ببراڤ ڤرايسين انت-تيڤو, تتاڤي مڠوربانکن کأوڤاياءن Raknetify2 اونتوق ممستيکن لالو لينتس ڤرماءينن يڠ تيدق برکاءيتن برجالن سماس تيمڤوه منوڠݢو ترسبوت.

<a name="rk-ordered-mode--enabling-ordered-mode"></a>

### ممبوليهکن مود تراتور

1. مواتکن ۏرسي Raknetify2 يڠ مڽوکوڠ مود تراتور ڤد ڤلاين اتاو ڤروکسي يڠ منريما سامبوڠن RakNet, سرتا ڤد ستياڤ کليئن RakNet.
2. چيڤتا `config/raknetify2-compatibility.json` دالم ديريکتوري کرجا ڤلاين اتاو ڤروکسي ترسبوت. چيڤتا ديريکتوري `config` جک بلوم اد.
3. تمبهکن ڤرکارا برايکوت:

   ```json
   {"mode": "ordered"}
   ```

4. سمق سمولا ڤلاين اتاو proxy.

کليئن مڠيکوتي تتڤن سرۏر سچارا اءوتوماتيک. ڤماءين تيدق ڤرلو ممبوات فاءيل کونفيݢوراسي اتاو مڠوبه علامت سرۏر RakNet مريک.

سموا ڤاکيت Minecraft مڠݢوناکن سالورن يڠ بوليه دڤرچاياءي دان تراتور دالم ستياڤ اره, ترماسوق ڤڠهادڠ ڤاکيت دان ڤراليهن دنيا.

<a name="rk-ordered-mode--proxy-setups"></a>

### ڤماسڠن ڤروکسي

اڤابيلا ڤماءين برهوبوڠ ملالوءي Velocity اتاو BungeeCord, تتڤکن مود ترتيب ڤد ڤروکسي ترسبوت, والاوڤون انت-تيڤو برجالن ڤد سرۏر ڤلادن بلاکڠ.

داسر اين تتڤ برقوات کواس اڤابيلا ڤماءين برڤينده انتارا ڤلاين بلاکڠ. دالم مود ترتيب, ڤروکسي مماجوکن ڤرمينتاءن ايشارت ککل هيدوڤ درڤد ڤلاين بلاکڠ کڤد کليئن سبنر دان تيدق منجوابڽ سنديري.

<a name="rk-ordered-mode--checking-the-setting"></a>

### ممريقسا تتڤن

ڤد سامبوڠن RakNet يڠ ڤرتام, کونسول ملاڤورکن:

```text
Raknetify2 compatibility: ordered (updated clients required, genuine acknowledgements)
```

ڤرتوکرن کسراسين يڠ برجاي جوݢ اکن مريکودکن نيلاي `ordered compatibility negotiated`, دأيکوتي دڠن علامت ڤيهق يڠ برکاءيتن.

جاڠن لوڤاکن اونتوق ممستيکن سيستم ڤمريقساءن انت-تيڤو سنتياس اکتيف, دان صحيحکن تتڤن خصوس اندا.

<a name="rk-ordered-mode--older-clients"></a>

### کليئن يڠ لبيه لاما

کليئن RakNet يڠ تيدق مڽوکوڠ مود تراتور تيدق داڤت مڽامبوڠ ک ڤلاين يڠ ممرلوکنڽ. بائيقي Raknetify2 ڤد کليئن-کليئن ترسبوت, اتاو سامبوڠ مڠݢوناکن علامت دان ڤورت TCP بياسا ڤلاين اتاو proxy تنڤا اولن `raknet;`.

<a name="rk-ordered-mode--returning-to-multichannel-mode"></a>

### کمبالي ک مود بربيلڠ سالورن

توکر فاءيل ترسبوت کڤد:

```json
{"mode": "multichannel"}
```

کمودين, مولاکن سمولا ڤلاين اتاو proxy ترسبوت. دڠن مڠهاڤوسکن فاءيل ترسبوت, مود بيلڠ سالورن اکن دڤوليهکن سلڤس سمولا ڤلاين.

<a name="rk-ordered-mode--configuration-problems"></a>

### مسئله کونفيݢوراسي

فاءيل ترسبوت مستي مڠاندوڠي ساتو تتڤن يڠ برنام `mode`, دڠن نيلاي `"ordered"` اتاو `"multichannel"`. نيلاي-نيلاي ترسبوت سينسيتيف ترهادڤ حروف بسر دان کچيل.

کونفيݢوراسي يڠ تيدق صح اتاو سوکر دباچ اکن منولق سامبوڠن RakNet. ڤربتولکن فاءيل ترسبوت دان مولاکن سمولا ڤروسيسڽ.

جک کونسول ماسيه ملاڤورکن `multichannel`, ڤستيکن فاءيل ترسبوت براد دالم ديريکتوري کرجا ڤلاين اتاو ڤروکسي يڠ منريما سامبوڠن RakNet, کمودين مولاکن سمولا ڤروسيس ترسبوت.

<a name="rk-automatic-transfers"></a>

## ڤيندهن اءوتوماتيک

سرۏر Fabric, Forge, دان NeoForge بوليه مميليه RakNet سماس مڠهانتر کليئن يڠ برکممڤوان ک ديستيناسي يڠ تله دتتڤکن. اين مڠݢوناکن سوکوڠن ڤميندهن اصلي Minecraft, يڠ دڤرکنلکن دالم [Java ايديسي 1.20.5](https://feedback.minecraft.net/hc/en-us/articles/26136167989005-Minecraft-Java-Edition-1-20-5-Armored-Paws). سمق سام اد ۏرسي Raknetify2 اندا مڽوکوڠ ۏرسي دان ڤموات Minecraft د کدوا-دوا هوجوڠ.

ڤاسڠ Raknetify2 ڤد ڤلاين ڤڠيريم دان ڤلاين ڤنريما. توجوان هاروس مڽدياکن الت ڤندڠر RakNet يڠ سراسي دان منريما ڤميندهن داتا Minecraft يڠ ماسوق.

کونفيݢوراسي اين دݢوناکن اونتوق ڤميندهن يڠ دهانتر اوليه تيݢ مود ڤموات يڠ دڽاتاکن د اتس. ڤلاݢين Spigot/Paper, Velocity, دان BungeeCord تيدق ممباچ فاءيل ڤميندهن اين.

<a name="rk-automatic-transfers--configure-the-sending-server"></a>

### تتڤکن ڤلاين ڤڠهانترن.

سيلا بوات فاءيل `config/raknetify2-transfers.json` د ديريکتوري ڤلاين ڤڠهانتر.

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

ݢنتيکن نام هوس دان ڤورت چونتوه دڠن نيلاي يڠ سسواي اونتوق ديستيناسي اندا, کمودين هيدوڤکن سمولا ڤلاين ڤڠهانترن. ديستيناسي تمبهن بوليه دماسوقکن ک دالم تتوسونن يڠ سام.

| ميدن | مقصودڽ |
| --- | --- |
| `host` | نام هوس اتاو علامت IP ديستيناسي, تنڤا اولن ڤڠڠکوتن اتاو ڤورت. |
| `tcpPort` | ڤورت ديستيناسي دالم ڤرمينتاءن ڤميندهن اصل |
| `udpPort` | ڤورت RakNet عوام يڠ دݢوناکن اوليه کليئن يڠ دڤيندهکن هاروس دهوبوڠي. |

نومبور ڤورت TCP دان UDP بوليه سام. جک ڤڠهالا منوکر ڤورت UDP, ݢوناکن ڤورت عوام يڠ ترداڤت دالم فاءيل اين. توليسکن نومبور ڤورت دالم فورمت JSON.

هانتر ڤميندهن ک نام هوس بياسا دان ڤورت TCP ديستيناسي. Raknetify2 اکن ممريقسا سام اد کليئن مڽوکوڠ سوکوڠن ڤميندهن اءوتوماتيک. باݢي کليئن يڠ ممڤو دان ديستيناسي يڠ سسواي, اي اکن مميليه ڤورت UDP يڠ تله دتتڤکن. کليئن لاءين دان ديستيناسي يڠ تيدق سسواي اکن تروس مڠݢوناکن علامت ڤميندهن اصل.

ڤادنن مڠݢوناکن نام هوس دان ڤورت TCP درڤد ڤرمينتاءن ڤميندهن. حروف بسر دان کچيل ڤد نام هوس, تيتيق ڤد هوجوڠ نام DNS دان چارا ڤنوليسن علامت IPv6 يڠ ستارا دأڠݢڤ سام. علامت تيدق دچاري ملالوءي DNS کتيک ممبوات ڤادنن. دوا نام هوس يڠ برلاءينن ممرلوکن اينتري براسيڠن والاوڤون مروجوع کڤد علامت يڠ سام. اکسارا کد بيبس تيدق دسوکوڠ.

<a name="rk-automatic-transfers--destination-setup"></a>

### ڤنتڤن ديستيناسي

اونتوق ديستيناسي يڠ مڠݢوناکن `server.properties` دالم Minecraft, اتورکن `accepts-transfers=true` دان هيدوڤکن سمولا ڤرخدمتن ترسبوت. ڤروکسي ديستيناسي موڠکين ممڤوڽاءي تتڤن ڤميندهن سنديري. Minecraft سچارا لالاي منولق ڤميندهن ماسوق, والاوڤون ڤڽرتاءن لڠسوڠ بياسا برجاي.

ڤندڠر RakNet ديستيناسي, ڤڠهانترن UDP عوام, دان تمبوق اڤي هوس مستي تله دتتڤکن. فاءيل ڤميندهن ڤلاين ڤڠيريم مميليه علامت يڠ دهانتر کڤد کليئن.

ڤريقسا کدوا-دوا لالوان IPv4 دان IPv6 باݢي ديستيناسي ترسبوت اڤابيلا نام هوسڽ مماڤرکن کدوا-دوا جنيس علامت. اوجي سامبوڠن RakNet بياسا ک ديستيناسي ترسبوت سبلوم مڽياست تيڠکه لاکو ڤميندهن اءوتوماتيک.

لاکوکن ڤمريقساءن لوݢ-اين اتاو کبنرن اونتوق ديستيناسي يڠ دتنتوکن. کونفيݢوراسي اين تيدق ممبريکن اکسيس کڤد ڤماءين, دان جوݢ تيدق مڠݢنتيکن ڤروسيس ڤڠصحن سرۏر.

<a name="rk-automatic-transfers--configuration-errors-and-disabling"></a>

### رالت کونفيݢوراسي دان ڤڠݢنتوڠن

ميدن يڠ هيلڠ, ميدن يڠ تيدق دکتاهوءي, ڤورت يڠ تيدق صح, دان ديستيناسي يڠ براولڠ مڽببکن رالت کونفيݢوراسي سماس ڤروسيس ڤميمولاءن. ݢوناکن لوݢ ڤلاين اونتوق مڠنل ڤستي رالت ترسبوت, ممبتولکن JSON, دان ممولاکن سمولا.

اونتوق مماتيکن ڤميليهن اءوتوماتيک, هاڤوس فاءيل کونفيݢوراسي اتاو ݢوناکن `{"destinations": []}`, کمودين هيدوڤکن سمولا ڤلاين ڤڠهانترن. ڤرمينتاءن ڤڠهانترن اکن تتڤ مڠݢوناکن علامت اصلڽ.

<a name="rk-udp-forwarding-and-proxy-protocol"></a>

## ڤميندهن UDP دان ڤروتوکول PROXY

Proxy UDP بوليه مڽالورکن ترافيک RakNet دان مڠکلکن علامت کليئن اصل مڠݢوناکن ڤروتوکول PROXY ۏرسي 2. اکتيفکن چيري اين اڤابيلا proxy UDP هولو مڠهانتر ڤڠڤالا ترسبوت ک ڤندڠر اندا. اکتيفکن ڤميندهن ڤورت ڤڠهالا بياسا تيدق ممرلوکن چيري اين.

د ڤلاين اتاو ڤروکسي Minecraft يڠ منريما ترافيک UDP يڠ دهانتر, بواتله فاءيل `config/raknetify2-proxy-protocol.json`:

```json
{
  "trustedProxies": ["192.0.2.10"]
}
```

ݢنتيکن چونتوه دڠن علامت IP سومبر سبنر ڤروکسي UDP اتاو جولت CIDR يڠ دکاول اوليه اندا. علامت ترسبوت مستي سام دڠن اڤ يڠ دليهت اوليه ڤنريما سلڤس سبارڠ اينترۏينسي نت. ليترل IPv4 دان IPv6 دتريما. نام هوس DNS دتولق. کمباليکن ڤلاين ڤنريما اتاو ڤروکسي ک کأداءن اصل.

تتڤکن ڤروکسي ڤڠهانترن اونتوق مڠهانتر ڤڠڤالا ڤروتوکول PROXY v2 اونتوق UDP. Raknetify2 هاڽ منريما علامت کليئن يڠ دهانتر ملالوءي سومبر يڠ دسنارايکن. کونفيݢوراسي اين اکن منولق سامبوڠن RakNet سچارا لڠسوڠ تنڤا ڤڠڤالا ترسبوت. ڤنريما TCP ڤولا ککل دڠن تتاڤنڽ يڠ سديا اد.

<a name="rk-udp-forwarding-and-proxy-protocol--trust-and-access"></a>

### کڤرچاياءن دان اکسيس

ستياڤ ڤروکسي دالم سناراي اين دبنرکن مڠهانتر علامت کليئن. ڤد تيمبوق اڤي ڤلاين بلاکڠ, بنرکن اکسيس ک ڤورت UDP هاڽ درڤد ڤروکسي يڠ دتتقکن. حدکن جولت علامت يڠ دڤرچاياءي کڤد علامت يڠ دڤرلوکن سهاج.

فاءيل ترسبوت مستي مڠاندوڠي هاڽ `trustedProxies`, دڠن سکورڠ-کورڠڽ ساتو اينتري. تتوسونن يڠ کوسوڠ مروڤاکن رالت. فاءيل يڠ تيدق صح اکن مڠهالڠ RakNet ڤندڠر درڤد دمولاکن.

اونتوق کمبالي کڤد سامبوڠن UDP سچارا لڠسوڠ, هاڤوس فاءيل ترسبوت دان هيدوڤکن سمولا ڤندڠر. اتور سمولا تيڠکه لاکو ڤڠهانترن هولو سرتا ڤراتورن تمبوق اڤي اونتوق لالوان بارو ڤد ماس يڠ سام.

جک سامبوڠن ݢاݢل ستله مڠکتيفکن چيري اين, ڤريقسا علامت سومبر سبنر ڤروکسي د بهاݢين بلاکڠ, جولت يڠ دتتڤکن سباݢاي بوليه دڤرچاياءي, دان سام اد ڤروکسي ترسبوت مڠلوارکن ڤڠڤالا ڤروتوکول UDP PROXY ۏرسي 2.

اونتوق ڤماسڠن proxy Minecraft دان کونفيݢوراسي ڤلادن بلاکڠ, ايکوتي [Velocity دان BungeeCord](#rk-velocity-and-bungeecord).

<a name="rk-simple-voice-chat"></a>

## Simple Voice Chat

ڤد Fabric, Forge, NeoForge, Spigot دان Paper, Raknetify2 دان Simple Voice Chat بوليه مڠݢوناکن سوکيت UDP يڠ سام اونتوق منريما سامبوڠن ڤد ڤلاين.

ڤاسڠ Simple Voice Chat ڤد ڤلاين دان ڤد ستياڤ کليئن يڠ ايڠين مڠݢوناکن ڤرخدمتن ڤربوالن سوارا. ايکوتي ڤندوان [ڤڽدياءن ڤلاين](https://modrepo.de/minecraft/voicechat/wiki/server_setup) اونتوق کونفيݢوراسي يڠ لاءين.

ݢوناکن ديريکتوري `config` ڤريڠکت ترتيڠݢي ڤد ڤلاين اونتوق فاءيل Raknetify2, ترماسوق ڤد Spigot/Paper. فاءيل Simple Voice Chat سنديري ککل د لوکاسي خصوس ڤلتفوم د باوه.

<a name="rk-simple-voice-chat--share-the-gameplay-port"></a>

### سيلا برکوڠسي ڤورت ڤرماءينن ترسبوت.

1. سيلا چيڤتا فاءيل `config/raknetify2-voicechat.json` د دالم ديريکتوري ڤلاين دڠن کاندوڠن برايکوت:

   ```json
   {"enabled": true}
   ```

2. اتورکن `port=-1` دالم کونفيݢوراسي ڤلاين Simple Voice Chat. ڤد ڤلاين يڠ دأوبهسواي, اي ترلتق د `config/voicechat/voicechat-server.properties`. ڤد Spigot/Paper, اي ترلتق د `plugins/voicechat/voicechat-server.properties`.
3. بيارکن `bind_address` کوسوڠ جک ترداڤت ساتو ڤمبسر سوارا RakNet يڠ سسواي. جک ڤلاين ممڤوڽاءي ببراڤ ڤمبسر سوارا ڤد ڤورت UDP ترسبوت, تتڤکن کڤد علامت تمڤتن ڤمبسر سوارا يڠ ايڠين دکوڠسي.
4. مولاکن سمولا ڤلاين دان جالنکن `/voicechat test <PLAYERNAME>` اونتوق سأورڠ ڤماءين يڠ سدڠ برسامبوڠ.

جک ڤندڠر RakNet مڠݢوناکن ڤورت يڠ بربيذا درڤد Minecraft, تتڤکن نيلاي `port` کڤد ڤورت UDP تمڤتن ترسبوت سچارا ايکسڤليسيت, بوکنڽ مڠݢوناکن `-1`. سباݢاي چونتوه, ڤندڠر RakNet ڤد ڤورت UDP تمڤتن `25570` ممرلوکن `port=25570`.

تتڤکن `voice_host` اڤابيلا کليئن ممرلوکن علامت عوام اتاو ڤورت يڠ بربيذا. اونتوق ڤڠهالا يڠ مڠاليهکن UDP عوام `25580` ک UDP تمڤتن `25570`, ݢوناکن `port=25570` دان `voice_host=play.example.com:25580`. علامت عوام ترکاندوڠ دالم `voice_host`. تتڤن `bind_address` مميليه ڤندڠر تمڤتن.

Raknetify2 مڽدياکن سوکيت UDP يڠ دکوڠسي ملالوءي اڤي Simple Voice Chat. Simple Voice Chat مڠوروسکن ڤروسيس ڤڠصحن سوارا دان ڤڽوليتن. ڤماءين بوليه مڠݢوناکن ڤربوالن سوارا سام اد ملالوءي سامبوڠن ڤرماءينن TCP اتاو RakNet.

<a name="rk-simple-voice-chat--other-udp-services-and-proxies"></a>

### ڤرخدمتن دان ڤروکسي UDP يڠ لاءين

ڤستيکن Query دان Geyser مڠݢوناکن ڤورت UDP يڠ براسيڠن. اينتݢراسي سوکيت يڠ دکوڠسي هاڽ مڽوکوڠ Simple Voice Chat سهاج.

اينتݢراسي اين تيدق برکوڠسي سوکيت ڤروکسي سوارا ڤد Velocity اتاو BungeeCord. ايکوتي [ݢاريس ڤندوان ڤڽدياءن ڤروکسي Simple Voice Chat](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup) دان برايکن ڤورت UDP يڠ براسيڠن کڤد ڤروکسي سوارا ترسبوت. دڠن ڤلاݢين ڤروکسي سوارا راسمي, تتڤکن سبارڠ تتڤن `voice_host` عوام دالم کونفيݢوراسي ڤروکسي سوارا. ڤلاݢين ترسبوت مڠابايکن تتڤن `voice_host` ڤد ڤلاين بلاکڠ.

باݢي تروووڠ UDP بياسا, تتڤکن `voice_host` کڤد نام هوس عوام دان ڤورت UDP يڠ مماجوکن ترافيک ک ڤلاين اين.

<a name="rk-simple-voice-chat--disable-sharing-or-resolve-a-socket-conflict"></a>

### هنتيکن ڤرکوڠسين اتاو سلسايکن کونفليک سوکيت.

جک لوݢ ترسبوت منونجوقکن `No RakNet listener matches the voice bind address and port`, ڤستيکن بهاوا RakNet تله دمولاکن دڠن برجاي, دان بهاوا ڤورت سوارا سرتا علامت ڤڠيکتن ترسبوت سڤادن دڠن علامت ڤندڠر د لوکاسي ترسبوت.

جک اي ملاڤورکن `Multiple RakNet listeners match the voice bind address`, ڤيليه علامت تمڤتن يڠ سسواي دالم `bind_address` دان چوبا سمولا.

هاڽ ساتو ڤلاݢين Simple Voice Chat يڠ بوليه مڽدياکن UDP سوکيتڽ. جک ڤرنتي مولا براوڤراسي ملاڤورکن بهاوا ترداڤت ڤلاݢين لاءين يڠ سوده مڽدياکن سوکيت, ڤيليه اينتݢراسي سوکيت يڠ ايڠين دݢوناکن.

اونتوق مماتيکن اينتݢراسي Raknetify2, اتور `{"enabled": false}` دالم کونفيݢوراسي سواراڽ اتاو هاڤوس فاءيل ترسبوت. برايکن Simple Voice Chat ڤورت UDP يڠ براسيڠن, کمس کيني تمبوق اڤي اتاو ڤراتورن ڤڠهانترن, دان هيدوڤکن سمولا ڤلاين.

<a name="rk-troubleshooting"></a>

## ڤڽلساين مسئله

<a name="rk-troubleshooting--tcp-works-but-raknet-times-out"></a>

### TCP برفوڠسي تتاڤي سامبوڠن RakNet تمت ماس

ڤريقسا سمواڽ مڠيکوت اوروتن:

1. کليئن ممڤوڽاءي مود Raknetify2 يڠ بتول اونتوق ۏرسي ڤموات دان Minecraftڽ.
2. سرۏر اتاو proxy يڠ منريما سامبوڠن ترسبوت تله مماسڠ Raknetify2 دان دجالنکن تنڤا سبارڠ رالت ڤد ڤرنتي ڤندڠر.
3. علامتڽ برمولا دڠن `raknet;` دان مڠݢوناکن ڤورت UDP عوام.
4. ڤڽديا ڤڠهوسن, ڤڠهالا, دان تمبوق اڤي هوس سمواڽ ممبنرکن UDP ڤد ڤورت ترسبوت.
5. علامت IPv4 دان IPv6 اونتوق نام هوس ترسبوت ممباوا ک هوس يڠ دمقصودکن, دان ممڤوڽاءي ڤراتورن تمبوق اڤي يڠ برفوڠسي.

سامبوڠن TCP يڠ برجاي هاڽ مڠصحکن لالوان TCP. ايکوتي [تتڤن تيمبوق اڤي دان ڤڠهالا](#rk-firewall-and-router-configuration) اونتوق مڽمق ڤماجوان UDP دان اکسيس IPv6. جک ڤروتوکول PROXY دأکتيفکن, کليئن مستي مڽامبوڠ ملالوءي ڤروکسي دڤرچاياءي يڠ دتتقکن.

<a name="rk-troubleshooting--address-already-in-use"></a>

### علامت ترسبوت سوده دݢوناکن.

ڤريقسا سام اد ترداڤت ڤروسيس لاءين يڠ مڠݢوناکن ڤورت UDP. ڤرخدمتن Geyser دان ڤرخدمتن UDP يڠ لاءين ممرلوکن ڤورت ترسنديري. Simple Voice Chat بوليه مڠݢوناکن [اينتݢراسي ڤورت برسام](#rk-simple-voice-chat).

اندا بوليه مميليه ڤلاين UDP تمڤتن يڠ لاءين مڠݢوناکن [ڤنتڤن ڤندڠر ڤلاين لڠسوڠ](#rk-installation--a-separate-udp-listener-port) اتاو [ڤنتڤن Velocity دان BungeeCord](#rk-velocity-and-bungeecord). سمق کڤرلوان ۏرسي اونتوق تتڤن Spigot/Paper. مڠوبه هاڽ ڤلاين عوام اکن مڽببکن کونفليک ڤد سوکيت تمڤتن.

<a name="rk-troubleshooting--joining-works-but-transfers-fail"></a>

### ڤندفترن برجاي, تتاڤي ڤميندهن تيدق برجاي.

سمبوڠکن سچارا لڠسوڠ ک ديستيناسي مڠݢوناکن علامت `raknet;`ڽا. جک اي ݢاݢل, بائيقي ترلبيه دهولو ڤمانچر ڤندڠر ديستيناسي اتاو لالوان رڠکاينڽ.

جک سامبوڠن لڠسوڠ برفوڠسي, ڤريقسا سام اد ديستيناسي ترسبوت منريما ڤميندهن داتا. سرۏر Minecraft يڠ مڠݢوناکن `server.properties` ڤرلو ممڤوڽاءي تتڤن `accepts-transfers=true`. سامبوڠن لڠسوڠ تيدق مڠوجي تتڤن اين.

کمودين بنديڠکن نام هوس دان ڤورت TCP دڠن فاءيل `config/raknetify2-transfers.json` د ڤلاين ڤڠيريم. ڤستيکن فاءيل ترسبوت تله دمواتکن سلڤس مولاکن سمولا دان بهاوا کليئن مڽوکوڠ ڤميندهن داتا سچارا اءوتوماتيک مڠݢوناکن RakNet. ليهت [ڤميندهن اءوتوماتيک](#rk-automatic-transfers).

<a name="rk-troubleshooting--encryption-or-protocol-errors"></a>

### رالت ڤڽوليتن اتاو ڤروتوکول

ڤريقسا ۏرسي Raknetify2 ڤد کدوا-دوا هوجوڠ سامبوڠن. ڤربهاروي کليئن دان ڤلاين اتاو ڤروکسي برسام-سام اڤابيلا ڤنربيتن مڠوبه ڤروتوکول يڠ دسوليتکن. سيمڤن تتڤن ڤڠصحن ڤلاين سماس مڽياست.

<a name="rk-troubleshooting--mod-specific-failures"></a>

### کݢاݢلن خصوس اونتوق مود ترتنتو

تنداکن تيندقن يڠ مڽببکن کݢاݢلن, سڤرتي ممبوک اينۏينتوري, منريما ڤاکيت سومبر, مڠوبه دنيا, اتاو مڠحاصيلکن اينتيتي. بنديڠکن تيندقن يڠ سام مڠݢوناکن TCP دان RakNet دڠن مڠݢوناکن ڤماسڠن اوجين يڠ براسيڠن اڤابيلا سسواي.

ببراڤ مواتن خاس برݢنتوڠ ڤد سوسونن ڤاکيت وانيلا. ڤارا ڤنچيڤتا مود بوليه مڠيشتيهارکن کترݢنتوڠن اين ملالوءي [انتارا موک سوسونن ڤاکيت](#rk-mod-integration).

<a name="rk-troubleshooting--report-a-bug"></a>

### لاڤورکن رالت

بوک لاڤورن د [ڤنججق ايسو Raknetify2](https://github.com/pjscruggs/raknetify2/issues) دان سرتاکن معلومت برايکوت:

- Minecraft, Java, ڤموات, دان ۏرسي Raknetify2 ڤد کدوا-دوا ڤيهق.
- ۏرسي ڤرايسين ڤلاين دان ڤروکسي, ترماسوق مان-مان ڤروکسي ڤڠهانترن UDP.
- مود-مود يڠ تله دڤاسڠ دان ۏرسي-ۏرسيڽ.
- لڠکه-لڠکه اونتوق منجاناکن مسئله دان اڤ يڠ دجڠک برلاکو.
- سام اد لڠکه-لڠکه يڠ سام برفوڠسي ملالوءي TCP.
- ڤتيقن لوݢ کليئن, ڤلاين, دان ڤروکسي يڠ برکاءيتن درڤد ڤرچوباءن يڠ سام.

بواڠ توکن اکسيس, کات لالوان دان معلومت سوليت يڠ لاءين سبلوم مموات ناءيق لوݢ. ککلکن ميسيج ڤڠچوالين دان سوريهن تيندنن يڠ دڤرلوکن اونتوق مڠنل ڤستي ڤونچا مسئله.

<a name="rk-mod-integration"></a>

## ڤڽڤادوان مود

Raknetify2 ممبوليهکن مود مڠيشتيهارکن ترافيک Minecraft يڠ ڤرلو ککل تراتور مڠݢوناکن مواتن خاس مريک. ݢوناکن اين اڤابيلا ڤڠندالين مواتن ممرلوکن اينتيتي, چڠک, اينۏينتوري, اتاو کأداءن لاءين يڠ دتتقکن اوليه ڤاکيت سبلومڽ.

<a name="rk-mod-integration--ordering-groups"></a>

### مڠاتور کومڤولن

| کومڤولن | لالو لينتس يڠ برکاءيتن |
| --- | --- |
| `ui` | مينو دان اينترکسي يڠ تيدق برݢنتوڠ ڤد دنيا |
| `entity` | کمونچولن, ڤڽيڠکيرن دان ڤرݢرقن اينتيتي |
| `world_interaction` | اينۏينتوري دان اينترکسي لاءين يڠ برݢنتوڠ ڤد کأداءن دنيا |
| `effects` | بوڽي دان ذره |
| `chunk` | ڤمباروان کاوسن تانه, بلوک, دان ڤنچهاياءن |

سموا کومڤولن مڠکلکن ڤڠهانترن يڠ بوليه دڤرچاياءي دان تراتور دالم سالورن مريک. ڤاکيت-ڤاکيت دالم کومڤولن يڠ بربيذا بوليه تيبا دالم اوروتن يڠ بربيذا. ڤيليه کومڤولن يڠ سسواي دڠن کبرݢنتوڠن مواتنڽ.

<a name="rk-mod-integration--optional-fabric-integration"></a>

### اينتݢراسي ڤيليهن Fabric

تمبهکن ڤڽديا د باوه اينتري `raknetify:packet_channels` دالم فاءيل `fabric.mod.json` مود اندا. ڤڽديا اين ملقساناکن فوڠسي `Consumer<BiConsumer<String, String>>` مڠݢوناکن جنيس-جنيس JDK. اي منريما معلومت بروڤا ايدينتيفيکاسي مواتن خاس دان کومڤولن ڤڠاتورن.

سرتاکن اينتري اين دالم ميتاداتا اندا يڠ سديا اد, دان ݢنتيکن نام کلس دڠن نام ڤنوه ڤڽديا اندا:

```json
{
  "entrypoints": {
    "raknetify:packet_channels": [
      "com.example.mod.OrderingProvider"
    ]
  }
}
```

ککلکن باقي کاندوڠن `fabric.mod.json` اندا, ترماسوق اينتري-اينتري يڠ سديا اد. اين مروڤاکن سبهاݢين درڤد فاءيل ميتاداتا.

سباݢاي چونتوه, ڤنمبهن ڤرݢرقن اينتيتي بوليه مندفترکن `example:entity_path` دڠن کومڤولن `entity`. دوکومنتاسي [PacketOrdering اڤي](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java) مڠاندوڠي ڤلقساناءن ڤڽديا ترسبوت.

Fabric تيدق ممڠݢيل تيتيق ماسوق اين اڤابيلا Raknetify2 تيدق اد. ڤڽديا هاروس مڠيشتيهارکن ايدينتيفيکاسي دان کومڤولن سماس ڤروسيس ڤميمولاءن, تنڤا برݢنتوڠ ڤد مود لاءين يڠ تله سلساي ڤروسيس ڤميمولاءنڽ سنديري.

<a name="rk-mod-integration--registration-behavior"></a>

### ڤريلاکو ڤندفترن

مود Forge دان NeoForge, سرتا ڤلباݢاي ڤلاݢين ڤلاين اتاو proxy, بوليه ممڠݢيل `PacketOrdering.register(identifier, group)` سماس ڤروسيس ڤميمولاءن اڤابيلا Raknetify2 ترسديا. کلسڽ اياله `com.ishland.raknetify.api.PacketOrdering`. دفترکن مود ترسبوت سبلوم منريما سامبوڠن ڤماءين, دان ايلقکن ڤمواتن کلس Raknetify2 جک کبرݢنتوڠن ترسبوت تيدق وجود.

ڤڠيشتيهارن ترسبوت برلاکو اونتوق سامبوڠن بارو. سامبوڠن يڠ سديا اد ڤولا ککل دڠن ڤراتورن يڠ دبريکن سماس ڤروسيس ڤنوبوهن. ڤڠولڠن ڤڠيشتيهارن يڠ سام دبنرکن. کومڤولن يڠ برچڠݢه اونتوق ايدينتيفيکاسي يڠ سام اکن دتولق.

ايدينتيفيکاسي مواتن مستي مڠݢوناکن نام رواڠ يڠ صح. نام رواڠ `minecraft` تله دخاصکن. حد اونتوق سموا تيتيق اخير اداله 128 ديکلاراسي, ترماسوق ڤراتورن بيناءن دان ڤندفترن دري مود لاءين. ايدينتيفيکاسي بوليه مڠاندوڠي سهيڠݢ 255 اکسارا ASCII مڠݢوناکن سينتکس ايدينتيفيکاسي نام رواڠ اڤي.

RakNet راکن منوکر ديکلاراسي سماس ڤروسيس ڤڽامبوڠن. سبواه ڤلاين اتاو ڤروکسي بوليه مڠݢوناکن ديکلاراسي راکن ترسبوت اڤابيلا تياد ڤراتورن تمڤتن اونتوق مواتن ترسبوت. ڤراتورن تمڤتن لبيه دأوتاماکن, دان ديکلاراسي راکن ترسبوت هاڽ ترحد کڤد سامبوڠن ترسبوت.

<a name="rk-udp-proxies"></a>

## Proxy UDP

سيلا روجوع [UDP ڤماجوان دان PROXY ڤروتوکول](#rk-udp-forwarding-and-proxy-protocol) اونتوق معلومت مڠناءي UDP ݢنتي دان علامت کليئن يڠ دهانتر.

اونتوق تتڤکن proxy Minecraft, سيلا ليهت [Velocity دان BungeeCord](#rk-velocity-and-bungeecord).

[English (US)](https://github.com/pjscruggs/raknetify2/wiki/Home)
