# xpm keygen

## Synopsis

```text
xpm keygen [path] [--force]
```

## Description

Create an Ed25519 signing key. Without a path, the key is written to
`~/.config/xpm/signing.key` with owner-only permissions (`0600`), and
the public key to `~/.config/xpm/signing.key.pub`. `xpm publish` then
signs new registry entries with it automatically.

## Options

| Option | Meaning |
|---|---|
| `[path]` | Write the key to this path instead of the default |
| `--force` | Replace an existing key deliberately |

## Examples

```sh
xpm keygen
```

```text
created Ed25519 signing key: ~/.config/xpm/signing.key
  private key file permissions: 0600 (owner read/write only)
  public key: ed25519:<hex>
  public key file: ~/.config/xpm/signing.key.pub
  keep the private key file secret and backed up; never commit it.
  `xpm publish` will now sign new registry entries with this key.
```

Running it again refuses to overwrite:

```text
xpm: error: refusing to overwrite existing key file(s) at ~/.config/xpm/signing.key (pass --force to replace them; replacing a key means future releases sign with a new public_key)
```

Keep the private key secret and backed up; share only the public key.
See [Signing releases](../signing.md).
