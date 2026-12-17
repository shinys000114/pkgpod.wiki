**English** · [Contents](https://github.com/shinys000114/pkgpod/wiki/Home)　/　[한국어](https://github.com/shinys000114/pkgpod/wiki/Upstreams-ko)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## Mirrors, proxies and forks

| Goal | Choose | When data moves |
|---|---|---|
| Keep a selected upstream snapshot locally | Mirror | On sync, before activation |
| Save space on rarely used packages | Proxy | On request, subject to format rules |
| Edit a snapshot independently | Fork | A fixed source version is copied into a new repository |

Check [Supported formats](https://github.com/shinys000114/pkgpod/wiki/Supported-formats) first. A cached fork can still reference upstream URLs. Confirm the exact package set and test offline installation before disconnecting a source.

### Files proxy on loopback

Use a separate lab catalog. Assume you run a trusted HTTP file server under `http://127.0.0.1:9000/files/` with a public `hello.txt`. Start pkgpod with the exact allowed base, including the final slash. After restart, log in as administrator if needed.

```bash
pkgpod serve --data-dir "$data" --listen 127.0.0.1:9090 \
  --allow-upstream http://127.0.0.1:9000/files/
```

In the authenticated client shell, create the source, fetch a file, then snapshot the cache.

```bash
pkgpod source create remote --format files --mode proxy --files-mode on-demand \
  --url http://127.0.0.1:9000/files/ --host 127.0.0.1:9090 --prefix remote --public
curl -fsS http://127.0.0.1:9090/remote/hello.txt
pkgpod source show remote
pkgpod source sync remote --expected-version 1
pkgpod version list remote
```

Select the version containing the file. For v2 use `pkgpod repo fork remote --version 2 --to independent`. Inspect `pkgpod file list independent` before editing. A fork stops tracking upstream. Publish its own signed distribution when using APT or RPM.

### Before enabling a source

- Files on-demand fetches the complete object even on a cold range request. The live cache is limited to 10,000 paths and 16 GiB per proxy. A sync pins cached paths for versioned access.
- For OCI, select 1–64 image references or use namespace-wide pull-through. Public readers can trigger imports of anything accessible under that namespace. Limit credentials to content you intend to expose.
- Optional rsync mirrors need a patched external client, a private staging directory, a trusted daemon and a separate operator policy. Account for both staging and retained versions.

[Source options](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/distribution.md#mirrors-proxies-and-forks) · [rsync and registry credentials](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/deploy/README.md#optional-rsync-mirrors)

---

**Next**　[Groups and releases](https://github.com/shinys000114/pkgpod/wiki/Groups-and-releases)
