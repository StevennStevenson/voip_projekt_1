# Deník nastavení (A = PCa 192.168.56.10, B = PCb 192.168.56.11)

## Síť a přístup
- Host-only síť 192.168.56.0/24 (hostitel 192.168.56.1), A = .10 (enp0s8), B = .11 (enp0s8), NAT na enp0s3.
- Ping hostitel → A i B: OK. SSH klíčem (ed25519) z Windows na `student@A/B`: OK.
- `sudo` bez hesla pro `student`.

## /etc/hosts (A i B)
```
192.168.56.10 a.lab.test
192.168.56.11 b.lab.test
```
Ověřeno `getent hosts a.lab.test b.lab.test`.

## codec_g729 (A i B)
Příčina chyby `asterisk.h: No such file or directory`: hlavičky Asterisku nejsou v `/usr/include`, jen ve zdrojích.
```bash
cd ~/asterisk-g72x
make distclean
PKG_CONFIG_PATH=/usr/local/lib/pkgconfig ./configure --prefix=/usr --with-bcg729 \
  --with-asterisk-includes=/usr/src/asterisk-22.12.0/include
make
sudo make install            # -> /usr/lib/asterisk/modules/codec_g729.so (stejný adresář jako res_srtp.so)
sudo asterisk -rx "module load codec_g729.so"
```
- `configure`: `Codecs impl: Bcg729`, build s `-DG72X_ASTERISK=160`.
- `ldd codec_g729.so` → `libbcg729.so.0 => /usr/local/lib/libbcg729.so.0`.
- `module show like g729`: `codec_g729.so  g729 Coder/Decoder, based on Bcg729  Running`.
- `core show translation`: řádek i sloupec `g729` přítomen (ulaw → g729 15000 µs, g729 → ulaw 15000 µs).
- `modules.conf`: `autoload=yes`, takže se modul načte i po restartu.

## Moduly a parametry – Asterisk 22.12.0
- `module show like srtp`: `res_srtp.so  Secure RTP (SRTP)  Running` (A i B).
- `module show like pjsip`: `res_pjsip.so`, `res_pjsip_session.so`, `res_pjsip_sdp_rtp.so` Running (51 modulů).
- `config show help res_pjsip transport method`: hodnoty `default, unspecified, tlsv1, tlsv1_1, tlsv1_2, tlsv1_3, sslv2, sslv3, sslv23` (dostupnost závisí na PJSIP).
- Existují parametry transportu: `verify_server`, `verify_client`, `ca_list_file`, `cert_file`, `priv_key_file`, `cipher`.
- Endpoint: `media_encryption` = `no | sdes | dtls`; `srtp_tag_32` (Boolean, default `no`); `media_encryption_optimistic` (Boolean, default `no`).
- Pozn.: pro výběr GCM endpoint žádný parametr nemá. Nabízené suites se musí ověřit v SDP (`a=crypto`) při hovoru.

## Certifikáty (postup kap. 5, generováno na A)
- Před generováním: `timedatectl` na A i B → `System clock synchronized: yes`. `/etc/asterisk/keys` předtím neexistoval. Asterisk běží jako `root`.
- Příkazy přesně podle kap. 5 (CA RSA 4096, uzly RSA 2048, SHA-256, 365 dní, SAN `DNS:a.lab.test` / `DNS:b.lab.test`), navíc `sudo chmod 600 ca.key a.key b.key`.
- `openssl verify -CAfile ca.crt a.crt b.crt` → `a.crt: OK`, `b.crt: OK`.
- Platnost: 2026-11-30 až 2027-11-30, vydavatel `CN = Lab CA`.
- Na A v `/etc/asterisk/keys`: `ca.key ca.crt ca.srl a.key a.csr a.ext a.crt b.key b.csr b.ext b.crt`.
- Přenos na B (`ca.crt`, `b.crt`, `b.key` do `/etc/asterisk/keys/`, vlastník root, `b.key` 600). A nemá SSH klíč pro B, proto šel přenos přes hostitele bez uložení na disk:
  ```powershell
  ssh student@192.168.56.10 "sudo tar -C /etc/asterisk/keys -czf - ca.crt b.crt b.key | base64 -w0"
  # výstup -> na B: echo <base64> | base64 -d | sudo tar -C /etc/asterisk/keys -xzf - --no-same-owner
  ```
  Ručně lze stejně dobře `scp` podle postupu (A → B), pokud má A přístup na B.
- Na B: `openssl verify -CAfile ca.crt b.crt` → `b.crt: OK`. Veřejný klíč z `b.key` se shoduje s `b.crt` (porovnání `sha256sum` výstupů `x509 -pubkey` a `pkey -pubout`).
- Pozor do repozitáře: `*.key` patří do `.gitignore`.

## Konfigurace (postup kap. 6) – 2026-12-03
Výchozí stav po `make samples`: `pjsip.conf` bez aktivních řádků, `extensions.conf` bez kontextů `[internal]` a `[from-a]`. Proto se jen přidávalo na konec, nic se nepřepisovalo.

Zálohy (A i B): `/etc/asterisk/pjsip.conf.orig`, `extensions.conf.orig`, `logger.conf.orig`.

- `pjsip.conf`: na konec doplněn obsah `configs/A/pjsip.conf`, resp. `configs/B/pjsip.conf` (blok `; ===== voip_projekt_1 ...`).
- `extensions.conf`: na konec doplněn `configs/A|B/extensions.conf`.
- `logger.conf`, sekce `[logfiles]`:
  ```
  full => notice,warning,error,verbose,debug      ; přidáno
  console => notice,warning,error,verbose         ; přidáno verbose
  ```
- `rtp.conf` beze změny: `rtpstart=10000`, `rtpend=20000`. `ufw`: inactive. CDR: backend `csv` aktivní (`cdr show status`).
- `sudo systemctl restart asterisk` na A i B.

Kontrola po restartu:
- `pjsip show transports` (A i B): `transport-tls12 tls 0.0.0.0:5061`, `transport-tls13 tls 0.0.0.0:5062`. `ss -ltnp` ukazuje Asterisk na 5061 i 5062.
- `pjsip show endpoints` A: `to-b-tls12` → `sip:b.lab.test:5061`, `to-b-tls13` → `sip:b.lab.test:5062` (NonQual, bez qualify). B: `from-a`, `Match: 192.168.56.10/32`.
- `dialplan show internal` (A): `test`. `dialplan show from-a` (B): `100`.
- `logger show channels`: `/var/log/asterisk/full ... DEBUG NOTICE WARNING ERROR VERBOSE`.

## Kontrola verze TLS (kap. 7) – ověřovací běh, ne důkaz
Z A: `openssl s_client -connect b.lab.test:<port> <verze> -CAfile /etc/asterisk/keys/ca.crt -verify_hostname b.lab.test </dev/null`

| Port | Klient | Výsledek |
|---|---|---|
| 5061 | `-tls1_2` | TLSv1.2, `ECDHE-RSA-AES256-GCM-SHA384`, Verify 0 (ok) |
| 5061 | `-tls1_3` | odmítnuto: `tlsv1 alert protocol version` (alert 70) |
| 5062 | `-tls1_3` | TLSv1.3, `TLS_AES_256_GCM_SHA384`, Verify 0 (ok) |
| 5062 | `-tls1_2` | odmítnuto: `tlsv1 alert protocol version` (alert 70) |

Na Asterisku 22.12.0 tedy `method=tlsv1_2` / `tlsv1_3` drží jen jednu verzi (chování z ASTERISK-29017 se neprojevilo). V `messages.log` na B jsou k odmítnutým pokusům řádky `SSL routines::unsupported protocol`.
Pro důkazový balíček zopakovat ručně a uložit celý výstup (`captures/tls_s_client.txt`).

## Zkušební hovor – ověření funkčnosti, ne měření
A: `channel originate PJSIP/100@to-b-tls13 extension test@internal`, `pjsip set logger on` na A i B, ukončeno po cca 8 s (`hangup request all`). Bez tcpdumpu.
- Kanál `PJSIP/to-b-tls13-00000000` Up, `Milliwatt()`. `pjsip show channelstats`: kodek `ulaw`, RTP tekl oběma směry, 0 ztrát.
- SDP nabídka A (INVITE na `b.lab.test:5062`): `m=audio ... RTP/SAVP 0 101`, `a=crypto:1 AES_CM_128_HMAC_SHA1_80`, **`a=crypto:2 AEAD_AES_128_GCM`**, `a=ptime:20`.
- SDP odpověď B (200 OK): `a=crypto:1 AES_CM_128_HMAC_SHA1_80`, tedy B vybral první nabídnutou suite.
- CDR na B: řádek `ANSWERED`, 8 s, kontext `from-a` (zkušební hovor, při měření ho ignorovat).

### Zjištění k SRTP suites
- GCM build funguje: Asterisk nabízí `AEAD_AES_128_GCM`, ale **až jako druhou** volbu za `_80`. Druhý Asterisk vybere první shodu, takže se reálně použije `_80`.
- `res_pjsip` nemá parametr, který by vybral jen GCM. Varianty V05, V06, V11, V12 proto nejdou nastavit čistě konfigurací. Možnosti: úprava pořadí nabídky ve zdrojích (`res/res_srtp.c`) a nový překlad, nebo zapsat jako zjištění.
- Chování se `srtp_tag_32=yes` (které suites se pak nabízejí) zatím neověřeno.
- V logu SIP je vidět `inline:` klíč SRTP. Proto SDES vyžaduje šifrovanou signalizaci (TLS). Klíče platí jen pro daný hovor.

## Výpadek uzlu A – 2026-12-03
- VM `PC_a` skončila ve stavu *aborted* (log VirtualBoxu useknutý bez vypnutí) a pak zamrzala při startu na `Begin: Loading essential drivers ...`.
- `VBox.log` obou VM: `HM: HMR3Init: Attempting fall back to NEM: AMD-V is not available`. Windows má aktivní hypervisor (Hyper-V / VBS, integrita paměti), takže VirtualBox běží přes Hyper-V (NEM). To je pomalejší a méně stabilní.
- Po opravě obě VM naběhly (jádro `6.8.0-151-generic`), stále v režimu NEM.

## Zkušební běhy podle kap. 8 – ověření postupu, NE měření do výsledků
Cíl: ověřit, že postup z kap. 8 a 9 funguje. Data nejsou určená do tabulky výsledků. Měření se provede znovu ručně.

Postup pro každou variantu přesně podle 8.1–8.5:
1. nastavit `allow` / `srtp_tag_32` / `media_encryption` na obou uzlech,
2. `systemctl restart asterisk` na obou,
3. `truncate full`, `pjsip set logger on`,
4. `tcpdump -i enp0s8 -s 0 -w Vxx.pcap host 192.168.56.11` na A,
5. `channel originate PJSIP/100@to-b-tlsXX extension test@internal`,
6. po 20 s `pjsip show channelstats` na A i B,
7. po skončení hovoru stop tcpdump, výřez logu, CDR.

Výstupy jsou ve složce `overeni/` (mimo repozitář).

| Běh | Endpoint | Nastavení (A i B) | Hovor | ServerHello | Dohodnutá suite (SDP 200 OK) | Rámec RTP L2 | Model L2 |
|---|---|---|---|---|---|---|---|
| V01 | to-b-tls12 | ulaw, sdes | 60 s ANSWERED | 0x0303, cipher 0xc030 | `AES_CM_128_HMAC_SHA1_80` | 224 B | 224 B |
| V07 | to-b-tls13 | ulaw, sdes | 60 s ANSWERED | 0x0303 + supported_version 0x0304, 0x1302 | `AES_CM_128_HMAC_SHA1_80` | 224 B | 224 B |
| V09 | to-b-tls13 | ulaw, sdes, `srtp_tag_32=yes` | 60 s ANSWERED | 0x0304, 0x1302 | `AES_CM_128_HMAC_SHA1_32` | 218 B | 218 B |
| V08 | to-b-tls13 | g729, sdes | 60 s ANSWERED | 0x0304, 0x1302 | `AES_CM_128_HMAC_SHA1_80`, PT 18 G729 | 84 B | 84 B |
| REF | to-b-tls13 | ulaw, `media_encryption=no` | 60 s ANSWERED | 0x0304, 0x1302 | bez SRTP (`RTP/AVP`) | 214 B | 214 B |

0xc030 = `TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384`, 0x1302 = `TLS_AES_256_GCM_SHA384`.

Zjištění z ověřovacích běhů:
- Postup z kap. 8 funguje beze změn. Hovor se sám ukončí po 60 s (`TIMEOUT(absolute)`), CDR `ANSWERED 60 s` na A i B.
- Se `srtp_tag_32=yes` nabízí A: `_32` + `AEAD_AES_128_GCM`. GCM je opět až druhý.
- Velikosti rámců RTP odpovídají přesně tabulce 9.4. Ojediněle se objeví 1 delší rámec (242/246/112 B). Je to první paket nebo telephone-event, ne chyba.
- Kontrola šířky pásma V07 A→B: 671 kB za 59,98 s ≈ 89,5 kbit/s L2 (model 224 B × 50 × 8 = 89,6 kbit/s).
- **Kap. 9.2 – oprava filtru pro TLS 1.3:** šifrované záznamy TLS 1.3 nemají `tls.record.content_type==23`, ale `tls.record.opaque_type==23`. Filtr pro obě verze:
  `"(tcp.flags.syn==1 && tcp.flags.ack==0) || tls.handshake.type==1 || tls.record.content_type==23 || tls.record.opaque_type==23"`.
  Navíc je třeba `-d tcp.port==5061,tls -d tcp.port==5062,tls`, protože tshark porty 5061/5062 sám jako TLS nedekóduje.
- **Kvalita RTP v režimu NEM:** směr A→B má 2999 paketů za 60 s a jitter ~0,4–0,5 ms. Směr B→A má jen ~2800–2880 paketů, max. odstup ~90 ms a průměrný jitter ~4,2–4,7 ms, při 0 ztrátách podle sekvencí (B pakety vůbec neodeslal). Jde nejspíš o plánování virtuálních CPU přes Hyper-V. Před ostrým měřením doporučeno vrátit VirtualBoxu AMD-V, nebo to v dokumentaci uvést jako omezení laboratoře.
- Konfigurace je po bězích vrácena na výchozí stav (V07: `allow=ulaw`, `media_encryption=sdes`, `;srtp_tag_32=yes`), Asterisk restartován. V CDR (`Master.csv`) na A i B zůstaly zkušební řádky z 3. 12. 2026 21:46–21:53.
