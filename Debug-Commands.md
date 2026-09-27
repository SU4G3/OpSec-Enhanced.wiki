# Debug Commands

The `/opsec` command is **off by default** (enable it in Misc → Debug Command). When enabled, use `/opsec` in-game to access debug information.

| Command | Description |
|---------|-------------|
| `/opsec` | Show available commands |
| `/opsec info` | Show overview of all tracked mods |
| `/opsec info <mod>` | Show details for a specific mod (translation keys, keybinds, channels, known packs, shaders) |
| `/opsec channels` | Show all tracked network channels with whitelist status |

## Understanding Alerts

- **Key Resolution Exploit Detected** - server is probing your keys
- **Resource Pack Fingerprinting Detected** - suspicious resource pack URL detected
- **Local URL Scan Detected** - resource pack targeting your local/private address

Chat and toast alerts can be disabled in **OpSec → Misc** settings if you don't want the notifications.
