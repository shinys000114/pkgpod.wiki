**한국어** · [목차](https://github.com/shinys000114/pkgpod/wiki/Home-ko)　/　[English](https://github.com/shinys000114/pkgpod/wiki/Permissions)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## 계정과 권한

**팀(team)**은 사용자에게 권한을 부여할 때 사용합니다. **그룹(group)**은 여러 저장소를 하나의 주소로 제공합니다. 팀 가입은 사용자의 권한을 바꿀 수 있고, 그룹의 저장소 구성은 클라이언트가 받는 내용을 바꿀 수 있습니다.

### 팀에 읽기 권한 부여

실습 관리자 계정에서 실행하세요. 기존 권한을 덮어쓰지 않도록 **새 빈 저장소**에서 실습합니다.

```bash
pkgpod repo create reports
read -rsp 'New password for alex: ' pw
printf '%s\n' "$pw" | pkgpod user create alex --password-stdin
unset pw
pkgpod team create readers
pkgpod team set-members readers --member alex
pkgpod repo grants reports
pkgpod repo set-grants reports --grant team:readers:reader
pkgpod repo grants reports --details
pkgpod people --user alex
```

`team set-members`는 수동으로 등록한 구성원을, `repo set-grants`는 명시적으로 부여한 권한 목록 전체를 교체합니다. 기존 목록을 먼저 조회하고 유지할 항목도 모두 넣으세요. 디렉터리 권한은 추가 방식입니다. 저장소 전체 읽기 권한이 있는 사용자에게 `reports/daily` 권한을 줘도 다른 디렉터리가 숨겨지지 않습니다.

### 실제 요청자의 권한 확인

확인할 사용자 또는 문제가 발생한 토큰으로 다음 명령을 실행하세요.

```bash
pkgpod whoami --details
pkgpod repo access reports
pkgpod repo paths reports
```

범위 제한 토큰에는 저장소 하나, 역할 상한, 만료 시각이 지정됩니다. 서버는 소유자의 현재 권한도 확인합니다. 토큰 역할은 `reader`, `publisher`, `maintainer`, `release_manager`입니다. 로컬 로그인 세션은 12시간 유지됩니다.

필요할 때만 아래 명령으로 1시간짜리 읽기 토큰을 발급하세요. 비밀값은 한 번 출력됩니다. 로그, 채팅, 명령 기록과 화면 캡처에 남기지 마세요.

```bash
pkgpod token create reports --role reader --ttl-seconds 3600
```

자동 작업에는 서비스 계정을 사용하세요. 패스키를 등록하려면 설정한 관리 주소에서 로컬 계정으로 먼저 로그인합니다. 사용자를 비활성화하면 세션과 토큰이 폐기됩니다. 재활성화하기 전에 소속 팀과 패스키를 검토하세요.

[세부 역할, OIDC, 패스키와 CI 계정](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/configuration.md)

---

**다음**　[지원 형식](https://github.com/shinys000114/pkgpod/wiki/Supported-formats-ko)
