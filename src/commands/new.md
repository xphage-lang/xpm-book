# xpm new

## Synopsis

```text
xpm new <name> [--lib] [--template=tri-modular|fusion|game|web|lib]
```

## Description

Create a new package in a directory named `<name>`: a manifest
(`xpm.toml`), a README, a `.gitignore`, source scaffolding and a git
repository.

Without `--lib` the package is a binary project with `src/main.xp` as
its entry point. With `--lib` it is a library package with
`src/lib.xh`, ready to publish to a Spore index.

`--template=<name>` scaffolds a dedicated starter per project shape
(see [Creating a new package](../creating-a-new-package.md#project-templates)):
`tri-modular` (`.xh` logic + `.xp0` execution), `fusion` (full declarative
`.xui` app with the fusion-ui dependency), `game` (deterministic fixed-timestep simulation core),
`web` (HTTP server on the `net` module) and `lib`. Every template
builds and runs with `xpm run` as scaffolded. An unknown template name
is an error naming the valid choices.

## Options

| Option | Meaning |
|---|---|
| `--lib` | Create a library package instead of a binary project |
| `--template=<name>` | Scaffold from a template: `tri-modular`, `fusion`, `game`, `web` or `lib` |

## Examples

```sh
xpm new hello
```

```text
created hello in /path/to/hello
next: cd hello && xpm run
```

```sh
xpm new my-app --template=tri-modular
```

```text
created my-app in /path/to/my-app
next: cd my-app && xpm run   (template: tri-modular)
```

```sh
xpm new my-lib --lib
```

```text
created my-lib in /path/to/my-lib
next: fill in src/lib.xh, then `xpm publish` to a Spore index
```

Omitting the name is a usage error:

```text
xpm: error: usage: xpm new <name> [--lib] [--template=tri-modular|fusion|game|web|lib] [--template=tri-modular|fusion|game|web|lib]
```

See [Creating a new package](../creating-a-new-package.md) for the
generated files in full.
