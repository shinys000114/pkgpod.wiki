**한국어** · [목차](https://github.com/shinys000114/pkgpod/wiki/Home-ko)　/　[English](https://github.com/shinys000114/pkgpod/wiki/Deployment)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## 배포와 저장장치

인증을 적용한 배포를 연습하는 예제입니다. RC1과 구버전 환경을 분리하고 관리자 권한이 없는 서비스 전용 계정을 사용하세요. 데이터 디렉터리, 설정 파일과 서명 키의 접근을 제한하세요.

### 접속 주소 선택

| 용도 | 예시 주소 | 루프백 리스너 |
|---|---|---|
| 콘솔, 관리 API, CLI, 메트릭 | `https://admin.example.org` | `127.0.0.1:9090` |
| 공개 패키지, 공유 링크, OCI, WebDAV | `https://packages.example.org` | `127.0.0.1:9091` |

`PKGPOD_SERVER`는 관리 주소로 설정합니다. 쿠키를 격리하려면 호스트 이름을 분리하세요. 포트만 달리해도 쿠키는 공유될 수 있습니다. 패키지 전용 서브도메인 루트를 쓰려면 해당 호스트를 선택하고 `--prefix`를 생략합니다. `/apt/` 같은 경로를 쓰려면 `--prefix apt`를 지정합니다. 원래 Host 헤더와 URL 경로를 보존하세요.

### 같은 호스트에서 TLS를 종료하는 프록시 구성

[pkgpod.toml](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/deploy/pkgpod.toml), [Caddyfile](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/deploy/Caddyfile), [systemd 유닛](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/deploy/pkgpod.service)을 함께 조정하고 두 예시 주소를 모두 교체하세요.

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

`public_https`는 신뢰하는 프록시에서 TLS를 종료할 때 사용합니다. [직접 HTTPS](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/tls.md)는 이 옵션을 제거하고 `tls_cert`, `tls_key`, `tls_name`을 설정합니다. 호스트가 더 있으면 `tls_sni`를 추가합니다. 관리 주소와 메트릭은 네트워크에서도 접근을 제한하세요.

### 시작 전 점검

대상 호스트에서 서버 바이너리를 사용하세요. 첫 명령은 설정을 검증하고, 두 번째는 시작 전 호스트의 경로, 포트, 볼륨과 TLS 자료를 확인합니다.

```bash
pkgpod config check --config /etc/pkgpod/pkgpod.toml
pkgpod config check --host --config /etc/pkgpod/pkgpod.toml
```

설정 우선순위는 명령행 옵션, 환경 변수, TOML, 기본값 순입니다. 목록은 우선순위가 높은 값이 전체를 교체합니다. [배포 가이드](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/deploy/README.md)에 따라 서비스 계정으로 한 번만 초기화합니다. 게시 권한을 열기 전에 두 HTTPS 주소와 백업 복원을 확인하세요.

### 객체 볼륨과 SSD 읽기 캐시 추가

마운트와 전용 디렉터리를 준비한 뒤에만 아래 설정을 추가하세요. 예제의 캐시 한도는 20 GiB이고 각 객체 볼륨에 5 GiB를 남깁니다.

```toml
volume = ["/srv/hdd/pkgpod-objects"]
cache_dir = "/srv/ssd/pkgpod-cache"
cache_bytes = 21474836480
reserve_bytes = 5368709120
```

systemd에서 `RequiresMountsFor`에 마운트를, `ReadWritePaths`에 쓰기가 필요한 경로를 추가합니다. 볼륨을 추가하면 저장 위치가 늘어납니다. 여러 검증된 사본을 유지하려면 [저장 정책](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/operations.md#automatic-copies-cold-storage-and-replacement)을 검토하고 서로 다른 파일시스템을 사용하세요. 캐시와 하드링크는 독립적인 복제본으로 계산하지 않습니다.

**마운트가 사라지면** 쓰기를 멈추고 장치 식별 정보를 확인하세요. 마운트 아래의 원래 파일시스템에 대체 디렉터리를 만들지 마세요. 올바른 볼륨 복귀와 전체 검사를 확인한 뒤 쓰기를 재개합니다. RC1에서는 실물 장치 재연결을 검증하지 않았습니다.

---

**다음**　[백업과 복구](https://github.com/shinys000114/pkgpod/wiki/Recovery-ko)
