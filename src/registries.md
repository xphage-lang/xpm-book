# Registries and configuration

A Spore index is a git repository with one TOML file per package under
`packages/`. Package resolution reads the index as a git repository; it
never depends on the discovery website. The default index is
`https://github.com/xphage-lang/Spore`.

## Choosing an index

First match wins:

1. `--index=<location>` on the command line
2. `$XPM_INDEX`
3. `index = "..."` in `~/.config/xpm/config.toml`
4. `[registries] default = "..."` in the project's `xpm.toml`
5. The default Spore index

A location may be a local directory, a `file://` path or any git URL,
so private and self-hosted registries use the same commands.

## User configuration

`~/.config/xpm/config.toml` accepts:

```toml
index = "https://github.com/xphage-lang/Spore"
signing_key = "~/.config/xpm/signing.key"
require_signatures = true
stats = true
```

## Environment variables

| Variable | Meaning |
|---|---|
| `XPHAGE_HOME` | Compiler tree |
| `XPM_XPHAGE` | Compiler binary |
| `XPM_INDEX` | Index location |
| `XPM_CACHE_DIR` | Cache root |
| `XPM_QUIET=1` | Silence progress lines |
| `XPM_SIGNING_KEY` | Signing key file |
| `XPM_REQUIRE_SIGNATURES=1` | Refuse unsigned entries |
| `XPM_NO_STATS=1` / `DO_NOT_TRACK=1` | No anonymous download ping |
| `XPM_STATS_URL` | Stats endpoint; empty disables counting |
