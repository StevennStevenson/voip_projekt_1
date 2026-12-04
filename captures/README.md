# Captures a důkazy

Jedna varianta = jedna složka `Vxx/` se soubory se stejnou předponou.

| Soubor | Obsah |
|---|---|
| `Vxx.pcap` | tcpdump na A (`host 192.168.56.11`), spuštěný před hovorem |
| `Vxx_sip_A.log` | výřez `/var/log/asterisk/full` s INVITE / 200 OK (`a=crypto`, `a=rtpmap`, `a=ptime`) |
| `Vxx_cdr_A.csv`, `Vxx_cdr_B.csv` | řádek hovoru z `Master.csv` |
| `Vxx_channelstats_A.txt`, `..._B.txt` | `pjsip show channelstats` cca 20 s po začátku hovoru |

Postup měření: `docs/mereni-postup.md`, kap. 8.

## Původ dat (4. 12. 2026)

| Složka | TLS | SRTP | Kodek | Poznámka |
|---|---|---|---|---|
| `V07/` | 1.3 | `_80` | G.711 | hlavní varianta (demo) |
| `V01/` | 1.2 | `_80` | G.711 | |
| `V09/` | 1.3 | `_32` | G.711 | |
| `REF-711/` | 1.3 | bez | G.711 | |
| `REF-729/` | 1.3 | bez | G.729 | |
| `V08/` | 1.3 | `_80` | G.729 | |
| `V10/` | 1.3 | `_32` | G.729 | |
| `handshake/HS-V07-1..5`, `HS-V01-1..5` | 1.3 / 1.2 | – | – | jen TCP 5061/5062, restart obou uzlů před každým během |

Všechny běhy podle `docs/navod-rucni-mereni.md`: cílená změna `pjsip.conf` na A i B, restart, tcpdump, hovor 60 s, `channelstats` během hovoru, SIP log, CDR.
Pozor: `*_sip_*.log` obsahují `inline:` klíče SRTP. To je v pořádku (jednorázové klíče z laboratoře), ale je to i důkaz, proč SDES vyžaduje TLS.
