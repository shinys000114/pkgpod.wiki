**한국어** · [목차](https://github.com/shinys000114/pkgpod/wiki/Home-ko)　/　[English](https://github.com/shinys000114/pkgpod/wiki/Automation)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## GitHub Actions·API·MCP

### API 요청자 확인

[빠른 시작](https://github.com/shinys000114/pkgpod/wiki/Quick-start-ko)의 로그인 세션으로 이번 요청에 적용되는 권한을 확인합니다. 셸 추적은 끄세요. 관리 주소를 사용하고 원격에서는 HTTPS로 접속하세요.

```bash
pkgpod --json whoami --details
curl -fsS "$PKGPOD_SERVER/api/v1/health"
curl -fsS --config - "$PKGPOD_SERVER/api/v1/auth/context" <<EOF
header = "Authorization: Bearer $PKGPOD_TOKEN"
EOF
```

실행 중인 서버의 `/api/v1/openapi.json` 또는 [RC1 OpenAPI 원본](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/api/openapi.json)을 확인하세요. 자동화에서는 CLI 표를 파싱하는 대신 `--json`을 사용하세요.

### GitHub Actions에서 빌드 결과 게시

빌드는 CI 러너에서 수행합니다. 체크아웃과 빌드 단계 뒤에 아래 단계를 추가하세요. 관리 주소에 연결되는 Linux 러너에 Bash, Python 3.9 이상과 같은 버전의 `pkgpod` CLI를 준비합니다. 빈 `builds` 저장소를 만들고 이 저장소에만 게시할 수 있는 토큰을 Actions의 `PKGPOD_TOKEN` 시크릿에 저장하세요. 예시 주소는 교체합니다.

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

두 필수 패턴 모두 파일과 일치해야 합니다. 버전 `0`은 새 저장소의 첫 게시에만 사용합니다. 이후에는 검토한 현재 버전을 전달하세요. `version`, `request-id`, `file-count`를 기록하고, 동일한 작업을 재시도할 때만 기존 요청 ID를 재사용하세요. 다른 CI도 같은 CLI나 API를 사용할 수 있습니다. [GitHub 릴리즈와 GHCR 가져오기](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/.github/actions/pkgpod-publish/README.md)

### MCP 클라이언트 연결

로컬 stdio 클라이언트에서 아래 명령을 실행하도록 설정하고 범위 제한 토큰을 환경 변수로 전달하세요. 기본 도구는 읽기 전용입니다.

```bash
pkgpod --server "$PKGPOD_SERVER" mcp --stdio
```

`--plan-repo demo` 또는 `--apply-repo demo`를 추가하기 전에 `capabilities_get`으로 범위를 확인하세요. 승인은 사람이 담당합니다. 읽기 전용 WebDAV나 rclone은 배포 주소의 `/dav/demo/versions/1/`을 사용하고 Basic 인증 비밀번호에 토큰을 넣으세요.

### Webhook 수신

원본 본문에 HMAC-SHA256을 적용해 `X-Pkgpod-Signature-256`을 검증합니다. 서명된 `delivery_id`로 중복을 제거하세요. 재시도에서도 ID는 유지되며 순서가 바뀌어 도착할 수 있습니다. 수동 재전송 전 `pkgpod webhook list --after 0 --limit 50`으로 이력을 확인하세요.

[원격 MCP](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/automation.md#optional-remote-mcp) · [수신 설정](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/operations.md#webhook-delivery)

---

**다음**　[배포와 저장장치](https://github.com/shinys000114/pkgpod/wiki/Deployment-ko)
