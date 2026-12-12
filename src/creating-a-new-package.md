# Creating a new package

`xpm new` scaffolds a package. There are two shapes: a binary project
(the default) and a library package (`--lib`).

## A binary project

```sh
xpm new hello
```

```text
created hello in /path/to/hello
next: cd hello && xpm run
```

This creates the directory `hello` containing:

```text
hello/
├── .gitignore
├── README.md
├── xpm.toml
└── src/
    └── main.xp
```

together with a git repository. The generated manifest is ready to edit:

```toml
[package]
name = "hello"
version = "0.1.0"
description = ""
authors = []
license = "MIT"
keywords = []
# homepage = "https://example.com"
# publisher = "your-username"  # profile/organisation username on your git host (required to publish; display names are rejected)
# xphage_min = "0.1.0"
edition = "2025"

[dependencies]

[build]
entry = "src/main.xp"
```

The commented lines are the fields you will want when you publish; see
[The package section](manifest-package.md) and
[Publisher identity](publisher-identity.md).

## A library package

```sh
xpm new my-lib --lib
```

```text
created my-lib in /path/to/my-lib
next: fill in src/lib.xh, then `xpm publish` to a Spore index
```

A library has `src/lib.xh` instead of `src/main.xp`, and a `[lib]`
section in the manifest instead of `[build]`:

```toml
[lib]
path = "src/lib.xh"
```

The generated `src/lib.xh` contains one example pulse. Consumers add the
package with `xpm add` and link it with `~link "my-lib"`; XPM passes the
library's `.xh` files to the compiler. See
[Publishing a package](publishing.md) for taking a library to the
registry.

## Naming

The name you pass becomes the directory name, the package name in the
manifest and — for libraries — the name consumers write in `~link`.
Choose a short, lowercase, hyphenated name; it is also the name the
package will carry in the registry.
