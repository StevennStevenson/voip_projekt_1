# Ruční měření a nahrání ukázky – krok za krokem

Ukázková dvojice: **V07** (TLS 1.3, SRTP `_80`, G.711) a **V01** (TLS 1.2, SRTP `_80`, G.711).
Obě varianty mají stejnou konfiguraci, liší se jen endpoint (`to-b-tls13` / `to-b-tls12`), takže se mezi nimi nic nepřepíná.
Je-li přidělená varianta jiná, změň ji podle kroku 4.1.

---

## 0. Co potřebuješ

| Co | Kde |
|---|---|
| Spuštěné VM `PC_a` a `PCb` (VirtualBox) | hostitel |
| Windows Terminal (nebo PowerShell) s 5 okny/záložkami SSH | hostitel |
| Wireshark 4.x (včetně tsharku) | hostitel |
| OBS Studio (nahrávání obrazovky) | hostitel |
| Složka `C:\Users\stepa\Documents\voip_projekt_1` | hostitel |

Rozložení oken (doporučuju pojmenovat záložky):

| Okno | Příkaz pro připojení | K čemu |
|---|---|---|
| **A-dump** | `ssh student@192.168.56.10` | tcpdump |
| **A-cli** | `ssh student@192.168.56.10`, pak `sudo asterisk -rvvv` | konzole Asterisku A, originate, SIP log |
| **A-sh** | `ssh student@192.168.56.10` | ukládání výstupů |
| **B-cli** | `ssh student@192.168.56.11`, pak `sudo asterisk -rvvv` | konzole Asterisku B, SIP log |
| **B-sh** | `ssh student@192.168.56.11` | ukládání výstupů |

Pozn.: VirtualBox teď běží přes Hyper-V (NEM). Velikosti paketů to neovlivní, jitter ve směru B→A ale bude horší (viz deník). Pro čistší jitter vypni před měřením Hyper-V / integritu paměti.

---

## 1. Kontrola laboratoře (jednou, před vším)

V **A-sh**:
```bash
ping -c 2 b.lab.test
timedatectl | grep synchronized
sudo asterisk -rx "pjsip show transports"
sudo asterisk -rx "pjsip show endpoints"
sudo asterisk -rx "pjsip show endpoint to-b-tls13" | grep -E "media_encryption |allow |srtp_tag_32 |transport "
```
Očekávám: `transport-tls12` na 5061, `transport-tls13` na 5062, endpointy `to-b-tls12` a `to-b-tls13`, `media_encryption : sdes`, `allow : (ulaw)`, `srtp_tag_32 : false`.

V **B-sh**:
```bash
sudo asterisk -rx "pjsip show endpoints"
grep -nE '^(allow|media_encryption|;?srtp_tag_32)=' /etc/asterisk/pjsip.conf
```

---

## 2. Test verze TLS (jednou)

V **A-sh**:
```bash
mkdir -p ~/mereni && cd ~/mereni
for t in "5061 -tls1_2" "5061 -tls1_3" "5062 -tls1_3" "5062 -tls1_2"; do
  set -- $t
  echo "===== port $1 $2" | tee -a tls_s_client.txt
  openssl s_client -connect b.lab.test:$1 $2 -CAfile /etc/asterisk/keys/ca.crt </dev/null 2>&1 | tee -a tls_s_client.txt | grep -E "^New,|alert"
done
```
Očekávám: 5061 + 1.2 → `New, TLSv1.2, Cipher is ECDHE-RSA-AES256-GCM-SHA384`, 5061 + 1.3 → `alert protocol version` + `New, (NONE)`, 5062 + 1.3 → `New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384`, 5062 + 1.2 → `alert protocol version` + `New, (NONE)`.

Pozn.: u TLS 1.3 OpenSSL 3.0 nevypisuje blok `SSL-Session` (`Protocol :`, `Cipher :`), proto se hledá řádek `New,`. U odmítnutého spojení je `Protocol : TLSv1.2` jen verze, kterou klient zkoušel. Důkazem odmítnutí je alert 70 a `Cipher : 0000`.

---

## 3. Měření jedné varianty (V07)

### 3.1 Restart a čistý log
Nejdřív v **A-cli** a **B-cli** ukonči konzoli Asterisku příkazem `exit` (nebo `Ctrl+C`). **Ne `Ctrl+Z`:** uspaná konzole (`rasterisk`, stav `Stopped`) zablokuje nový start Asterisku (`/usr/sbin/asterisk already running`, pak `Unable to connect … asterisk.ctl`). Náprava: `jobs`, `kill %1` (nebo `sudo pkill -9 -f '^rasterisk'`), pak znovu restart.

V **A-sh** i **B-sh**:
```bash
sudo systemctl restart asterisk
sudo truncate -s 0 /var/log/asterisk/full
```
Po restartu znovu otevři konzole: **A-cli** a **B-cli** → `sudo asterisk -rvvv`.

### 3.2 Zapnout SIP logger
V **A-cli** i **B-cli**:
```
pjsip set logger on
```

### 3.3 Spustit capture (před hovorem!)
V **A-dump**:
```bash
mkdir -p ~/mereni && cd ~/mereni
sudo tcpdump -i enp0s8 -s 0 -w V07.pcap host 192.168.56.11
```

### 3.4 Hovor
V **A-cli**:
```
channel originate PJSIP/100@to-b-tls13 extension test@internal
```
V A-cli i B-cli proběhne INVITE / 200 OK se SDP (řádky `a=crypto`, `a=rtpmap`, `a=ptime`). Hovor běží 60 s a sám skončí.

### 3.5 Za běhu (cca po 20 s)
**Pozor:** oba `channelstats` musí proběhnout, dokud hovor běží (60 s od 200 OK). Po zavěšení vrátí Asterisk `No objects found.` a soubor je prázdný. Příkazy si napiš do A-sh a B-sh předem a Enter dej mezi 15. a 40. sekundou hovoru. Aktivní hovor ověříš přes `sudo asterisk -rx "core show channels"`, kde musí být `1 active call`.

V **A-sh**:
```bash
cd ~/mereni
sudo asterisk -rx "pjsip show channelstats" | tee V07_channelstats_A.txt
sudo asterisk -rx "core show channels verbose" | tee V07_channels_A.txt
```
V **B-sh**:
```bash
mkdir -p ~/mereni && cd ~/mereni
sudo asterisk -rx "pjsip show channelstats" | tee V07_channelstats_B.txt
```

### 3.6 Po skončení hovoru
V **A-dump**: `Ctrl+C`, pak `sudo chown student: V07.pcap`.

V **A-sh**:
```bash
sudo grep -E 'INVITE sip|SIP/2.0 [0-9]{3}|m=audio|a=crypto|a=rtpmap|a=ptime' /var/log/asterisk/full > V07_sip_A.log
sudo tail -1 /var/log/asterisk/cdr-csv/Master.csv > V07_cdr_A.csv
cat V07_sip_A.log V07_cdr_A.csv
```
V **B-sh**:
```bash
sudo grep -E 'INVITE sip|SIP/2.0 [0-9]{3}|m=audio|a=crypto|a=rtpmap|a=ptime' /var/log/asterisk/full > V07_sip_B.log
sudo tail -1 /var/log/asterisk/cdr-csv/Master.csv > V07_cdr_B.csv
```

### 3.7 Druhá varianta (V01)
Zopakuj 3.1–3.6, jen:
- capture: `-w V01.pcap`,
- hovor: `channel originate PJSIP/100@to-b-tls12 extension test@internal`,
- soubory: `V01_*`.

---

## 4. Přepnutí na jinou variantu (když je potřeba)

### 4.1 Co se mění (vždy na A i B, na A u obou endpointů)
```bash
sudo nano /etc/asterisk/pjsip.conf      # blok "voip_projekt_1" na konci souboru
```

| Varianta | `allow=` | `srtp_tag_32` | Endpoint pro originate |
|---|---|---|---|
| V01 | `ulaw` | `;srtp_tag_32=yes` (vypnuto) | `to-b-tls12` |
| V03 | `ulaw` | `srtp_tag_32=yes` | `to-b-tls12` |
| V02 / V04 | `g729` | vypnuto / zapnuto | `to-b-tls12` |
| V07 | `ulaw` | vypnuto | `to-b-tls13` |
| V09 | `ulaw` | zapnuto | `to-b-tls13` |
| V08 / V10 | `g729` | vypnuto / zapnuto | `to-b-tls13` |
| srovnání bez SRTP | `ulaw` | – , `media_encryption=no` | `to-b-tls13` |

V05/V06/V11/V12 (GCM) nejdou nastavit konfigurací (GCM se nabízí až jako druhý, viz deník).

### 4.2 Kontrola a restart (A i B)
```bash
grep -nE '^(allow|media_encryption|;?srtp_tag_32)=' /etc/asterisk/pjsip.conf
sudo systemctl restart asterisk
```

### 4.3 Po měření vrátit výchozí stav
`allow=ulaw`, `media_encryption=sdes`, `;srtp_tag_32=yes` na A i B, restart.

---

## 5. Přenos na hostitele

V PowerShellu na hostiteli:
```powershell
cd "C:\Users\stepa\Documents\voip_projekt_1\captures"
```
```powershell
scp "student@192.168.56.10:mereni/*" .
```
```powershell
scp "student@192.168.56.11:mereni/*" .
```

---

## 6. Rozbor ve Wiresharku

Otevři `V07.pcap`. Nastavení dekódování (jednou, Wireshark si ho pamatuje):
- **TLS:** filtr `tcp.port==5062`, klik na první paket → *Analyze → Decode As…* → sloupec **Value**: vybrat `5062` (ne náhodný port klienta, např. 43915) → sloupec **Current**: `TLS`. Tlačítkem **+** druhý řádek `5061` → `TLS`. **Save**, **OK**. Rozsah portů Decode As neumí, co řádek, to jeden port.
- **RTP:** *Analyze → Enabled Protocols…* → hledat `rtp_udp` → zaškrtnout → **OK** (heuristika najde RTP na libovolném UDP portu).
- Kontrola: ve sloupci *Protocol* je `TLSv1.3` / `TLSv1.2` a `RTP` místo `TCP` / `UDP`.

| Co hledám | Kde ve Wiresharku |
|---|---|
| Verze TLS | filtr `tls.handshake.type == 2` → ServerHello → *Extension: supported_versions* = `TLS 1.3 (0x0304)`. U TLS 1.2 rozšíření chybí a `Version: TLS 1.2 (0x0303)`. |
| TLS cipher | tamtéž, *Cipher Suite* (1.3: `TLS_AES_256_GCM_SHA384`, 1.2: `TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384`) |
| Šifrovaný SIP | filtr `sip` → nic. Signalizace je jen `TLS Application Data`. |
| RTP toky, jitter, ztráty | *Telephony → RTP → RTP Streams* |
| Velikost paketu | filtr `rtp`, sloupec *Length* |
| Šířka pásma | *Statistics → Conversations → UDP* → bajty a doba toku, `bajty × 8 / doba` |
| Doba handshaku | čas SYN → ClientHello → první Application Data |

Totéž v terminálu (PowerShell, `$ts = "$env:ProgramFiles\Wireshark\tshark.exe"`):
```powershell
& $ts -r V07.pcap -d tcp.port==5061,tls -d tcp.port==5062,tls -Y "tls.handshake.type==2" -T fields -e tls.handshake.version -e tls.handshake.extensions.supported_version -e tls.handshake.ciphersuite
```
```powershell
& $ts -r V07.pcap -d tcp.port==5061,tls -d tcp.port==5062,tls -Y "(tcp.flags.syn==1 && tcp.flags.ack==0) || tls.handshake.type==1 || tls.record.content_type==23 || tls.record.opaque_type==23" -T fields -e frame.time_relative -e tls.handshake.type
```
```powershell
& $ts -d udp.port==10000-20000,rtp -r V07.pcap -Y "rtp" -T fields -e frame.len | Group-Object | Sort-Object Count -Descending | Select-Object Count, Name -First 3
```
```powershell
& $ts -d udp.port==10000-20000,rtp -r V07.pcap -q -z rtp,streams
```
```powershell
& $ts -r V07.pcap -q -z conv,udp
```

---

## 7. Co v měření hledám (podstata)

1. **Skutečná verze TLS = konfigurace.** ServerHello (`0x0304` = 1.3) a `openssl s_client`: port 5061 jen 1.2, 5062 jen 1.3.
2. **Signalizace je šifrovaná.** Ve Wiresharku není SIP vidět. SDP (`a=crypto`) je jen v logu Asterisku. Klíč SRTP (`inline:`) jde v SDP, proto SDES bez TLS nedává smysl.
3. **Dohodnutá SRTP suite.** `a=crypto` v odpovědi **200 OK** (log B / A). Nabídka je `_80` (nebo `_32`) + `AEAD_AES_128_GCM`, odpověď vybere první. `m=audio … RTP/SAVP` (se SRTP) vs `RTP/AVP` (bez).
4. **Kodek a ptime.** `a=rtpmap:0 PCMU/8000` (G.711) nebo `18 G729/8000`, `a=ptime:20` → 50 paketů/s.
5. **Velikost rámce = model.** Délka rámce dokládá délku autentizačního tagu SRTP:

   | Kodek | bez SRTP | `_80` | `_32` |
   |---|---|---|---|
   | G.711 | 214 B | 224 B | 218 B |
   | G.729 | 74 B | 84 B | 78 B |

6. **Šířka pásma na směr.** L2: 224 B × 50 × 8 = 89,6 kbit/s (V07/V01), L3 model 84,0 kbit/s. Relativní režie SRTP: G.711 +5 %, G.729 +16,7 %.
7. **Kvalita.** Ztráty, jitter (RTP Streams, `channelstats`). Pozor na směr B→A v režimu NEM.
8. **Doba handshaku TLS 1.2 vs 1.3.** 1.2 = 2 RTT, 1.3 = 1 RTT. V laboratoři jen orientačně (ms).
9. **CDR.** `ANSWERED`, 60 s na A i B.

### Šablona řádku tabulky
| Varianta | TLS | Cipher TLS | SRTP suite | Kodek | Rámec L2 | Pkt/s | kbit/s A→B (L2) | kbit/s B→A (L2) | Jitter | Ztráty | Handshake | Pozn. |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| V07 | | | | | | | | | | | | |
| V01 | | | | | | | | | | | | |

---

## 8. Demo video (2–3 min, OBS)

Příprava: OBS → *Zdroj: Snímání obrazovky*, okna srovnaná vedle sebe (A-cli, B-cli, A-dump, Wireshark). Před nahráváním proveď 3.1 a 3.2, ať video začíná rovnou ukázkou.

| Čas | Co ukázat | Příkaz / akce |
|---|---|---|
| 0:00–0:20 | Topologie a varianta | říct: A 192.168.56.10 → B 192.168.56.11, V07 = TLS 1.3, SRTP `_80`, G.711 |
| 0:20–0:45 | Konfigurace | A-cli: `pjsip show endpoint to-b-tls13` → `media_encryption`, `allow`, `transport`; `pjsip show transports` |
| 0:45–1:05 | Verze TLS | A-sh: `openssl s_client` na 5062 s `-tls1_3` (OK) a `-tls1_2` (alert) |
| 1:05–1:50 | Živý hovor | A-dump: tcpdump; A-cli: `channel originate PJSIP/100@to-b-tls13 extension test@internal`; ukázat v logu `a=crypto` a `a=rtpmap` v INVITE i 200 OK; `pjsip show channelstats` |
| 1:50–2:40 | Wireshark | otevřít `V07.pcap`: ServerHello (`supported_versions 0x0304`, cipher), filtr `sip` je prázdný, RTP Streams, délka rámce 224 B |
| 2:40–3:00 | Závěr | velikost rámce sedí s modelem (+10 B tag `_80`), TLS 1.3 potvrzené handshakem |

Druhá dvojice (V01) ve videu stačí zkráceně: originate na `to-b-tls12` a ServerHello bez `supported_versions` (TLS 1.2).

Tip: zálohou pro živou obhajobu jsou hotové `V07.pcap` a `V01.pcap` v `captures/`.
