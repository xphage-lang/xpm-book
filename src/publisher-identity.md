# Publisher identity

Every package on Spore names its publisher, and that name is an
**account username** — your profile username, or your organisation's
username, on the git host that holds the package repository. It is
never a personal name or an organisation display name.

```toml
[package]
publisher = "cybernahid-dev"   # a profile username
# publisher = "AeonCoreX-Lab"  # an organisation username
```

`publisher = "Nahid Hasan"` or `publisher = "AeonCoreX"` will not
publish: the first is a display name, and the second is a brand, not
the account that owns the repository.

## Why a username

A username is verifiable. When you publish, XPM checks the declared
`publisher` against the owner of the declared `repository` URL, and
the Spore registry validator checks it again before an entry is
accepted. If the two do not match, publishing is refused before
anything is written — so nobody can publish a package under another
account's name, and readers can always trace a package back to the
account that owns its source.

This works on any git host — GitHub, GitLab, Codeberg, Gitea, Forgejo
or a self-hosted instance — because the check reads the owner from
the repository URL itself. On GitLab, a project inside subgroups
belongs to its top-level group username.

## Rules

- `publisher` is required to publish.
- It must be a username: letters, digits, `-`, `_` and `.`, with no
  spaces.
- It must match the repository owner, case-insensitively.
- If `publisher` is unset, XPM falls back to the first entry in
  `authors` — which then has to be a username too. Setting
  `publisher` explicitly is clearer, and `xpm new` leaves a commented
  line in the manifest for it.

## Common refusals

| Message | Fix |
|---|---|
| publisher must be your profile or organisation username | Replace the display name with the account username from your profile URL |
| publisher does not match the repository owner | Publish under the account that owns the repository, or correct the `repository` URL |
| publisher is required | Add `publisher = "<username>"` under `[package]` |

If you rename your account or transfer the repository, publish the
next version under the new username; earlier versions keep the
publisher they were published with.
