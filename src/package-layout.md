# Package layout

An XPM package is a directory with a manifest at its root. XPM finds the
manifest by walking up from the current directory, so commands work from
any subdirectory of the project. Outside a project, commands that need a
manifest stop with a clear error:

```text
xpm: error: no xpm.toml found in this or any parent directory (run `xpm new <name>` to create a project)
```

## Binary project

```text
hello/
├── xpm.toml        # the manifest
├── xpm.lock        # pinned dependencies (written by xpm)
├── README.md
├── src/
│   ├── main.xp     # entry point
│   └── *.xh        # your own logic modules
└── target/
    └── hello       # the built binary
```

## Library package

```text
my-lib/
├── xpm.toml
├── xpm.lock
├── README.md
├── docs/           # optional; shown on the Spore site
└── src/
    ├── lib.xh      # library entry
    └── *.xh        # further modules shipped with the package
```

Every `.xh` file under `src/` is part of the package: XPM passes them to
the compiler (dependencies before dependents, then your own modules, then
the entry point) and they are included in the published tree checksum.

## Generated files

- `xpm.lock` is written by `xpm add`, `xpm lock` and any build that
  re-resolves. Commit it; see [The lockfile](lockfile.md).
- `target/` holds build output, including the final binary at
  `target/<name>`. It is covered by the generated `.gitignore`.
- Fetched dependency checkouts are cached outside the project, under
  `~/.cache/xpm/pkg/`, keyed by package and commit, so projects share
  downloads and the cache is immutable per commit.
