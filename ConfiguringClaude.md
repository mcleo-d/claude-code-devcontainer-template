# Configuring Claude Code in a DevContainer

## Prerequisites

- VS Code with the Dev Containers extension
- Docker Desktop running on macOS
- A Claude Pro or Max subscription
- Claude Code installed on your host machine (`npm install -g @anthropic-ai/claude-code`)

## Step 1: DevContainer Configuration

Your `devcontainer.json` needs two things to support Claude Code:

### Bind-mount your Claude config directory

This shares your Claude Code settings between host and container:

```json
"mounts": [
  "source=${localEnv:HOME}/.claude,target=/home/node/.claude,type=bind"
],
"containerEnv": {
  "CLAUDE_CONFIG_DIR": "/home/node/.claude"
},
"initializeCommand": "mkdir -p ${localEnv:HOME}/.claude"
```

### Install Claude Code

This template uses `postCreateCommand` in `devcontainer.json` to install Claude Code at container creation time (rather than baking it into the Docker image). This ensures every new container gets the latest version from npm without needing an image rebuild.

```json
"postCreateCommand": "npm install -g @anthropic-ai/claude-code@latest"
```

### Do NOT set a custom BROWSER env var

VS Code handles browser opening natively in devcontainers. Setting `BROWSER` to a custom script will break the OAuth flow.

## Step 2: Build and Open the DevContainer

1. Open the project in VS Code
2. When prompted, click **Reopen in Container** (or run `Dev Containers: Rebuild and Reopen in Container` from the Command Palette)
3. Wait for the build to complete — you'll see `Running the initializeCommand from devcontainer.json...` followed by `mkdir -p ~/.claude`

## Step 3: Authenticate Claude Code

OAuth login requires a workaround because the browser callback can't reach the container directly.

1. **Open a terminal** inside the devcontainer and run:
   ```bash
   claude
   ```

2. **Select the OAuth login option** when prompted by the authentication wizard.

3. **Open the OAuth URL** — Claude Code will display an authorization URL. Open it in Chrome and sign in / approve the authorization.

4. **The browser will hang** after approval. This is expected. Copy the **full URL** from Chrome's address bar. It will look like:
   ```
   http://localhost:43279/callback?code=abc123...&state=xyz789...
   ```

5. **Open a second terminal** in the devcontainer (click the `+` button in the terminal panel) and run `curl` with the full URL you copied:
   ```bash
   curl "http://localhost:43279/callback?code=abc123...&state=xyz789..."
   ```

6. **Switch back to the first terminal** — you should see `Login successful`.

## Troubleshooting

### Why not just copy-paste the code?

The "paste the code" option in the auth wizard doesn't work reliably. The browser's redirect attempt to `localhost` invalidates the single-use OAuth code before you can paste it manually.

### Why not use VS Code port forwarding?

VS Code detects and forwards the callback port automatically, but the forwarding doesn't reliably reach Claude Code inside the container. The `curl` method bypasses this entirely.

### Why not use an API key?

You can set `ANTHROPIC_API_KEY` in the container, but API keys use **pay-per-use billing** — separate from your Pro/Max subscription. The OAuth flow uses your existing subscription at no extra cost.

### Do I need to re-authenticate after rebuilding?

Yes. OAuth tokens are stored inside the container, not in the bind-mounted `~/.claude` directory (they live in the system keychain on macOS). After a container rebuild, repeat Step 3.

## Future improvements

The `curl` callback method in Step 3 is a workaround, not a permanent fix. If a future version of Claude Code introduces device-code authentication or file-based token storage, consider adopting that instead — it would eliminate the need for the two-terminal `curl` workflow and simplify re-authentication after container rebuilds.

## Using Claude Code to Configure Itself

This guide was written collaboratively with Claude Code running on the host machine. Claude Code diagnosed the devcontainer login issues, applied fixes to `devcontainer.json`, and walked through the authentication flow interactively — all from within the same CLI session. You can use the same approach to troubleshoot your own setup:

```bash
claude
```

Then describe the issue and let Claude Code investigate your configuration files directly.
