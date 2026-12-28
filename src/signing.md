# Signing releases

Registry entries are signed with Ed25519 so consumers authenticate
the publisher, not just the checksum. Signing is mandatory: unsigned
entries are refused by consumers and by the Spore registry gate, and
publishing without a key is refused. Create a signing key once:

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
  next: publish a new version of your package; consumers
  refuse unsigned entries, so every release must be signed. Share
  only the public key above -- never the private key file.
```

The private key is a secret: never commit or share it, and back it up.
`xpm publish` then signs every new version automatically. Each signed
version records its public key and signature in the registry entry, so
key rotation never invalidates older releases.

Running `xpm keygen` again refuses to overwrite the existing key:

```text
xpm: error: refusing to overwrite existing key file(s) at ~/.config/xpm/signing.key (pass --force to replace them; replacing a key means future releases sign with a new public_key)
```

`--force` replaces it deliberately; future releases then sign with the
new public key, while older entries keep verifying against the key they
recorded. See [xpm keygen](commands/keygen.md).

## For consumers

`xpm add` verifies the entry's signature before downloading and prints
`Verified Ed25519 signature for <name> v<version>`. An unsigned entry or
an invalid signature is a hard error with no override and no opt-out:
`--require-signatures` is still accepted for compatibility, and
`XPM_REQUIRE_SIGNATURES` / `require_signatures` are deprecated and
ignored (`=0` / `false` does not permit unsigned entries). The Spore
registry gate verifies signatures cryptographically as well, so a
tampered or unsigned entry cannot merge.

If a signing key is compromised, the registry records it in
`security/revocations.json`. `xpm add` refuses to install a version
signed by a revoked key, even when the signature itself is valid.
When the registry publishes a security advisory for a package, XPM
warns about it at install time.
