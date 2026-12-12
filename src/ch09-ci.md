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

Pin versions with the action's inputs when a workflow must be
reproducible, and commit `xpm.lock` so CI resolves the identical
dependency set. Set `XPM_QUIET=1` for clean logs.

On other CI systems, run the installer script from
[Getting started](ch01-getting-started.md) and then the same `xpm`
commands.
