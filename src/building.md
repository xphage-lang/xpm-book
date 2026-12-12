# Building and running

Three commands cover the build cycle:

```sh
xpm build            # compile into target/<name>
xpm run              # build, then run
xpm run -- <args>    # arguments after -- reach the program
xpm check            # compile without keeping the binary
```

## What a build does

1. XPM finds `xpm.toml` (walking up from the current directory) and
   resolves the dependency graph, reusing `xpm.lock` while it satisfies
   the manifest.
2. Missing checkouts are fetched and verified — signature first, then
   the SHA-256 tree checksum.
3. The compiler is invoked with the standard library modules your
   sources link, each dependency's `.xh` files (dependencies before
   dependents), your own `src/*.xh`, and finally the entry point.

Compiler output, including errors, reaches you verbatim. If compilation
fails, XPM reports it plainly and exits non-zero:

```text
   Compiling hello v0.1.0 (/path/to/hello)
<compiler diagnostics>
xpm: error: compilation failed (compiler output above)
```

## Output

Progress is reported Cargo-style on stderr — `Compiling`, `Finished`,
`Running` — while stdout stays clean for scripts:

```sh
xpm build
```

```text
   Compiling hello v0.1.0 (/path/to/hello)
    Finished in 3.66s
built /path/to/hello/target/hello
```

```sh
xpm check
```

```text
   Compiling hello v0.1.0 (/path/to/hello)
    Finished in 3.62s
check OK: hello compiles
```

Set `XPM_QUIET=1` to silence the progress lines; the result line still
prints:

```sh
XPM_QUIET=1 xpm build
```

```text
built /path/to/hello/target/hello
```

See [Choosing a backend](backends.md) and
[Compiler discovery](compiler-discovery.md) for the two knobs every
build accepts.
