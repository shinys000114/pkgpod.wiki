**English** · [Contents](https://github.com/shinys000114/pkgpod/wiki/Home)　/　[한국어](https://github.com/shinys000114/pkgpod/wiki/Permissions-ko)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## Accounts and permissions

A **team** assigns access to people. A repository **group** presents several repositories at one endpoint. Joining a team can change permissions. Adding a repository to a group can change what clients download.

### Grant read access through a team

Run as the lab administrator. These commands create a **new, empty** repository so the replacement operations cannot discard existing assignments.

```bash
pkgpod repo create reports
read -rsp 'New password for alex: ' pw
printf '%s\n' "$pw" | pkgpod user create alex --password-stdin
unset pw
pkgpod team create readers
pkgpod team set-members readers --member alex
pkgpod repo grants reports
pkgpod repo set-grants reports --grant team:readers:reader
pkgpod repo grants reports --details
pkgpod people --user alex
```

`team set-members` replaces manual membership. `repo set-grants` replaces the complete explicit grant list. Read the current lists first and repeat every entry you intend to keep. Directory grants add access. Granting `reports/daily` cannot hide other directories from someone who already has repository-wide read access.

### Check the acting identity

Run these as the user or with the exact token under investigation.

```bash
pkgpod whoami --details
pkgpod repo access reports
pkgpod repo paths reports
```

A scoped token has one repository, a role ceiling and an expiry. The server also checks its owner's current rights. Roles available to tokens are `reader`, `publisher`, `maintainer` and `release_manager`. Local login sessions last 12 hours.

Issue a one-hour read token only if needed. The output contains the secret once. Keep it out of logs, chat, shell history and screenshots.

```bash
pkgpod token create reports --role reader --ttl-seconds 3600
```

For unattended work use a service account. For interactive use, sign in locally before registering a passkey on the configured management origin. Disabling a user revokes sessions and tokens. Review memberships and passkeys before reactivation.

[Role details, OIDC, passkeys and CI identities](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/configuration.md)

---

**Next**　[Supported formats](https://github.com/shinys000114/pkgpod/wiki/Supported-formats)
