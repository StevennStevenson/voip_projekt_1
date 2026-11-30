# Certifikáty

Vlastní CA + certifikát pro každý uzel. Generuje se na A, na B se kopírují `ca.crt`, `b.crt`, `b.key`.
Jméno v SAN musí sedět s adresou v `contact=` (jinak selže `verify_server`).

Klíče ani certifikáty nejsou v repu (`.gitignore`).

## Na uzlu A

```bash
sudo mkdir -p /etc/asterisk/keys && cd /etc/asterisk/keys

# CA
sudo openssl genrsa -out ca.key 4096
sudo openssl req -x509 -new -key ca.key -sha256 -days 365 -subj "/CN=Lab CA" -out ca.crt

# uzel A
sudo openssl genrsa -out a.key 2048
sudo openssl req -new -key a.key -subj "/CN=a.lab.test" -out a.csr
echo "subjectAltName=DNS:a.lab.test" | sudo tee a.ext
sudo openssl x509 -req -in a.csr -CA ca.crt -CAkey ca.key -CAcreateserial -days 365 -sha256 -extfile a.ext -out a.crt

# uzel B
sudo openssl genrsa -out b.key 2048
sudo openssl req -new -key b.key -subj "/CN=b.lab.test" -out b.csr
echo "subjectAltName=DNS:b.lab.test" | sudo tee b.ext
sudo openssl x509 -req -in b.csr -CA ca.crt -CAkey ca.key -CAcreateserial -days 365 -sha256 -extfile b.ext -out b.crt

sudo chmod 600 ca.key a.key b.key
```

## Kontrola

```bash
sudo openssl verify -CAfile ca.crt a.crt b.crt          # a.crt: OK, b.crt: OK
sudo openssl x509 -in b.crt -noout -subject -ext subjectAltName
```

## Na uzel B

`ca.crt`, `b.crt`, `b.key` do `/etc/asterisk/keys/` (vlastník root, `b.key` s právy 600), např. přes `scp`.

```bash
sudo openssl verify -CAfile ca.crt b.crt                  # b.crt: OK
```
