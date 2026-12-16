# Agentic Containers

Standalone Docker container manager for isolated dev environments. Ships with Claude Code, SSH access, PostgreSQL, and common tooling. Supports multiple container types in one repo.

## Project Structure

```
ac                         CLI script (bash) — manages containers via Docker
install                    Symlinks ac to /usr/local/bin
.env.example               Environment variable template (user copies to .env)
.dockerignore              Trims the build context (the repo root — see How It Works)
proxy/                     Secrets proxy — bind-mounted into the ac-proxy container, not built
  inject.py                mitmproxy addon: swaps placeholders for real values per host
  secrets.conf             ENV_VAR → allowed hosts
shared/                    Copied into every type's image first
  configs/home/            → /home/agent/ (.claude/ also staged to /opt/ac/claude)
    .zshrc .gitconfig .ssh/config .config/gh/ .tmux.conf .claude.json
    .claude/settings.json .claude/statusline.sh .claude/hooks/
  scripts/home/            → /usr/local/bin/
    yolo
types/
  <type>/
    Dockerfile             Image definition for this type
    type.yaml              Container config (ports, mounts, resources, required env)
    configs/home/          Copied over shared/ — only what differs per type
      .zshenv .claude/CLAUDE.md
    scripts/home/          Copied over shared/ — only what differs per type
      startup help
    .extras                Optional, gitignored — user shell customizations
```

Current types:
- `typescript` — Node.js 22/24, pnpm, Playwright + Chromium, MongoDB 8.2
- `dotnet` — .NET SDK 10 (override via `DOTNET_VERSION` env or `--build-arg`)
- `go` — Go 1.25.0 on top of the typescript stack (Node 22/24, pnpm, Playwright)

All types share: Debian slim base, PostgreSQL 18, Claude Code CLI, GitHub CLI, AWS CLI v2, Terraform, SSH server, tmux, zsh + Pure, neovim (upstream), uv, rsync.

## How It Works

1. `ac build <type>` — builds the type's Docker image (e.g., `ts-agent`, `dotnet-agent`). The build context is the **repo root** with `-f types/<type>/Dockerfile`, so a Dockerfile can COPY from both `shared/` and `types/<type>/`; `.dockerignore` keeps the context small.
2. `ac create <type> <name> [index]` — runs a container with port mappings derived from the type's `type.yaml` (base + index), mounts volumes, passes env vars from `.env`, installs SSH key, configures host SSH config. Labels the container with `ac_type=<type>`.
   Variables listed in `proxy/secrets.conf` are passed as `ac-placeholder-<VAR>`; `ac create` starts the shared `ac-proxy` container (on `ac-network`) that holds the real values, and sets `HTTPS_PROXY` plus a mount of the proxy CA cert.
3. Container startup — trusts the proxy CA (`update-ca-certificates`), configures git auth, PostgreSQL, Claude Code, then `exec sshd`.
4. User connects via `ac shell`, `ac open` (VS Code), or `ssh <name>` (config installed automatically).

Other subcommands resolve the type from the container's `ac_type` label and default to `typescript` if missing (covers pre-multi-type containers).

## Key Design Decisions

- **Shared configs + per-type overrides** — anything identical across types lives in `shared/`; `types/<type>/configs` and `types/<type>/scripts` hold only files that genuinely differ (today `.zshenv`, `.claude/CLAUDE.md`, `startup`, `help`). Each Dockerfile copies `shared/` first, then its own dir on top, so a per-type file wins by overwriting. Dockerfiles stay per-type — that's where the real divergence is.
- **Secrets stay out of agent containers** — one `ac-proxy` (stock mitmproxy image + `proxy/inject.py`) serves every container. It intercepts TLS only for hosts named in `proxy/secrets.conf` and replaces the placeholder in headers/URLs only on HTTPS requests to the host a secret is bound to; everything else is tunnelled raw. Real values reach the proxy via its env, the CA key stays in `~/.config/ac/proxy/`. `ac create` restarts the proxy when its config hash (conf, addon, values) changes. `AC_PERSIST_ENV` tells `startup` which extra vars to write to `/etc/environment` for SSH sessions. `AC_PROXY=0` disables it all.
- **Single index pool across types** — `ac_index` is unique across the entire `ac_agent` label set. Per-type port ranges (typescript 2600/3000/5600/27000, dotnet 2700/5000/5700, go 2800/8080/3000/5900) avoid clashes within an index.
- **Bind mount for workspace** — persists at `~/.config/ac/agents/<name>/workspace/`.
- **Shared mounts for Claude + nvim + AWS** — all containers share at `~/.config/ac/shared/<name>/` so credentials, nvim config, and plugin data persist across types and containers. `~/.aws` is shared, so one `aws configure` / SSO login covers every container.
- **Named volumes** — language stores (pnpm, nuget), postgres data, zsh history survive container recreation.
- **SSH key bind mount** — host key bind-mounted read-only into container; rotation on host flows through automatically.

## Modifying a Type

- **Add system packages** — edit `apt-get install` in `types/<type>/Dockerfile`
- **Change runtime version** — typescript: nvm lines, `MONGODB_VERSION` ARG (with `MONGODB_KEY_VERSION` for the repo signing key, which lags the release); dotnet: `DOTNET_VERSION` ARG / .env; terraform (all types): `TERRAFORM_VERSION` ARG / .env
- **Add services** — edit `types/<type>/scripts/home/startup` (start before sshd exec)
- **Add a secret** — value in `.env`, host binding in `proxy/secrets.conf`, then `ac proxy restart` and `ac upgrade <name>`
- **Add ports** — `ports:` in `types/<type>/type.yaml`
- **Add persistent storage** — `mounts:` in `types/<type>/type.yaml`
- **Change container resources** — `resources:` in `types/<type>/type.yaml`
- **Customize shell** — `shared/configs/home/.zshrc` (all types) or `types/<type>/configs/home/.zshenv` (one type)
- **Customize Claude** — `shared/configs/home/.claude/settings.json` (all types) or `types/<type>/configs/home/.claude/CLAUDE.md` (one type)

To make a shared file differ for one type, copy it into that type's `configs/home/`
or `scripts/home/` at the same relative path — the per-type COPY runs second and wins.

## Adding a New Type

1. Copy an existing type dir: `cp -r types/typescript types/<newtype>`
2. Edit `types/<newtype>/type.yaml` — set `name`, `image_name`, port `host_base`s (unique across types)
3. Edit `types/<newtype>/Dockerfile` — add `LABEL ac_type=<newtype>`, install the toolchain you need, and repoint the `COPY … types/typescript/…` lines at `types/<newtype>/`
4. `ac build <newtype>` then `ac create <newtype> <name>`
