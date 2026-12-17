**English** · [Contents](https://github.com/shinys000114/pkgpod/wiki/Home)　/　[한국어](https://github.com/shinys000114/pkgpod/wiki/Registries-ko)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## OCI and PyPI

### Push a local OCI image

In the lab administrator session run `pkgpod repo create images`, then `pkgpod token create images --role publisher --ttl-seconds 3600`. Use the token value as the password. The first component after the host selects the repository. Use an existing local image tagged `my-local-image:latest` and a Docker client that supports loopback HTTP.

```bash
read -rsp 'Publisher token: ' registry_token
printf '%s' "$registry_token" | docker login 127.0.0.1:9090 -u pkgpod --password-stdin
unset registry_token
docker tag my-local-image:latest 127.0.0.1:9090/images/demo/app:rc1
docker push 127.0.0.1:9090/images/demo/app:rc1
docker pull 127.0.0.1:9090/images/demo/app:rc1
docker logout 127.0.0.1:9090
```

Record the digest from the push. Use `images/demo/app@sha256:…` with the registry host for a reproducible pull. A moved tag leaves the previous manifest accessible by digest. RC1 supports up to 4 GiB per blob and 4 MiB per manifest. Upload checkpoints expire after 24 hours of inactivity. OCI groups are read-only.

### Serve a Python wheel

Prepare a valid wheel named `sample_pkg-1.0-py3-none-any.whl` for the `sample-pkg` project. This example stages the wheel with the CLI, builds a public Simple index, and downloads it with pip without modifying the active Python environment.

```bash
pkgpod repo create python-lab
wheel=sample_pkg-1.0-py3-none-any.whl
pkgpod file publish python-lab --put "$wheel=$wheel" \
  --expected-version 0 --request-id wheel-first
pkgpod distribution publish python-lab --version 1 --format pypi \
  --host 127.0.0.1:9090 --prefix python --public
python3 -m pip download --no-deps --dest fetched \
  --index-url http://127.0.0.1:9090/python/simple/ sample-pkg==1.0
cmp "$wheel" "fetched/$wheel"
```

Check for additional package indexes in pip configuration before relying on source isolation. A successful native download does not imply that a protocol's native upload command is supported. See [Supported formats](https://github.com/shinys000114/pkgpod/wiki/Supported-formats) and [hosted package inputs](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/distribution.md#hosted-package-indexes).

---

**Next**　[Mirrors, proxies and forks](https://github.com/shinys000114/pkgpod/wiki/Upstreams)
