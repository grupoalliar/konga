# Certificados SSL locais

Arquivos `.key`, `.crt` e `.csr` **não são versionados** — configure via env vars `SSL_KEY_PATH` e `SSL_CRT_PATH`.

## Gerar certificado self-signed (dev)

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout server.key -out server.crt \
  -subj "/CN=localhost"
```

Depois:

```bash
export SSL_KEY_PATH="$(pwd)/certs/server.key"
export SSL_CRT_PATH="$(pwd)/certs/server.crt"
```
