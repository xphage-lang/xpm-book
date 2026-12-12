# Appendix: command reference

```text
xpm new <name> [--lib]     create a new project (or library package)
xpm build                  compile the project into target/
xpm run [-- <args>...]     build and run, passing args to the program
xpm check                  compile without keeping the binary
xpm add <spec>             add a dependency
xpm remove <name>          remove a dependency
xpm list                   list locked dependencies
xpm lock                   resolve dependencies and write xpm.lock
xpm publish [--unsigned]   publish (signed, when a signing key exists)
xpm keygen [path] [--force]  create an Ed25519 signing key
xpm version                print the xpm version
xpm help                   usage text
```

Global options: `--backend=<name>`, `--index=<location>`,
`--compiler=<path>`, `--tag=<tag>` (with `add`),
`--signing-key=<path>`, `--require-signatures`.

This book always follows the latest XPM release. Run `xpm help` for the
exact surface of the version you have installed.
