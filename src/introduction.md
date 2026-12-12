# Introduction

XPM is the package manager for the [XPhage](https://xphage-lang.github.io/)
programming language. It scaffolds projects, resolves and fetches
dependencies, builds programs, and publishes packages to a
[Spore](https://xphage-lang.github.io/Spore/) registry — the same role
Cargo plays for Rust, designed for a decentralised ecosystem where every
package lives in its publisher's own git repository.

XPM is written in XPhage itself and treats the compiler as an external
tool. This book always follows the latest XPM release, and every command
shown here is verified against it. The examples in this edition were run
with XPM 0.1.6.

## What XPM does for you

- **Projects** — `xpm new` creates a ready-to-run project or library.
- **Dependencies** — `xpm add` resolves packages from the Spore index or
  directly from any git host, verifies checksums and Ed25519 signatures,
  and pins exact commits in `xpm.lock`.
- **Builds** — `xpm build`, `xpm run` and `xpm check` compile your
  program together with its dependencies and the standard library modules
  it links.
- **Publishing** — `xpm publish` signs and registers a new version of
  your package in a Spore index.

## How this book is organised

The **Guide** teaches XPM topic by topic, from your first project to
configuration and continuous integration. **Publishing** covers signing,
publisher identity and registries. The **Reference** documents every
command in detail — synopsis, options, examples and the exact output to
expect — together with the full manifest format.

Start with [Getting started](getting-started.md), or jump straight to the
[command reference](commands.md).
