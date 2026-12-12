# Publishing a package

## Create a library

```sh
xpm new my-lib --lib
cd my-lib
```

Fill in `src/lib.xh`, and complete the manifest: a name, description and
licence are required, along with keywords and a repository URL so the
package presents well on the Spore site.

## Publish

Commit everything — publishing requires a clean git working tree — tag
the release, and publish:

```sh
git add -A && git commit -m "my-lib 0.1.0"
git tag v0.1.0
xpm publish
```

XPM checks that the package compiles, computes the tree checksum, signs
the entry with your [signing key](signing.md), and writes the
registry entry into the index working copy, staged with `git add`.
Open a pull request against the Spore index with that entry; automated
checks verify the schema, version, commit pin, checksum and signature,
and a maintainer reviews and merges it. Your package page, documentation
and version history then appear on the Spore site, fetched from your
repository at the pinned release commit.

Your manifest must also name you by account username — see
[Publisher identity](publisher-identity.md).

Publishing refuses, with the reason, when the manifest is incomplete,
the tree is dirty, the package does not compile, the version already
exists in the index, or no repository URL is known. Each version is
published once; publish a new version for every change.

`xpm publish --unsigned` publishes without a signature; signed is the
recommended default.
