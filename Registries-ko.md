**한국어** · [목차](https://github.com/shinys000114/pkgpod/wiki/Home-ko)　/　[English](https://github.com/shinys000114/pkgpod/wiki/Registries)　/　[1.0.0-rc1](https://github.com/shinys000114/pkgpod/releases/tag/v1.0.0-rc1)

## OCI와 PyPI

### 로컬 OCI 이미지 푸시

실습 관리자 세션에서 `pkgpod repo create images`를 실행한 뒤 `pkgpod token create images --role publisher --ttl-seconds 3600`으로 토큰을 발급합니다. 토큰 값을 비밀번호로 사용하세요. 호스트 뒤의 첫 경로가 저장소를 결정합니다. 로컬에 `my-local-image:latest` 이미지가 있고 Docker가 루프백 HTTP를 지원해야 합니다.

```bash
read -rsp 'Publisher token: ' registry_token
printf '%s' "$registry_token" | docker login 127.0.0.1:9090 -u pkgpod --password-stdin
unset registry_token
docker tag my-local-image:latest 127.0.0.1:9090/images/demo/app:rc1
docker push 127.0.0.1:9090/images/demo/app:rc1
docker pull 127.0.0.1:9090/images/demo/app:rc1
docker logout 127.0.0.1:9090
```

기록해 둔 푸시 다이제스트를 사용해 레지스트리 호스트 뒤에 `images/demo/app@sha256:…`을 지정하면 같은 이미지를 다시 받을 수 있습니다. 태그가 이동해도 이전 매니페스트는 다이제스트로 조회할 수 있습니다. RC1의 한도는 블롭당 4 GiB, 매니페스트당 4 MiB입니다. 업로드 체크포인트는 24시간 동안 활동이 없으면 만료됩니다. OCI 그룹은 읽기 전용입니다.

### Python wheel 제공

`sample-pkg` 프로젝트의 유효한 `sample_pkg-1.0-py3-none-any.whl`을 준비하세요. CLI로 파일을 올려 공개 Simple 색인을 만든 뒤, 현재 Python 환경에 설치하지 않고 pip로 다운로드합니다.

```bash
pkgpod repo create python-lab
wheel=sample_pkg-1.0-py3-none-any.whl
pkgpod file publish python-lab --put "$wheel=$wheel" \
  --expected-version 0 --request-id wheel-first
pkgpod distribution publish python-lab --version 1 --format pypi \
  --host 127.0.0.1:9090 --prefix python --public
python3 -m pip download --no-deps --dest fetched \
  --index-url http://127.0.0.1:9090/python/simple/ sample-pkg==1.0
cmp "$wheel" "fetched/$wheel"
```

원본을 하나로 제한하려면 pip 설정에 추가 색인이 있는지도 확인하세요. 패키지 클라이언트의 다운로드가 성공하더라도 해당 클라이언트의 업로드 명령까지 지원한다는 뜻은 아닙니다. [지원 형식](https://github.com/shinys000114/pkgpod/wiki/Supported-formats-ko)과 [호스팅 입력 형식](https://github.com/shinys000114/pkgpod/blob/v1.0.0-rc1/docs/distribution.md#hosted-package-indexes)을 참고하세요.

---

**다음**　[미러·프록시·포크](https://github.com/shinys000114/pkgpod/wiki/Upstreams-ko)
