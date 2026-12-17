**English** · [Contents](https://github.com/shinys000114/pkgpod/wiki/Home)　/　[한국어](https://github.com/shinys000114/pkgpod/wiki/Sharing-ko)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## Sharing and file requests

### Give someone one file

Open `demo` → **Share links**. Choose a specific file version and an expiry. The CLI equivalent below uses v1 from [Quick start](https://github.com/shinys000114/pkgpod/wiki/Quick-start) and expires after one hour. Run it in a private terminal.

```bash
pkgpod share create demo hello.txt --version 1 --ttl-seconds 3600
pkgpod share list demo
```

Anyone holding the URL can use it until it expires or is revoked, subject to the issuer's current permissions. The complete link appears once. A later rollback leaves the link pinned to v1.

### Collect uploads for review

1. In a hosted Files repository, open **File requests** as a repository administrator. Set the destination, expiration, file count and byte budget.
2. Restrict the link to an enabled account when possible. If you leave the account blank, anyone holding the URL can submit. Deliver it privately.
3. The uploader uses HTTPS or loopback. They can select the same file again in the same browser to resume. A pending receipt (HTTP 202) means the file awaits review.
4. Check paths and SHA-256 values in the inbox. Approve selected files together as one version or reject them. Publishing an approved version publicly is a separate decision.

Incomplete and rejected uploads still consume reserved capacity. Closing the request stops transfers immediately. Pending files stay available for review for the configured period after closure or expiry.

[Request commands and receipt states](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/automation.md#collect-files-for-review)

---

**Next**　[pkgpod](https://github.com/shinys000114/pkgpod/wiki/Home)
