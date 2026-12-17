**한국어** · [목차](https://github.com/shinys000114/pkgpod/wiki/Home-ko)　/　[English](https://github.com/shinys000114/pkgpod/wiki/Groups-and-releases)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## 그룹과 릴리즈

### 여러 저장소를 한 주소로 제공

**그룹**은 같은 형식의 저장소 버전 2~32개를 고정해 묶습니다. **팀**은 사용자 묶음입니다. [빠른 시작](https://github.com/shinys000114/pkgpod/wiki/Quick-start-ko)에서 만든 `demo@1`에는 `hello.txt`가 있습니다. 아래에서는 Files 저장소를 하나 더 만듭니다. 선택한 모든 파일은 실습 서버에서 인증 없이 다운로드할 수 있게 됩니다.

```bash
pkgpod repo create extras
printf 'release notes\n' > notes.txt
pkgpod file publish extras --put notes.txt=notes.txt \
  --expected-version 0 --request-id extras-first
pkgpod group preview combined --expected-version 0 --format files \
  --member demo@1 --member extras@1 --host 127.0.0.1:9090 --prefix combined
```

미리보기 결과를 검토한 뒤 같은 입력으로 `publish`를 실행합니다. 다음 변경부터는 **그룹 자체의 현재 버전**을 기준으로 지정하세요.

```bash
pkgpod group publish combined --expected-version 0 --format files \
  --member demo@1 --member extras@1 --host 127.0.0.1:9090 --prefix combined --public
curl -fsS http://127.0.0.1:9090/combined/hello.txt
curl -fsS http://127.0.0.1:9090/combined/notes.txt
```

같은 경로나 패키지 식별자에 서로 다른 내용이 있으면 게시가 중단되고 이전 배포 세대가 유지됩니다. 출처를 확인하세요. Files의 충돌을 명시적으로 해결하려면 `--prefer hello.txt=demo` 같은 옵션을 **미리보기와 게시 양쪽에** 넣습니다. 멤버 순서에 의존하지 마세요. 중첩 그룹과 승인이 필요한 원본은 제외됩니다.

### 여러 저장소를 하나의 릴리즈로 고정

번들은 색인을 합치지 않고 버전과 해시를 기록합니다. 채널은 특정 번들을 가리킵니다. 아래는 새 채널의 첫 세대를 만드는 예제입니다.

```bash
pkgpod bundle create candidate --pin demo@1 --pin extras@1
pkgpod channel promote testing --bundle candidate --expected-generation 0
pkgpod channel show testing --generation 1
pkgpod file download demo hello.txt --channel testing --generation 1
```

채널 승격 도중 서로 다른 릴리즈가 섞이지 않도록 여러 명령에서 같은 세대를 지정하세요. 기존 공개 배포는 독립적으로 유지됩니다. [그룹 쓰기 대상](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/repositories.md#upload-through-a-pinned-group)과 [릴리즈 검사](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/automation.md#check-a-release-before-moving-a-channel)를 참고하세요.

---

**다음**　[GitHub Actions·API·MCP](https://github.com/shinys000114/pkgpod/wiki/Automation-ko)
