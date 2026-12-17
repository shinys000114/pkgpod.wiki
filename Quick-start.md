**English** · [Contents](https://github.com/shinys000114/pkgpod/wiki/Home)　/　[한국어](https://github.com/shinys000114/pkgpod/wiki/Quick-start-ko)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## Quick start

Use Bash on a clean Linux test host with curl, GNU tar and sha256sum. The **server** archive includes the CLI and web console. The **cli** archive is for remote operators and cannot start a server.

### 1. Verify the download

```bash
mkdir pkgpod-lab && cd pkgpod-lab
case "$(uname -m)" in
  x86_64) arch=amd64 ;;
  aarch64|arm64) arch=arm64 ;;
  *) echo "Unsupported architecture" >&2; exit 1 ;;
esac
base=https://github.com/shinys000114/pkgpod/releases/download/v1.0.0-rc1
file=pkgpod-1.0.0-rc1-server-linux-$arch.tar.gz
curl -fSLO "$base/SHA256SUMS" &&
curl -fSLO "$base/$file" &&
awk -v f="$file" '$2 == f' SHA256SUMS | sha256sum -c - &&
tar -xzf "$file" --strip-components=1 &&
./pkgpod --version
```

Expect `OK` and `pkgpod 1.0.0-rc1`. Stop if verification fails. The [release](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1) also provides unsigned DEB and RPM packages and offline OCI images.

### 2. Start the server in terminal A

Choose a unique password of at least 12 bytes. Save the printed data directory for the recovery exercise. Stop if initialization fails.

```bash
umask 077
data=$(mktemp -d)
printf 'Data directory: %s\n' "$data"
read -rsp 'Initial password: ' pw
printf '%s\n' "$pw" | ./pkgpod init --admin owner --password-stdin --data-dir "$data"
unset pw
./pkgpod serve --listen 127.0.0.1:9090 --data-dir "$data"
```

Open `http://127.0.0.1:9090` on this machine and sign in as `owner`. Changing the console language reloads the page. The browser saves the choice for this origin.

### 3. Publish in terminal B

Open a second shell **inside the same `pkgpod-lab` directory**. Keep shell tracing off. The token stays in this shell's environment.

```bash
export PATH="$PWD:$PATH"
export PKGPOD_SERVER=http://127.0.0.1:9090
read -rsp 'Password: ' pw
PKGPOD_TOKEN=$(printf '%s\n' "$pw" | pkgpod login --name owner --password-stdin)
unset pw
export PKGPOD_TOKEN
pkgpod whoami
pkgpod repo create demo
printf 'first build\n' > hello.txt
pkgpod file publish demo --put hello.txt=hello.txt \
  --expected-version 0 --request-id demo-first
pkgpod file download demo hello.txt --repo-version 1
```

The download prints `first build`. Refresh the console and open `demo` to see version 1. Continue in terminal B for the next exercises. To finish, run `pkgpod logout`, then `unset PKGPOD_TOKEN` and stop the server with Ctrl+C in A. Restart with the same data path and `serve` without running `init` again.

---

**Next**　[Files and rollback](https://github.com/shinys000114/pkgpod/wiki/Files-and-versions)
