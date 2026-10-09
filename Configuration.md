# Configuration

The settings menu is accessible via the **OpSec** button in the multiplayer server selection menu header, or via [Mod Menu](https://modrinth.com/mod/modmenu) on Fabric.

If settings are changed while connected to a server, it's recommended to reconnect to ensure changes are applied.

## Protection Tab

| Setting | Description |
|---------|-------------|
| **Client Spoofer** | Enable/disable [Client Spoofer](Feature-Details#client-spoofer) |
| **Spoof As** | While Client Spoofer is on, choose the advertised brand: Vanilla (default), Lunar Client, or Badlion Client. See [Spoof As Options](Feature-Details#spoof-as-options) |
| **Fragment TLS Handshake** | Enable/disable [DPI Evasion](Feature-Details#dpi-evasion-tls-fragmentation) for the mod's own update/integrity-check requests |
| **Isolate Pack Cache** | Enable/disable [cache isolation](Feature-Details#isolate-pack-cache) |
| **Block Local Pack URLs** | Enable/disable [local URL blocking](Feature-Details#block-local-urls) |
| **Bypass Server Pack Requirement** | Configure [server pack bypass](Feature-Details#bypass-server-pack-requirement) behavior: **MANUAL** (default) - default vanilla behavior on push, you can still toggle any server pack. **ASK** - server resource pack not applied but with a consent screen. **ALWAYS ON** - server resource pack not applied by default, still toggleable |
| **Strip Mod Shader Overrides** | Enable/disable [shader override stripping](Feature-Details#strip-mod-shader-overrides) |
| **Clear Cache** | Delete all cached server resource packs |
| **Key Resolution Spoofing** | Enable/disable [key resolution protection](Feature-Details#key-resolution-protection) |
| **Fake Default Keybinds** | Return default vanilla keybind values instead of actual bindings |
| **Meteor Fix** | Disable Meteor Client's broken key resolution protection (only shown when Meteor is installed) |
| **Signing Mode** | Configure [chat signing](Feature-Details#chat-signing-control): **OFF** strips signatures (max privacy), **ON** default Minecraft behavior, **AUTO** only sign when required (recommended) |
| **Disable Telemetry** | Enable/disable [telemetry blocking](Feature-Details#telemetry-blocking) |
| **Command History Guard** | Enable/disable [command history redaction](Feature-Details#command-history-guard) (default: on) |
| **Block Cookies** | Enable/disable [cookie blocking](Feature-Details#block-cookies) (MC 1.20.5+, default: on) |
| **Client Information Normalizer** | Enable/disable [reporting a fixed common client info combo](Feature-Details#client-information-normalizer) (default: off) |
| **Scrub Pack Download Headers** | Enable/disable [neutralizing per-player pack-download headers](Feature-Details#scrub-pack-download-headers) (MC 1.20.3+, default: on) |
| **Auto-Purge Pack Cache On Exit** | Enable/disable [wiping the pack cache on game close](Feature-Details#auto-purge-pack-cache-on-exit) (default: off) |
| **Lazy Server List Ping** | Enable/disable [skipping the automatic multiplayer-list ping](Feature-Details#lazy-server-list-ping) (default: off) |
| **Cloudflare Ping Relay** | Only shown while Lazy Server List Ping is on. Backs saved-server pings with a self-hosted [Cloudflare Worker relay](Feature-Details#cloudflare-ping-relay) instead of just skipping them (default: off) |
| **Game Connection Proxy** | Route the actual multiplayer connection through **SOCKS5**, **HTTP**, or **Off** (default). See [Game Connection Proxy](Feature-Details#game-connection-proxy) |

## Whitelist Tab

| Setting | Description |
|---------|-------------|
| **Whitelist Mode** | **BLOCK ALL** - all mod content blocked. **AUTO** - mods with network channels are automatically whitelisted (default, Fabric only - see [Known Issues](Known-Issues)). **CUSTOM** - manually select which mods to whitelist |
| **Installed Mods** | Toggle individual mods ON/OFF to exempt them from protection (CUSTOM mode only) |

When the whitelist is active (AUTO or CUSTOM), Client Spoofer is disabled — exposing mods this way needs the client brand to match accordingly.

## Miscellaneous Tab

| Setting | Description |
|---------|-------------|
| **Accent Color** | Cosmetic accent used for the HUD indicator and the multiplayer-screen "OpSec" button |
| **Compact Layout** | Tighter row spacing in this settings menu |
| **Show HUD Indicator** | Small on-screen label showing your current spoof brand. Reliable on 1.20.1-1.21.11 (direct Mixin); experimental on 26.1+ (newer rendering path) |
| **Custom Profile For This Server** | Save/clear a settings snapshot tied to the currently-connected server address. Only shown when the config screen is opened with an active connection |
| **Show Alerts** | Display chat messages when tracking is detected |
| **Show Toasts** | Display popup notifications for important events |
| **Log Detections** | Log all detection events to game log for transparency |
| **Debug Alerts** | Show alerts for all probed keys, even unchanged ones |
| **Debug Command** | Enable the `/opsec` debug command (off by default) — see [Debug Commands](Debug-Commands) |
| **Streamer Mode** | Master switch for [Streamer Mode](Feature-Details#streamer-mode)'s on-screen redaction (default: off) |
| **Hide Coordinates (F3)** | Replace the F3 position group with a placeholder (MC 1.21.11+ only, default: on) |
| **Mask Player Names** | Replace every player's nametag/tab-list name, including your own (default: on) |
| **Name Mask Style** | **Hidden** (fixed placeholder) or **Glyphs** (rotating, default) — see [Streamer Mode](Feature-Details#streamer-mode) |

## Accounts Tab

| Setting | Description |
|---------|-------------|
| **Saved Accounts** | List of added accounts with login/logout and remove buttons |
| **Refresh All** | Revalidate all account tokens (invalid tokens marked red) |
| **Add Session Token** | Add a new account using a session (access) token |
| **Import / Export** | Backup and restore accounts via JSON files |
| **Randomize Skin** | Uploads a procedurally-generated flat-color skin for the currently logged-in account, via Mojang's official skin API |
| **Randomize Cape** | Picks a random cape from the ones the current account actually owns (or clears it) |
| **Random name button** | On the offline/cracked account screen - fills the username field with a randomly generated name |

See [Account Manager](Feature-Details#account-manager) for the full behavior.
