# Appendix: glossary

**Checksum** — the SHA-256 tree checksum of a package's published
source. XPM verifies it after every download; a mismatch is a hard
error.

**Commit pin** — the exact git commit a registry entry and a lockfile
entry point at, so every build uses identical source.

**Index** — a Spore registry: a git repository with one TOML file per
package under `packages/`. The default index is
`https://github.com/xphage-lang/Spore`.

**Lockfile** — `xpm.lock`, the resolved dependency set with exact
commits and checksums. Commit it for reproducible builds.

**Manifest** — `xpm.toml`, the file describing a package: identity,
dependencies and targets.

**Minimal version selection** — XPM's resolution rule: requirements are
minimums, and the lowest version satisfying the highest minimum is
selected.

**Publisher** — the profile or organisation username that owns a
package's repository; verified against the repository URL at publish
time.

**Registry entry** — the TOML file in an index describing one package:
versions, repository, commit pins, checksums and signatures.

**Signing key** — your Ed25519 key pair. The private key signs registry
entries at publish time; consumers verify with the recorded public key.

**Spore** — the XPhage package registry: decentralised index, discovery
website, and the verification gate every publish passes.

**Yanked version** — a published version withdrawn from selection.
Yanked versions are never chosen by resolution, while existing
lockfiles keep working.
