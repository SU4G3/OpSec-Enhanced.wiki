# Known Issues

Documented, deliberate gaps and platform-specific limitations — not bugs, just things this mod genuinely can't or doesn't yet do on certain builds.

## NeoForge: no Mod Whitelist AUTO mode

NeoForge builds don't offer [Mod Whitelist](Feature-Details#mod-whitelist)'s AUTO mode. NeoForge has no equivalent to Fabric's global network-channel registry, so there's no way to scan installed mods for "has a server channel" the way AUTO mode does on Fabric. Use **BLOCK ALL** or **CUSTOM** instead — every other protection feature works the same as on Fabric.

NeoForge builds are also newer and less battle-tested overall than the Fabric line (available since v1.6.0, for MC 1.21.1 / 1.21.11 / 26.2) — please report issues.

## HUD Indicator on 26.1+ is less battle-tested

The [Show HUD Indicator](Configuration#miscellaneous-tab) setting renders via a direct Mixin on 1.20.1–1.21.11, which is reliable. On 26.1+ it uses Fabric API's newer HUD rendering pipeline instead, since vanilla's own rendering internals there change shape between patches. Report back if it doesn't show up for you on 26.1+.

## MC 26.3: two features are scaled back

MC 26.3 changed a lot at once (authlib 9.x→10.x, GLFW→SDL windowing, a resource-pack composition rework). Two features are scaled back rather than shipped as an unverified guess:

- **Bypass Server Pack Requirement / Strip Mod Shader Overrides don't apply.** 26.3 replaced how server packs are opened internally (`openPrimary`/`openFull` → `openMetadata`/`openResources` returning a `Stream<PackResources>`) — a real architecture change, not a signature tweak, and not something to wrap correctly on a guess without a server actually pushing a pack to test against. Every other protection feature is unaffected.
- **Account Import/Export uses a fixed file path instead of a native file picker** — 26.3 dropped the `lwjgl-tinyfd` module entirely (window backend moved to SDL). Import reads from, and Export writes to, `opsec-accounts-import.json` / `opsec-accounts-export.json` in your Minecraft config folder.

## Known-Pack Filtering doesn't apply on NeoForge

Tracked as [#8](https://github.com/SU4G3/OpSec-Enhanced/issues/8) — not yet fixed, listing here for visibility. [Known-Pack Filtering](Feature-Details#known-pack-filtering) currently silently does nothing on any NeoForge build: the Fabric-specific detection it uses to check whether the known-packs hook is present never finds it on NeoForge, so the feature is a permanent no-op there with no warning shown. Every other protection feature is unaffected. Impact is narrow (it only covers mod-injected known-pack identifiers, a niche fingerprinting vector, and other protections like Channel Spoofing and Key Resolution Protection still work normally) but it's a real gap.
