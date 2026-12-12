# Building and running

```sh
xpm build            # compile into target/<name>
xpm run              # build, then run
xpm run -- <args>    # arguments after -- reach the program
xpm check            # compile without keeping the binary
```

XPM resolves the dependency graph, fetches any missing checkouts, and
invokes the compiler with the standard library modules your sources
link, each dependency's `.xh` files (dependencies before dependents),
your own `src/*.xh`, and finally the entry point. Compiler output,
including errors, reaches you verbatim.

Progress is reported Cargo-style on stderr — `Compiling`, `Finished`,
`Running` — while stdout stays clean for scripts. Set `XPM_QUIET=1` to
silence the progress lines.

## Choosing a backend

```sh
xpm build --backend=llvm
xpm run --backend=xil
```

The backend is passed through to the compiler: `transpiler` (the
default), `llvm` or `xil`.

## Compiler discovery

XPM treats the compiler as an external tool. It looks, in order, at the
`--compiler=<path>` flag or `$XPM_XPHAGE`, then `$XPHAGE_HOME`, then
`xphage` on your `PATH`.
