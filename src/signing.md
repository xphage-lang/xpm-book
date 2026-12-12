# Signing releases

Registry entries can be signed with Ed25519 so consumers authenticate
the publisher, not just the checksum. Create a signing key once:

```sh
xpm keygen
```

```text
created Ed25519 signing key: ~/.config/xpm/signing.key
  private key file permissions: 0600 (owner read/write only)
  public key: ed25519:<hex>
  public key file: ~/.config/xpm/signing.key.pub
```

The private key is a secret: never commit or share it, and back it up.
`xpm publish` then signs every new version automatically. Each signed
version records its public key and signature in the registry entry, so
key rotation never invalidates older releases.

## For consumers

`xpm add` verifies a signed entry before downloading and prints
`Verified Ed25519 signature for <name> v<version>`. An invalid signature
is a hard error with no override. To require signatures for every
package:

```sh
xpm add cli --require-signatures
```

or set `XPM_REQUIRE_SIGNATURES=1`, or `require_signatures = true` in
`~/.config/xpm/config.toml`. The Spore registry gate verifies signatures
cryptographically as well, so a tampered entry cannot merge.
