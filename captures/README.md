# Captures a důkazy

Jedna varianta = jedna sada souborů se stejnou předponou.

| Soubor | Obsah |
|---|---|
| `Vxx.pcap` | tcpdump na A (`host 192.168.56.11`), spuštěný před hovorem |
| `Vxx_sip_A.log` | výřez `/var/log/asterisk/full` s INVITE / 200 OK (`a=crypto`, `a=rtpmap`, `a=ptime`) |
| `Vxx_cdr_A.csv`, `Vxx_cdr_B.csv` | řádek hovoru z `Master.csv` |
| `Vxx_channelstats_A.txt`, `..._B.txt` | `pjsip show channelstats` cca 20 s po začátku hovoru |
| `tls_s_client.txt` | výstup 4× `openssl s_client` (5061/5062 × TLS 1.2/1.3) |

Postup měření: `docs/mereni-postup.md`, kap. 8.
