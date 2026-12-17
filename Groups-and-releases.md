**English** · [Contents](https://github.com/shinys000114/pkgpod/wiki/Home)　/　[한국어](https://github.com/shinys000114/pkgpod/wiki/Groups-and-releases-ko)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## Groups and releases

### One endpoint for multiple repositories

A **group** combines 2–32 pinned versions of one format. A **team** is a collection of users. In this lab, `demo@1` from [Quick start](https://github.com/shinys000114/pkgpod/wiki/Quick-start) contains `hello.txt`. Create one more Files repository. All selected files will be publicly readable on the lab listener.

```bash
pkgpod repo create extras
printf 'release notes\n' > notes.txt
pkgpod file publish extras --put notes.txt=notes.txt \
  --expected-version 0 --request-id extras-first
pkgpod group preview combined --expected-version 0 --format files \
  --member demo@1 --member extras@1 --host 127.0.0.1:9090 --prefix combined
```

Review the preview, then repeat its inputs with `publish`. Use the **current group version** as the expected version in subsequent changes.

```bash
pkgpod group publish combined --expected-version 0 --format files \
  --member demo@1 --member extras@1 --host 127.0.0.1:9090 --prefix combined --public
curl -fsS http://127.0.0.1:9090/combined/hello.txt
curl -fsS http://127.0.0.1:9090/combined/notes.txt
```

If content differs for the same path or package identity, publication stops and the previous generation stays available. Inspect the origins. For a Files conflict, an explicit choice such as `--prefer hello.txt=demo` belongs in **both** preview and publish. Do not rely on member order. Nested groups and approval-protected sources are excluded.

### Freeze a release across repositories

A bundle records versions and hashes without combining their indexes. A channel points to a bundle. This example creates the first generation of a new channel.

```bash
pkgpod bundle create candidate --pin demo@1 --pin extras@1
pkgpod channel promote testing --bundle candidate --expected-generation 0
pkgpod channel show testing --generation 1
pkgpod file download demo hello.txt --channel testing --generation 1
```

Pin the same generation across commands to avoid mixing releases during promotion. Public distributions stay pinned independently. See [group write targets](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/repositories.md#upload-through-a-pinned-group) and [release checks](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/automation.md#check-a-release-before-moving-a-channel).

---

**Next**　[GitHub Actions, API and MCP](https://github.com/shinys000114/pkgpod/wiki/Automation)
