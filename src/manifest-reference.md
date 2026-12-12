# Manifest reference

The complete `xpm.toml` format. Sections and fields not listed here are
not read by XPM.

## `[package]`

| Field | Type | Required to publish | Meaning |
|---|---|---|---|
| `name` | string | yes | Package name; registry and `~link` name |
| `version` | string | yes | `MAJOR.MINOR.PATCH` version of this package |
| `description` | string | yes | One line shown on the Spore site |
| `authors` | array of string | no | Author display names |
| `license` | string | yes | Licence identifier |
| `keywords` | array of string | no | Search keywords for the Spore site |
| `homepage` | string | no | Project homepage URL |
| `publisher` | string | yes | Profile/organisation username on the git host |
| `repository` | string | yes | Source repository URL, any git host |
| `xphage_min` | string | no | Minimum compiler version required |
| `edition` | string | no | Language edition |

## `[dependencies]`

Each key is a package name; each value is a version requirement or a
table:

```toml
[dependencies]
cli = "0.1.1"
exact-lib = "=1.0.0"
git-lib = { git = "https://example.com/lib", tag = "v1.0.0" }
local-lib = { path = "../local-lib" }
```

## `[build]`

| Field | Default | Meaning |
|---|---|---|
| `entry` | `src/main.xp` | Binary entry point |

## `[lib]`

| Field | Default | Meaning |
|---|---|---|
| `path` | `src/lib.xh` | Library entry |

## `[registries]`

| Field | Meaning |
|---|---|
| `default` | Project-level Spore index location: git URL, local directory or `file://` path |

## `[docs]`

Optional presentation metadata for the Spore site, such as the
documentation entry page. Package documentation itself lives in the
repository (README and `docs/`) and is fetched by the site at the
pinned release commit.
