**한국어** · [목차](https://github.com/shinys000114/pkgpod/wiki/Home-ko)　/　[English](https://github.com/shinys000114/pkgpod/wiki/Files-and-versions)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## 파일과 롤백

[빠른 시작](https://github.com/shinys000114/pkgpod/wiki/Quick-start-ko)에서 만든 `demo` v1을 사용합니다. 각 행은 기본 브랜치에서 해당 작업을 마친 시점의 상태입니다.

| 작업 | 최신 버전 | 현재 `hello.txt` | v1에서 조회 |
|---|---|---|---|
| 게시 | v1 | first build | first build |
| 삭제 | v2 | 없음 | first build |
| v1으로 롤백 | v3 | first build | first build |

### 삭제, 비교, 복원

실습용 저장소에서만 실행하세요.

```bash
pkgpod file publish demo --delete hello.txt --expected-version 1 --request-id demo-delete
pkgpod version diff demo --from 1 --to 2
pkgpod file download demo hello.txt --repo-version 1
pkgpod version rollback demo --to-version 1 --expected-version 2 --request-id demo-restore
pkgpod --json operation show demo demo-restore
pkgpod file history demo hello.txt
pkgpod file download demo hello.txt | cmp - hello.txt
```

영수증에서 `version: 3`과 `rollback_from: 1`을 확인하세요. `cmp`는 일치하면 아무것도 출력하지 않습니다. 롤백은 전체 스냅샷을 복원합니다. 다른 변경을 유지하고 파일 하나만 복구하려면 과거 버전에서 해당 파일을 다운로드한 뒤 현재 버전을 기준으로 새로 게시하세요.

### 콘솔에서 같은 결과 확인

**전체 저장소 → demo → 파일**을 엽니다. 저장소 이름 옆에 현재 버전이 보입니다. **파일 게시**에서 변경을 준비하고 확정 전에 경로를 확인하세요.

![v3의 hello.txt가 보이는 파일 탭](https://raw.githubusercontent.com/wiki/shinys000114/pkgpod/files-ko.png)

**버전 이력**에서 앞의 세 작업과 요청 ID를 대조하세요. 복원하기 전에 **비교**로 변경 내용을 확인합니다.

![v1에서 복원한 v3이 보이는 버전 이력](https://raw.githubusercontent.com/wiki/shinys000114/pkgpod/versions-ko.png)

### 인증 없이 v1 다운로드하기

로컬 실습 서버에서만 실행하세요. 공개 배포를 하면 URL에 직접 쓰지 않은 파일도 포함해 **선택한 스냅샷 전체**가 공개됩니다. RC1에는 별도의 배포 해제 명령이 없습니다.

```bash
pkgpod distribution publish demo --version 1 --format files \
  --host 127.0.0.1:9090 --prefix downloads --public
curl -fsS http://127.0.0.1:9090/downloads/hello.txt
pkgpod distribution show demo
```

저장소의 최신 버전은 v3이고 공개 버전은 v1입니다. 이후 저장소 내용이 바뀌어도 배포 버전은 고정됩니다.

### 안전하게 재시도하기

- 응답이 끊기면 `operation show`로 요청 ID를 조회합니다. 같은 작업을 재시도할 때는 요청 ID, 기준 버전, 입력을 그대로 사용합니다.
- 다른 게시자가 먼저 변경했다면 차이를 확인합니다. 변경 내용을 수정한 경우 새 요청 ID를 사용합니다. 한 번에 최대 1,000개 변경을 묶을 수 있습니다.
- 작업 중인 변경에는 브랜치를, 특정 버전에 영구적인 이름을 붙일 때는 고정 라벨을 사용합니다. 저장소 안의 모든 브랜치는 버전 번호를 공유합니다.

[브랜치, 병합 충돌과 보존 정책](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/repositories.md)

---

**다음**　[계정과 권한](https://github.com/shinys000114/pkgpod/wiki/Permissions-ko)
