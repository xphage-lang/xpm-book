# xpm list

## Synopsis

```text
xpm list
```

## Description

List the locked dependency set — the exact versions and sources
recorded in `xpm.lock`. This is what builds will use while the lockfile
satisfies the manifest.

## Examples

```sh
xpm list
```

```text
cli 0.1.1 (registry+https://github.com/xphage-lang/Spore)
```

With no dependencies:

```text
no dependencies
```

Outside a project, `xpm list` reports the missing manifest like every
other project command.
