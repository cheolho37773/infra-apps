# infra-apps

u-server 서비스별 **값 파일** 저장소입니다. ArgoCD가 이 저장소의 `main`을 감시해 배포합니다.

| 경로 | 내용 | 수정 주체 |
|---|---|---|
| `apps/<svc>/frontend.yaml`, `backend.yaml` | 이미지 tag·digest, replicas, size, env | deploy-bot(버전), 에이전트(PR) |
| `apps/<svc>/app-secret.yaml` | 앱 비밀값 **암호문**(SealedSecret encryptedData) | 에이전트·관리자(PR) |
| `sealed-secrets-cert.pem` | 봉인용 **공개 인증서** (암호화만 가능, 공개해도 안전) | 관리자 |

- 차트와 구조는 [`infra`](https://github.com/cheolho37773/infra) 저장소의 `charts/service`가 정합니다. 허용된 키는 `values.schema.json`을 보세요.
- **평문 비밀값과 `.env`는 절대 커밋하지 마세요.** 봉인 방법: `infra` 저장소 docs/01 §9-4.
