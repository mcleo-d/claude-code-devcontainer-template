# Claude Code Base Template

A stack-agnostic, reusable devcontainer template for [Claude Code](https://claude.ai/code) with a strict modular network firewall.

## What's included

- **DevContainer** built on Node 22 with zsh, git, gh CLI, fzf, jq, git-delta
- **Network firewall** that blocks all outbound traffic except domains required by Claude Code and the devcontainer
- **Modular firewall extensions** — enable GitHub, Docker Hub, PyPI, or add your own
- **Claude Code** installed via `postCreateCommand` to always get the latest version

## Quick start

1. Clone this repository
2. Open in VS Code
3. Click **Reopen in Container** (or run `Dev Containers: Rebuild and Reopen in Container`)
4. Authenticate Claude Code — see [ConfiguringClaude.md](ConfiguringClaude.md) for details

## Firewall

The firewall is enabled by default and restricts outbound traffic to only:

| Domain | Purpose |
|--------|---------|
| `api.anthropic.com` | Claude API |
| `claude.ai` | Claude Code WebFetch |
| `statsig.anthropic.com` | Feature flags / telemetry |
| `statsig.com` | Feature flags (upstream) |
| `sentry.io` | Error reporting |
| `registry.npmjs.org` | npm registry |
| `marketplace.visualstudio.com` | VS Code extensions |
| `vscode.blob.core.windows.net` | VS Code extension binaries |
| `update.code.visualstudio.com` | VS Code updates |
| `storage.googleapis.com` | Claude Code self-updates (via `claude-update.sh` extension) |

GitHub, Docker Hub, PyPI, and all other hosts are **blocked by default**.

### Enabling firewall extensions

Drop-in extensions live in `.devcontainer/firewall.d/`. To enable one:

```bash
cd .devcontainer/firewall.d
cp github.sh.example github.sh
chmod +x github.sh
```

Then rebuild the container. See [firewall.d/README.md](.devcontainer/firewall.d/README.md) for details on writing custom extensions.

## Extending this template

This is a base template — add your stack-specific tools on top:

1. **Languages & runtimes**: Add install steps to the `Dockerfile`
2. **VS Code extensions**: Add extension IDs to `devcontainer.json`
3. **Linters & formatters**: Add configs (`.eslintrc`, `.prettierrc`, etc.) and corresponding VS Code extensions
4. **Network access**: Enable or create firewall extensions in `firewall.d/`

## Documentation

- [ConfiguringClaude.md](ConfiguringClaude.md) — Claude Code authentication setup
- [CLAUDE.md](CLAUDE.md) — Project context for Claude Code
- [CHANGELOG.md](CHANGELOG.md) — Change history
