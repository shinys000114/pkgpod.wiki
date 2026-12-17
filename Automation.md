**English** · [Contents](https://github.com/shinys000114/pkgpod/wiki/Home)　/　[한국어](https://github.com/shinys000114/pkgpod/wiki/Automation-ko)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## GitHub Actions, API and MCP

### Verify the API identity

With the session from [Quick start](https://github.com/shinys000114/pkgpod/wiki/Quick-start), inspect the permissions that apply to this request. Keep command tracing off. Use the management origin, including HTTPS for remote access.

```bash
pkgpod --json whoami --details
curl -fsS "$PKGPOD_SERVER/api/v1/health"
curl -fsS --config - "$PKGPOD_SERVER/api/v1/auth/context" <<EOF
header = "Authorization: Bearer $PKGPOD_TOKEN"
EOF
```

Download the deployed contract at `/api/v1/openapi.json` or browse the [RC1 OpenAPI source](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/api/openapi.json). Prefer CLI `--json` output over parsing tables.

### Publish a build from GitHub Actions

Build on your CI runner. Add the following step after checkout and build. Install a matching `pkgpod` CLI on PATH first. Use a Linux runner with Bash, Python 3.9+ and access to the management endpoint. Create an empty `builds` repository and store a publisher token scoped to it as the Actions secret `PKGPOD_TOKEN`. Replace the example URL.

```yaml
- name: Publish build output
  id: publish
  uses: shinys000114/pkgpod/.github/actions/pkgpod-publish@a30e5394cbafbc7cfc310a5db3f2b74319f680ee
  env:
    PKGPOD_TOKEN: ${{ secrets.PKGPOD_TOKEN }}
  with:
    url: https://admin.example.org
    repository: builds
    expected-version: '0'
    required-files: |
      dist/*.tar.gz
      dist/SHA256SUMS
```

Both required patterns must match. Version `0` applies only to a new repository. For later publications supply the reviewed current version. Record `version`, `request-id` and `file-count`. Reuse the original request ID only for an identical retry. Other CI systems can run the same CLI or API. [GitHub release imports and GHCR](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/.github/actions/pkgpod-publish/README.md)

### Connect an MCP client

Configure a local stdio client to launch the command below with a scoped token in the environment. The initial tool set is read-only.

```bash
pkgpod --server "$PKGPOD_SERVER" mcp --stdio
```

Check `capabilities_get` before enabling `--plan-repo demo` or `--apply-repo demo`. Keep approval with a human reviewer. For read-only WebDAV or rclone, use `/dav/demo/versions/1/` on the distribution listener with the token as the Basic password.

### Consume webhooks

Verify `X-Pkgpod-Signature-256` over the raw body using HMAC-SHA256. Deduplicate with the signed `delivery_id`. Retries reuse that ID and events may arrive out of order. Inspect `pkgpod webhook list --after 0 --limit 50` before requesting another delivery.

[Remote MCP](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/automation.md#optional-remote-mcp) · [Receiver configuration](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/operations.md#webhook-delivery)

---

**Next**　[Deployment and storage](https://github.com/shinys000114/pkgpod/wiki/Deployment)
