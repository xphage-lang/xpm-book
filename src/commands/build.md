# xpm build

## Synopsis

```text
xpm build [--backend=<name>] [--index=<location>] [--compiler=<path>]
```

## Description

Resolve dependencies, fetch and verify any missing checkouts, and
compile the project into `target/<name>`. The compiler receives the
standard library modules your sources link, each dependency's `.xh`
files (dependencies before dependents), your own `src/*.xh`, and finally
the entry point from `[build] entry`.

While `xpm.lock` still satisfies the manifest, the locked set is used
directly; otherwise resolution runs first and the lockfile is rewritten.

## Options

See [General options](general-options.md): `--backend`, `--index`,
`--compiler`, `--require-signatures`.

## Examples

```sh
xpm build
```

```text
   Compiling hello v0.1.0 (/path/to/hello)
    Finished in 3.66s
built /path/to/hello/target/hello
```

```sh
xpm build --backend=llvm
XPM_QUIET=1 xpm build
```

```text
built /path/to/hello/target/hello
```

A compilation failure prints the compiler's diagnostics verbatim,
followed by `xpm: error: compilation failed (compiler output above)`,
and exits non-zero.
