# The manifest: `xpm.toml`

Every XPM project is described by `xpm.toml` in its root directory:

```toml
[package]
name = "hello"
version = "0.1.0"
description = "A friendly greeting program"
authors = ["Your Name"]
license = "MIT"
keywords = ["cli"]
edition = "2025"

[dependencies]
cli = "0.1.1"

[build]
entry = "src/main.xp"
```

## `[package]`

| Field | Meaning |
|---|---|
| `name` | Package name; used in the registry and by `~link` |
| `version` | This package's version |
| `description` | One line shown on the Spore site; required to publish |
| `authors` | Author names |
| `license` | Licence identifier; required to publish |
| `keywords` | Search keywords shown on the Spore site |
| `homepage` | Project homepage shown on the Spore site |
| `publisher` | Profile or organisation **username** on your git host; required to publish — see [Publisher identity](publisher-identity.md) |
| `xphage_min` | Minimum compiler version this package needs |
| `edition` | Language edition |
| `repository` | Source repository URL — any git host |

## `[dependencies]`

Each entry names a package and where it comes from; see
[Dependencies](dependencies.md).

## `[build]` and `[lib]`

A binary project declares its entry point (default `src/main.xp`):

```toml
[build]
entry = "src/main.xp"
```

A library package declares its library entry (default `src/lib.xh`):

```toml
[lib]
path = "src/lib.xh"
```

`xpm new --lib` scaffolds the library form.

## `[registries]`

Point the project at a private or self-hosted Spore index:

```toml
[registries]
default = "https://github.com/xphage-lang/Spore"
```

The location may be a git URL, a local directory or a `file://` path.
