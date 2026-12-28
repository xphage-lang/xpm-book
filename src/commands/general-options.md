# General options

These options are accepted across commands:

| Option | Meaning |
|---|---|
| `--backend=<name>` | Compiler backend: `transpiler`, `llvm` or `xil` |
| `--index=<location>` | Spore index: local directory, `file://` path or git URL |
| `--compiler=<path>` | Path to the `xphage` compiler binary |
| `--tag=<tag>` | With `add`: git tag to pin |
| `--signing-key=<path>` | Ed25519 signing key file for `publish` |
| `--require-signatures` | Accepted for compatibility; signatures are always required |

Examples:

```sh
xpm build --backend=llvm
xpm add cli --require-signatures
xpm add https://example.com/my-lib --tag=v1.0.0
xpm publish --index=https://git.example.com/team/spore-index
```

## Exit codes and errors

Commands exit `0` on success and `1` on failure. Errors are printed to
stderr with an `xpm: error:` prefix and state the remedy where one
exists:

```text
xpm: error: no xpm.toml found in this or any parent directory (run `xpm new <name>` to create a project)
xpm: error: usage: xpm new <name> [--lib]
```

An unknown command prints the error followed by the full usage text:

```text
xpm: unknown command 'badcmd'
```

Progress lines (`Compiling`, `Fetching`, `Downloading`, …) also go to
stderr, keeping stdout clean for scripts. `XPM_QUIET=1` silences them.
