# Publishing a package

Publishing registers one version of your package in a Spore index. The
source stays in your repository; the index entry records the repository
URL, the exact release commit, the SHA-256 tree checksum and your
Ed25519 signature.

## Prepare the package

```sh
xpm new my-lib --lib
cd my-lib
```

Fill in `src/lib.xh`, and complete the manifest: a name, description and
licence are required, along with your publisher username and repository
URL so the package presents well and verifies cleanly — see
[Publisher identity](publisher-identity.md). Keywords, a homepage and a
`docs/` directory all feed the package page on the Spore site.

## Publish

Commit everything — publishing requires a clean git working tree — tag
the release, and publish:

```sh
git add -A && git commit -m "my-lib 0.1.0"
git tag v0.1.0
xpm publish
```

XPM then, in order:

1. Validates the manifest, including publisher identity against the
   repository owner.
2. Checks that the package compiles.
3. Computes the tree checksum and signs the entry with your
   [signing key](signing.md).
4. Writes the registry entry into the index working copy, staged with
   `git add`.

Open a pull request against the Spore index with that entry; automated
checks verify the schema, version, commit pin, checksum and signature,
and a maintainer reviews and merges it. Your package page, documentation
and version history then appear on the Spore site, fetched from your
repository at the pinned release commit.

## Refusals

Publishing refuses, with the reason, when the manifest is incomplete,
the tree is dirty, the package does not compile, the version already
exists in the index, or no repository URL is known:

```text
xpm: error: refusing to publish: [package].description is empty
```

Each version is published once; publish a new version for every change.

Signing is mandatory: without a signing key `xpm publish` refuses,
and the old `--unsigned` flag is removed. Run `xpm keygen` once first. See [xpm publish](commands/publish.md) for every
option.
