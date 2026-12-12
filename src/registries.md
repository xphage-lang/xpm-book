# Registries

A Spore index is a git repository with one TOML file per package under
`packages/`. Package resolution reads the index as a git repository; it
never depends on the discovery website. The default index is
`https://github.com/xphage-lang/Spore`.

Because the index is just a git repository, registries are
decentralised by construction: the public Spore index, a company index
and a personal index all work with the same commands, and package source
always stays in each publisher's own repository on whatever git host
they use.

## Choosing an index

First match wins:

1. `--index=<location>` on the command line
2. `$XPM_INDEX`
3. `index = "..."` in `~/.config/xpm/config.toml`
4. `[registries] default = "..."` in the project's `xpm.toml`
5. The default Spore index

A location may be a local directory, a `file://` path or any git URL,
so private and self-hosted registries use the same commands:

```sh
xpm add internal-lib --index=https://git.example.com/team/spore-index
xpm publish --index=/srv/spore-index
```

## Project-level index

Point a project at a private or self-hosted index in its manifest:

```toml
[registries]
default = "https://git.example.com/team/spore-index"
```

Everyone who clones the project then resolves against that index without
extra configuration.
