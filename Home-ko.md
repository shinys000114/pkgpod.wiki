**한국어** · [목차](https://github.com/shinys000114/pkgpod/wiki/Home-ko)　/　[English](https://github.com/shinys000114/pkgpod/wiki/Home)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## pkgpod 사용 안내

pkgpod는 파일과 패키지를 한 서버에서 관리합니다. Rust 바이너리 하나와 SQLite로 시작할 수 있습니다. 여러 변경을 저장소 버전 하나로 묶고, 다음 버전을 준비하는 동안 이용자에게는 이미 검증한 버전을 계속 제공할 수 있습니다.

> **RC1을 시험할 때** 빈 데이터 디렉터리로 시작하세요. [구버전 서버](https://github.com/shinys000114/pkgpod/tree/0.0.0)의 DB, 키, 백업은 따로 보존하세요. 기존 DB를 새 바이너리로 직접 여는 업그레이드는 지원하지 않습니다.

### 작업별 안내

| 하려는 일 | 가이드 |
|---|---|
| 로컬 서버를 띄우고 첫 파일 게시하기 | [빠른 시작](https://github.com/shinys000114/pkgpod/wiki/Quick-start-ko) |
| 삭제한 파일 복구와 이전 버전 조회 | [파일과 롤백](https://github.com/shinys000114/pkgpod/wiki/Files-and-versions-ko) |
| 팀 권한 부여와 토큰 범위 제한 | [계정과 권한](https://github.com/shinys000114/pkgpod/wiki/Permissions-ko) |
| 23개 형식별 저장소 기능 비교 | [지원 형식](https://github.com/shinys000114/pkgpod/wiki/Supported-formats-ko) |
| 패키지 색인 서명과 공개 키 배포 | [APT와 RPM 서명](https://github.com/shinys000114/pkgpod/wiki/Signed-packages-ko) |
| 컨테이너 이미지 푸시와 Python 패키지 설치 | [OCI와 PyPI](https://github.com/shinys000114/pkgpod/wiki/Registries-ko) |
| 외부 저장소 동기화 방식 선택 | [미러·프록시·포크](https://github.com/shinys000114/pkgpod/wiki/Upstreams-ko) |
| 저장소 통합과 검증한 버전 묶음 배포 | [그룹과 릴리즈](https://github.com/shinys000114/pkgpod/wiki/Groups-and-releases-ko) |
| CI에서 게시하거나 AI 클라이언트 연결하기 | [GitHub Actions·API·MCP](https://github.com/shinys000114/pkgpod/wiki/Automation-ko) |
| 호스트 분리, TLS 설정, 볼륨 추가 | [배포와 저장장치](https://github.com/shinys000114/pkgpod/wiki/Deployment-ko) |
| 서비스 전환 전 복원 연습 | [백업과 복구](https://github.com/shinys000114/pkgpod/wiki/Recovery-ko) |
| 게시 오류와 오래된 다운로드 원인 찾기 | [문제 해결](https://github.com/shinys000114/pkgpod/wiki/Troubleshooting-ko) |
| 파일 공유와 제출 파일 검토 | [공유와 파일 요청](https://github.com/shinys000114/pkgpod/wiki/Sharing-ko) |

### 게시하면 어디까지 바뀌나요?

**저장소**는 비공개로 시작합니다. 내용을 게시하면 저장소 버전이 바뀝니다. **공개 배포**는 선택한 버전을 로그인 없이 제공합니다. 저장소가 v4가 되어도 공개 배포가 v3을 가리키면 이용자는 계속 v3을 받습니다. 검토 후 배포 버전을 별도로 변경하세요.

**팀(team)**은 사용자 묶음이고 **그룹(group)**은 저장소 묶음입니다. **번들(bundle)**은 형식이 달라도 여러 저장소 버전을 고정할 수 있습니다. **채널(channel)**은 이용자가 특정 번들을 이름으로 찾게 해 줍니다.

[다운로드](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1) · [소스](https://github.com/shinys000114/pkgpod/tree/v1.0.0-rc1) · [API 명세](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/api/openapi.json) · [문제 신고](https://github.com/shinys000114/pkgpod/issues)

---

**다음**　[빠른 시작](https://github.com/shinys000114/pkgpod/wiki/Quick-start-ko)
