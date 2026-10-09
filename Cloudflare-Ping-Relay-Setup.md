# Cloudflare Ping Relay Setup

Resolves [issue #15](https://github.com/SU4G3/OpSec-Enhanced/issues/15): lets the multiplayer screen show live MOTD/player-count/version for every saved server *without* connecting to each one directly from your own IP. A Cloudflare Worker you deploy does the raw TCP server-list-ping handshake on your behalf and hands the mod back only the parsed status JSON.

This is entirely optional. Nobody but you runs the worker you deploy, so nobody but you (and whichever server you point it at) ever sees which servers you're checking.

> **Requires Minecraft 1.20.6+.** See [Known Issues](Known-Issues) — `ServerStatusPinger`'s callback shape before that version isn't special-cased by the relay.

## 1. Deploy your own worker

The reference worker script lives in the mod's repository at [`cloudflare-worker/ping-relay.js`](https://github.com/SU4G3/OpSec-Enhanced/blob/main/cloudflare-worker/ping-relay.js), with a matching [`wrangler.toml`](https://github.com/SU4G3/OpSec-Enhanced/blob/main/cloudflare-worker/wrangler.toml).

1. Create a free [Cloudflare account](https://dash.cloudflare.com/sign-up) if you don't have one.
2. Install [Node.js](https://nodejs.org/) if you don't have it, then install Wrangler (Cloudflare's CLI):
   ```bash
   npm install -g wrangler
   ```
3. Grab the two worker files from the repo (either `git clone` the whole mod repo, or just download `cloudflare-worker/ping-relay.js` and `cloudflare-worker/wrangler.toml` into a folder together).
4. Log in from that folder (opens a browser to authorize against your Cloudflare account):
   ```bash
   wrangler login
   ```
5. Deploy:
   ```bash
   wrangler deploy
   ```
   Wrangler prints a URL like `https://opsec-ping-relay.<your-subdomain>.workers.dev` when it finishes — that's your relay URL. Keep it; you'll paste it into the mod next.

## 2. Configure the mod

1. Open OpSec's settings → **Protection** tab.
2. Turn on **Lazy Server List Ping** (this is what stops the mod from auto-pinging every saved server directly in the first place).
3. Turn on **Cloudflare Ping Relay**.
4. Click **Configure Ping Relay...** and paste your worker URL (the full `https://...workers.dev` address — no `/ping` suffix, the mod appends that itself).

Saved servers will now show live status again, routed through your worker.

## Limitations

- **MC 1.20.6+ only** — see above.
- The player-list hover tooltip isn't populated (MOTD, player count, and version still show correctly) — this trims a bit of per-version formatting complexity vanilla normally handles internally.
- Cloudflare's free plan limits a Worker invocation to 10ms of CPU time and a handful of simultaneous TCP sockets; normally plenty for one-off status pings, but can be a bottleneck with a very large saved-server list refreshed all at once.
- **Large, security-hardened servers (Hypixel, 2b2t, and similar) commonly firewall off datacenter/cloud IP ranges, including Cloudflare's.** Pinging one of these through the relay fails with `"proxy request failed, cannot connect to the specified address"` — this is the target server's own anti-bot filtering, not a bug in the relay. The relay itself works correctly for servers that don't block cloud ranges (which is most smaller/community servers).

## Troubleshooting

- **Everything still shows "can't resolve" / no preview** — double check both **Lazy Server List Ping** and **Cloudflare Ping Relay** are on, and that the URL in **Configure Ping Relay...** is the bare `https://...workers.dev` address with no trailing `/ping`.
- **A specific server never loads** — try opening `https://your-worker.workers.dev/ping?host=<that server's address>&port=25565` directly in a browser. If you get `{"ok":false,"error":"proxy request failed, cannot connect to the specified address"}`, that server is blocking Cloudflare's IP ranges (see Limitations above) — nothing to fix on your end. Any other error, or no response at all, means the worker itself needs attention — re-deploy with `wrangler deploy` and check the output for errors.
