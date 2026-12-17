**English** · [Contents](https://github.com/shinys000114/pkgpod/wiki/Home)　/　[한국어](https://github.com/shinys000114/pkgpod/wiki/Deployment-ko)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## Deployment and storage

Use this layout to rehearse an authenticated deployment. Keep RC1 isolated from a legacy installation. Use a dedicated unprivileged service user. Protect the data directory, configuration and signing keys.

### Choose where requests go

| Client | Example address | Loopback listener |
|---|---|---|
| Console, management API, CLI, metrics | `https://admin.example.org` | `127.0.0.1:9090` |
| Published packages, shares, OCI, WebDAV | `https://packages.example.org` | `127.0.0.1:9091` |

Keep `PKGPOD_SERVER` pointed at management. Different hostnames isolate cookies. Changing only ports does not. For a dedicated package subdomain, use the public host and omit `--prefix`. For a path like `/apt/` set `--prefix apt`. Preserve the original Host header and URL path.

### Example behind a local TLS proxy

Adapt [pkgpod.toml](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/deploy/pkgpod.toml), the [Caddyfile](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/deploy/Caddyfile) and the [systemd unit](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/deploy/pkgpod.service) together. Replace both example origins.

```toml
version = 1
production = true
data_dir = "/var/lib/pkgpod"
listen = "127.0.0.1:9090"
distribution_listen = "127.0.0.1:9091"
management_origin = "https://admin.example.org"
distribution_origin = "https://packages.example.org"
public_https = true
shutdown_seconds = 30
```

`public_https` assumes a trusted proxy terminates TLS. For [direct HTTPS](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/tls.md), remove that option and configure `tls_cert`, `tls_key` and `tls_name`. Use `tls_sni` for additional names. Restrict management and metrics at the network boundary.

### Preflight

Use the server binary on the target host. The first command validates the file. The second checks host paths, ports, volumes and TLS material before startup.

```bash
pkgpod config check --config /etc/pkgpod/pkgpod.toml
pkgpod config check --host --config /etc/pkgpod/pkgpod.toml
```

Settings take precedence in this order. Flags override environment variables, which override TOML and then built-in defaults. The winning list replaces the entire lower-priority list. Initialize once as the service user using [the deployment guide](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/deploy/README.md). Verify both HTTPS origins and a restore before allowing publishers.

### Add an object volume and SSD read cache

Append this example only after preparing the mounts and private directories. The cache limit here is 20 GiB. Reserve 5 GiB per object volume.

```toml
volume = ["/srv/hdd/pkgpod-objects"]
cache_dir = "/srv/ssd/pkgpod-cache"
cache_bytes = 21474836480
reserve_bytes = 5368709120
```

Add mounts to `RequiresMountsFor` and writable paths to `ReadWritePaths`. An extra volume adds placement choices. To require multiple verified copies, review [storage policy](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/operations.md#automatic-copies-cold-storage-and-replacement) and use distinct filesystems. Cache files and hard links do not count as independent replicas.

**If a mount disappears**, stop writers and check its identity. Never create a substitute object directory on the underlying filesystem. Restore the intended mount and verify all volumes before resuming. Physical reconnection has not been verified for RC1.

---

**Next**　[Backup and recovery](https://github.com/shinys000114/pkgpod/wiki/Recovery)
