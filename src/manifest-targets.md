# Build and library targets

## Binary target: `[build]`

```toml
[build]
entry = "src/main.xp"
```

`entry` is the program's entry point, defaulting to `src/main.xp`.
`xpm build` compiles it — together with your `src/*.xh` modules, your
dependencies and the standard library modules you link — into
`target/<name>`.

## Library target: `[lib]`

```toml
[lib]
path = "src/lib.xh"
```

`path` is the library entry, defaulting to `src/lib.xh`. A library
package has no binary; consumers link it by name:

```xphage
~link "my-lib"
```

and XPM passes the library's `.xh` files to the compiler ahead of the
consumer's own modules. `xpm new --lib` scaffolds this form; see
[Creating a new package](creating-a-new-package.md).

## Tri-modular sources

XPhage projects may also use the tri-modular layout — `.xh` logic,
`.xui` interface and `.xp0` engine files alongside the `.xp` entry.
XPM passes the package's source files to the compiler, which handles
layer detection and sibling discovery; no extra manifest configuration
is needed.
