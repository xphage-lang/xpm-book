# xpm lock

## Synopsis

```text
xpm lock [--index=<location>] [--require-signatures]
```

## Description

Resolve the dependency graph from the manifest and write `xpm.lock`,
fetching and verifying packages as needed. Use it after editing
requirements in `xpm.toml` by hand, or to refresh the pinned set
deliberately.

## Examples

```sh
xpm lock
```

```text
    Fetching from Spore registry
    Verified Ed25519 signature for cli v0.1.1
 Downloading cli v0.1.1
   Verifying checksum for cli v0.1.1
locked cli 0.1.1 @ 1d00043b
xpm.lock written
```

Each locked package is reported with the short form of its pinned
commit. See [The lockfile](../lockfile.md) for the file format.
