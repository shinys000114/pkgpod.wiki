**한국어** · [목차](https://github.com/shinys000114/pkgpod/wiki/Home-ko)　/　[English](https://github.com/shinys000114/pkgpod/wiki/Recovery)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## 백업과 복구

### 격리 복원 연습

서버 바이너리를 사용하세요. 독립 CLI에는 이 명령이 없습니다. 단일 볼륨 실습에서는 터미널 A에서 서버를 멈추고 `pkgpod-lab` 안에서 기존 `data` 변수를 유지합니다. 백업 경로와 복원 경로 모두 새 경로여야 합니다.

> **모든 백업 범위에 카탈로그와 개인 서명 키가 평문으로 포함됩니다.** 실제 데이터는 접근을 제한한 암호화 저장소에 보관하고 원본 장치와 분리된 독립 사본도 두세요.

```bash
umask 077
workdir=$(mktemp -d)
./pkgpod check --data-dir "$data" &&
./pkgpod backup --data-dir "$data" --output "$workdir/backup" &&
./pkgpod verify-backup --input "$workdir/backup" &&
./pkgpod restore --input "$workdir/backup" --data-dir "$workdir/restored" &&
./pkgpod check --data-dir "$workdir/restored"
```

모든 명령이 성공해야 합니다. 추가 볼륨이 있으면 원본 검사와 백업 시 모든 `--volume PATH`를 전달하세요. 복원본은 별도 경로를 사용합니다. 네트워크가 격리된 환경에서 대표적인 고정 버전 파일을 내려받아 해시를 대조하세요. 복원된 세션과 예약 작업이 여전히 유효할 수 있습니다.

| 백업 범위 | 보존하거나 복구해야 할 내용 |
|---|---|
| 기본 전체 백업 | 독립 복원에 필요한 프록시 본문은 백업 전에 모두 받아 두세요 |
| `--mode exclude-proxy` | 다시 받을 수 있는 프록시 본문만 제외합니다. 나중에 원본에서 사라질 수 있습니다 |
| `--mode metadata` | 본문이 전혀 포함되지 않습니다. 일치하는 객체 루트를 별도로 보존하세요 |
| `--repo NAME` | 선택한 저장소의 이력에 속한 본문을 포함합니다. 다른 저장소 본문은 빠질 수 있습니다 |

JSON의 `coverage`에서 빠진 범위를 확인하세요. 복원은 기본적으로 누락된 객체도 요구합니다. 보존한 객체 루트를 `--object-root PATH`로 지정할 수 있습니다. `--allow-proxy-refetch`는 다시 받을 수 있는 누락 본문을 이후 조회 시점에 가져오도록 남깁니다.

### 기존 주소를 다시 사용하기 전

1. 모든 쓰기와 백그라운드 워커를 중지합니다. 원본 카탈로그는 보존합니다.
2. 검증된 백업에 대해 `recovery evidence`로 최종 발급 이력을 기록합니다. `recovery reconcile`로 차이를 대조합니다.
3. 백업 이후 발급된 버전, 계정 변경, 예약 작업과 전송 ID를 확인합니다. 검토한 정확한 다이제스트만 적용합니다.
4. 기록이 불완전하면 별도 식별자와 주소로 복구합니다. 클라이언트가 이미 본 버전 번호를 과거 카탈로그가 재사용하게 두지 마세요.

[복구 명령 상세](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/operations.md#reconcile-issued-versions-before-reusing-an-address) · [전환 리허설](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/cutover.md)

---

**다음**　[문제 해결](https://github.com/shinys000114/pkgpod/wiki/Troubleshooting-ko)
