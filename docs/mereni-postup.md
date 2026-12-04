# Postup měření: Asterisk trunk s TLS a SRTP

## 1. Co stáhnout a kam

Stahování je rozdělené na dvě místa: **hostitelský počítač** (váš PC, na kterém běží virtualizace) a **virtuální stroje A a B**. Na virtuálkách se vše instaluje z terminálu přes `apt` a `wget`, nic se tam nestahuje v prohlížeči.

### 1.1 Jen na hostitelském PC

| Co | K čemu | Odkud |
|---|---|---|
| Virtualizace (VirtualBox, VMware Workstation Player nebo Hyper-V) | provoz strojů A a B | stránky výrobce |
| Ubuntu Server 24.04 LTS (ISO) | instalační médium pro obě VM | ubuntu.com/download/server |
| Wireshark (včetně `tshark`) | rozbor `.pcap` souborů, ukázka při obhajobě | wireshark.org |
| Git + účet GitHub/GitLab | repozitář, commity konfigurací a důkazů | git-scm.com |
| OBS Studio nebo záznam obrazovky | demo video 2 až 3 min | obsproject.com |
| SSH klient a `scp` (ve Windows 10/11 je OpenSSH součástí systému) | přihlášení na VM, přenos capture na hostitele | v systému |
| Textový editor (např. VS Code), volitelně | úprava konfigurací a dokumentace | code.visualstudio.com |

### 1.2 Jen na virtuálních strojích (A i B, pokud není uvedeno jinak)

Všechno se stahuje uvnitř VM, proto musí mít VM přístup na internet (viz poznámka v kapitole 2).

| Co | K čemu | Jak |
|---|---|---|
| Asterisk, LTS větev (doporučuji 22), zdrojový balík `asterisk-22-current.tar.gz` | ústředna, **na A i B** | `wget` z downloads.asterisk.org/pub/telephony/asterisk/ **[OVĚŘIT]** aktuální LTS |
| `build-essential`, `wget`, `git`, `pkg-config` | překlad ze zdrojů | `apt install` |
| `libssl-dev` (OpenSSL) | TLS | `apt install` |
| `libsrtp2-dev` | SRTP v Asterisku | `apt install` |
| `tcpdump` | zachytávání provozu, hlavně **na A** (na B pro případné kontroly) | `apt install` |
| bcg729 a asterisk-g72x | G.729 překódování, **na A i B**, jen pro varianty s G.729 | `git clone` a překlad, viz kapitola 4 |
| Certifikáty (CA, A, B) | TLS | generují se `openssl` na A, soubory pro B se kopírují `scp` (kapitola 5) |

Na VM nepotřebujete Wireshark. Git se tam používá jen ke stažení bcg729 a asterisk-g72x. Repozitář s konfiguracemi a capture vedete na hostiteli, soubory z VM tam přenášíte přes `scp`.

### 1.3 Co se kde dělá (přehled)

| Činnost | Kde |
|---|---|
| Vytvoření VM, instalace Ubuntu | hostitelský PC |
| Instalace a konfigurace Asterisku, certifikáty | VM A a B |
| Hovor (`channel originate`), tcpdump, výpisy z CLI | VM A (a B pro výpisy) |
| Přenos `.pcap`, logů, CDR | `scp` z VM na hostitele |
| Rozbor ve Wiresharku/tsharku, tabulka výsledků | hostitelský PC |
| Git, dokumentace, video | hostitelský PC |

Poznámka k nástrojům pro generování hovorů: nechávám je zcela na Asterisku. Hovor vyvoláte z CLI uzlu A (`channel originate`), uzel B ho přijme. SIPp ani softphone tak nepotřebujete. Podpora SRTP v SIPp jsem neověřil.

---

## 2. Příprava dvou virtuálních strojů

1. Vytvořte dvě VM s Ubuntu Server 24.04 (2 vCPU, 2 GB RAM, 20 GB disk stačí). Instalace SSH serveru zapnuta.
2. Síť: každá VM dostane **dva adaptéry**. Adaptér 1 typu NAT dává přístup na internet pro `apt` a `wget`. Adaptér 2 typu *Host-only* (VirtualBox, VMware) je laboratorní síť, přes ni se stroje vidí navzájem i z hostitele a po ní se měří. Pevné adresy z kroku 3 nastavte jen na laboratorním adaptéru. Capture dělejte na rozhraní laboratorní sítě.
3. Pevné adresy, příklad: A = `192.168.56.10`, B = `192.168.56.11`.
4. Na obou do `/etc/hosts`:
   ```
   192.168.56.10  a.lab.test
   192.168.56.11  b.lab.test
   ```
5. Ověřte `ping b.lab.test` z A a naopak. Čas musí být správný na obou (certifikáty): `timedatectl`.
6. Zjistěte název rozhraní pro tcpdump: `ip -br a` (např. `ens33`, `enp0s3`).

---

## 3. Instalace Asterisku ze zdrojů (na A i B)

```bash
sudo apt update
sudo apt install -y build-essential wget git pkg-config libssl-dev libsrtp2-dev tcpdump

cd /usr/src
sudo wget https://downloads.asterisk.org/pub/telephony/asterisk/asterisk-22-current.tar.gz
sudo tar xzf asterisk-22-current.tar.gz
cd asterisk-22.*/

sudo contrib/scripts/install_prereq install     # doinstaluje závislosti
```

Verze bez a s podporou AES-GCM pro SRTP. Podle komunitní dokumentace Asterisk standardně nabízí jen `AES_CM_128_HMAC_SHA1_80` a další suites zapíná až definice při překladu (`ENABLE_SRTP_AES_GCM`). **[OVĚŘIT]** zda to platí i pro vaši verzi (viz 3.1).

```bash
# varianta 1: výchozí sestavení (suite _80, případně _32 přes srtp_tag_32)
sudo ./configure

# varianta 2: s AES-GCM (pro varianty V05, V06, V11, V12)
sudo CFLAGS='-DENABLE_SRTP_AES_GCM' ./configure

sudo make menuselect      # ověřte, že jsou zapnuté res_srtp, res_pjsip*, pbx_*, app_milliwatt, cdr_csv
sudo make -j"$(nproc)"
sudo make install
sudo make samples         # vytvoří ukázkové konfigurace (cdr, logger…); pjsip.conf a extensions.conf nahradíme
sudo make config
sudo ldconfig
```

Pozor: `make samples` přepíše konfigurační soubory. Dělejte ho jen jednou, před vlastní konfigurací.

### 3.1 Co ověřit po instalaci

```bash
asterisk -V                      # verze Asterisku
openssl version                  # verze OpenSSL
dpkg -l | grep -E "libsrtp2|libssl"
sudo systemctl start asterisk
sudo asterisk -rvvv
*CLI> module show like srtp      # res_srtp musí být Running
*CLI> module show like pjsip
*CLI> core show version
```

Podporu suites ověřte přímo ve zdrojích:

```bash
cd /usr/src/asterisk-22.*/
grep -n -i "AEAD\|GCM\|ENABLE_SRTP" res/res_srtp.c
grep -n -i "crypto\|AEAD\|GCM" res/res_pjsip_sdp_rtp.c | head -40
```

Zapište si, které suites kód nabízí a v jakém pořadí. Pokud GCM v kódu není, nebo se nedá vynutit, je to zjištění pro kapitolu Výsledky.

Parametry PJSIP si vždy ověřte v nápovědě své verze:

```
*CLI> config show help res_pjsip transport
*CLI> config show help res_pjsip endpoint
```

---

## 4. G.729 (jen pro varianty s G.729)

Dvě možnosti, rozhodněte se podle toho, co chcete ukázat:

**a) Překódování (Asterisk převádí G.711 ↔ G.729).** Potřebujete modul `codec_g729`. Veřejně dostupná varianta je asterisk-g72x nad knihovnou bcg729 (GPLv3, domovská stránka asterisk.hosting.lv). Komerční modul od Sangoma je licencovaný po kanálech.

Orientační postup, přesné kroky vezměte z README obou projektů **[OVĚŘIT]**:

```bash
# bcg729 (knihovna)
git clone https://gitlab.linphone.org/BC/public/bcg729.git
cd bcg729 && cmake . && make && sudo make install && sudo ldconfig && cd ..

# asterisk-g72x (modul)
git clone https://github.com/arkadijs/asterisk-g72x.git
cd asterisk-g72x
./autogen.sh
./configure --help            # najděte přepínače pro bcg729 a pro vaši verzi Asterisku
./configure --with-bcg729 --with-asterisk-includes=/usr/include/asterisk   # příklad, upravit podle --help
make && sudo make install
```

Ověření:

```
*CLI> module load codec_g729.so
*CLI> module show like g729
*CLI> core show codecs
*CLI> core show translation
```

**b) Pass-through** (bez překódování): oba konce hovoru musí samy mluvit G.729. Při testu Asterisk ↔ Asterisk s Milliwatt zdrojem to nejde, proto zvolte variantu a).

---

## 5. Certifikáty (jednou, na A, pak zkopírovat)

Vlastní CA a certifikáty pro oba uzly. Jméno v SAN musí odpovídat adrese, na kterou se připojujete, jinak selže `verify_server`.

```bash
sudo mkdir -p /etc/asterisk/keys && cd /etc/asterisk/keys

# CA
sudo openssl genrsa -out ca.key 4096
sudo openssl req -x509 -new -key ca.key -sha256 -days 365 -subj "/CN=Lab CA" -out ca.crt

# certifikát uzlu A
sudo openssl genrsa -out a.key 2048
sudo openssl req -new -key a.key -subj "/CN=a.lab.test" -out a.csr
echo "subjectAltName=DNS:a.lab.test" | sudo tee a.ext
sudo openssl x509 -req -in a.csr -CA ca.crt -CAkey ca.key -CAcreateserial -days 365 -sha256 -extfile a.ext -out a.crt

# certifikát uzlu B
sudo openssl genrsa -out b.key 2048
sudo openssl req -new -key b.key -subj "/CN=b.lab.test" -out b.csr
echo "subjectAltName=DNS:b.lab.test" | sudo tee b.ext
sudo openssl x509 -req -in b.csr -CA ca.crt -CAkey ca.key -CAcreateserial -days 365 -sha256 -extfile b.ext -out b.crt
```

Na B zkopírujte `ca.crt`, `b.crt`, `b.key` (např. `scp`) do `/etc/asterisk/keys/`. Soukromé klíče nepatří do repozitáře.

Kontrola: `openssl verify -CAfile ca.crt a.crt b.crt`.

Alternativa: skript `contrib/scripts/ast_tls_cert` ve zdrojích Asterisku (viz dokumentace Asterisku, Secure Calling Tutorial).

---

## 6. Konfigurace

Princip: uzel B poslouchá na dvou TLS portech, **5061 = TLS 1.2** a **5062 = TLS 1.3**. Uzel A má dva endpointy (jeden na každý port). Verzi TLS vybíráte volbou endpointu v dialplanu. Kodek a suite měníte v endpointech na obou stranách.

Předpoklad: jeden `method` na transport (zjištěno z komunitní dokumentace). Pokud na vaší verzi `tlsv1_3` nefunguje, zapište to jako zjištění (viz 3.1).

### 6.1 Uzel B: `/etc/asterisk/pjsip.conf`

```ini
[transport-tls12]
type=transport
protocol=tls
bind=0.0.0.0:5061
cert_file=/etc/asterisk/keys/b.crt
priv_key_file=/etc/asterisk/keys/b.key
ca_list_file=/etc/asterisk/keys/ca.crt
method=tlsv1_2

[transport-tls13]
type=transport
protocol=tls
bind=0.0.0.0:5062
cert_file=/etc/asterisk/keys/b.crt
priv_key_file=/etc/asterisk/keys/b.key
ca_list_file=/etc/asterisk/keys/ca.crt
method=tlsv1_3

[from-a]
type=endpoint
context=from-a
disallow=all
allow=ulaw             ; pro G.729 testy: allow=g729
media_encryption=sdes
;srtp_tag_32=yes       ; zapnout pro varianty se suite _32

[from-a]
type=identify
endpoint=from-a
match=192.168.56.10
```

Trunk je v laboratoři identifikován podle IP adresy. V reálném provozu by přibyla autentizace.

### 6.2 Uzel B: `/etc/asterisk/extensions.conf`

```ini
[from-a]
exten => 100,1,NoOp(Prichozi test z A)
 same => n,Answer()
 same => n,Set(TIMEOUT(absolute)=60)
 same => n,Milliwatt()
 same => n,Hangup()
```

`Milliwatt()` posílá souvislý tón 1004 Hz, takže RTP teče nepřetržitě a stejnou rychlostí.

### 6.3 Uzel A: `/etc/asterisk/pjsip.conf`

```ini
[transport-tls12]
type=transport
protocol=tls
bind=0.0.0.0:5061
cert_file=/etc/asterisk/keys/a.crt
priv_key_file=/etc/asterisk/keys/a.key
ca_list_file=/etc/asterisk/keys/ca.crt
method=tlsv1_2
verify_server=yes

[transport-tls13]
type=transport
protocol=tls
bind=0.0.0.0:5062
cert_file=/etc/asterisk/keys/a.crt
priv_key_file=/etc/asterisk/keys/a.key
ca_list_file=/etc/asterisk/keys/ca.crt
method=tlsv1_3
verify_server=yes

[to-b-tls12]
type=endpoint
transport=transport-tls12
context=internal
disallow=all
allow=ulaw             ; pro G.729 testy: allow=g729
media_encryption=sdes
;srtp_tag_32=yes       ; zapnout pro varianty se suite _32
aors=to-b-tls12

[to-b-tls12]
type=aor
contact=sip:b.lab.test:5061;transport=tls

[to-b-tls13]
type=endpoint
transport=transport-tls13
context=internal
disallow=all
allow=ulaw
media_encryption=sdes
;srtp_tag_32=yes
aors=to-b-tls13

[to-b-tls13]
type=aor
contact=sip:b.lab.test:5062;transport=tls
```

Názvy parametrů (`verify_server`, `ca_list_file`, `method`, `srtp_tag_32`) porovnejte s `config show help res_pjsip` na své verzi **[OVĚŘIT]**. Dokumentace Asterisku potvrzuje `media_encryption`, `srtp_tag_32`, `method`, `cipher`, `cert_file`, `priv_key_file`. U ostatních transportních voleb jsem to nepotvrdil.

### 6.4 Uzel A: `/etc/asterisk/extensions.conf`

```ini
[internal]
exten => test,1,NoOp(Test volani)
 same => n,Set(TIMEOUT(absolute)=60)
 same => n,Milliwatt()
 same => n,Hangup()
```

### 6.5 Logování a CDR (na obou uzlech)

CDR do CSV je po `make samples` zapnuté (`/var/log/asterisk/cdr-csv/Master.csv`). Pro log s SIP zprávami upravte `/etc/asterisk/logger.conf`:

```ini
[logfiles]
console => notice,warning,error,verbose
full => notice,warning,error,verbose,debug
```

Pak `*CLI> logger reload` a `*CLI> pjsip set logger on`. Výpis SIP včetně SDP (řádky `a=crypto`, `a=rtpmap`, `a=ptime`) uvidíte v konzoli i v `/var/log/asterisk/full` **[OVĚŘIT]** že se tam logger uloží.

Spuštění po změně konfigurace: `*CLI> core restart now` (nebo `systemctl restart asterisk`) a kontrola:

```
*CLI> pjsip show transports
*CLI> pjsip show endpoints
```

---

## 7. Test, že TLS verze opravdu odpovídá

Nespoléhejte na konfiguraci. Komunitní hlášení uvádějí, že `method=tlsv1_2` mohl na starších Asterisk 16.x přijímat i TLS 1.3. Z uzlu A:

```bash
openssl s_client -connect b.lab.test:5061 -tls1_2 -CAfile /etc/asterisk/keys/ca.crt </dev/null
openssl s_client -connect b.lab.test:5061 -tls1_3 -CAfile /etc/asterisk/keys/ca.crt </dev/null
openssl s_client -connect b.lab.test:5062 -tls1_3 -CAfile /etc/asterisk/keys/ca.crt </dev/null
openssl s_client -connect b.lab.test:5062 -tls1_2 -CAfile /etc/asterisk/keys/ca.crt </dev/null
```

Očekávání: 5061 přijme 1.2 (a 1.3 buď odmítne, nebo ne, zapište), 5062 přijme jen 1.3. V každém výpisu je řádek `Protocol  :` a `Cipher    :`. Výstup uložte do repozitáře.

---

## 8. Měření jedné varianty (opakujte pro každou)

Označení V01 až V12 podle matice v dokumentaci. Příklad: V07 = TLS 1.3, SRTP `_80`, G.711.

### 8.1 Příprava varianty

1. Nastavte kodek (`allow=`) a suite (`srtp_tag_32`) na **obou** uzlech podle varianty.
2. Restartujte Asterisk na **obou** uzlech (nové spojení TLS, čistý handshake): `sudo systemctl restart asterisk`.
3. Vyčistěte log: `sudo truncate -s 0 /var/log/asterisk/full`.
4. Zapněte logger na A i B: `sudo asterisk -rx "pjsip set logger on"`.

### 8.2 Capture (na A)

TLS spojení vzniká až při prvním hovoru, capture proto spusťte **před** hovorem:

```bash
sudo tcpdump -i ens33 -s 0 -w V07.pcap host 192.168.56.11
```

### 8.3 Hovor (na A, druhý terminál)

```bash
sudo asterisk -rvvv
*CLI> channel originate PJSIP/100@to-b-tls13 extension test@internal
```

Pro TLS 1.2 použijte `to-b-tls12`. Hovor běží 60 s a sám se ukončí.

### 8.4 Údaje za běhu hovoru (na A a B, po cca 20 s)

```
*CLI> pjsip show channelstats
*CLI> core show channels verbose
*CLI> core show channel PJSIP/<jméno kanálu>
```

Výstupy uložte do souboru (`sudo asterisk -rx "pjsip show channelstats" | tee V07_channelstats_A.txt`).

### 8.5 Ukončení a úklid

Po konci hovoru zastavte tcpdump (Ctrl+C). Uložte:
- `V07.pcap`,
- výřez `/var/log/asterisk/full` se SIP zprávami (`a=crypto`, `a=rtpmap`, `a=ptime`),
- výřez `Master.csv` s tímto hovorem (A i B),
- výpisy z 8.4.

Soubory pojmenujte konzistentně (`V07_*`) a commitněte do repozitáře po každé variantě.

---

## 9. Rozbor ve Wiresharku a tsharku

Capture přeneste na hostitele: `scp uzivatel@192.168.56.10:V07.pcap .`

### 9.1 Verze TLS a cipher suite

Ve Wiresharku filtr `tls.handshake.type == 1` (ClientHello) a `== 2` (ServerHello). V ServerHello:
- TLS 1.3: rozšíření *supported_versions* = `0x0304`. Pole *version* v záznamu zůstává `0x0303`, to je normální.
- TLS 1.2: pole *version* = `0x0303` a žádné *supported_versions* s 1.3.

V terminálu:

```bash
tshark -r V07.pcap -Y "tls.handshake.type==2" \
  -T fields -e tls.handshake.version -e tls.handshake.extensions.supported_version -e tls.handshake.ciphersuite
```

Názvy polí se mezi verzemi Wiresharku mírně liší, seznam vypíšete `tshark -G fields | grep tls.handshake`.

### 9.2 Doba handshaku

Čas od ClientHello po první šifrovaná aplikační data (`tls.record.content_type == 23`) a po SYN:

```bash
tshark -r V07.pcap -Y "tls.handshake.type==1 || tls.record.content_type==23 || tcp.flags.syn==1 && tcp.flags.ack==0" \
  -T fields -e frame.number -e frame.time_relative -e tls.handshake.type -e tls.record.content_type | head -20
```

Zapište rozdíl časů. V laboratoři bude blízký RTT virtuální sítě, což je jen orientační srovnání TLS 1.2 vs 1.3.

### 9.3 Média: RTP v SRTP

Signalizace je v TLS šifrovaná, takže Wireshark nezná porty RTP. Řešení: *Analyze → Decode As… → UDP port (rozsah 10000–20000, výchozí rozsah `rtp.conf`) → RTP*, případně v *Preferences → Protocols → RTP* povolit heuristiku `rtp_udp`. Hlavičky RTP se pak dekódují, payload zůstane šifrovaný.

```bash
# velikost rámců (L2) a jejich počet
tshark -d udp.port==10000-20000,rtp -r V07.pcap -Y rtp -T fields -e frame.len | sort -n | uniq -c

# toky RTP s jitterem a ztrátami
tshark -d udp.port==10000-20000,rtp -r V07.pcap -q -z rtp,streams

# konverzace UDP (bajty, rámce, doba)
tshark -r V07.pcap -q -z conv,udp
```

Ve Wiresharku: *Telephony → RTP → RTP Streams* (jitter, ztráty), *Statistics → Conversations → UDP* (bajty, doba). Šířku pásma na směr spočtěte z bajtů a doby toku: `bajty × 8 / doba`.

### 9.4 Očekávané velikosti rámců (kontrola modelu, ptime 20 ms)

Rámec L2 = Ethernet 14 B + IP 20 B + UDP 8 B + RTP 12 B + payload + tag SRTP.

| Kodek | Payload | Bez SRTP | SRTP _80 (+10) | SRTP _32 (+4) | GCM (+16) |
|---|---|---|---|---|---|
| G.711 | 160 B | 214 B | 224 B | 218 B | 230 B |
| G.729 | 20 B | 74 B | 84 B | 78 B | 90 B |

Pokud naměříte jiné velikosti, ověřte v SDP hodnotu `ptime` a případné další prvky (RTCP je samostatný tok, telephone-event nebo komfortní šum by se objevily v jiné délce rámce).

### 9.5 Rozbor SIP obsahu v TLS

- **TLS 1.3:** dešifrování pomocí soukromého klíče není možné (klíče relace jsou odvozeny z dočasné výměny). Podle komunitní diskuse Asterisk nepodporuje `SSLKEYLOGFILE`. Spolehněte se na handshake z capture (9.1) a na výpis `pjsip set logger on` pro obsah SIP a SDP.
- **TLS 1.2, jen ladicí průchod mimo měřené varianty:** komunitní postup: omezit cipher na výměnu klíčů RSA (např. `cipher=AES128-SHA` v transportu na obou uzlech), pak v *Edit → Preferences → Protocols → TLS → RSA keys list* přidat IP, port 5061, protokol `sip` a soubor `b.key`. **[OVĚŘIT]** přesný zápis `cipher` na vaší verzi. Ten průchod slouží jen k ukázce a jeho výsledky nemíchejte s měřenými variantami (jiná cipher suite).
- Volitelně: injekce `SSLKEYLOGFILE` přes knihovnu `libsslkeylog` pomocí `LD_PRELOAD` jsem neověřoval. Zkoušejte jen pokud budete mít čas.

---

## 10. Tabulka výsledků (šablona)

| Varianta | TLS | SRTP suite | Kodek | Zvolený cipher TLS | Rámec L2 [B] | Pkt/s | kbit/s na směr (L2) | kbit/s model (L3) | Jitter [ms] | Ztráty | Handshake [ms] | Poznámka |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| V07 | 1.3 | _80 | G.711 | | | | | 84,0 | | | | |

Zapisujte jen to, co jste skutečně naměřil. Pokud kombinace nefunguje (např. suite není nabízena, TLS 1.3 selže), zapište to jako výsledek i s chybou z logu.

Doporučené pořadí: nejprve **přidělená varianta**, pak jedna srovnávací bez SRTP (`media_encryption=no`, stejný kodek) pro určení režie, potom ostatní kombinace podle času.

---

## 11. Repozitář (postupná historie)

Struktura:

```
configs/   pjsip.conf a extensions.conf pro A i B (bez klíčů)
certs/     skript pro generování (bez klíčů a certifikátů)
captures/  V01.pcap … + výřezy logů, CDR, channelstats
docs/      index.html (dokumentace)
README.md  postup nasazení
```

Doporučené commity: základní UDP trunk bez šifrování → TLS 1.2 → SRTP → TLS 1.3 → G.729 → měření jednotlivých variant → doplnění dokumentace. Do `.gitignore` přidejte `*.key`.

---

## 12. Příprava na obhajobu

Živá ukázka (4 min): dvě okna terminálu (A a B) + Wireshark.
1. `pjsip show endpoint to-b-tls13` a ukázat `media_encryption`, kodek.
2. Spustit tcpdump na A, `pjsip set logger on`.
3. `channel originate …`, ukázat v logu SDP s `a=crypto` a `a=rtpmap`.
4. `pjsip show channelstats`, pak v Wiresharku ServerHello (verze TLS, cipher) a RTP toky.
5. Tabulka výsledků a závěr.

Demo video 2 až 3 min nahrajte stejným postupem (OBS). Připravte i hotové `.pcap` pro případ, že živá ukázka selže.

---

## 13. Časté problémy

| Příznak | Pravděpodobná příčina | Kontrola |
|---|---|---|
| `488 Not Acceptable Here` | SRTP nesouhlasí (jedna strana `media_encryption=no`, rozdíl v suite) | `pjsip set logger on`, porovnat `a=crypto` v INVITE a odpovědi |
| TLS handshake selže | CN/SAN neodpovídá jménu, chybí CA, špatný čas | `openssl s_client … -CAfile ca.crt`, `/etc/hosts`, `timedatectl` |
| `method=tlsv1_3` nefunguje | pjproject/OpenSSL v dané verzi | `openssl version`, log Asterisku, zapsat do dokumentace |
| Hovor naváže, ale není RTP | firewall (`ufw`), RTP rozsah | `sudo ufw status`, `rtp.conf` |
| `g729` chybí v `core show codecs` | modul není načten | `module load codec_g729.so` |
| Wireshark nevidí RTP | nezná porty (signalizace je šifrovaná) | Decode As UDP → RTP (9.3) |
| Wireshark neukazuje SIP v TLS 1.3 | očekávané chování | použít logger Asterisku |

---

## 14. Veřejné zdroje

- Asterisk, Secure Calling Tutorial: https://docs.asterisk.org/Deployment/Secure-Calling/Secure-Calling-Tutorial/
- Asterisk, konfigurace res_pjsip: https://docs.asterisk.org/Latest_API/API_Documentation/Module_Configuration/res_pjsip/
- Asterisk Community, `SSLKEYLOGFILE`: https://community.asterisk.org/t/does-asterisk-support-sslkeylogfile/94766
- Asterisk Community, ladění TLS ve Wiresharku: https://community.asterisk.org/t/pjsip-debug-tls-issues-with-wireshark/70230
- Asterisk Community, `method=tlsv1_3`: https://community.asterisk.org/t/please-a-little-help-to-enable-tls1-3-on-pjsip/95832
- Asterisk Community, nejvyšší podporovaná verze TLS: https://community.asterisk.org/t/how-to-configure-pjsip-to-use-maximum-supported-tls-version/100938
- ASTERISK-29017: https://lists.digium.com/pipermail/asterisk-bugs/2020-August/203655.html
- ASTERISK-26190 (suites AES-256, AES-GCM): https://issues-archive.asterisk.org/ASTERISK-26190
- Alpine aports, build flags pro SRTP suites: https://gitlab.alpinelinux.org/alpine/aports/-/issues/11609
- PJSIP, SRTP: https://docs.pjsip.org/en/latest/specific-guides/security/srtp.html
- RFC 7714: https://www.rfc-editor.org/rfc/rfc7714
- asterisk-g72x: http://asterisk.hosting.lv/
- Sangoma G.729: https://www.asterisk.org/?p=8746
- Wireshark TLS: https://wiki.wireshark.org/TLS
