# Changelog

## 2026-05-15

### Changed
- Base image updated from `node:20` to `node:22` (Node 20 reached EOL April 2026; Node 22 is Active LTS)
- `git-delta` updated from `0.18.2` to `0.19.2`
- `zsh-in-docker` updated from `1.2.0` to `1.2.1`

## 2026-02-21

### Added
- `claude-update.sh` firewall extension enabled by default — allows `storage.googleapis.com` so Claude Code can self-update via its native installer without needing a container rebuild

## 2026-02-11 — Base Template Overhaul

### Added
- **Modular firewall architecture**: drop-in extensions in `.devcontainer/firewall.d/` — add domains by copying `.sh.example` to `.sh` and rebuilding
- Firewall extension examples: `github.sh.example`, `docker-hub.sh.example`, `pypi.sh.example`
- `claude.ai` added to base firewall allowlist (required by Claude Code WebFetch)
- `.editorconfig` for cross-editor consistency (UTF-8, LF, 2-space indent, 4-space for `.sh`)
- `README.md` with template usage guide and firewall documentation
- Expanded `.gitignore` with common cross-stack patterns (OS files, editor files, `.env`, build output)

### Changed
- Renamed container from "Claude Code Sandbox" to "Claude Code Base Template"
- Firewall domain resolution failures are now warnings instead of fatal errors (CDN IPs rotate)
- `CLAUDE.md` rewritten: describes base template purpose, documents firewall as enabled by default, removes ESLint/Prettier references
- `ConfiguringClaude.md` updated to document `postCreateCommand` installation method

### Removed
- `aggregate` package from Dockerfile (leftover from removed CIDR processing)
- ESLint and Prettier VS Code extensions from `devcontainer.json` (stack-specific)
- `editor.formatOnSave`, `editor.defaultFormatter`, and `editor.codeActionsOnSave` settings (tied to removed extensions)

## 2026-02-11

### Changed
- Enabled network firewall by default — `postStartCommand` and `waitFor` are now active in `devcontainer.json`
- Stripped firewall allowlist to the minimum required for Claude Code and the devcontainer to function: Anthropic API, npm registry, Sentry, Statsig, and VS Code Marketplace
- Moved Claude Code installation from Dockerfile image layer to `postCreateCommand` in `devcontainer.json` — ensures every new container gets the latest version from npm without needing an image rebuild

### Removed
- Removed GitHub IP ranges and SSH (port 22) from firewall allowlist — add these back as needed for git/gh operations
- Removed `aggregate` and `jq`-based GitHub CIDR processing from `init-firewall.sh`; switched ipset from `hash:net` to `hash:ip`
- Removed `CLAUDE_CODE_VERSION` build arg from both `Dockerfile` and `devcontainer.json` — no longer needed

## 2026-02-09

### Fixed
- Removed non-existent `/usr/bin/open-browser` from `BROWSER` env var in `devcontainer.json` — was breaking the OAuth login flow
- Removed unused `SNIPPET` variable from `Dockerfile` bash history setup — dead code that was never written to any file
- Removed extra blank line in `Dockerfile` between Claude install and firewall setup

### Removed
- Removed `updateRemoteUserUID: true` from `devcontainer.json` — confirmed non-functional on macOS (host UID 501 was not remapped to container `node` user)

### Added
- `ConfiguringClaude.md` — step-by-step guide for authenticating Claude Code in a devcontainer, including the `curl` callback workaround for OAuth login
- Reference to `ConfiguringClaude.md` in `CLAUDE.md` for discoverability
