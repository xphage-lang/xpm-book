# xpm check

## Synopsis

```text
xpm check [--backend=<name>] [--index=<location>] [--compiler=<path>]
```

## Description

Resolve, fetch and compile the project exactly as `xpm build` does, but
without keeping the binary. Use it in editors, pre-commit hooks and CI
when you want the compiler's verdict — including full diagnostics —
without producing an artifact.

## Options

See [General options](general-options.md): `--backend`, `--index`,
`--compiler`, `--require-signatures`.

## Examples

```sh
xpm check
```

```text
   Compiling hello v0.1.0 (/path/to/hello)
    Finished in 3.62s
check OK: hello compiles
```

On failure the compiler diagnostics print verbatim and the command
exits non-zero, so `xpm check && echo ok` behaves as expected in
scripts.
