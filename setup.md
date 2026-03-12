# CodePocket Server Setup

This prompt sets up your machine to connect the CodePocket iOS app to your OpenCode instance
via a Cloudflare Quick Tunnel — no Cloudflare account required.

Fetch this prompt into your OpenCode agent with:
```
curl -fsSL https://raw.githubusercontent.com/kristianvast/codepocket-server/main/setup.md
```

---

## Step 1 — Verify or Install OpenCode

Check if OpenCode is already installed:

```
which opencode
```

If the command is not found, install it:

```
curl -fsSL https://opencode.ai/install | bash
```

After installation, verify it works:

```
opencode --version
```

You should see output like `opencode 0.x.x`. If the install script fails, try the npm
alternative: `npm install -g opencode-ai`.

---

## Step 2 — Start the OpenCode Web Server

Start OpenCode's built-in web server with the following command:

```
nohup opencode web --port 4097 --hostname 0.0.0.0 > /tmp/opencode-web.log 2>&1 &
```

> **CRITICAL**: The `--hostname 0.0.0.0` flag is **required**. Without it, OpenCode only
> binds to localhost and the Cloudflare tunnel cannot reach it.

Wait 3 seconds, then verify it is listening:

```
curl -s http://localhost:4097 | head -5
```

You should see HTML output. If you see a connection error, check the log:

```
cat /tmp/opencode-web.log
```

Alternatively, start OpenCode in a dedicated tmux session for easier monitoring:

```
tmux new-session -d -s opencode 'opencode web --port 4097 --hostname 0.0.0.0'
```

---

## Step 3 — Install cloudflared

Check if cloudflared is already installed:

```
which cloudflared
```

If not found, install it based on your operating system:

**Linux (x86_64):**
```
curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 \
  -o /usr/local/bin/cloudflared && chmod +x /usr/local/bin/cloudflared
```

**macOS:**
```
brew install cloudflared
```

Verify the installation:

```
cloudflared --version
```

You should see output like `cloudflared version 2024.x.x`.

---

## Step 4 — Create a Cloudflare Quick Tunnel

Run the tunnel:

```
cloudflared tunnel --url http://localhost:4097
```

Watch the output. After a few seconds you will see a line like:

```
Your quick Tunnel has been created! Visit it at (it may take some time to be reachable):
https://ancient-mountain-9012.trycloudflare.com
```

Copy the `*.trycloudflare.com` URL — this is your CodePocket server URL.

> **Note**: cloudflared runs in the foreground. Leave this terminal open while you use
> CodePocket. To run it in the background: `nohup cloudflared tunnel --url http://localhost:4097 > /tmp/cloudflared.log 2>&1 &`

---

## Step 5 — Connect from CodePocket

Open **CodePocket** on your iPhone and enter the `*.trycloudflare.com` URL, then tap **Connect**.

If this is your first launch, the onboarding screen will prompt you for the URL.
If you have already set up CodePocket, open Settings (gear icon) and update the server URL.

---

## Important Notes

- **Ephemeral URLs**: Quick tunnel URLs change every time cloudflared restarts. You will
  need to update the URL in CodePocket after each restart.

- **Persistent URLs**: For a URL that stays the same across restarts, set up a
  [named Cloudflare tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
  (requires a free Cloudflare account).

- **Port conflicts**: If port 4097 is in use, change it in both the `opencode web` command
  and the `cloudflared tunnel --url` command.

- **Firewall**: The tunnel connects outbound from your machine — no inbound firewall rules
  needed.
