# Environment variables

| Variable | Meaning |
|---|---|
| `XPHAGE_HOME` | Compiler tree (binary and standard library) |
| `XPM_XPHAGE` | Compiler binary path |
| `XPM_INDEX` | Spore index location |
| `XPM_CACHE_DIR` | Cache root for fetched checkouts and the index |
| `XPM_QUIET=1` | Silence progress lines |
| `XPM_SIGNING_KEY` | Ed25519 signing key file for `xpm publish` |
| `XPM_REQUIRE_SIGNATURES` | Deprecated and ignored; signatures are always required, `=0` does not permit unsigned entries |
| `XPM_NO_STATS=1` | No anonymous download ping |
| `DO_NOT_TRACK=1` | No anonymous download ping (honoured alongside `XPM_NO_STATS`) |
| `XPM_STATS_URL` | Stats endpoint; empty disables counting |

## Download counting and privacy

After a package download has been verified, XPM sends one anonymous
ping containing only the package name, its version and a random
single-use event identifier — no username, hostname, project path or
machine information. It is fire-and-forget: a slow or unreachable stats
endpoint never delays or fails an install, and cache hits do not ping.
Turn it off with `XPM_NO_STATS=1`, `DO_NOT_TRACK=1`, or
`stats = false` in `~/.config/xpm/config.toml`; self-hosted registries
can point `XPM_STATS_URL` at their own endpoint.
