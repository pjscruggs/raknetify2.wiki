# Raknetify2 · Bahasa Melayu (Malaysia)

[Bahasa](https://github.com/pjscruggs/raknetify2/wiki/Languages)

- [Laman utama](#rk-home)
- [Pemasangan](#rk-installation)
- [Velocity dan BungeeCord](#rk-velocity-and-bungeecord)
- [Konfigurasi Firewall dan Router](#rk-firewall-and-router-configuration)
- [Keserasian](#rk-compatibility)
- [Mod Teratur](#rk-ordered-mode)
- [Pindahan automatik](#rk-automatic-transfers)
- [Pemindahan UDP dan protokol PROXY](#rk-udp-forwarding-and-proxy-protocol)
- [Simple Voice Chat](#rk-simple-voice-chat)
- [Penyelesaian Masalah](#rk-troubleshooting)
- [Penyepaduan mod](#rk-mod-integration)
- [Proxy UDP](#rk-udp-proxies)

## Multipemain

Sambungan rangkaian melalui RakNet untuk pelanggan dan pelayan Minecraft.

[Muat Turun · GitHub](https://github.com/pjscruggs/raknetify2/releases)

| Minecraft | Raknetify2 | Pelanggan / Pelayan |
| --- | --- | --- |
| Fabric | `mods/raknetify2-fabric-*.jar` | Pelanggan / Pelayan |
| Forge | `mods/raknetify2-forge-*.jar` | Pelanggan / Pelayan |
| NeoForge | `mods/raknetify2-neoforge-*.jar` | Pelanggan / Pelayan |
| Spigot / Paper | `plugins/raknetify2-spigot-*.jar` | Pelayan |
| Velocity | `plugins/raknetify2-velocity-*.jar` | Velocity |
| BungeeCord | `plugins/raknetify2-bungee-*.jar` | BungeeCord |

### Tambah Pelayan

1. **Multipemain**
2. **Tambah Pelayan**
3. **Alamat Pelayan**

   | | Alamat Pelayan |
   | --- | --- |
   | RakNet · UDP | `raknet;play.example.com:25565` |
   | TCP | `play.example.com:25565` |

4. **Selesai**
5. **Sertai Pelayan**

### F3 · Raknetify2

| | F3 |
| --- | --- |
| RakNet · UDP | Aktif · MTU 1400 |
| TCP | Tidak aktif |

### Velocity / BungeeCord

1. Pelanggan · Raknetify2 → UDP → Velocity / BungeeCord · Raknetify2
2. Velocity / BungeeCord → TCP → Pelayan

| | Nombor Port · UDP | Java |
| --- | --- | --- |
| Fabric / Forge / NeoForge | 1–65534 | `-Draknetify.fabric.portOverride=25570` |
| Spigot / Paper ≥ 0.1.0-beta.1.431 | 1–65535 | `-Draknetify.spigot.portOverride=25570` |
| Velocity | 1–65534 | `-Draknetify.velocity.portOverride=25570` |
| BungeeCord | 1–65534 | `-Draknetify.bungee.portOverride=25570` |

### Tamat masa

| Alamat Pelayan | UDP |
| --- | --- |
| `raknet;play.example.com:25580` | `play.example.com:25580` → NAT → `192.0.2.10:25570` |
| Pelayan · `192.0.2.10` | `25570/udp` |

### `config/raknetify2-compatibility.json`

Pelayan / Velocity / BungeeCord

| | JSON |
| --- | --- |
| ① ② ③ | `{"mode":"ordered"}` |
| ① ∥ ② ∥ ③ | `{"mode":"multichannel"}` |

### Simple Voice Chat

| Pelayan | Raknetify2 · UDP 25565 | Simple Voice Chat |
| --- | --- | --- |
| Fabric / Forge / NeoForge | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `config/voicechat/voicechat-server.properties` · `port=-1` |
| Spigot / Paper | `config/raknetify2-voicechat.json` · `{"enabled":true}` | `plugins/voicechat/voicechat-server.properties` · `port=-1` |

[Simple Voice Chat · Velocity / BungeeCord](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup)

### PROXY protocol v2 · UDP

| Alamat Pelayan | `trustedProxies` | RakNet |
| --- | --- | --- |
| `192.0.2.10` · PROXY v2 / UDP | `["192.0.2.10"]` | ✓ |
| `192.0.2.11` · PROXY v2 / UDP | `["192.0.2.10"]` | ✗ |
| Pelanggan → RakNet / UDP | `["192.0.2.10"]` | ✗ |

`config/raknetify2-proxy-protocol.json`

```json
{"trustedProxies":["192.0.2.10"]}
```

### Minecraft ≥ 1.20.5 · `/transfer`

1. Pelayan A · Fabric / Forge / NeoForge · `config/raknetify2-transfers.json`

   ```json
   {"destinations":[{"host":"play.example.com","tcpPort":25565,"udpPort":25570}]}
   ```

2. Pelayan B · `play.example.com` · `server.properties` → `accepts-transfers=true`
3. Pelayan A · `/transfer play.example.com 25565 Alex` → Pelanggan (Alex) → RakNet · `play.example.com:25570`

### `PacketOrdering`

| | Minecraft |
| --- | --- |
| `ui` | Tetapan |
| `entity` | Kerangka |
| `world_interaction` | Inventori |
| `effects` | Partikel |
| `chunk` | Blok |

[PacketOrdering.java](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java)

### Versi tidak serasi!

- Fabric · [`compatibility.json`](https://github.com/pjscruggs/raknetify2/releases) · `gameVersions` / `runtimes` / `depends`
- Forge / NeoForge / Spigot / Paper · [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases)

[Laporkan Pepijat](https://github.com/pjscruggs/raknetify2/issues)

<a name="rk-home"></a>

## Laman utama

<a name="rk-home--raknetify2"></a>

### Raknetify2

Raknetify2 menggunakan RakNet melalui UDP untuk permainan multiplayer Minecraft. Ia memisahkan trafik kepada saluran-saluran tertentu supaya kehilangan paket pada satu saluran tidak akan mengganggu trafik yang tidak berkaitan. Ini membolehkan interaksi berjalan dengan lancar semasa sambungan sedang pulih atau memindahkan chunk.

Raknetify2 merupakan versi yang diuruskan secara bebas daripada [Raknetify](https://github.com/RelativityMC/raknetify), yang asalnya dibangunkan oleh ishland. Versi ini menambah sokongan untuk versi Minecraft yang lebih baru serta mengekalkan integrasi platform dan ujian keserasian.

<a name="rk-home--get-started"></a>

### Mula sahaja.

1. [Periksa keserasian Minecraft dan mod](#rk-compatibility).
2. [Pilih fail yang sesuai, muat turun dan pasang](#rk-installation).
3. Sambungkan dengan alamat seperti `raknet;play.example.com`.

<a name="rk-home--server-guides"></a>

### Panduan Server

- [Velocity dan BungeeCord](#rk-velocity-and-bungeecord)
- [Konfigurasi Firewall dan Router](#rk-firewall-and-router-configuration)
- [Pindahan automatik](#rk-automatic-transfers)
- [Pemindahan UDP dan Protokol PROXY](#rk-udp-forwarding-and-proxy-protocol)
- [Menggunakan port UDP bersama Simple Voice Chat](#rk-simple-voice-chat)
- [Penyelesaian masalah dan laporan pepijat](#rk-troubleshooting)

Para pencipta mod boleh menggunakan [interface pengaturan paket](#rk-mod-integration) untuk mengisytiharkan ketergantungan antara payload khas dan trafik Minecraft.

<a name="rk-home--project-links"></a>

### Lanjutan dari manual rangkaian Minecraft:

- [Unduhan](https://github.com/pjscruggs/raknetify2/releases)
- [Kod sumber](https://github.com/pjscruggs/raknetify2)
- [Jalur pantauan isu](https://github.com/pjscruggs/raknetify2/issues)
- [Bina dan pemeriksaan keserasian](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml)

Raknetify2 menggunakan [lesen MIT](https://github.com/pjscruggs/raknetify2/blob/main/LICENSE) dan mengekalkan notis hak cipta asal. Pelaksanaan rangkaiannya dibina berdasarkan Raknetify dan [netty-raknet](https://github.com/RelativityMC/netty-raknet).

<a name="rk-installation"></a>

## Pemasangan

Unduh versi baru dari [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases). Semak versi Minecraft dan keperluan loader untuk versi tersebut sebelum memasangnya.

| Di mana anda sedang memasangnya | Fail | Folder |
| --- | --- | --- |
| Klien atau pelayan Fabric | `raknetify2-fabric-*.jar` | `mods` |
| Klien atau pelayan Forge | `raknetify2-forge-*.jar` | `mods` |
| Klien atau pelayan NeoForge | `raknetify2-neoforge-*.jar` | `mods` |
| Pelayan Spigot atau Paper | `raknetify2-spigot-*.jar` | `plugins` |
| Velocity proxy | `raknetify2-velocity-*.jar` | `plugins` |
| BungeeCord proxy | `raknetify2-bungee-*.jar` | `plugins` |

Tutup klien atau hentikan pelayan sebelum menggantikan fail JARnya. Hapus fail Raknetify asal dan fail Raknetify2 yang lebih lama daripada instalasi yang sama sebelum menambah fail baru.

Folder klien terletak dalam salinan Minecraft atau pek mod yang anda jalankan. Gunakan folder pemasangan pelayan atau proksi untuk fail pelayan atau proksi tersebut. Jika pemuat mod belum menyediakan folder yang diperlukan, cipta folder itu.

<a name="rk-installation--direct-server-connections"></a>

### Sambungan terus ke pelayan

1. Install mod klien untuk loader anda.
2. Install mod pelayan yang sesuai, atau plugin Spigot/Paper pada pelayan yang serasi.
3. Ikuti [Konfigurasi Firewall dan router](#rk-firewall-and-router-configuration) untuk membenarkan sambungan UDP ke pelayan.
4. Tetapkan semula klien dan pelayan.
5. Tambahkan alamat pelayan seperti `raknet;play.example.com` atau `raknet;play.example.com:25565`.

Alamat yang tidak mempunyai awalan `raknet;` menggunakan TCP.

Memasang mod pada klien sahaja tidak menambah sokongan RakNet pada pelayan jauh. Pengendali pelayan mesti menyediakan titik akhir RakNet. Pemain yang menyertai pelayan orang lain biasanya tidak perlu menetapkan pemajuan port masuk pada penghala mereka.

<a name="rk-installation--velocity-and-bungeecord"></a>

### Velocity dan BungeeCord

Install plugin proxy yang sesuai serta mod klien. Ikuti [Velocity dan BungeeCord](#rk-velocity-and-bungeecord) untuk tetapan pendengar, penghantaran backend, sekatan akses, dan alamat yang perlu digunakan oleh pemain.

<a name="rk-installation--a-separate-udp-listener-port"></a>

### Port pendengar UDP yang berasingan

Untuk pelayan Minecraft secara langsung, atur argumen Java yang sesuai di bawah ini. Pengendali proksi harus menggunakan tetapan pendengar [Velocity dan BungeeCord](#rk-velocity-and-bungeecord).

| Platform | Argumen Java | Port yang diterima |
| --- | --- | --- |
| Server Fabric, Forge, atau NeoForge | `-Draknetify.fabric.portOverride=25570` | `1` hingga `65534` |
| Pelayan Spigot atau Paper | `-Draknetify.spigot.portOverride=25570` | `1` hingga `65535` |

Forge dan NeoForge menggunakan kod pendengar yang dikongsi, jadi nama sifat mereka juga mengandungi `fabric`. Gantikan `25570` dengan port UDP yang diinginkan.

Spigot / Paper ≥ [0.1.0-beta.1.431](https://github.com/pjscruggs/raknetify2/releases/tag/v0.1.0-beta.1.431)

Tambahkan argumen sebelum `-jar` dalam arahan Java, atau dalam medan argumen JVM host anda. Kembali semula pelayan dan benarkan UDP pada port pendengar yang dipilih. Jika port awam juga adalah `25570`, sambungkan dengan `raknet;play.example.com:25570`. Jika penghala menterjemahkan port tersebut, gunakan port awamnya dalam alamat klien. Port TCP kekal pada nilai semasa.

Pada Spigot/Paper, pendengar UDP mengekalkan alamat bind tempatan pendengar TCP Minecraft. Port UDP yang tidak sah atau terisi akan menghalang RakNet daripada dimulakan. Semak log permulaan untuk mencari alamat dan port UDP yang terikat. Hapuskan argumen tersebut dan cuba semula untuk kembali ke nombor port pendengar TCP.

Sebuah router atau proksi UDP juga boleh menggunakan port UDP awam yang berbeza dan menghantarnya ke pendengar yang sedia ada tanpa mengubah argumen Java pelayan.

<a name="rk-installation--development-builds"></a>

### Kumpulan pembangunan (Development builds)

Buka sesi `main` yang berjaya dalam [GitHub Actions](https://github.com/pjscruggs/raknetify2/actions/workflows/build.yml) dan download arkib `Artifacts`nya. GitHub memerlukan akaun untuk memuat turun arkib workflow. Gunakan jadual instalasi di atas untuk memilih fail JAR daripada arkib tersebut.

<a name="rk-velocity-and-bungeecord"></a>

## Velocity dan BungeeCord

Velocity dan BungeeCord berada di antara pemain dan pelayan Minecraft. Install Raknetify2 pada proksi dan pada setiap klien yang akan berhubung melalui RakNet.

```text
Raknetify2 client --UDP--> Velocity atau BungeeCord --TCP--> backend server
```

Server belakang tidak memerlukan Raknetify2 untuk laluan sambungan ini. Mereka masih memerlukan mod, plugin, dan sokongan penghantaran yang diperlukan oleh rangkaian anda. Raknetify2 tidak menterjemahkan versi Minecraft atau mengubah pengesahan akaun proksi.

<a name="rk-velocity-and-bungeecord--install-the-proxy-plugin"></a>

### Pasang pemalam proksi

1. Pastikan sambungan TCP biasa melalui proksi anda berfungsi dengan baik, termasuk proses pengesahan dan peralihan antara pelayan belakang.
2. Hentikan proxy tersebut dan download plugin yang sesuai dari [GitHub Releases](https://github.com/pjscruggs/raknetify2/releases).
3. Letakkan `raknetify2-velocity-*-all.jar` atau `raknetify2-bungee-*-all.jar` dalam folder `plugins` pada proxy. Hapuskan sebarang plugin Raknetify atau Raknetify2 yang lebih lama daripada folder tersebut.
4. Install mod Raknetify2 yang sesuai menggunakan [panduan instalasi](#rk-installation).
5. Semak tetapan pendengar di bawah, semulakan proxy, dan periksa lognya untuk mencari ralat pendengar RakNet.
6. Benarkan trafik UDP awam ke proksi, dan kawal port permainan backend seperti yang diterangkan dalam [Konfigurasi Firewall dan Router](#rk-firewall-and-router-configuration--velocity-or-bungeecord).

Gunakan versi Raknetify2 yang serasi pada klien dan proksi. Semak [Keserasian](#rk-compatibility) sebelum mencampurkan versi yang berbeza.

<a name="rk-velocity-and-bungeecord--velocity"></a>

### Velocity

Seting `bind` dalam `velocity.toml` memilih alamat pendengaran Minecraft dan port TCP menggunakan teknik Velocity. Raknetify2 biasanya menggunakan nombor port yang sama untuk UDP. Entri `[servers]` mengenal pasti pelayan belakang. Entri tersebut harus diarahkan ke alamat TCP pelayan belakang. Sila rujuk [rujukan konfigurasi Velocity](https://docs.papermc.io/velocity/configuration/).

Untuk menggunakan port UDP yang berasingan, tambahkan argumen JVM ini sebelum `-jar` dalam arahan permulaan Velocity:

```text
-Draknetify.velocity.portOverride=25570
```

Gantikan `25570` dengan port yang telah anda pilih. Ini akan mengubah port UDP RakNet, sambil mengekalkan port TCP dan alamat backend Velocity. Semak semula Velocity setelah mengubah argumen tersebut.

Konfigurasikan penghantaran pemain pada kedua-dua Velocity dan backend-belakangnya. Gunakan penghantaran moden apabila perisian backend menyokongnya, dan jaga agar penghantaran tersebut dirahsiakan. Ikuti arahan khusus backend dalam [garis panduan penghantaran maklumat pemain](https://docs.papermc.io/velocity/player-information-forwarding/) Velocity. Pertahankan sekatan firewall backend bersama-sama dengan penghantaran tersebut.

<a name="rk-velocity-and-bungeecord--bungeecord"></a>

### BungeeCord

Dalam `config.yml` BungeeCord, nilai `host` di bawah setiap entri `listeners` menentukan alamat pendengar Minecraft dan port TCP. Raknetify2 biasanya menambah UDP pada nombor port tersebut. Entri `servers` pula menyimpan alamat TCP backend. Tetapan ini diterangkan dalam [ panduan konfigurasi BungeeCord](https://www.spigotmc.org/wiki/bungeecord-configuration-guide/).

Untuk port UDP yang berasingan, tambahkan argumen JVM ini sebelum `-jar` dalam arahan permulaan BungeeCord:

```text
-Draknetify.bungee.portOverride=25570
```

Proses override ini merangkumi keseluruhan proses proksi. Untuk konfigurasi yang menggunakan beberapa pendengar Minecraft, semak titik akhir RakNet sebenar dalam log permulaan sebelum menambah peraturan firewall. Kembali menjalankan BungeeCord setelah mengubah argumen.

Lindungi pengesahan akaun di proksi. Untuk backend Spigot, [panduan penghantaran IP BungeeCord](https://www.spigotmc.org/wiki/bungeecord-ip-forwarding/) menggabungkan `ip_forward: true` pada proksi dengan `settings.bungeecord: true` pada backend. Penghantaran sahaja tidak dapat menghalang seseorang daripada menyambung terus ke backend. Larang akses backend menggunakan [arah firewall](#rk-firewall-and-router-configuration--velocity-or-bungeecord).

<a name="rk-velocity-and-bungeecord--choose-the-address-players-use"></a>

### Pilih alamat yang digunakan oleh pemain.

Kedua-dua penggantian proksi menerima port dari `1` hingga `65534`. Nilai yang tidak sah akan diabaikan, jadi semak port UDP yang terikat dalam log permulaan. Hapuskan argumen dan cuba semula untuk kembali ke nombor port pendengar Minecraft.

Pemain menyambung ke nama host awam dan port UDP proksi, contohnya `raknet;play.example.com:25570`. Apabila sebuah router menterjemahkan port, gunakan port UDP awamnya dalam alamat klien. Alamat yang tidak mempunyai awalan `raknet;` akan terus menggunakan pendengar TCP proksi.

Gunakan port UDP yang berasingan untuk Query, Geyser dan perkhidmatan UDP yang lain. Menukar port TCP tidak menyelesaikan konflik soket UDP.

<a name="rk-velocity-and-bungeecord--voice-chat-and-additional-udp-forwarding"></a>

### Chat Suara dan penghantaran semula UDP tambahan

Pada Velocity dan BungeeCord, Simple Voice Chat menggunakan pemalam proksi dan port UDP tersendiri. Ikuti [panduan proksi Simple Voice Chat](#rk-simple-voice-chat--other-udp-services-and-proxies) untuk menetapkannya.

Jika terdapat relay UDP berasingan yang berada di hadapan proxy Minecraft anda dan menghantar header protokol PROXY versi 2, konfigurasikan Raknetify2 menggunakan [UDP forwarding dan protokol PROXY](#rk-udp-forwarding-and-proxy-protocol). Pemasangan Velocity atau BungeeCord secara sendirian tidak memerlukan konfigurasi tersebut.

<a name="rk-velocity-and-bungeecord--check-the-connection"></a>

### Periksa sambungan.

Uji dari luar rangkaian tempatan anda menggunakan klien Raknetify2. Sertai melalui proksi, tukar antara pelayan belakang yang digunakan, dan pastikan identiti pemain serta kebenaran aksesnya tetap betul.

- Jika TCP melalui proksi berfungsi tetapi RakNet gagal, periksa pendengar UDP proksi, port awam, laluan IPv4 dan IPv6, serta peraturan firewall.
- Jika kedua-dua jenis sambungan gagal apabila proksi cuba menyambung ke pelayan belakang, semak alamat TCP pelayan itu, peraturan akses dan tetapan pemajuan maklumat pemain.
- Jika proksi melaporkan bahawa port UDP sedang digunakan, periksa sama ada terdapat proses Query, Geyser, proksi suara, atau proses lain yang terhubung ke port tersebut.

Untuk laporan, sertakan log proxy dan backend daripada percubaan sambungan yang sama. Sila rujuk [Troubleshooting](#rk-troubleshooting--report-a-bug) untuk maklumat versi yang perlu disertakan.

<a name="rk-firewall-and-router-configuration"></a>

## Konfigurasi Firewall dan Router

Panduan ini ditujukan untuk pengendali pelayan. Raknetify2 memerlukan laluan UDP yang berfungsi ke pelayan atau proksi yang menerima sambungan RakNet. Pembinaan lalai menggunakan nombor port yang sama seperti pendengar TCP Minecraft.

Bagi pemain yang berada dalam rangkaian tempatan yang sama, gunakan alamat tempatan server dan izinkan UDP melalui firewall hostnya. Perlu menggunakan fungsi forwarding port router apabila trafik internet perlu melintasi NAT IPv4 router anda.

<a name="rk-firewall-and-router-configuration--choose-the-destination-and-port"></a>

### Pilih destinasi dan port.

<a name="rk-firewall-and-router-configuration--direct-server"></a>

#### Sambungan terus ke pelayan

Hantar laluan UDP awam ke mesin yang menjalankan pelayan Minecraft menggunakan Raknetify2. Port destinasi ialah pendengar UDP RakNet bagi pelayan tersebut. Benarkan port tersebut dalam firewall host mesin pelayan. Pertahankan laluan TCP sedia ada untuk sambungan Minecraft biasa.

Sebagai contoh, jika Raknetify2 mendengar pada UDP `25570`, hantar port UDP awam ke alamat tempatan pelayan pada port `25570`. Port TCP pelayan boleh kekal pada `25565`. Sila rujuk [penetapan pendengar pelayan langsung](#rk-installation--a-separate-udp-listener-port) untuk memilih port UDP yang berbeza.

<a name="rk-firewall-and-router-configuration--velocity-or-bungeecord"></a>

#### Velocity atau BungeeCord

Hantar trafik UDP awam ke mesin yang menjalankan Velocity atau BungeeCord menggunakan plugin Raknetify2. Gunakan pendengar UDP RakNet pada proksi tersebut sebagai destinasi penghantaran. Pertahankan laluan TCP awam yang sedia ada pada proksi untuk sambungan Minecraft biasa.

Proxies ini menyambung ke pelayan Minecraft backend melalui TCP. Menambahkan Raknetify2 ke dalam proksies tidak memerlukan pembukaan port UDP untuk permainan bagi pemain.

| Koneksi | Akses yang dibenarkan |
| --- | --- |
| Pemain yang menggunakan proksi | UDP awam ke pendengar RakNet, ditambah dengan pendengar TCP awam yang sedia ada. |
| Proxies ke pelayan belakang (backend servers) | Port TCP pelayan Minecraft di belakang proksi. Hanya pelayan proksi yang ditetapkan boleh mengakses port ini. |
| Pemain terus ke port permainan backend. | Teruskan dilarang, termasuk melalui IPv6. |

Apabila proksi dan backend berjalan secara langsung pada mesin khusus yang dikawal oleh anda, pendengar backend boleh menggunakan alamat loopback dengan proksi yang dikonfigurasi untuk mencapai mereka di sana. Di antara mesin-mesin tersebut, kawal akses TCP backend ke host proksi menggunakan firewall atau rangkaian peribadi yang terisolasi. Kontainer dan host yang diuruskan perlu mempunyai sekatan yang sama untuk susunan rangkaian mereka. Sila rujuk [Panduan Keselamatan Backend Velocity](https://docs.papermc.io/velocity/security/) dan [Panduan Firewall BungeeCord](https://www.spigotmc.org/wiki/firewall-guide/).

Pemindahan pemain dan sekatan firewall berfungsi bersama-sama. Akses backend secara langsung dapat mengelakkan pemeriksaan log-in oleh proksi. Untuk pemasangan plugin, tetapan pemindahan, dan penggantian port UDP, ikuti [Velocity dan BungeeCord](#rk-velocity-and-bungeecord).

<a name="rk-firewall-and-router-configuration--public-and-local-port-numbers"></a>

#### Nombor port awam dan tempatan

Port awam dan port pendengar boleh berbeza apabila penghala menterjemahkan antara keduanya.

| Menetapkan | Port yang perlu digunakan |
| --- | --- |
| Alamat pelayan klien | Port UDP awam |
| Peraturan penghantaran router pada port luaran | Port UDP awam |
| Peraturan penghantaran router yang berkaitan dengan port dalaman | Port UDP pendengar RakNet |
| Port tempatan firewall tuan rumah | Port UDP pendengar RakNet |

<a name="rk-firewall-and-router-configuration--ipv4-port-forwarding"></a>

### Pemajuan port IPv4

Untuk penyediaan perkhidmatan di belakang router IPv4:

1. Cari alamat IPv4 setempat bagi mesin yang menerima sambungan RakNet. Gunakan tempahan alamat DHCP atau alamat statik yang sesuai supaya peraturan pemajuan terus menghala ke mesin itu.
2. Tambahkan peraturan alihkan UDP untuk port awam yang akan digunakan oleh pemain.
3. Tetapkan destinasi peraturan tersebut ke alamat tempatan mesin tersebut dan port UDP pendengar RakNet.
4. Izinkan UDP masuk ke port pendengar pada firewall host.

Sebagai contoh, pelayan yang mendengar pada port UDP `25565` boleh menggunakan peraturan dengan port awam `25565`, alamat destinasi `192.168.1.100`, dan port destinasi `25565`. Gantikan alamat contoh dengan alamat tempatan sebenar pelayan anda.

Pertahankan peraturan TCP untuk sambungan biasa dalam Minecraft. Peraturan alihkan TCP sahaja tidak dapat membawa UDP.

<a name="rk-firewall-and-router-configuration--when-forwarding-still-fails"></a>

#### Jika pemajuan port masih gagal

Periksa sama ada terdapat router lain atau ISP anda yang melakukan NAT sebelum trafik sampai ke router anda. Dengan adanya dua router, fungsi penghantaran mesti meliputi kedua-duanya. Jika ISP anda menggunakan NAT tahap tinggi, tanyakan sama ada ia dapat menyediakan alamat IPv4 awam atau menggunakan perkhidmatan hosting atau terowong yang menyokong UDP inbound. Peraturan penghantaran router anda tidak boleh mengkonfigurasi NAT ISP. Sila rujuk [Panduan penghantaran port TP-Link](https://www.tp-link.com/us/support/faq/1379/) untuk maklumat mengenai keperluan alamat WAN awam.

<a name="rk-firewall-and-router-configuration--ipv6-firewall-rules"></a>

### Peraturan firewall IPv6

Izinkan port UDP yang dipilih melalui firewall IPv6 router dan firewall host. Sasarkan alamat IPv6 mesin yang menerima sambungan RakNet.

Periksa sama ada alamat IPv6 nama host tersebut menunjukkan ke mesin tersebut. Jika alamat IPv6nya berubah, perbetulkan rekod DNS dan sebarang peraturan firewall yang berkaitan dengan alamat tersebut.

Nama host yang mempublikasikan kedua-dua alamat IPv4 dan IPv6 perlu mempunyai laluan yang berfungsi untuk setiap alamat yang diterbitkan. Periksa kedua-dua set peraturan apabila seorang pemain dapat menyambung, manakala pemain lain tidak dapat.

Jika penghantaran IPv4 mengubah nombor port, pastikan port yang dimasukkan oleh pemain juga dapat diterima oleh pendengar IPv6. Terjemahan port IPv4 tidak mengkonfigurasi laluan IPv6.

<a name="rk-firewall-and-router-configuration--hosting-providers-and-tunnels"></a>

### Penyedia hosting dan terowong

Penyedia atau terowong mesti menyokong UDP pada titik akhir awam yang anda berikan kepada pemain. Semak pengagihan port dan peraturan firewall rangkaiannya, serta firewall perkhidmatan tersebut.

Jika sebuah proksi UDP tambahan memproses alamat klien menggunakan protokol PROXY v2, ikuti [Pemprosesan UDP dan Protokol PROXY](#rk-udp-forwarding-and-proxy-protocol) dan bataskan akses kepada pendengar UDP kepada proksi yang dipercayai.

<a name="rk-firewall-and-router-configuration--check-the-connection"></a>

### Periksa sambungan.

Sambung dari luar rangkaian tempatan pelayan, menggunakan klien Raknetify2 yang telah dikemas kini, dengan alamat seperti `raknet;play.example.com:25565`. Gunakan port UDP awam dalam alamat ini.

Gunakan sambungan RakNet sebenar untuk mengesahkan laluan. Pencarian UDP yang tidak mendapat sebarang respons boleh melaporkan hasil yang tidak pasti, kerana perkhidmatan yang berfungsi mungkin akan menolak probe yang tidak dikenali. [Dokumentasi pencarian UDP Nmap](https://nmap.org/book/scan-methods-udp-scan.html) menjelaskan tingkah laku ini.

Koneksi TCP yang berjaya hanya mengesahkan laluan TCP tersebut. Jika RakNet gagal, periksa pemancar, destinasi penghantaran, port UDP, dan peraturan firewall menggunakan [garis panduan penyelesaian masalah](#rk-troubleshooting).

<a name="rk-compatibility"></a>

## Keserasian

Semak keserasian bagi keluaran yang anda muat turun. Cabang pembangunan mungkin sudah menyokong versi yang belum disertakan dalam keluaran rasmi.

<a name="rk-compatibility--minecraft-and-java-versions"></a>

### Versi Minecraft dan Java

Untuk Fabric, download `compatibility.json` daripada versi yang sama dengan JAR tersebut. Semak versi Minecraft anda dalam `gameVersions`, kemudian semak entri yang berkaitan di bawah `runtimes` untuk keperluan `depends`nya. Fail JSON ini merupakan dokumen rujukan dan tidak perlu diletakkan dalam folder `mods`.

Untuk Forge, NeoForge, dan Spigot/Paper, semak keperluan versi yang dinyatakan oleh artefak dan senarai pemuatannya. Sokongan pada satu pemuat tidak bermakna sokongan pada pemuat yang lain.

Keperluan Java yang dinyatakan oleh Raknetify2 merupakan keperluan minimum. Minecraft atau perisian pemuat mungkin memerlukan versi Java yang lebih baru. Pilih versi Java yang memenuhi ketiga-tiga keperluan tersebut.

<a name="rk-compatibility--client-and-server-versions"></a>

### Versi klien dan pelayan

Gunakan versi Raknetify2 yang sama pada klien dan pelayan, atau proksi yang menerima sambungannya jika memungkinkan. Semak nota rilis sebelum mencampurkan versi yang berbeza. Sambungan RakNet yang dienkripsi memerlukan sokongan untuk protokol enkripsi yang diautentikkan di kedua-dua hujung. Versi Raknetify dan Raknetify2 yang asal sebelum protokol tersebut diperkenalkan tidak dapat membuat sambungan enkripsi dengan rakan-rakan yang telah dikemas kini.

Raknetify2 membawa protokol permainan Minecraft yang sedia ada. Untuk menyambungkan versi Minecraft yang berbeza, perlu ada penyesuaian terjemahan protokol yang serasi.

<a name="rk-compatibility--other-mods"></a>

### Mod-mod lain

[Aliran kerja pembinaan](https://github.com/pjscruggs/raknetify2/blob/main/.github/workflows/build.yml) termasuk pemeriksaan keserasian yang melibatkan Polymer, Krypton, PacketFixer, dan Fast IP Ping. Pemeriksaan tersebut meliputi versi dan kombinasi yang dipilih oleh aliran kerja tersebut. Semak hasil pembinaan yang berkaitan dengan rilis tertentu semasa menyiasat kombinasi tertentu.

Untuk masalah yang berlaku dalam modpack yang lebih besar, ikuti [garis panduan penyelesaian masalah](#rk-troubleshooting). Sertakan versi mod yang lengkap dalam laporan anda.

<a name="rk-ordered-mode"></a>

## Mod Teratur

<a name="rk-ordered-mode--ordered-mode"></a>

### Mod Teratur

Biasanya, Raknetify2 membenarkan saluran paket bebas berterusan sambil satu saluran menunggu data yang hilang. Mod teratur meletakkan semua paket Minecraft pada satu saluran, jadi paket yang hilang akan menghalang semua paket lain dalam arah yang sama sehingga ia diteruskan semula. Ini memelihara susunan yang dijangka oleh beberapa perisian anti-cheat, tetapi mengorbankan keupayaan Raknetify2 untuk memastikan lalu lintas permainan yang tidak berkaitan berjalan semasa tempoh menunggu tersebut.

<a name="rk-ordered-mode--enabling-ordered-mode"></a>

### Membolehkan mod teratur

1. Muatkan versi Raknetify2 yang menyokong mod teratur pada pelayan atau proksi yang menerima sambungan RakNet, serta pada setiap klien RakNet.
2. Cipta `config/raknetify2-compatibility.json` dalam direktori kerja pelayan atau proksi tersebut. Cipta direktori `config` jika belum ada.
3. Tambahkan perkara berikut:

   ```json
   {"mode": "ordered"}
   ```

4. Semak semula pelayan atau proxy.

Klien mengikuti tetapan server secara automatik. Pemain tidak perlu membuat fail konfigurasi atau mengubah alamat server RakNet mereka.

Semua paket Minecraft menggunakan saluran yang boleh dipercayai dan teratur dalam setiap arah, termasuk penghadang paket dan peralihan dunia.

<a name="rk-ordered-mode--proxy-setups"></a>

### Pemasangan Proxies

Apabila pemain berhubung melalui Velocity atau BungeeCord, konfigurasikan mod tertib pada proksi tersebut, walaupun anti-cheat berjalan pada server backend.

Dasar ini tetap berkuat kuasa apabila pemain berpindah antara pelayan belakang. Dalam mod tertib, proksi memajukan permintaan keepalive daripada pelayan belakang kepada klien sebenar dan tidak menjawabnya sendiri.

<a name="rk-ordered-mode--checking-the-setting"></a>

### Memeriksa tetapan

Pada sambungan RakNet yang pertama, konsol melaporkan:

```text
Raknetify2 compatibility: ordered (updated clients required, genuine acknowledgements)
```

Pertukaran kompatibiliti yang berjaya juga akan merekodkan nilai `ordered compatibility negotiated`, diikuti dengan alamat pihak yang berkaitan.

Jangan lupakan untuk memastikan sistem pemeriksaan anti-cheat sentiasa aktif, dan sahkan tetapan khusus anda.

<a name="rk-ordered-mode--older-clients"></a>

### Klien yang lebih lama

Klien RakNet yang tidak menyokong mod teratur tidak dapat menyambung ke pelayan yang memerlukannya. Perbaiki Raknetify2 pada klien-klien tersebut, atau sambung menggunakan alamat dan port TCP biasa pelayan atau proxy tanpa awalan `raknet;`.

<a name="rk-ordered-mode--returning-to-multichannel-mode"></a>

### Kembali ke mod berbilang saluran

Tukar fail tersebut kepada:

```json
{"mode": "multichannel"}
```

Kemudian, semulakan pelayan atau proxy tersebut. Dengan menghapuskan fail tersebut, mod multichannel akan dipulihkan selepas semula pelayan.

<a name="rk-ordered-mode--configuration-problems"></a>

### Masalah konfigurasi

Fail tersebut mesti mengandungi satu tetapan yang bernama `mode`, dengan nilai `"ordered"` atau `"multichannel"`. Nilai-nilai tersebut sensitif terhadap huruf besar dan kecil.

Konfigurasi yang tidak sah atau sukar dibaca akan menolak sambungan RakNet. Perbetulkan fail tersebut dan mulakan semula prosesnya.

Jika konsol masih melaporkan `multichannel`, pastikan fail tersebut berada dalam direktori kerja pelayan atau proksi yang menerima sambungan RakNet, kemudian restart proses tersebut.

<a name="rk-automatic-transfers"></a>

## Pindahan automatik

Server Fabric, Forge, dan NeoForge boleh memilih RakNet semasa menghantar klien yang berkemampuan ke destinasi yang telah dikonfigurasi. Ini menggunakan sokongan pemindahan asli Minecraft, yang diperkenalkan dalam [Java Edition 1.20.5](https://feedback.minecraft.net/hc/en-us/articles/26136167989005-Minecraft-Java-Edition-1-20-5-Armored-Paws). Semak sama ada versi Raknetify2 anda menyokong versi dan loader Minecraft di kedua-dua hujung.

Install Raknetify2 pada pelayan pengirim dan pelayan penerima. Tujuan harus menyediakan alat pendengar RakNet yang serasi dan menerima pemindahan data Minecraft yang masuk.

Konfigurasi ini digunakan untuk pemindahan yang dihantar oleh tiga mod loader yang dinyatakan di atas. Plugin Spigot/Paper, Velocity, dan BungeeCord tidak membaca fail pemindahan ini.

<a name="rk-automatic-transfers--configure-the-sending-server"></a>

### Konfigurasikan pelayan penghantaran.

Sila buat fail `config/raknetify2-transfers.json` di direktori pelayan penghantar.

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

Gantikan nama host dan port contoh dengan nilai yang sesuai untuk destinasi anda, kemudian hidupkan semula pelayan penghantaran. Destinasi tambahan boleh dimasukkan ke dalam array yang sama.

| Medan | Maksudnya |
| --- | --- |
| `host` | Nama host atau alamat IP destinasi, tanpa awalan pengangkutan atau port. |
| `tcpPort` | Port destinasi dalam permintaan pemindahan asal |
| `udpPort` | Port RakNet awam yang digunakan oleh klien yang dipindahkan harus dihubungi. |

Nombor port TCP dan UDP boleh sama. Jika penghala menukar port UDP, gunakan port awam yang terdapat dalam fail ini. Tuliskan nombor port dalam format JSON.

Hantar pemindahan ke nama host biasa dan port TCP destinasi. Raknetify2 akan memeriksa sama ada klien menyokong sokongan pemindahan automatik. Bagi klien yang mampu dan destinasi yang sesuai, ia akan memilih port UDP yang telah dikonfigurasikan. Klien lain dan destinasi yang tidak sesuai akan terus menggunakan alamat pemindahan asal.

Padanan menggunakan nama hos dan port TCP daripada permintaan pemindahan. Huruf besar dan kecil pada nama hos, titik pada hujung nama DNS dan cara penulisan alamat IPv6 yang setara dianggap sama. Alamat tidak dicari melalui DNS ketika membuat padanan. Dua nama hos yang berlainan memerlukan entri berasingan walaupun merujuk kepada alamat yang sama. Aksara kad bebas tidak disokong.

<a name="rk-automatic-transfers--destination-setup"></a>

### Penetapan destinasi

Untuk destinasi yang menggunakan `server.properties` dalam Minecraft, aturkan `accepts-transfers=true` dan hidupkan semula perkhidmatan tersebut. Proxies destinasi mungkin mempunyai tetapan pemindahan sendiri. Minecraft secara lalai menolak pemindahan masuk, walaupun penyertaan langsung biasa berjaya.

Pendengar RakNet destinasi, penghantaran UDP awam, dan firewall host mesti telah dikonfigurasikan. Fail pemindahan pelayan pengirim memilih alamat yang dihantar kepada klien.

Periksa kedua-dua laluan IPv4 dan IPv6 bagi destinasi tersebut apabila nama hostnya memaparkan kedua-dua jenis alamat. Uji sambungan RakNet biasa ke destinasi tersebut sebelum menyiasat tingkah laku pemindahan automatik.

Lakukan pemeriksaan log-in atau kebenaran untuk destinasi yang ditentukan. Konfigurasi ini tidak memberikan akses kepada pemain, dan juga tidak menggantikan proses pengesahan server.

<a name="rk-automatic-transfers--configuration-errors-and-disabling"></a>

### Ralat konfigurasi dan penggantungan

Medan yang hilang, medan yang tidak diketahui, port yang tidak sah, dan destinasi yang berulang menyebabkan ralat konfigurasi semasa proses inisialisasi. Gunakan log pelayan untuk mengenal pasti ralat tersebut, membetulkan JSON, dan memulakan semula.

Untuk mematikan pemilihan automatik, hapus fail konfigurasi atau gunakan `{"destinations": []}`, kemudian hidupkan semula pelayan penghantaran. Permintaan penghantaran akan tetap menggunakan alamat asalnya.

<a name="rk-udp-forwarding-and-proxy-protocol"></a>

## Pemindahan UDP dan protokol PROXY

Proxy UDP boleh menyalurkan trafik RakNet dan mengekalkan alamat klien asal menggunakan protokol PROXY versi 2. Aktifkan ciri ini apabila proxy UDP upstream menghantar header tersebut ke pendengar anda. Aktifkan pemindahan port router biasa tidak memerlukan ciri ini.

Di pelayan atau proksi Minecraft yang menerima trafik UDP yang dihantar, buatlah fail `config/raknetify2-proxy-protocol.json`:

```json
{
  "trustedProxies": ["192.0.2.10"]
}
```

Gantikan contoh dengan alamat IP sumber sebenar proksi UDP atau julat CIDR yang dikawal oleh anda. Alamat tersebut mesti sama dengan apa yang dilihat oleh penerima selepas sebarang intervensi NAT. Literal IPv4 dan IPv6 diterima. Nama host DNS ditolak. Kembalikan pelayan penerima atau proksi ke keadaan asal.

Konfigurasikan proksi penghantaran untuk menghantar header protokol PROXY v2 untuk UDP. Raknetify2 hanya menerima alamat klien yang dihantar melalui sumber yang disenaraikan. Konfigurasi ini akan menolak sambungan RakNet secara langsung tanpa header tersebut. Penerima TCP pula kekal dengan konfigurasinya yang sedia ada.

<a name="rk-udp-forwarding-and-proxy-protocol--trust-and-access"></a>

### Kepercayaan dan akses

Setiap proksi dalam senarai ini dibenarkan menghantar alamat klien. Pada tembok api pelayan belakang, benarkan akses ke port UDP hanya daripada proksi yang ditetapkan. Hadkan julat alamat yang dipercayai kepada alamat yang diperlukan sahaja.

Fail tersebut mesti mengandungi hanya `trustedProxies`, dengan sekurang-kurangnya satu entri. Array yang kosong merupakan ralat. Fail yang tidak sah akan menghalang RakNet listener daripada dimulakan.

Untuk kembali kepada sambungan UDP secara langsung, hapus fail tersebut dan hidupkan semula listener. Atur semula tingkah laku penghantaran upstream serta peraturan firewall untuk laluan baru pada masa yang sama.

Jika sambungan gagal setelah mengaktifkan ciri ini, periksa alamat sumber sebenar proksi di bahagian belakang, julat yang dikonfigurasikan sebagai boleh dipercayai, dan sama ada proksi tersebut mengeluarkan header protokol UDP PROXY versi 2.

Untuk pemasangan proxy Minecraft dan konfigurasi backend, ikuti [Velocity dan BungeeCord](#rk-velocity-and-bungeecord).

<a name="rk-simple-voice-chat"></a>

## Simple Voice Chat

Pada Fabric, Forge, NeoForge, Spigot dan Paper, Raknetify2 dan Simple Voice Chat boleh menggunakan soket UDP yang sama untuk menerima sambungan pada pelayan.

Install Simple Voice Chat pada pelayan dan pada setiap klien yang ingin menggunakan perkhidmatan perbualan suara. Ikuti panduan [penyediaan pelayan](https://modrepo.de/minecraft/voicechat/wiki/server_setup) untuk konfigurasi yang lain.

Gunakan direktori `config` peringkat tertinggi pada pelayan untuk fail Raknetify2, termasuk pada Spigot/Paper. Fail Simple Voice Chat sendiri kekal di lokasi khusus platform di bawah.

<a name="rk-simple-voice-chat--share-the-gameplay-port"></a>

### Sila berkongsi port permainan tersebut.

1. Sila cipta fail `config/raknetify2-voicechat.json` di dalam direktori pelayan dengan kandungan berikut:

   ```json
   {"enabled": true}
   ```

2. Aturkan `port=-1` dalam konfigurasi pelayan Simple Voice Chat. Pada pelayan yang diubahsuai, ia terletak di `config/voicechat/voicechat-server.properties`. Pada Spigot/Paper, ia terletak di `plugins/voicechat/voicechat-server.properties`.
3. Biarkan `bind_address` kosong jika terdapat satu pembesar suara RakNet yang sesuai. Jika pelayan mempunyai beberapa pembesar suara pada port UDP tersebut, tetapkan kepada alamat tempatan pembesar suara yang ingin dikongsi.
4. Mulakan semula pelayan dan jalankan `/voicechat test <PLAYERNAME>` untuk seorang pemain yang sedang bersambung.

Jika pendengar RakNet menggunakan port yang berbeza daripada Minecraft, tetapkan nilai `port` kepada port UDP tempatan tersebut secara eksplisit, bukannya menggunakan `-1`. Sebagai contoh, pendengar RakNet pada port UDP tempatan `25570` memerlukan `port=25570`.

Tetapkan `voice_host` apabila klien memerlukan alamat awam atau port yang berbeza. Untuk router yang mengalihkan UDP awam `25580` ke UDP tempatan `25570`, gunakan `port=25570` dan `voice_host=play.example.com:25580`. Alamat awam terkandung dalam `voice_host`. Tetapan `bind_address` memilih pendengar tempatan.

Raknetify2 menyediakan socket UDP yang dikongsi melalui API Simple Voice Chat. Simple Voice Chat menguruskan proses pengesahan suara dan enkripsi. Pemain boleh menggunakan perbualan suara sama ada melalui sambungan permainan TCP atau RakNet.

<a name="rk-simple-voice-chat--other-udp-services-and-proxies"></a>

### Perkhidmatan dan proksi UDP yang lain

Pastikan Query dan Geyser menggunakan port UDP yang berasingan. Integrasi socket yang dikongsi hanya menyokong Simple Voice Chat sahaja.

Integrasi ini tidak berkongsi socket proksi suara pada Velocity atau BungeeCord. Ikuti [garis panduan penyediaan proksi Simple Voice Chat](https://modrepo.de/minecraft/voicechat/wiki/proxy_setup) dan berikan port UDP yang berasingan kepada proksi suara tersebut. Dengan plugin proksi suara rasmi, tetapkan sebarang tetapan `voice_host` awam dalam konfigurasi proksi suara. Plugin tersebut mengabaikan tetapan `voice_host` pada pelayan belakang.

Bagi terowong UDP biasa, tetapkan `voice_host` kepada nama hos awam dan port UDP yang memajukan trafik ke pelayan ini.

<a name="rk-simple-voice-chat--disable-sharing-or-resolve-a-socket-conflict"></a>

### Hentikan perkongsian atau selesaikan konflik socket.

Jika log tersebut menunjukkan `No RakNet listener matches the voice bind address and port`, pastikan bahawa RakNet telah dimulakan dengan berjaya, dan bahawa port suara serta alamat pengikatan tersebut sepadan dengan alamat pendengar di lokasi tersebut.

Jika ia melaporkan `Multiple RakNet listeners match the voice bind address`, pilih alamat tempatan yang sesuai dalam `bind_address` dan cuba semula.

Hanya satu plugin Simple Voice Chat yang boleh menyediakan UDP socketnya. Jika peranti mula beroperasi melaporkan bahawa terdapat plugin lain yang sudah menyediakan socket, pilih integrasi socket yang ingin digunakan.

Untuk mematikan integrasi Raknetify2, atur `{"enabled": false}` dalam konfigurasi suaranya atau hapus fail tersebut. Berikan Simple Voice Chat port UDP yang berasingan, kemas kini firewall atau peraturan penghantaran, dan hidupkan semula pelayan.

<a name="rk-troubleshooting"></a>

## Penyelesaian Masalah

<a name="rk-troubleshooting--tcp-works-but-raknet-times-out"></a>

### TCP berfungsi tetapi sambungan RakNet tamat masa

Periksa semuanya mengikut urutan:

1. Klien mempunyai mod Raknetify2 yang betul untuk versi loader dan Minecraftnya.
2. Server atau proxy yang menerima sambungan tersebut telah memasang Raknetify2 dan dijalankan tanpa sebarang ralat pada peranti pendengar.
3. Alamatnya bermula dengan `raknet;` dan menggunakan port UDP awam.
4. Penyedia hosting, router, dan firewall host semuanya membenarkan UDP pada port tersebut.
5. Alamat IPv4 dan IPv6 untuk nama host tersebut membawa ke host yang dimaksudkan, dan mempunyai peraturan firewall yang berfungsi.

Sambungan TCP yang berjaya hanya mengesahkan laluan TCP. Ikuti [Tetapan tembok api dan penghala](#rk-firewall-and-router-configuration) untuk menyemak pemajuan UDP dan akses IPv6. Jika protokol PROXY diaktifkan, klien mesti menyambung melalui proksi dipercayai yang ditetapkan.

<a name="rk-troubleshooting--address-already-in-use"></a>

### Alamat tersebut sudah digunakan.

Periksa sama ada terdapat proses lain yang menggunakan port UDP. Perkhidmatan Geyser dan perkhidmatan UDP yang lain memerlukan port tersendiri. Simple Voice Chat boleh menggunakan [integrasi port bersama](#rk-simple-voice-chat).

Anda boleh memilih pelayan UDP tempatan yang lain menggunakan [penetapan pendengar pelayan langsung](#rk-installation--a-separate-udp-listener-port) atau [penetapan Velocity dan BungeeCord](#rk-velocity-and-bungeecord). Semak keperluan versi untuk tetapan Spigot/Paper. Mengubah hanya pelayan awam akan menyebabkan konflik pada socket tempatan.

<a name="rk-troubleshooting--joining-works-but-transfers-fail"></a>

### Pendaftaran berjaya, tetapi pemindahan tidak berjaya.

Sambungkan secara langsung ke destinasi menggunakan alamat `raknet;`nya. Jika ia gagal, perbaiki terlebih dahulu pemancar pendengar destinasi atau laluan rangkaiannya.

Jika sambungan langsung berfungsi, periksa sama ada destinasi tersebut menerima pemindahan data. Server Minecraft yang menggunakan `server.properties` perlu mempunyai tetapan `accepts-transfers=true`. Sambungan langsung tidak menguji tetapan ini.

Kemudian bandingkan nama host dan port TCP dengan fail `config/raknetify2-transfers.json` di pelayan pengirim. Pastikan fail tersebut telah dimuatkan selepas restart dan bahawa klien menyokong pemindahan data secara automatik menggunakan RakNet. Lihat [Pemindahan automatik](#rk-automatic-transfers).

<a name="rk-troubleshooting--encryption-or-protocol-errors"></a>

### Ralat enkripsi atau protokol

Periksa versi Raknetify2 pada kedua-dua hujung sambungan. Perbaharui klien dan pelayan atau proksi bersama-sama apabila penerbitan mengubah protokol yang dienkripsi. Simpan tetapan pengesahan pelayan semasa menyiasat.

<a name="rk-troubleshooting--mod-specific-failures"></a>

### Kegagalan khusus untuk mod tertentu

Tandakan tindakan yang menyebabkan kegagalan, seperti membuka inventori, menerima paket sumber, mengubah dunia, atau menghasilkan entiti. Bandingkan tindakan yang sama menggunakan TCP dan RakNet dengan menggunakan instalasi ujian yang berasingan apabila sesuai.

Beberapa payload khas bergantung pada susunan paket vanilla. Para pencipta mod boleh mengisytiharkan ketergantungan ini melalui [antaramuka susunan paket](#rk-mod-integration).

<a name="rk-troubleshooting--report-a-bug"></a>

### Laporkan ralat

Buka laporan di [penjejak isu Raknetify2](https://github.com/pjscruggs/raknetify2/issues) dan sertakan maklumat berikut:

- Minecraft, Java, loader, dan versi Raknetify2 pada kedua-dua pihak.
- Versi perisian pelayan dan proksi, termasuk mana-mana proksi penghantaran UDP.
- Mod-mod yang telah dipasang dan versi-versinya.
- Langkah-langkah untuk menggenerakan masalah dan apa yang dijangka berlaku.
- Sama ada langkah-langkah yang sama berfungsi melalui TCP.
- Petikan log klien, pelayan, dan proksi yang berkaitan daripada percubaan yang sama.

Buang token akses, kata laluan dan maklumat sulit yang lain sebelum memuat naik log. Kekalkan mesej pengecualian dan surihan tindanan yang diperlukan untuk mengenal pasti punca masalah.

<a name="rk-mod-integration"></a>

## Penyepaduan mod

Raknetify2 membolehkan mods mengisytiharkan trafik Minecraft yang perlu kekal teratur menggunakan payload khas mereka. Gunakan ini apabila pengendalian payload memerlukan entiti, chunk, inventori, atau keadaan lain yang ditetapkan oleh paket sebelumnya.

<a name="rk-mod-integration--ordering-groups"></a>

### Mengatur kumpulan

| Kumpulan | Lalu lintas yang berkaitan |
| --- | --- |
| `ui` | Menu dan interaksi yang tidak bergantung pada dunia |
| `entity` | Kemunculan, penyingkiran dan pergerakan entiti |
| `world_interaction` | Inventori dan interaksi lain yang bergantung pada keadaan dunia |
| `effects` | Bunyi dan zarah |
| `chunk` | Pembaruan kawasan tanah, blok, dan pencahayaan |

Semua kumpulan mengekalkan penghantaran yang boleh dipercayai dan teratur dalam saluran mereka. Paket-paket dalam kumpulan yang berbeza boleh tiba dalam urutan yang berbeza. Pilih kumpulan yang sesuai dengan kebergantungan payloadnya.

<a name="rk-mod-integration--optional-fabric-integration"></a>

### Integrasi pilihan Fabric

Tambahkan penyedia di bawah entri `raknetify:packet_channels` dalam fail `fabric.mod.json` mod anda. Penyedia ini melaksanakan fungsi `Consumer<BiConsumer<String, String>>` menggunakan jenis-jenis JDK. Ia menerima maklumat berupa identifikasi payload khas dan kumpulan pengaturan.

Sertakan entri ini dalam metadata anda yang sedia ada, dan gantikan nama kelas dengan nama penuh penyedia anda:

```json
{
  "entrypoints": {
    "raknetify:packet_channels": [
      "com.example.mod.OrderingProvider"
    ]
  }
}
```

Kekalkan baki kandungan `fabric.mod.json` anda, termasuk entri-entri yang sedia ada. Ini merupakan sebahagian daripada fail metadata.

Sebagai contoh, penambahan pergerakan entiti boleh mendaftarkan `example:entity_path` dengan kumpulan `entity`. Dokumentasi [PacketOrdering API](https://github.com/pjscruggs/raknetify2/blob/main/common/src/main/java/com/ishland/raknetify/api/PacketOrdering.java) mengandungi pelaksanaan penyedia tersebut.

Fabric tidak memanggil titik masuk ini apabila Raknetify2 tidak ada. Penyedia harus mengisytiharkan identifikasi dan kumpulan semasa proses inisialisasi, tanpa bergantung pada mod lain yang telah selesai proses inisialisasinya sendiri.

<a name="rk-mod-integration--registration-behavior"></a>

### Perilaku pendaftaran

Mod Forge dan NeoForge, serta pelbagai plugin pelayan atau proxy, boleh memanggil `PacketOrdering.register(identifier, group)` semasa proses inisialisasi apabila Raknetify2 tersedia. Kelasnya ialah `com.ishland.raknetify.api.PacketOrdering`. Daftarkan mod tersebut sebelum menerima sambungan pemain, dan elakkan pemuatan kelas Raknetify2 jika kebergantungan tersebut tidak wujud.

Pengisytiharan tersebut berlaku untuk sambungan baru. Sambungan yang sedia ada pula kekal dengan peraturan yang diberikan semasa proses penubuhan. Pengulangan pengisytiharan yang sama dibenarkan. Kumpulan yang bercanggah untuk identifikasi yang sama akan ditolak.

Identifikasi payload mesti menggunakan nama ruang yang sah. Nama ruang `minecraft` telah dikhaskan. Had untuk semua titik akhir adalah 128 deklarasi, termasuk peraturan binaan dan pendaftaran dari mod lain. Identifikasi boleh mengandungi sehingga 255 aksara ASCII menggunakan sintaks identifikasi nama ruang API.

RakNet peers menukar deklarasi semasa proses penyambungan. Sebuah pelayan atau proksi boleh menggunakan deklarasi peer tersebut apabila tiada peraturan tempatan untuk payload tersebut. Peraturan tempatan lebih diutamakan, dan deklarasi peer tersebut hanya terhad kepada sambungan tersebut.

<a name="rk-udp-proxies"></a>

## Proxy UDP

Sila rujuk [UDP forwarding dan PROXY protocol](#rk-udp-forwarding-and-proxy-protocol) untuk maklumat mengenai UDP relay dan alamat klien yang dihantar.

Untuk tetapkan proxy Minecraft, sila lihat [Velocity dan BungeeCord](#rk-velocity-and-bungeecord).

[English (US)](https://github.com/pjscruggs/raknetify2/wiki/Home)
