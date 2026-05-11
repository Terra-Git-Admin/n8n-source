# n8n — project quick map

This is the n8n Community Edition monorepo (Vue 3 frontend + Node/Express backend, pnpm workspaces). The full developer guide is imported at the bottom via `@AGENTS.md`.

## What we use this clone for

This particular checkout is being self-hosted for a small team:
- **Now:** Running `docker.n8n.io/n8nio/n8n:latest` (official image) on the owner's Macbook (`192.168.31.205:5678`), accessed by teammates over the LAN. Data persisted in a Docker volume `n8n_data`. Env config in `~/.n8n.env` (includes `N8N_ENCRYPTION_KEY` — keep safe).
- **Later:** the same image + the `n8n_data` volume will be moved to a Ubuntu server.
- **Source builds:** `pnpm build:docker` produces `n8nio/n8n:local` for when we add custom FE tweaks or connectors. Requires Node 22 LTS — install via `brew install fnm && fnm install 22` (Homebrew Node 25 breaks sqlite3 native build).

## Stack

- Frontend: Vue 3 + Vite + Pinia, full SPA in `packages/frontend/editor-ui/`. Built into `dist/` and **auto-served by the CLI** at `/`. No separate web server needed.
- Backend: Node.js 22.16+ + Express + TypeORM (`packages/cli/`).
- Built-in nodes: `packages/nodes-base/` (~400 connectors).
- Config: every env var is declared as an `@Env()` decorator in `packages/@n8n/config/src/configs/*.config.ts`.
- Default port: `5678`. Default data dir: `~/.n8n/` (sqlite + binary_data + settings).

## Key paths

| Need | Path |
|---|---|
| Run scripts (root) | [package.json](package.json) — `pnpm build`, `pnpm build:docker`, `pnpm dev`, `pnpm dev:fe`, `pnpm dev:be` |
| Backend entry | [packages/cli/bin/n8n](packages/cli/bin/n8n) |
| Frontend SPA | [packages/frontend/editor-ui/](packages/frontend/editor-ui/) |
| Add a connector | [packages/nodes-base/nodes/](packages/nodes-base/nodes/) |
| Env var schema | [packages/@n8n/config/src/configs/](packages/@n8n/config/src/configs/) |
| DB schema / migrations | [packages/@n8n/db/](packages/@n8n/db/) |
| Production Dockerfile | [docker/images/n8n/Dockerfile](docker/images/n8n/Dockerfile) |
| Image build driver | [scripts/dockerize-n8n.mjs](scripts/dockerize-n8n.mjs) — overrides via `IMAGE_BASE_NAME`, `IMAGE_TAG` |
| Local env template | [.env.local.example](.env.local.example) |

## Common commands

```bash
# Toolchain (one-time on macOS, since Homebrew Node has no corepack)
npm install -g pnpm@10.32.1

# Install + build
pnpm install
pnpm build:docker > build.log 2>&1   # produces n8nio/n8n:local

# Fast iteration (no Docker)
pnpm dev:fe       # frontend hot reload
pnpm dev:be       # backend hot reload (requires N8N_ENCRYPTION_KEY env)

# Run the deployed image (Mac LAN) — use official image until Node 22 is set up
docker volume create n8n_data
docker run -d --name n8n --restart unless-stopped \
  -p 5678:5678 --env-file ~/.n8n.env \
  -e N8N_HOST=<mac-lan-ip> \
  -e WEBHOOK_URL=http://<mac-lan-ip>:5678/ \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n:latest
# N8N_SECURE_COOKIE=false must be set in ~/.n8n.env for plain HTTP LAN access

# Once Node 22 is set up (fnm), build a custom image from source:
# fnm exec --using=22 -- npm_config_user_agent="pnpm/10.32.1 npm/? node/v22 darwin arm64" pnpm build:docker
# Then replace docker.n8n.io/n8nio/n8n:latest with n8nio/n8n:local in the run command
```

## Customization workflow

1. Iterate locally with `pnpm dev:fe` / `pnpm dev:be` (hot reload, separate `~/.n8n-dev` if you set `N8N_USER_FOLDER`).
2. When ready to ship: `pnpm build:docker`, then `docker stop n8n && docker rm n8n` and re-run the `docker run`. The `n8n_data` volume is preserved across image rebuilds.

## Migration to Ubuntu (high-level)

`docker stop n8n` → tar the `n8n_data` volume → rsync to server → either rebuild the image on the server or push to a registry (do **not** `docker save` across architectures — Mac is ARM64) → start with the **same `N8N_ENCRYPTION_KEY`** (otherwise stored credentials become unreadable).

---

@AGENTS.md

