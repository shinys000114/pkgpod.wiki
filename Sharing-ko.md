**한국어** · [목차](https://github.com/shinys000114/pkgpod/wiki/Home-ko)　/　[English](https://github.com/shinys000114/pkgpod/wiki/Sharing)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## 공유와 파일 요청

### 파일 하나 공유하기

`demo` → **공유 링크**에서 특정 파일 버전과 만료 시간을 선택합니다. 아래 CLI 예제는 [빠른 시작](https://github.com/shinys000114/pkgpod/wiki/Quick-start-ko)의 v1을 사용하고 1시간 뒤에 만료됩니다. 비공개 터미널에서 실행하세요.

```bash
pkgpod share create demo hello.txt --version 1 --ttl-seconds 3600
pkgpod share list demo
```

주소를 가진 사람은 발급자의 현재 권한이 허용하는 범위에서 만료 또는 폐기 전까지 사용할 수 있습니다. 전체 링크는 한 번만 표시됩니다. 나중에 롤백해도 링크는 v1을 가리킵니다.

### 검토 후 게시할 파일 받기

1. 자체 호스팅 Files 저장소에서 저장소 관리자로 **파일 요청**을 엽니다. 대상 경로, 만료 시각, 파일 수와 용량 한도를 설정합니다.
2. 가능하면 사용 가능한 계정 하나로 제한합니다. 계정을 비우면 주소를 가진 누구나 제출할 수 있습니다. 링크는 비공개로 전달하세요.
3. 제출자는 HTTPS 또는 루프백으로 접속합니다. 같은 브라우저에서 같은 파일을 다시 선택해 전송을 재개할 수 있습니다. 대기 영수증(HTTP 202)은 검토를 기다린다는 뜻입니다.
4. 수신함에서 경로와 SHA-256을 확인합니다. 선택한 파일을 한 버전으로 승인하거나 반려하세요. 승인한 버전의 공개 배포는 별도로 결정합니다.

미완료·반려 업로드도 예약된 용량을 소모합니다. 요청을 닫으면 전송이 즉시 중단됩니다. 대기 파일은 종료 또는 만료 후 설정한 기간 동안 검토할 수 있습니다.

[파일 요청 명령과 영수증 상태](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/automation.md#collect-files-for-review)

---

**다음**　[pkgpod 사용 안내](https://github.com/shinys000114/pkgpod/wiki/Home-ko)
