# konga — triagem de leaks (gitleaks)

**Branch:** `hotfix/security-leaks`  
**Base:** `master`  
**Scan:** working tree, gitleaks 8.30.1 (2026-06-11)  
**Achados gitleaks:** 2

---

## Resumo executivo

| Veredito | Detalle |
|----------|---------|
| **Leaks reais** | **2** |
| **Falsos positivos** | **0** |
| **Rotação** | **Alta** — chave privada SSL + JWT secret Konga |

> Konga UI admin para Kong Gateway. Credenciais versionadas apesar de `.gitignore` ter `/certs/` (commit anterior ao ignore).

---

## Triagem por achado

| # | Arquivo | Regra | Veredito | Explicação |
|---|---------|-------|----------|------------|
| 1 | `certs/server.key:1` | private-key | **Real** | RSA private key self-signed (`CN=localhost`, gerado 2009) |
| 2 | `config/jwt.js:5` | generic-api-key | **Real** | `TOKEN_SECRET` hardcoded (`8fe171f3-...`) |

### Contexto

| Credencial | Uso runtime | Observação |
|------------|-------------|------------|
| `server.key` | SSL Konga via `SSL_KEY_PATH` | Cert dev localhost — ainda expõe chave privada |
| `jwt.secret` | Config Sails (`config/jwt.js`) | `Token.js` já usa `process.env.TOKEN_SECRET` — valor em `jwt.js` era fallback morto mas versionado |

Arquivos relacionados removidos do Git: `server.crt`, `server.csr` (mesmo par SSL).

---

## Ações nesta branch

- [x] Remover `certs/server.key`, `server.crt`, `server.csr` do repositório
- [x] `certs/README.md` — instruções para gerar certs locais
- [x] `config/jwt.js` — ler `process.env.TOKEN_SECRET` (sem fallback hardcoded)
- [x] `.gitignore` — `/certs/*` com exceção `README.md`
- [x] Documentação de triagem

---

## Plano de rotação (pós-merge)

### SSL (`server.key`)

1. Se cert/key expostos alguma vez usados fora de dev local → tratar como comprometidos.
2. Gerar novo par SSL no ambiente de deploy (ou usar cert gerenciado pelo ingress/LB).
3. Configurar `SSL_KEY_PATH` / `SSL_CRT_PATH` via Secret Manager ou volume K8s — **não** commitar.

### JWT Konga (`TOKEN_SECRET`)

1. Gerar novo `TOKEN_SECRET` (256-bit+ ou UUID v4).
2. Atualizar env var nos deploys (Docker, Helm `config.token_secret`, Cloud Build).
3. **Invalidará** sessões JWT ativas da UI Konga — usuários precisam re-login.
4. Confirmar `TOKEN_SECRET` setado em prod/staging (não depender de fallback `oursecret` em `Token.js`).

### Pós-merge checklist

- [ ] Konga sobe com `TOKEN_SECRET` + SSL paths configurados
- [ ] Login admin UI funciona
- [ ] Re-scan gitleaks → 0 leaks reais
- [ ] (Backlog) Reescrever histórico Git (`git filter-repo` / BFG)
