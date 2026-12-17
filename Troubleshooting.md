**English** · [Contents](https://github.com/shinys000114/pkgpod/wiki/Home)　/　[한국어](https://github.com/shinys000114/pkgpod/wiki/Troubleshooting-ko)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## Troubleshooting

### Identify the failing layer

Run these with the same server URL and credentials as the failing client. Replace `demo` with the affected repository.

```bash
pkgpod --version
pkgpod whoami --details
pkgpod repo access demo
pkgpod version list demo --limit 5
```

| Symptom | Check and next action |
|---|---|
| The CLI lacks `serve` | Install the server variant. Both archives contain an executable named `pkgpod` |
| Login works but the repository is missing | Check `PKGPOD_SERVER`, token scope, team membership and path grants. Compare [Accounts and permissions](https://github.com/shinys000114/pkgpod/wiki/Permissions) |
| `version_conflict` or CLI exit 3 during publication | Inspect the current head and the diff. Preserve the old request ID only for an identical retry |
| `approval_required` while applying a plan | A separate approver must review the saved plan. Recheck eligibility and expiry before applying |
| Upload interrupted or HTTP 408 | Check the request receipt first. For resumable browser uploads of at least 8 MiB, reselect the same file within 24 hours of inactivity |
| HTTP 413 | Compare the reverse proxy limit against `GET /api/v1/repos/NAME/upload-limits`. The Files ceiling is 10 GiB per object and a rule may lower it |
| Public download still shows old data | Compare `distribution show` with `version list`. Also check a pinned group member, channel generation or client cache |
| APT rejects a key | Check the suite, active distribution generation, URL and fingerprint. Never disable signature verification as a workaround |
| A proxy cannot fetch a file | Confirm the exact allowed base, trailing slash, redirect policy, upstream trust and format constraints |
| An object volume disappears | Pause writes. Check mounts and volume identities before restarting. See [Deployment and storage](https://github.com/shinys000114/pkgpod/wiki/Deployment) |

### Gather useful evidence

For a failed publish, record the version, request ID, response status and sanitized CLI output. For a download, include the format, path, client version and expected digest. Remove tokens, cookies, invitation URLs, private hostnames and signing material before [filing an issue](https://github.com/shinys000114/pkgpod/issues).

---

**Next**　[Sharing and file requests](https://github.com/shinys000114/pkgpod/wiki/Sharing)
