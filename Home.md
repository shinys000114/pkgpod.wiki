**English** · [Contents](https://github.com/shinys000114/pkgpod/wiki/Home)　/　[한국어](https://github.com/shinys000114/pkgpod/wiki/Home-ko)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## pkgpod

Host files and packages in a single Rust binary with SQLite. Publish a set of changes as one repository version. Give clients a stable address while you prepare the next version privately.

> **Evaluating RC1?** Start with an empty data directory. Keep the [legacy server](https://github.com/shinys000114/pkgpod/tree/0.0.0), its database, keys and backups separate. An in-place upgrade from the legacy catalog is unsupported.

### Start here

| I want to… | Guide |
|---|---|
| Run a local server and publish my first file | [Quick start](https://github.com/shinys000114/pkgpod/wiki/Quick-start) |
| Recover a deleted file or inspect an older snapshot | [Files and rollback](https://github.com/shinys000114/pkgpod/wiki/Files-and-versions) |
| Give a team access or limit a token | [Accounts and permissions](https://github.com/shinys000114/pkgpod/wiki/Permissions) |
| Check hosted, proxy, mirror, group and fork support for 23 formats | [Supported formats](https://github.com/shinys000114/pkgpod/wiki/Supported-formats) |
| Sign a package index and distribute its public key | [Signed APT and RPM](https://github.com/shinys000114/pkgpod/wiki/Signed-packages) |
| Push an image or install a Python wheel | [OCI and PyPI](https://github.com/shinys000114/pkgpod/wiki/Registries) |
| Choose what to fetch from an upstream | [Mirrors, proxies and forks](https://github.com/shinys000114/pkgpod/wiki/Upstreams) |
| Combine repositories or promote a tested set | [Groups and releases](https://github.com/shinys000114/pkgpod/wiki/Groups-and-releases) |
| Publish from CI or connect an AI client | [GitHub Actions, API and MCP](https://github.com/shinys000114/pkgpod/wiki/Automation) |
| Separate hosts, configure TLS and add volumes | [Deployment and storage](https://github.com/shinys000114/pkgpod/wiki/Deployment) |
| Rehearse a restore before switching traffic | [Backup and recovery](https://github.com/shinys000114/pkgpod/wiki/Recovery) |
| Diagnose a failed publish or stale download | [Troubleshooting](https://github.com/shinys000114/pkgpod/wiki/Troubleshooting) |
| Share a file or review incoming submissions | [Sharing and file requests](https://github.com/shinys000114/pkgpod/wiki/Sharing) |

### What changes when I publish?

A **repository** starts private. A publication advances its version. A **public distribution** serves a chosen version without login. If the repository advances to v4 while the distribution points to v3, clients still get v3. Update the distribution explicitly after review.

A **team** contains users. A **group** combines repositories. A **bundle** pins several repository versions, even across formats. A **channel** names a particular release selection.

[Downloads](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1) · [Source](https://github.com/shinys000114/pkgpod/tree/v1.0.0-rc1) · [API reference](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/api/openapi.json) · [Report an issue](https://github.com/shinys000114/pkgpod/issues)

---

**Next**　[Quick start](https://github.com/shinys000114/pkgpod/wiki/Quick-start)
