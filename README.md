# infra-apps

개인 홈 서버(k3s)에서 실행되는 서비스들의 **배포 값 저장소**입니다.
이미지 버전(tag + digest), 레플리카 수, 환경변수, 봉인된 비밀값이 여기에 있고, **ArgoCD가 이 저장소의 `main`을 감시해 바뀐 값을 자동으로 배포**합니다.

> 공개 저장소입니다. 평문 비밀값과 `.env`는 절대 커밋하지 않습니다. 비밀값은 Sealed Secrets로 암호화한 암호문만 둡니다.

## 저장소 관계

```mermaid
flowchart LR
  svc[서비스 저장소<br/>코드 · 버전 태그] -->|GitHub Actions 빌드| reg[(Container Registry)]
  svc -->|배포 봇: tag+digest 커밋| apps[infra-apps<br/>값 파일]
  agent[서비스 에이전트] -->|PR change/svc/설명| apps
  infra[infra<br/>Helm 차트 · 관리자 고정값] --> argo[ArgoCD]
  apps --> argo
  argo -->|Helm 렌더링 · 동기화| k3s[(k3s 클러스터)]
  k3s -.이미지 pull.-> reg
```

- **차트와 허용 키**는 [infra](https://github.com/cheolho37773/infra) 저장소의 `charts/service`(`values.schema.json`)가 정합니다.
- 리소스·보안 설정·도메인 같은 **관리자 고정값**은 infra 저장소에 있으며, 이 저장소의 값보다 우선합니다.

## 구조

| 경로 | 내용 | 수정 주체 |
|---|---|---|
| `apps/<svc>/backend.yaml` | 백엔드 이미지 tag·digest, replicas, size, env | 배포 봇(버전), 에이전트(PR) |
| `apps/<svc>/frontend.yaml` | 프론트엔드 이미지 tag·digest, replicas, size, env | 배포 봇(버전), 에이전트(PR) |
| `apps/<svc>/app-secret.yaml` | 앱 비밀값 **암호문**(SealedSecret encryptedData) | 에이전트·관리자(PR) |
| `sealed-secrets-cert.pem` | 봉인용 **공개 인증서** (암호화만 가능, 공개해도 안전) | 관리자 |
| `.github/workflows/values-check.yml` | PR 검사 | 관리자 |

## 값이 바뀌는 방법

| 경우 | 방법 |
|---|---|
| 새 버전 배포 | 서비스 저장소에 `vX.Y.Z` 태그 push → 빌드 후 배포 봇이 `deploy(<svc>): vX.Y.Z` 커밋. 이전 최고 버전보다 높을 때만 반영 |
| 환경변수·레플리카 변경 | `change/<svc>/<설명>` 브랜치로 PR → 검사 통과 후 머지 |
| 롤백 | 해당 `deploy(...)` 커밋을 revert하는 PR (브랜치 이름 규칙 동일) |
| 비밀값 변경 | 공개 인증서로 봉인한 암호문을 `app-secret.yaml`에 넣어 PR |

> `env`는 공개된 평문입니다. 공개돼도 되는 값만 두고, 비밀값과 개인을 특정하는 값(관리자 계정 ID, 개인 이메일 등)은 앱 비밀값(`app-secret.yaml`)으로 넣습니다.

## PR 검사 (`values-check`)

값 파일을 바꾸는 PR은 아래 세 가지를 모두 통과해야 머지됩니다.

1. 브랜치 이름이 `change/<svc>/<설명>` 형식이고, **그 서비스의 값 파일만** 바뀌었는지
2. 파일마다 YAML 문서 1개, 관리자 전용 키(`platform`) 없음
3. ArgoCD와 같은 순서(값 파일 → 관리자 고정값)로 차트 schema 검증과 Helm 렌더링 성공

**예외**: 루트 `README.md`의 수정·추가**만** 있는 PR은 값 검사를 생략합니다. README 삭제·이름 변경이 있거나 다른 파일이 하나라도 섞이면 위 검사를 그대로 거칩니다.

머지 후 ArgoCD가 주기적으로 변경을 감지해 자동 반영하고, 결과는 관리자에게 메일로 전달됩니다.
