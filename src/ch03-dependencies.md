# Dependencies

## Adding packages

```sh
xpm add cli            # latest release from the Spore index
xpm add cli@0.1        # minimum version 0.1 from the index
xpm add cli@=0.1.1     # exact version
xpm add https://gitlab.com/you/my-lib        # direct git dependency
xpm add my-lib@https://example.com/my-lib    # named git dependency
xpm add https://example.com/my-lib --tag=v1.0.0   # pinned to a tag
```

In `xpm.toml` the same forms are written as:

```toml
[dependencies]
cli = "0.1.1"                                        # index, minimum version
exact-lib = "=1.0.0"                                 # index, exact
git-lib = { git = "https://example.com/lib", tag = "v1.0.0" }
local-lib = { path = "../local-lib" }                # local development
```

Any git host works — GitHub, GitLab, Codeberg/Gitea and self-hosted
servers, over https, ssh, git or scp-style URLs.

## Resolution: minimal version selection

Version requirements are *minimums*. XPM walks the requirement graph,
reading each fetched package's own manifest for transitive dependencies,
takes the highest requested minimum per package, and selects the lowest
index version satisfying it. A bare `xpm add <name>` explicitly requests
the latest release and records it as the requirement. Yanked versions
are never selected.

## Verification

Before a package is downloaded, XPM verifies its Ed25519 signature when
the registry entry carries one. After fetching, it verifies the SHA-256
tree checksum against the registry entry. A mismatch is a hard error.
Use `--require-signatures` to refuse unsigned entries outright; see
[Signing releases](ch06-signing.md).

## Removing and listing

```sh
xpm remove cli
xpm list
```

`xpm list` shows the locked dependency set with its sources.
