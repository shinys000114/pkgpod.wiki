**English** · [Contents](https://github.com/shinys000114/pkgpod/wiki/Home)　/　[한국어](https://github.com/shinys000114/pkgpod/wiki/Files-and-versions-ko)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## Files and rollback

Continue from [Quick start](https://github.com/shinys000114/pkgpod/wiki/Quick-start) with `demo` at v1. Each row below describes the default branch after one operation.

| Operation | Head | Current `hello.txt` | At v1 |
|---|---|---|---|
| Publish | v1 | first build | first build |
| Delete | v2 | absent | first build |
| Roll back to v1 | v3 | first build | first build |

### Delete, inspect, restore

Use this disposable repository only.

```bash
pkgpod file publish demo --delete hello.txt --expected-version 1 --request-id demo-delete
pkgpod version diff demo --from 1 --to 2
pkgpod file download demo hello.txt --repo-version 1
pkgpod version rollback demo --to-version 1 --expected-version 2 --request-id demo-restore
pkgpod --json operation show demo demo-restore
pkgpod file history demo hello.txt
pkgpod file download demo hello.txt | cmp - hello.txt
```

The receipt records `version: 3` and `rollback_from: 1`. A successful `cmp` prints nothing. A rollback restores the entire snapshot. To recover one file while preserving other changes, download it from a pinned version and publish it in a new batch against the current head.

### Find the same result in the console

Open **All repositories → demo → Files**. The current version appears beside the repository name. Use **Publish files** to stage a change. Check the paths before confirming.

![The Files tab shows hello.txt at v3](https://raw.githubusercontent.com/wiki/shinys000114/pkgpod/files-en.png)

Open **Version history**. Match the request IDs to the three operations above. Use **Compare** before restoring a snapshot.

![Version history shows v3 restored from v1](https://raw.githubusercontent.com/wiki/shinys000114/pkgpod/versions-en.png)

### Make v1 available without login

Only run this on the loopback lab instance. Public distribution exposes the **entire selected snapshot**, including files you did not mention in the URL. RC1 has no separate unpublish command.

```bash
pkgpod distribution publish demo --version 1 --format files \
  --host 127.0.0.1:9090 --prefix downloads --public
curl -fsS http://127.0.0.1:9090/downloads/hello.txt
pkgpod distribution show demo
```

The working head is v3 and the public version is v1. A later change to the head leaves the distribution pinned.

### Retry safely

- If the response is lost, look up the request ID with `operation show`. Repeat exactly the same request ID, base version and inputs to retry.
- If another publisher advanced the branch, inspect the diff first. Use a new request ID for a revised change. A batch accepts up to 1,000 changes.
- Use a branch for work in progress and a fixed label for a permanent name. Branches share a repository-wide sequence of version numbers.

[Branches, merge conflicts and retention](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/repositories.md)

---

**Next**　[Accounts and permissions](https://github.com/shinys000114/pkgpod/wiki/Permissions)
