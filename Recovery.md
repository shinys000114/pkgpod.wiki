**English** · [Contents](https://github.com/shinys000114/pkgpod/wiki/Home)　/　[한국어](https://github.com/shinys000114/pkgpod/wiki/Recovery-ko)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## Backup and recovery

### Run an isolated restore drill

Use the server binary, not the standalone CLI. For the single-volume lab, stop the server in terminal A, stay in `pkgpod-lab` and keep its original `data` variable. The backup and restore paths must both be new.

> **Every backup scope includes the catalog and private signing keys in plaintext.** Use a private, encrypted destination for real data. Keep an independent copy away from the source device.

```bash
umask 077
workdir=$(mktemp -d)
./pkgpod check --data-dir "$data" &&
./pkgpod backup --data-dir "$data" --output "$workdir/backup" &&
./pkgpod verify-backup --input "$workdir/backup" &&
./pkgpod restore --input "$workdir/backup" --data-dir "$workdir/restored" &&
./pkgpod check --data-dir "$workdir/restored"
```

Every command must succeed. For additional volumes, pass every `--volume PATH` when checking or backing up the original. The restored copy has its own paths. Test representative pinned downloads and compare digests in a network-isolated environment. Restored sessions and schedules can still be active.

| Backup scope | What you must keep or recover |
|---|---|
| Default full | Fetch any uncached proxy bodies before relying on a self-contained copy |
| `--mode exclude-proxy` | Only eligible proxy bodies can be fetched again. The upstream could remove them |
| `--mode metadata` | Preserve matching object roots separately. No object bodies are included |
| `--repo NAME` | Selects bodies across that repository's history. Other repositories' bodies may be absent |

Inspect JSON `coverage` for omissions. Restore checks omitted objects by default. Use `--object-root PATH` for matching preserved roots. `--allow-proxy-refetch` leaves eligible missing bodies for later reads.

### Before reusing an existing address

1. Stop all writers and background workers. Keep the original catalog available.
2. Capture a final issuance record with `recovery evidence` for the verified backup. Compare it with `recovery reconcile`.
3. Review version numbers issued after the backup, account changes, schedules and delivery IDs. Only apply the exact reviewed digest.
4. If the record is incomplete, recover to a separate identity and address. Do not let an older catalog reuse a version number that clients have already seen.

[Detailed recovery commands](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/operations.md#reconcile-issued-versions-before-reusing-an-address) · [Cutover rehearsal](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/cutover.md)

---

**Next**　[Troubleshooting](https://github.com/shinys000114/pkgpod/wiki/Troubleshooting)
