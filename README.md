# Asterisk trunk s TLS a SRTP

Téma: trunk mezi dvěma ústřednami Asterisk, šifrovaná signalizace (TLS 1.2 / 1.3) a média (SRTP).
Porovnávají se kombinace verze TLS × SRTP crypto suite × kodek (G.711 / G.729).

Autoři: Štěpán Šimeček (SIM0445), Václav Jáchym (JAC0039)

Přidělená varianta: **V__** (doplnit). Hlavní a předváděná varianta: **V07** (TLS 1.3, `AES_CM_128_HMAC_SHA1_80`, G.711).

Webová dokumentace: https://stevennstevenson.github.io/voip_projekt_1/ (zdroj `docs/index.html`)

## Laboratoř

| Uzel | Hostname | IP (host-only) | Role |
|---|---|---|---|
| A | `a.lab.test` | 192.168.56.10 | volající, capture (tcpdump) |
| B | `b.lab.test` | 192.168.56.11 | volaný, `Milliwatt()` 1004 Hz |

- VirtualBox, 2× Ubuntu Server 24.04, adaptér 1 NAT (internet), adaptér 2 host-only (měření).
- Asterisk 22.12.0 ze zdrojů, sestaven s `-DENABLE_SRTP_AES_GCM`.
- OpenSSL 3.0.13, libsrtp2 2.5.0.
- G.729: bcg729 1.1.2 + asterisk-g72x (`codec_g729.so`).

B poslouchá na dvou TLS portech: **5061 = TLS 1.2**, **5062 = TLS 1.3**. A má na každý port jeden endpoint (`to-b-tls12`, `to-b-tls13`).

## Matice variant

| TLS | SRTP suite | G.711 | G.729 |
|---|---|---|---|
| 1.2 | `AES_CM_128_HMAC_SHA1_80` | V01 | V02 |
| 1.2 | `AES_CM_128_HMAC_SHA1_32` | V03 | V04 |
| 1.2 | `AEAD_AES_128_GCM` | V05 | V06 |
| 1.3 | `AES_CM_128_HMAC_SHA1_80` | V07 | V08 |
| 1.3 | `AES_CM_128_HMAC_SHA1_32` | V09 | V10 |
| 1.3 | `AEAD_AES_128_GCM` | V11 | V12 |

Kodek = `allow=` v endpointu, suite `_32` = `srtp_tag_32=yes`. Mění se vždy na **obou** uzlech, potom restart Asterisku na obou.

## Struktura

```
configs/A/      pjsip.conf, extensions.conf, logger.conf.diff, rtp.conf, hosts, verze SW (uzel A)
configs/B/      totéž pro uzel B
certs/          postup generování certifikátů (bez klíčů a certifikátů)
captures/       měření: Vxx/ a REF-*/ (pcap, SIP log, CDR, channelstats), handshake/
docs/           webová dokumentace (index.html, img/, video/), postup měření, deník, návod
```

## Nasazení (stručně)

1. Asterisk ze zdrojů na A i B (`make install`, `make samples` jen jednou, `make config`, `ldconfig`).
2. `/etc/hosts` na obou uzlech: `a.lab.test`, `b.lab.test`.
3. Certifikáty na A podle `certs/README.md`, na B zkopírovat `ca.crt`, `b.crt`, `b.key`.
4. Konfigurace z `configs/A` a `configs/B` do `/etc/asterisk/`, `sudo systemctl restart asterisk`.
5. Kontrola: `pjsip show transports`, `pjsip show endpoints`.
6. Test verze TLS z A: `openssl s_client -connect b.lab.test:5061 -tls1_2 -CAfile /etc/asterisk/keys/ca.crt`.
7. Hovor z A: `channel originate PJSIP/100@to-b-tls13 extension test@internal`.

Podrobný postup: `docs/mereni-postup.md`, skutečně provedené kroky: `docs/denik-nastaveni.md`, měření krok za krokem: `docs/navod-rucni-mereni.md`.

## Stav

- [x] Asterisk, SRTP (GCM v buildu), G.729 na A i B
- [x] Certifikáty (CA, A, B)
- [x] Konfigurace pjsip / dialplan, logger, kontrola TLS verzí (5061 jen 1.2, 5062 jen 1.3)
- [x] Měření V01, V07, V08, V09, V10, REF-711, REF-729, handshake 5× TLS 1.2 a 5× TLS 1.3
- [x] Webová dokumentace s výsledky, demo video (`docs/video/demo-V07.mp4`)
- [ ] GCM (V05, V06, V11, V12): Asterisk ho nabízí až jako druhou suite, konfigurací nejde upřednostnit (zjištění)
- [ ] Doplnit přidělenou variantu

Soukromé klíče (`*.key`) nejsou v repozitáři.
