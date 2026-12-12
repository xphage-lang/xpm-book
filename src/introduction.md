# Introduction

XPM is the package manager for the [XPhage](https://xphage-lang.github.io/)
programming language. It scaffolds projects, resolves and fetches
dependencies, builds programs, and publishes packages to a
[Spore](https://xphage-lang.github.io/Spore/) registry — the same role
Cargo plays for Rust, designed for a decentralised ecosystem where every
package lives in its publisher's own git repository.

XPM is written in XPhage itself and treats the compiler as an external
tool. This book always follows the latest XPM release, and every command
shown here is verified against it.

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

Start with [Getting started](ch01-getting-started.md).
