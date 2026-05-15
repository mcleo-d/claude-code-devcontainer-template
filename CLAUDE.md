# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a stack-agnostic base accelerator template for Claude Code devcontainers. It provides a locked-down development environment with a modular network firewall. No application code is included — add your own stack-specific tools, extensions, and configs on top.

## Development Environment

The project uses a VS Code devcontainer built on Node 22 with:
- **Shell**: zsh (default), bash available
- **Editor**: nano (default), vim available
- **Tools**: gh CLI, git-delta, fzf, jq

The devcontainer mounts `~/.claude` from the host for Claude Code config persistence. Claude Code is installed via `postCreateCommand` (not baked into the Docker image) to always get the latest version. See `ConfiguringClaude.md` for authentication setup instructions.

## Network Firewall

The network firewall is **enabled by default** via `postStartCommand` in `devcontainer.json`. It restricts all outbound traffic to only the domains required by Claude Code and the devcontainer infrastructure:

- Anthropic API (`api.anthropic.com`, `claude.ai`)
- Telemetry (`statsig.anthropic.com`, `statsig.com`, `sentry.io`)
- npm registry (`registry.npmjs.org`)
- VS Code services (`marketplace.visualstudio.com`, `vscode.blob.core.windows.net`, `update.code.visualstudio.com`)
- Claude Code self-updates (`storage.googleapis.com`) — via the bundled `claude-update.sh` extension

**GitHub is not included in the base allowlist.** To enable GitHub access (or other services), use the modular extension system in `.devcontainer/firewall.d/` — copy a `.sh.example` file to `.sh`, make it executable, and rebuild the container. See `firewall.d/README.md` for details.
