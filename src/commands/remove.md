# xpm remove

## Synopsis

```text
xpm remove <name> [--index=<location>]
```

## Description

Remove a dependency: delete its requirement from `xpm.toml`, re-resolve
the graph and rewrite `xpm.lock`. Transitive dependencies that are no
longer needed drop out of the lockfile with it.

## Examples

```sh
xpm remove cli
```

```text
removed cli
```

Removing a name that is not a dependency is an error, so typos cannot
pass silently:

```text
xpm: error: no dependency named 'cli' in /path/to/hello/xpm.toml
```
