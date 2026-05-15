# Firewall Drop-in Extensions

This directory contains modular firewall extensions for the devcontainer network firewall.

## How it works

The main firewall script (`init-firewall.sh`) sources every executable `*.sh` file in this directory at startup. Each extension appends domains to the `DOMAINS` array, which the firewall then resolves and adds to the iptables allowlist.

## Enabling an extension

1. Copy the `.sh.example` file to `.sh`:
   ```bash
   cp github.sh.example github.sh
   chmod +x github.sh
   ```
2. Rebuild the devcontainer.

Files ending in `.sh.example` are never sourced — only `*.sh` files are loaded.

## Writing a custom extension

Create a new `.sh` file that appends to the `DOMAINS` array:

```bash
#!/bin/bash
# my-service.sh — allow access to my-service
DOMAINS+=(
    "api.my-service.com"
    "cdn.my-service.com"
)
```

Make it executable (`chmod +x my-service.sh`) and rebuild the container.
