**한국어** · [목차](https://github.com/shinys000114/pkgpod/wiki/Home-ko)　/　[English](https://github.com/shinys000114/pkgpod/wiki/Supported-formats)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## 지원 형식

RC1의 23개 형식은 모두 자체 호스팅과 그룹을 지원합니다. 그룹 쓰기와 패키지 클라이언트에서 직접 업로드할 수 있는 범위는 형식마다 다릅니다. 형식 이름을 누르면 해당 시험 코드를 볼 수 있습니다.

**조건부**는 특정 원본 구조나 프로토콜 동작이 필요하다는 뜻입니다. **선택** 포크는 선택한 스냅샷을 복사합니다. **캐시** 포크는 동기화 때 고정된 경로만 포함하며 원본 URL이 남을 수 있습니다. 오프라인 설치는 별도로 확인하세요.

| 형식과 시험 | 프록시 | 미러 | 포크 | 범위 |
|---|---|---|---|---|
| [files](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/sources.py) | 지원 | 지원 | 선택 | 매니페스트, 해시, 고정 경로 |
| [deb](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/apt_source.py) | 지원 | 지원 | 선택 | 서명된 by-hash와 여러 suite 지원. 그룹은 단일 suite |
| [rpm](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/rpm_source.py) | 지원 | 지원 | 선택 | DNF로 서명된 repomd.xml과 primary 확인 |
| [apk](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_apk_source.py) | 조건부 | 지원 | 선택 | 미서명 v2. 프록시는 아키텍처별 해시 파일 필요 |
| [arch](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_arch_source.py) | 지원 | 지원 | 선택 | pacman DB와 files, 서명 키 교체 |
| [ipk](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/feeds.py) | 지원 | 지원 | 선택 | Packages와 Packages.gz. opkg가 원본 서명 확인 |
| [oci](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/oci.py) | 지원 | 지원 | 선택 | 태그, 다이제스트, 중첩 매니페스트, 참조 아티팩트. 그룹 읽기 전용 |
| [helm](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/chart_import.py) | 조건부 | 지원 | 선택 | 선택한 차트와 출처 증명. 프록시는 크기를 포함한 HEAD 필요 |
| [conda](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/feeds.py) | 지원 | 지원 | 선택 | 선택한 플랫폼과 noarch |
| [cran](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/chart_import.py) | 조건부 | 지원 | 선택 / 캐시 | 현재 소스 선택. Archive 자동 탐색 제외 |
| [pypi](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_pypi.py) | 조건부 | 미지원 | 캐시 | pip, PEP 691, 별도 파일 원본 설정 |
| [npm](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_npm.py) | 조건부 | 미지원 | 캐시 | 메타데이터와 tarball. 실시간 검색 캐시 제외 |
| [cargo](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_cargo.py) | 조건부 | 미지원 | 캐시 | 희소 색인과 다운로드. 검색 별도 |
| [go](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_go.py) | 조건부 | 미지원 | 캐시 | 버전 목록, info, mod, zip |
| [maven](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_maven.py) | 조건부 | 미지원 | 캐시 | POM·JAR 경로와 선택적 실시간 그룹 프록시 |
| [pub](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_dart.py) | 조건부 | 미지원 | 캐시 | Dart pub v2 메타데이터와 아카이브 |
| [nuget](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_nuget.py) | 조건부 | 미지원 | 캐시 | v3 서비스 색인, 플랫 컨테이너. 신규 자체 호스팅 저장소와 그룹 검색 |
| [gems](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_gems.py) | 조건부 | 미지원 | 캐시 | Bundler 압축 색인과 gem 파일 |
| [composer](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_composer.py) | 조건부 | 미지원 | 캐시 | 전체 p2 문서와 동일 출처 ZIP. 축약 메타데이터 제외 |
| [galaxy](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_galaxy.py) | 조건부 | 미지원 | 캐시 | Ansible Galaxy v3 목록, 페이지 이동, 의존성 |
| [swift](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_swift.py) | 조건부 | 미지원 | 캐시 | SwiftPM 버전과 아카이브. 원본 서명·대체 링크 헤더 전달 제외 |
| [conan](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_conan.py) | 조건부 | 미지원 | 캐시 | Conan 2 전용 접두 경로, 익명 읽기, 리비전 |
| [terraform](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/tests/registry_terraform.py) | 조건부 | 미지원 | 캐시 | 모듈과 제공자, 동일 출처 다운로드 |

세부 사용법 · [APT와 RPM 서명](https://github.com/shinys000114/pkgpod/wiki/Signed-packages-ko) · [OCI와 PyPI](https://github.com/shinys000114/pkgpod/wiki/Registries-ko) · [미러·프록시·포크](https://github.com/shinys000114/pkgpod/wiki/Upstreams-ko)

---

**다음**　[APT와 RPM 서명](https://github.com/shinys000114/pkgpod/wiki/Signed-packages-ko)
