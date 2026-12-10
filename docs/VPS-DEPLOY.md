# Imoveis DI — Deploy na VPS (referência)

> **Status: desativado em 2026-12-10.** O container e a imagem foram removidos da VPS do homelab.
> Este documento descreve como o projeto rodava ali, para reativar se necessário.
> O guia genérico (systemd + Caddy) está em [deploy.md](deploy.md). O que rodou de fato foi Docker Compose + Cloudflare Tunnel, descrito abaixo.

> Este repositório é **público**: nunca commite `.env` nem bancos (`data/`, `*.db`).

## Estado de produção

O banco (`data/imoveis.db`, `data/imoveis_clean.db`) e o `.env` não estão no git. Estão num arquivo privado do dono, guardado fora do repositório: `imoveis-di-final-2026-12-10.tar.gz`, com os caminhos `imoveis-di/.env` e `imoveis-di/data/`.

## Como rodava

| Item | Valor |
|---|---|
| Código | `/home/shibby/imoveis-di` (clone deste repo) |
| Container | `imoveis-di`, build local via `docker-compose.yml` |
| Porta | host `8001` → container `8000` (uvicorn) |
| Dados | `./data` → `/data` no container (`WORKSPACE` aponta para o `.db` lá dentro) |
| Exposição | Cloudflare Tunnel: `imoveis.mjflab.dev` → `http://localhost:8001` |
| Imagem | ~2,3 GB, por causa do Chromium do Playwright usado nos scrapers |

### `.env` (somente as chaves)

```
WORKSPACE=/data/imoveis.db
SESSION_SECRET=   # python3 -c "import secrets; print(secrets.token_hex(32))"
ENV=production
```

## Reativar

```bash
cd /home/shibby && git clone git@github.com:shibbys/imoveis-di-v2.git imoveis-di && cd imoveis-di
tar xzf /caminho/imoveis-di-final-2026-12-10.tar.gz -C /home/shibby   # restaura .env e data/
docker compose up -d --build
curl -fsS -o /dev/null -w '%{http_code}\n' localhost:8001/
```

Depois, recrie no Cloudflare Tunnel o hostname `imoveis.mjflab.dev` → `http://localhost:8001`.

A porta fica presa ao `127.0.0.1`, e o acesso público passa só pelo túnel. Não há backup automático configurado. Se voltar a usar, adicione um snapshot do SQLite com a API `.backup` (não use `cp` com o app rodando).
