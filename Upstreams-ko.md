**한국어** · [목차](https://github.com/shinys000114/pkgpod/wiki/Home-ko)　/　[English](https://github.com/shinys000114/pkgpod/wiki/Upstreams)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## 미러·프록시·포크

| 목적 | 선택 | 데이터를 가져오는 시점 |
|---|---|---|
| 선택한 원본 범위를 로컬에 보유 | 미러 | 동기화 중, 새 배포 활성화 전 |
| 가끔 쓰는 패키지의 공간 절약 | 프록시 | 형식별 조건에 따라 요청할 때 |
| 특정 시점의 내용을 독립적으로 수정 | 포크 | 고정한 원본 버전을 새 저장소에 복사할 때 |

먼저 [지원 형식](https://github.com/shinys000114/pkgpod/wiki/Supported-formats-ko)을 확인하세요. 캐시 포크에는 원본 URL이 남을 수 있습니다. 원본 연결을 끊기 전에 필요한 패키지와 오프라인 설치를 확인하세요.

### 루프백에서 Files 프록시 사용

별도 실습 카탈로그를 사용합니다. 신뢰할 수 있는 HTTP 파일 서버가 `http://127.0.0.1:9000/files/`에서 공개용 `hello.txt`를 제공한다고 가정합니다. 마지막 슬래시까지 포함해 정확한 원본 주소를 허용하세요. 재시작 후 필요하면 관리자로 로그인하세요.

```bash
pkgpod serve --data-dir "$data" --listen 127.0.0.1:9090 \
  --allow-upstream http://127.0.0.1:9000/files/
```

인증한 클라이언트 셸에서 원본을 만들고 파일을 받은 뒤 캐시를 스냅샷으로 고정합니다.

```bash
pkgpod source create remote --format files --mode proxy --files-mode on-demand \
  --url http://127.0.0.1:9000/files/ --host 127.0.0.1:9090 --prefix remote --public
curl -fsS http://127.0.0.1:9090/remote/hello.txt
pkgpod source show remote
pkgpod source sync remote --expected-version 1
pkgpod version list remote
```

파일이 포함된 버전을 고르세요. v2라면 `pkgpod repo fork remote --version 2 --to independent`를 실행합니다. 수정 전에 `pkgpod file list independent`로 내용을 확인하세요. 포크는 원본을 더 이상 추적하지 않습니다. APT·RPM은 포크의 키로 서명한 배포를 생성하세요.

### 원본을 등록하기 전에

- Files 주문형 프록시는 캐시에 없는 파일의 일부 범위만 요청해도 전체 파일을 가져옵니다. 실시간 캐시는 프록시당 최대 10,000개 경로와 16 GiB입니다. 동기화하면 캐시 경로를 버전으로 고정합니다.
- OCI는 이미지 참조 1~64개를 선택하거나 네임스페이스 전체를 대상으로 주문형 가져오기를 할 수 있습니다. 공개 이용자가 해당 범위의 콘텐츠를 가져오도록 요청할 수 있으므로 공개할 자료로만 자격 증명 범위를 제한하세요.
- 선택 기능인 rsync 미러에는 최신 보안 패치를 적용한 외부 클라이언트, 비공개 임시 디렉터리, 신뢰할 수 있는 데몬과 별도 운영 정책이 필요합니다. 임시 공간과 보존할 버전의 용량을 함께 계산하세요.

[원본 설정](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/distribution.md#mirrors-proxies-and-forks) · [rsync와 레지스트리 인증](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/deploy/README.md#optional-rsync-mirrors)

---

**다음**　[그룹과 릴리즈](https://github.com/shinys000114/pkgpod/wiki/Groups-and-releases-ko)
