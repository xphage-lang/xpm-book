# xpm version and xpm help

## Synopsis

```text
xpm version
xpm help
```

`--version`, `--help` and `-h` are accepted as aliases.

## Description

`xpm version` prints the installed version, one line, suitable for
scripts:

```sh
xpm version
```

```text
xpm 0.1.5
```

`xpm help` prints the full usage text: every command, the global
options, the environment variables, the user config location and the
default index. It is the ground truth for the version you have
installed, and this book follows it.

Running `xpm` with no command prints the usage text and exits non-zero;
an unknown command does the same after naming the problem:

```text
xpm: unknown command 'badcmd'
```
