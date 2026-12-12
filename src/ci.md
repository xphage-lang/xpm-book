# XPM in continuous integration

The official GitHub Action installs the compiler, XPM and xforge with
checksum verification and caching:

```yaml
steps:
  - uses: actions/checkout@v7
  - uses: xphage-lang/setup-xphage@v1
  - run: xpm build
  - run: xpm run
```

## Reproducible CI builds

- Commit `xpm.lock` so CI resolves the identical dependency set, pinned
  to exact commits and checksums.
- Pin tool versions with the action's inputs when a workflow must be
  reproducible across releases.
- Set `XPM_QUIET=1` for clean logs, or leave progress lines on — they go
  to stderr and read well in CI output.
- Set `XPM_REQUIRE_SIGNATURES=1` if your supply-chain policy requires
  signed registry entries.

On other CI systems, run the installer script from
[Getting started](getting-started.md) and then the same `xpm` commands.
Package repositories can use the same action to build and test every
push, and to cut releases from tags.
