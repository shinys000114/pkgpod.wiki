**English** · [Contents](https://github.com/shinys000114/pkgpod/wiki/Home)　/　[한국어](https://github.com/shinys000114/pkgpod/wiki/Supported-formats-ko)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## Supported formats

All 23 formats support hosted repositories and groups in RC1. Group writes and native client uploads vary by format. The table summarizes tested paths. Check the linked tests for exact client behavior.

**Conditional** requires a specific upstream layout or protocol behavior. A **selected** fork copies the selected snapshot. A **cached** fork includes only paths pinned at sync and may retain upstream URLs. Test offline installs separately.

| Format and test | Proxy | Mirror | Fork | Scope |
|---|---|---|---|---|
| [files](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/sources.py) | yes | yes | selected | Manifest, hashes and pinned paths |
| [deb](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/apt_source.py) | yes | yes | selected | Signed by-hash, all and source packages, multiple suites. Groups use a single suite |
| [rpm](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/rpm_source.py) | yes | yes | selected | Signed repomd.xml and primary with DNF |
| [apk](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_apk_source.py) | conditional | yes | selected | Unsigned v2. Proxy requires a per-architecture hash sidecar |
| [arch](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_arch_source.py) | yes | yes | selected | pacman DB and files with signature rotation |
| [ipk](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/feeds.py) | yes | yes | selected | Packages and Packages.gz. opkg verifies upstream signatures |
| [oci](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/oci.py) | yes | yes | selected | Tags, digests, nested manifests and referrers. Groups read only |
| [helm](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/chart_import.py) | conditional | yes | selected | Selected charts and provenance. Proxy requires HEAD with size |
| [conda](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/feeds.py) | yes | yes | selected | Selected platforms and noarch |
| [cran](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/chart_import.py) | conditional | yes | selected / cached | Selected current sources. No Archive discovery |
| [pypi](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_pypi.py) | conditional | no | cached | pip and PEP 691, configured file origin |
| [npm](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_npm.py) | conditional | no | cached | Metadata and tarballs. Live search excluded from cache |
| [cargo](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_cargo.py) | conditional | no | cached | Sparse index and downloads. Separate search |
| [go](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_go.py) | conditional | no | cached | Version list, info, mod and zip |
| [maven](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_maven.py) | conditional | no | cached | POM and JAR paths with optional live group fallback |
| [pub](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_dart.py) | conditional | no | cached | Dart pub v2 metadata and archives |
| [nuget](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_nuget.py) | conditional | no | cached | v3 service index and flat container. Search for newly published hosted repositories and groups |
| [gems](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_gems.py) | conditional | no | cached | Bundler compact index and gems |
| [composer](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_composer.py) | conditional | no | cached | Full p2 documents and same-origin ZIPs. No minified metadata |
| [galaxy](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_galaxy.py) | conditional | no | cached | Ansible Galaxy v3 listing, paging and dependencies |
| [swift](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_swift.py) | conditional | no | cached | SwiftPM versions and archives. No upstream signature or alternate link headers |
| [conan](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_conan.py) | conditional | no | cached | Dedicated Conan 2 prefix, anonymous reads and revisions |
| [terraform](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_terraform.py) | conditional | no | cached | Modules and providers with same-origin downloads |

Recipes · [Signed APT and RPM](https://github.com/shinys000114/pkgpod/wiki/Signed-packages) · [OCI and PyPI](https://github.com/shinys000114/pkgpod/wiki/Registries) · [Mirrors, proxies and forks](https://github.com/shinys000114/pkgpod/wiki/Upstreams)

---

**Next**　[Signed APT and RPM](https://github.com/shinys000114/pkgpod/wiki/Signed-packages)
