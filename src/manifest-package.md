# The package section

```toml
[package]
name = "hello"
version = "0.1.0"
description = "A friendly greeting program"
authors = ["Your Name"]
license = "MIT"
keywords = ["cli", "greeting"]
homepage = "https://example.com/hello"
publisher = "your-username"
repository = "https://github.com/your-username/hello"
xphage_min = "0.1.1"
edition = "2025"
```

| Field | Meaning |
|---|---|
| `name` | Package name; used in the registry and by `~link` |
| `version` | This package's version, `MAJOR.MINOR.PATCH` |
| `description` | One line shown on the Spore site; required to publish |
| `authors` | Author names (display names belong here) |
| `license` | Licence identifier; required to publish |
| `keywords` | Search keywords shown on the Spore site |
| `homepage` | Project homepage shown on the Spore site |
| `publisher` | Profile or organisation **username** on your git host; required to publish — see [Publisher identity](publisher-identity.md) |
| `repository` | Source repository URL — any git host |
| `xphage_min` | Minimum compiler version this package needs |
| `edition` | Language edition |

Publishing validates the section before anything is written. An empty
description, for example, stops the publish immediately:

```text
xpm: error: refusing to publish: [package].description is empty
```

Bump `version` for every published change: each version is published
once and can never be replaced, so consumers' lockfiles stay meaningful.
