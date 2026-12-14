# Creating a new package

`xpm new` scaffolds a package. There are two shapes: a binary project
(the default) and a library package (`--lib`) — plus dedicated
[project templates](#project-templates) for common app shapes.

## A binary project

```sh
xpm new hello
```

```text
created hello in /path/to/hello
next: cd hello && xpm run
```

This creates the directory `hello` containing:

```text
hello/
├── .gitignore
├── README.md
├── xpm.toml
└── src/
    └── main.xp
```

together with a git repository. The generated manifest is ready to edit:

```toml
[package]
name = "hello"
version = "0.1.0"
description = ""
authors = []
license = "MIT"
keywords = []
# homepage = "https://example.com"
# publisher = "your-username"  # profile/organisation username on your git host (required to publish; display names are rejected)
# xphage_min = "0.1.0"
edition = "2025"

[dependencies]

[build]
entry = "src/main.xp"
```

The commented lines are the fields you will want when you publish; see
[The package section](manifest-package.md) and
[Publisher identity](publisher-identity.md).

## A library package

```sh
xpm new my-lib --lib
```

```text
created my-lib in /path/to/my-lib
next: fill in src/lib.xh, then `xpm publish` to a Spore index
```

A library has `src/lib.xh` instead of `src/main.xp`, and a `[lib]`
section in the manifest instead of `[build]`:

```toml
[lib]
path = "src/lib.xh"
```

The generated `src/lib.xh` contains one example pulse. Consumers add the
package with `xpm add` and link it with `~link "my-lib"`; XPM passes the
library's `.xh` files to the compiler. See
[Publishing a package](publishing.md) for taking a library to the
registry.

## Naming

The name you pass becomes the directory name, the package name in the
manifest and — for libraries — the name consumers write in `~link`.
Choose a short, lowercase, hyphenated name; it is also the name the
package will carry in the registry.

## Project templates

`xpm new <name> --template=<template>` scaffolds a starter shaped for
one kind of project. Every template builds and runs with `xpm run`
exactly as scaffolded — no placeholder code that needs fixing first.

| Template | Shape | Entry point |
|---|---|---|
| `tri-modular` | Logic in `src/models.xh` (forge + pulse signature), execution in `src/main.xp0` (body + `main`) | `src/main.xp0` |
| `fusion` | Full declarative Fusion UI app: professional `.xui` screen in `src/app.xui` (`BeamBar`, `NavOrbit`, `flux` state, `emit`/`absorb`) with the `fusion-ui` git dependency | `src/app.xui` |
| `game` | Deterministic fixed-timestep simulation core (`Player`, `step`, 600 ticks) that rendering/input plug into | `src/main.xp` |
| `web` | HTTP server on the `net` module: routes `/` and `/health`; `xpm run -- serve` listens on `127.0.0.1:8080` | `src/main.xp` |
| `lib` | Library package, same as `--lib` | `src/lib.xh` |

```sh
xpm new shop --template=web
cd shop
xpm run            # prints the routes and exits
xpm run -- serve   # listens on http://127.0.0.1:8080
```

The `fusion` template is a full app, not a pointer: the manifest
declares `src/app.xui` as the `[build] entry` and
[fusion-ui](https://github.com/xphage-lang/fusion-ui) as a git
dependency, and `xpm run` builds and runs it end to end.
Dependency and project sources are collected recursively
(`.xh`/`.xp`/`.xp0`/`.xui` under `src/`), so nested engine module
trees contribute correctly, and a dependency's own app entry is
never injected into your build.

An unknown template is rejected before anything is created:

```text
xpm: error: unknown template 'nope': use tri-modular, fusion, game, web or lib
```
