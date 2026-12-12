# Commands

Every XPM command, documented in detail. `xpm help` prints the same
surface for the version you have installed:

```text
xpm 0.1.5 -- the XPhage package manager

Usage: xpm <command> [options]

Commands:
  new <name> [--lib]     create a new project (or library package)
  build                  compile the project into target/
  run [-- <args>...]     build and run, passing args to the program
  check                  compile without keeping the binary
  add <spec>             add a dependency
  remove <name>          remove a dependency
  list                   list locked dependencies
  lock                   resolve dependencies and write xpm.lock
  publish [--unsigned]   publish (signed, when a signing key exists)
  keygen [path] [--force]  create an Ed25519 signing key (0600, private)
  version                print the xpm version
  help                   this text
```

| Command | Purpose |
|---|---|
| [xpm new](commands/new.md) | Create a project or library package |
| [xpm build](commands/build.md) | Compile the project into `target/` |
| [xpm run](commands/run.md) | Build and run, passing arguments through |
| [xpm check](commands/check.md) | Compile without keeping the binary |
| [xpm add](commands/add.md) | Add a dependency |
| [xpm remove](commands/remove.md) | Remove a dependency |
| [xpm list](commands/list.md) | List locked dependencies |
| [xpm lock](commands/lock.md) | Resolve dependencies and write `xpm.lock` |
| [xpm publish](commands/publish.md) | Publish a version to a Spore index |
| [xpm keygen](commands/keygen.md) | Create an Ed25519 signing key |
| [xpm version and xpm help](commands/version-help.md) | Version and usage text |

Options shared by several commands are documented once in
[General options](commands/general-options.md). This book always
follows the latest XPM release; run `xpm help` for the exact surface of
the version you have installed.
