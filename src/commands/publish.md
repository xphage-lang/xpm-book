# xpm publish

## Synopsis

```text
xpm publish [--unsigned] [--index=<location>] [--backend=<name>]
            [--compiler=<path>] [--signing-key=<path>]
```

## Description

Publish the current version of the package to a Spore index. XPM
validates the manifest (including
[publisher identity](../publisher-identity.md) against the repository
owner), requires a clean git working tree, checks that the package
compiles, computes the SHA-256 tree checksum, signs the entry with your
Ed25519 key when one exists, and writes the registry entry into the
index working copy staged with `git add`, ready for a pull request.

Each version is published once. Publishing a version that already
exists in the index is refused; bump `version` in `xpm.toml` and tag
the new release instead.

## Options

| Option | Meaning |
|---|---|
| `--unsigned` | Publish without a signature |
| `--index=<location>` | Publish to a different Spore index |
| `--signing-key=<path>` | Signing key file to use |
| `--backend=<name>` | Backend for the compile check |
| `--compiler=<path>` | Compiler binary for the compile check |

## Examples

```sh
git add -A && git commit -m "my-lib 0.1.0"
git tag v0.1.0
xpm publish
```

Refusals name the exact problem:

```text
xpm: error: refusing to publish: [package].description is empty
```

See [Publishing a package](../publishing.md) for the full workflow.
