# Compiler discovery

XPM treats the compiler as an external tool, so the compiler and the
package manager can be upgraded independently. XPM looks for the
compiler in this order:

1. `--compiler=<path>` on the command line
2. `$XPM_XPHAGE` — path to the compiler binary
3. `$XPHAGE_HOME` — the compiler tree (binary and standard library)
4. `xphage` on your `PATH`

```sh
xpm build --compiler=/opt/xphage/bin/xphage
XPM_XPHAGE=/opt/xphage/bin/xphage xpm run
```

The standard library modules your sources `~link` are taken from the
compiler tree, so the library always matches the compiler that compiles
it. When you install through xforge or the XPM installer, both tools
land in `~/.xphage/bin` and discovery needs no configuration at all.
