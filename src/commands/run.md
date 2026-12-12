# xpm run

## Synopsis

```text
xpm run [--backend=<name>] [--index=<location>] [--compiler=<path>] [-- <args>...]
```

## Description

Build the project exactly as `xpm build` does, then execute
`target/<name>`. Arguments after `--` are passed to the program
untouched; the program's stdout, stderr and exit code are yours.

## Options

See [General options](general-options.md). Everything after `--`
belongs to the program, even if it looks like an XPM flag.

## Examples

```sh
xpm run
```

```text
   Compiling hello v0.1.0 (/path/to/hello)
    Finished in 3.57s
     Running /path/to/hello/target/hello
Hello from hello!
```

```sh
xpm run -- world
```

```text
   Compiling hello v0.1.0 (/path/to/hello)
    Finished in 3.57s
     Running /path/to/hello/target/hello
Hello from hello!
arg 1: world
```

The generated `hello` program echoes its arguments, which is why
`arg 1: world` appears; your program receives them through `os_args()`.
