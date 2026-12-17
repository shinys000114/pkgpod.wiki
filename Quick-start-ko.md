**한국어** · [목차](https://github.com/shinys000114/pkgpod/wiki/Home-ko)　/　[English](https://github.com/shinys000114/pkgpod/wiki/Quick-start)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## 빠른 시작

curl, GNU tar, sha256sum이 설치된 깨끗한 Linux 시험 환경에서 Bash로 실행하세요. **server** 압축 파일에는 CLI와 웹 콘솔이 포함됩니다. **cli** 압축 파일은 원격 관리용이며 서버를 실행할 수 없습니다.

### 1. 다운로드 검증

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

`OK`와 `pkgpod 1.0.0-rc1`을 확인하세요. 검증 실패 시 중단하세요. [릴리즈](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)에서 미서명 DEB·RPM과 오프라인 OCI 이미지도 받을 수 있습니다.

### 2. 터미널 A에서 서버 시작

12바이트 이상의 고유한 비밀번호를 사용하세요. 복원 실습에 쓸 데이터 경로를 기록하고 초기화가 실패하면 중단하세요.

```bash
umask 077
data=$(mktemp -d)
printf 'Data directory: %s\n' "$data"
read -rsp 'Initial password: ' pw
printf '%s\n' "$pw" | ./pkgpod init --admin owner --password-stdin --data-dir "$data"
unset pw
./pkgpod serve --listen 127.0.0.1:9090 --data-dir "$data"
```

같은 PC에서 `http://127.0.0.1:9090`을 열고 `owner`로 로그인하세요. 콘솔에서 언어를 바꾸면 페이지가 새로고침됩니다. 선택은 브라우저에 접속 주소별로 저장됩니다.

### 3. 터미널 B에서 게시

두 번째 셸을 **같은 `pkgpod-lab` 디렉터리 안에서** 여세요. 셸 명령 추적은 끄세요. 토큰은 현재 셸의 환경 변수에 보관됩니다.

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

다운로드 결과는 `first build`입니다. 콘솔을 새로고침하고 `demo`를 열면 버전 1이 보입니다. 다음 실습은 터미널 B에서 계속하세요. 끝낼 때 `pkgpod logout`과 `unset PKGPOD_TOKEN`을 차례로 실행하고 A에서 Ctrl+C로 서버를 종료하세요. 재시작할 때는 같은 데이터 경로로 `serve`만 실행하세요.

---

**다음**　[파일과 롤백](https://github.com/shinys000114/pkgpod/wiki/Files-and-versions-ko)
