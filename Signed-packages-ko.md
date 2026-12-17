**한국어** · [목차](https://github.com/shinys000114/pkgpod/wiki/Home-ko)　/　[English](https://github.com/shinys000114/pkgpod/wiki/Signed-packages)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## APT와 RPM 서명

[빠른 시작](https://github.com/shinys000114/pkgpod/wiki/Quick-start-ko)의 실습용 관리자 세션을 사용하세요. 작업 디렉터리에 amd64 패키지 `example.deb`를 준비합니다. 공개해도 되는 패키지만 사용하고 형식마다 별도 저장소를 만드세요.

### 서명한 APT 색인 배포

실습용 OpenPGP 서명 키를 만들고 세 종류의 공개 키 주소를 활성화합니다. 개인 키는 서버에 보관하세요.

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

설치 안내의 대상은 `stable`입니다. 클라이언트에 적용하기 전에 내용을 검토하세요. 여러 suite를 배포하려면 `pool/main/noble/example.deb`처럼 컴포넌트 아래에 suite별 디렉터리를 두고 추가 suite마다 `--additional-suite`를 지정하세요.

### 공개 키 범위 선택

| 옵션 | 실습의 기본 URL 경로 | 적합한 경우 |
|---|---|---|
| `--host-key` | `/_key.asc` | 호스트 내 저장소가 같은 인증서 집합을 공유할 때 |
| `--repo-key` | `/apt/key.asc` | 저장소별로 서명 키를 교체할 때 |
| `--central-key` | `/keys/lab/key.asc` | 중앙에서 관리하는 키를 여러 배포처에서 사용할 때 |

각 옵션은 독립적으로 선택합니다. 모두 꺼도 색인은 서명되며 공개 키는 별도로 전달해야 합니다. 설치 전 신뢰할 수 있는 별도 경로로 전체 지문을 확인하세요.

```bash
curl -fsS http://127.0.0.1:9090/apt/key.asc -o lab.asc
gpg --show-keys --fingerprint lab.asc
pkgpod distribution history archive
```

### RPM 색인 배포

같은 디렉터리에 `example.rpm`을 준비합니다. 앞에서 만든 실습 키로 저장소 메타데이터에 서명합니다.

```bash
pkgpod repo create redhat
pkgpod file publish redhat --put Packages/example.rpm=example.rpm \
  --expected-version 0 --request-id rpm-initial
pkgpod distribution publish redhat --version 1 --format rpm \
  --host 127.0.0.1:9090 --prefix rpm --key lab --repo-key --public
pkgpod distribution install redhat
```

**RPM 패키지 자체의 서명은 별개입니다.** `repomd.xml`에 서명해도 RPM 파일에는 서명이 추가되지 않습니다. 두 검사를 모두 유지하고 필요하면 패키지 서명자의 키도 배포하세요. RC1 릴리즈의 패키지는 미서명입니다.

키 교체 전 활성 배포 세대와 공용 키 URL을 확인하세요. 개인 키는 암호화되지 않은 상태로 저장됩니다. 키 디렉터리 접근을 제한하고 백업을 암호화하세요.

[서명 정책, 별칭과 키 교체](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/distribution.md#signed-apt-and-rpm-snapshots)

---

**다음**　[OCI와 PyPI](https://github.com/shinys000114/pkgpod/wiki/Registries-ko)
