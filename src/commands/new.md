# xpm new

## Synopsis

```text
xpm new <name> [--lib]
```

## Description

Create a new package in a directory named `<name>`: a manifest
(`xpm.toml`), a README, a `.gitignore`, source scaffolding and a git
repository.

Without `--lib` the package is a binary project with `src/main.xp` as
its entry point. With `--lib` it is a library package with
`src/lib.xh`, ready to publish to a Spore index.

## Options

| Option | Meaning |
|---|---|
| `--lib` | Create a library package instead of a binary project |

## Examples

```sh
xpm new hello
```

```text
created hello in /path/to/hello
next: cd hello && xpm run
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
xpm: error: usage: xpm new <name> [--lib]
```

See [Creating a new package](../creating-a-new-package.md) for the
generated files in full.
