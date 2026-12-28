# xpm add

## Synopsis

```text
xpm add <spec> [--tag=<tag>] [--index=<location>] [--require-signatures]
```

where `<spec>` is one of:

```text
<name>            latest release from the index
<name>@<version>  minimum version from the index
<name>@=<version> exact version from the index
<git-url>         direct git dependency
<name>@<git-url>  named git dependency
```

## Description

Add a dependency: record the requirement in `xpm.toml` under
`[dependencies]`, resolve the graph, verify and download the package,
and rewrite `xpm.lock`.

For index packages the Ed25519 signature is verified before the
download and the SHA-256 tree checksum after it. A bare `<name>`
requests the latest release and records that version as the minimum
requirement.

## Options

| Option | Meaning |
|---|---|
| `--tag=<tag>` | Pin a git dependency to a tag |
| `--index=<location>` | Resolve against a different Spore index |
| `--require-signatures` | Accepted for compatibility; signatures are always required |

## Examples

```sh
xpm add cli
```

```text
    Fetching from Spore registry
    Verified Ed25519 signature for cli v0.1.1
 Downloading cli v0.1.1
   Verifying checksum for cli v0.1.1
added cli 0.1.1 (registry+https://github.com/xphage-lang/Spore)
```

```sh
xpm add cli@=0.1.0
xpm add https://gitlab.com/you/my-lib
xpm add my-lib@https://example.com/my-lib --tag=v1.0.0
```

See [Specifying dependencies](../specifying-dependencies.md) for how
each form is written in the manifest.
