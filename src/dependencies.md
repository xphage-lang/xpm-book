# Dependencies

A dependency is another package your code links with `~link`. XPM
resolves the whole graph — your direct dependencies and everything they
depend on — fetches each package once, verifies it, and pins the exact
result in `xpm.lock`.

## Adding packages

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

`xpm add` records the requirement in `xpm.toml`, resolves and downloads
the package, and rewrites `xpm.lock`. The forms a dependency can take —
index versions, exact pins, direct git dependencies, local paths — are
covered in [Specifying dependencies](specifying-dependencies.md).

## Resolution: minimal version selection

Version requirements are *minimums*. XPM walks the requirement graph,
reading each fetched package's own manifest for transitive dependencies,
takes the highest requested minimum per package, and selects the lowest
index version satisfying it. A bare `xpm add <name>` explicitly requests
the latest release and records it as the requirement. Yanked versions
are never selected.

Minimal selection keeps builds predictable: a dependency only moves when
someone in the graph raises their minimum, and `xpm.lock` records the
exact commits either way.

## Verification

Before a package is downloaded, XPM verifies its Ed25519 signature when
the registry entry carries one. After fetching, it verifies the SHA-256
tree checksum against the registry entry. A mismatch is a hard error —
there is no override flag.

Older entries published before signing existed are accepted with a
warning that names the situation and the remedy:

```text
xpm: warning: registry entry 'cli' 0.1.0 is unsigned (published before Ed25519 signing, or without a signing key); its commit pin and sha256 checksum are still verified, but its publisher is not authenticated.
```

Use `--require-signatures` to refuse unsigned entries outright; see
[Signing releases](signing.md).

## Removing and listing

```sh
xpm remove cli
xpm list
```

```text
removed cli
no dependencies
```

`xpm remove` deletes the requirement from `xpm.toml` and re-resolves the
lockfile. `xpm list` shows the locked set with sources; see
[xpm list](commands/list.md).
