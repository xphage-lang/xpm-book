# Getting started

## Installing XPM

The unified installer is [xforge](https://github.com/xphage-lang/xforge),
which installs the XPhage compiler and XPM together. XPM also ships its
own one-command installer, which fetches the latest official XPM and
compiler releases and verifies their SHA-256 checksums:

```sh
curl -sSf https://raw.githubusercontent.com/xphage-lang/XPM/main/scripts/install.sh | sh
```

On Windows, in PowerShell:

```powershell
irm https://raw.githubusercontent.com/xphage-lang/XPM/main/scripts/install.ps1 | iex
```

Both install into `~/.xphage/bin`, so one `PATH` entry covers `xphage`,
`xpm` and `xforge`. You also need `git` and a system C++ compiler for
the final link step (g++ or clang++ on Linux and macOS, MSYS2 g++ on
Windows).

Check the installation:

```sh
xpm version
```

```text
xpm 0.1.6
```

`xpm help` prints the full command and option list for the version you
have installed; see [xpm version and xpm help](commands/version-help.md).

## Your first project

```sh
xpm new hello
cd hello
xpm run
```

```text
created hello in /path/to/hello
next: cd hello && xpm run
   Compiling hello v0.1.0 (/path/to/hello)
    Finished in 3.57s
     Running /path/to/hello/target/hello
Hello from hello!
```

`xpm new` creates `xpm.toml` (the manifest), `src/main.xp` (the entry
point), a README and a git repository. The generated program echoes any
arguments it receives, which makes argument passing easy to see:

```sh
xpm run -- world
```

```text
   Compiling hello v0.1.0 (/path/to/hello)
    Finished in 3.57s
     Running /path/to/hello/target/hello
Hello from hello!
arg 1: world
```

Everything after `--` is passed to your program untouched. See
[Creating a new package](creating-a-new-package.md) and
[xpm run](commands/run.md) for the details.

## Adding a dependency

```sh
xpm add cli
xpm list
```

```text
    Fetching from Spore registry
    Verified Ed25519 signature for cli v0.1.1
 Downloading cli v0.1.1
   Verifying checksum for cli v0.1.1
added cli 0.1.1 (registry+https://github.com/xphage-lang/Spore)
cli 0.1.1 (registry+https://github.com/xphage-lang/Spore)
```

Progress lines go to stderr, so stdout stays clean for scripts. The
signature is verified before the download, and the SHA-256 tree checksum
after it. Link the package in your source and call its pulses:

```xphage
~link "cli"
```

XPM passes the package's `.xh` files to the compiler for you. The next
chapters explain the manifest, dependency resolution and publishing in
detail.
