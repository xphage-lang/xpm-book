# Specifying dependencies

## From the command line

```sh
xpm add cli                                        # latest release from the index
xpm add cli@0.1                                    # minimum version 0.1
xpm add cli@=0.1.1                                 # exact version
xpm add https://gitlab.com/you/my-lib              # direct git dependency
xpm add my-lib@https://example.com/my-lib          # named git dependency
xpm add https://example.com/my-lib --tag=v1.0.0    # git dependency pinned to a tag
```

## In the manifest

The same forms are written in `xpm.toml` as:

```toml
[dependencies]
cli = "0.1.1"                                        # index, minimum version
exact-lib = "=1.0.0"                                 # index, exact
git-lib = { git = "https://example.com/lib", tag = "v1.0.0" }
local-lib = { path = "../local-lib" }                # local development
```

| Form | Meaning |
|---|---|
| `name = "1.2.0"` | Index package, version 1.2.0 or higher (lowest satisfying) |
| `name = "=1.2.0"` | Index package, exactly 1.2.0 |
| `name = { git = "<url>" }` | Direct git dependency, default branch |
| `name = { git = "<url>", tag = "v1" }` | Direct git dependency at a tag |
| `name = { path = "../lib" }` | Local directory, for developing both together |

## Any git host

Git dependencies and registry packages can live on any git host —
GitHub, GitLab, Codeberg/Gitea, Forgejo and self-hosted servers — over
https, ssh, git or scp-style URLs (`git@host:owner/repo.git`). The
registry stores the repository URL, commit pin and checksum; the source
itself always comes from the publisher's host.

## Exact versions in practice

```sh
xpm add cli@=0.1.0
```

```text
    Fetching from Spore registry
 Downloading cli v0.1.0
   Verifying checksum for cli v0.1.0
added cli 0.1.0 (registry+https://github.com/xphage-lang/Spore)
```

An exact pin is recorded as `cli = "=0.1.0"` in the manifest, so later
resolution keeps that version even when newer releases exist.
