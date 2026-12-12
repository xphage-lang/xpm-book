# Configuration

XPM reads user configuration from `~/.config/xpm/config.toml`:

```toml
index = "https://github.com/xphage-lang/Spore"
signing_key = "~/.config/xpm/signing.key"
require_signatures = true
stats = true
```

| Key | Meaning |
|---|---|
| `index` | Default Spore index location |
| `signing_key` | Ed25519 signing key file used by `xpm publish` |
| `require_signatures` | Refuse unsigned registry entries |
| `stats` | Anonymous download counting on or off |

Command-line flags override environment variables, which override this
file, which overrides project settings in `xpm.toml`. The full
precedence for the index is listed in [Registries](registries.md), and
every environment variable is documented in
[Environment variables](environment-variables.md).

## Signing key location

The default signing key is `~/.config/xpm/signing.key`, created by
`xpm keygen` with owner-only permissions. Point XPM elsewhere with
`--signing-key=<path>`, `$XPM_SIGNING_KEY`, or the `signing_key` config
key. See [Signing releases](signing.md).
