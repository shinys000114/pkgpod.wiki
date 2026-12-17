**한국어** · [목차](https://github.com/shinys000114/pkgpod/wiki/Home-ko)　/　[English](https://github.com/shinys000114/pkgpod/wiki/Troubleshooting)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## 문제 해결

### 실패한 지점 찾기

문제가 발생한 클라이언트와 같은 서버 주소와 인증 정보로 실행하세요. `demo`는 해당 저장소 이름으로 교체합니다.

```bash
pkgpod --version
pkgpod whoami --details
pkgpod repo access demo
pkgpod version list demo --limit 5
```

| 증상 | 확인과 조치 |
|---|---|
| CLI에 `serve`가 없음 | 서버판을 설치하세요. 두 압축 파일의 실행 파일 이름은 모두 `pkgpod`입니다 |
| 로그인은 되지만 저장소가 보이지 않음 | `PKGPOD_SERVER`, 토큰 범위, 팀 소속, 경로 권한을 확인하세요. [계정과 권한](https://github.com/shinys000114/pkgpod/wiki/Permissions-ko) 참고 |
| 게시 중 `version_conflict` 또는 종료 코드 3 | 최신 버전과 차이를 조회하세요. 동일한 요청을 재시도할 때만 이전 요청 ID를 유지합니다 |
| 계획 적용 중 `approval_required` | 별도의 승인자가 저장한 계획을 검토해야 합니다. 적용 전 자격과 만료 시각을 확인하세요 |
| 업로드 중단 또는 HTTP 408 | 요청 영수증을 먼저 조회하세요. 브라우저에서 8 MiB 이상 파일은 마지막 활동 후 24시간 안에 같은 파일을 다시 선택해 재개할 수 있습니다 |
| HTTP 413 | 역방향 프록시의 한도와 `GET /api/v1/repos/NAME/upload-limits`를 비교하세요. Files의 객체당 상한은 10 GiB이고 저장소 규칙이 더 낮을 수 있습니다 |
| 공개 다운로드가 이전 버전임 | `distribution show`와 `version list`를 비교하세요. 고정된 그룹 멤버, 채널 세대와 클라이언트 캐시도 확인하세요 |
| APT 키 검증 실패 | suite, 활성 배포 세대, URL과 지문을 확인하세요. 서명 검사를 끄지 마세요 |
| 프록시에서 파일을 가져오지 못함 | 허용한 원본 주소, 끝 슬래시, 리다이렉트 정책, 원본 신뢰 설정과 형식별 조건을 확인하세요 |
| 객체 볼륨이 사라짐 | 쓰기를 멈추고 재시작 전 마운트와 볼륨 식별 정보를 확인하세요. [배포와 저장장치](https://github.com/shinys000114/pkgpod/wiki/Deployment-ko) 참고 |

### 문제 신고에 필요한 정보

게시 실패 시 버전, 요청 ID, 응답 상태와 민감한 내용을 지운 CLI 출력을 기록하세요. 다운로드 문제는 형식, 경로, 클라이언트 버전과 예상 해시를 포함하세요. [이슈 등록](https://github.com/shinys000114/pkgpod/issues) 전에 토큰, 쿠키, 초대 URL, 내부 호스트 이름과 서명 자료를 제거하세요.

---

**다음**　[공유와 파일 요청](https://github.com/shinys000114/pkgpod/wiki/Sharing-ko)
