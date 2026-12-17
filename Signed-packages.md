**English** · [Contents](https://github.com/shinys000114/pkgpod/wiki/Home)　/　[한국어](https://github.com/shinys000114/pkgpod/wiki/Signed-packages-ko)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## Signed APT and RPM

Use a disposable administrator session from [Quick start](https://github.com/shinys000114/pkgpod/wiki/Quick-start). Place an amd64 package named `example.deb` in your working directory. Only use packages you may distribute publicly. Each format needs its own repository.

### Publish a signed APT index

This creates a test OpenPGP identity and exposes three public key URLs. Keep the private key on the server.

```bash
pkgpod key create lab --uid 'Lab archive <archive@example.test>'
pkgpod key list
pkgpod repo create archive
pkgpod file publish archive --put pool/main/example.deb=example.deb \
  --expected-version 0 --request-id deb-initial
pkgpod distribution publish archive --version 1 --format deb \
  --suite stable --component main --architecture amd64 \
  --host 127.0.0.1:9090 --prefix apt --key lab \
  --host-key --repo-key --central-key --public
pkgpod distribution install archive --deb822
```

The install recipe targets the `stable` suite. Inspect it before changing a client. For multiple suites, put the suite under each component, e.g. `pool/main/noble/example.deb`, and repeat `--additional-suite` for each extra suite.

### Choose a trust boundary

| Flag | Default URL path in this lab | Appropriate when |
|---|---|---|
| `--host-key` | `/_key.asc` | Repositories on a host intentionally share a certificate set |
| `--repo-key` | `/apt/key.asc` | A repository rotates its signer independently |
| `--central-key` | `/keys/lab/key.asc` | Multiple endpoints distribute one managed identity |

The switches are independent. With all three off, the index stays signed and you must deliver the public key separately. Verify the full fingerprint through a trusted independent channel before installation.

```bash
curl -fsS http://127.0.0.1:9090/apt/key.asc -o lab.asc
gpg --show-keys --fingerprint lab.asc
pkgpod distribution history archive
```

### Publish an RPM index

Place `example.rpm` in the same directory. Reuse the lab identity to sign repository metadata.

```bash
pkgpod repo create redhat
pkgpod file publish redhat --put Packages/example.rpm=example.rpm \
  --expected-version 0 --request-id rpm-initial
pkgpod distribution publish redhat --version 1 --format rpm \
  --host 127.0.0.1:9090 --prefix rpm --key lab --repo-key --public
pkgpod distribution install redhat
```

**RPM packages have their own signatures.** Signing `repomd.xml` does not sign the RPM files. Keep both checks enabled and distribute the package signer's key as needed. RC1 release packages are unsigned.

For key rotation, inspect active generations and shared key URLs before changing the certificate set. Private signing keys are stored unencrypted. Restrict the key directory and encrypt backups.

[Signing policies, aliases and key rotation](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/distribution.md#signed-apt-and-rpm-snapshots)

---

**Next**　[OCI and PyPI](https://github.com/shinys000114/pkgpod/wiki/Registries)
