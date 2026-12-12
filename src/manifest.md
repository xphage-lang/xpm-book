# The manifest: `xpm.toml`

Every XPM project is described by `xpm.toml` in its root directory. It
has four sections:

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

- `[package]` — identity and metadata; see
  [The package section](manifest-package.md).
- `[dependencies]` — the packages you link; see
  [Specifying dependencies](specifying-dependencies.md).
- `[build]` / `[lib]` — what gets built; see
  [Build and library targets](manifest-targets.md).
- `[registries]` — an optional project-level index override; see
  [Registries](registries.md).

The complete field list is in the
[Manifest reference](manifest-reference.md). XPM edits the manifest for
you in two places: `xpm add` inserts the new requirement under
`[dependencies]`, and `xpm remove` deletes it. Everything else is yours
to write, and comments are preserved.
