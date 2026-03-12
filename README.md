# codepocket-server — Connect CodePocket to your OpenCode

Connect your [CodePocket](https://codepocket.ai) iOS app to your OpenCode instance using a
Cloudflare Quick Tunnel — no account required, works in minutes.

## Quick Start

Paste this into your OpenCode agent:

```
curl -fsSL https://raw.githubusercontent.com/kristianvast/codepocket-server/main/setup.md
```

The agent will automatically check for OpenCode, start the web server, install cloudflared,
and generate a public `*.trycloudflare.com` URL. Enter that URL in CodePocket and tap Connect.

## Manual Setup

If you prefer to set things up yourself:

1. **Install OpenCode** (skip if already installed):
   ```
   curl -fsSL https://opencode.ai/install | bash
   ```

2. **Start the OpenCode web server**:
   ```
   opencode web --port 4097 --hostname 0.0.0.0
   ```
   > **Important**: `--hostname 0.0.0.0` is required — without it the tunnel cannot reach
   > OpenCode (it would only listen on localhost).

3. **Install cloudflared**:
   - Linux: `curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 -o /usr/local/bin/cloudflared && chmod +x /usr/local/bin/cloudflared`
   - macOS: `brew install cloudflared`

4. **Create a Quick Tunnel**:
   ```
   cloudflared tunnel --url http://localhost:4097
   ```

5. **Copy the URL** from the cloudflared output — it looks like `https://ancient-mountain-9012.trycloudflare.com`

6. **Open CodePocket** on your iPhone → enter the URL → tap **Connect**

## Troubleshooting

- **Port already in use**: Change `4097` to any free port in both the `opencode web` and
  `cloudflared tunnel` commands.

- **cloudflared not found after install**: Ensure `/usr/local/bin` is in your PATH:
  ```
  export PATH=$PATH:/usr/local/bin
  ```

- **Tunnel starts but CodePocket can't connect**: Verify OpenCode is actually listening:
  ```
  curl -s http://localhost:4097
  ```
  You should see HTML. If not, the web server may have crashed — check its logs.

- **URL changes every restart**: Quick tunnel URLs are ephemeral by design. For a
  persistent URL, set up a [named Cloudflare tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
  (requires a free Cloudflare account).

- **Connection drops while using CodePocket**: cloudflared must stay running. Use tmux or
  nohup to keep it alive after you close the terminal.

## How It Works

```
iPhone (CodePocket)
      │
      │  HTTPS
      ▼
*.trycloudflare.com  ←──  cloudflared (on your machine)
                                │
                                │  HTTP  localhost:4097
                                ▼
                         opencode web server
```

CodePocket's WebView connects to your OpenCode session through the Cloudflare tunnel.
All traffic is encrypted by Cloudflare's TLS termination.

---

by [Kristian Vastveit](https://codepocket.ai)
