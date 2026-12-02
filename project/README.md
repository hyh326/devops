# 방명록 (DevOps)

6주차부터 사용한 방명록(guestbook) 앱 하나로 Docker → Docker Compose → Kubernetes → GitHub Actions → Argo CD까지 수업 파이프라인을 끝까지 진행했다.

- 작성: 황유현 (GitHub: hyh326), 컴퓨터정보공학과 B반
- 발표 자료: [presentation.pptx](presentation.pptx)

## 1. 아키텍처

```
코드 ──git push──▶ GitHub (hyh326/devops)
                     │ PR + Branch Protection (PR 필수, build 검사 통과 필수)
                     ▼
               GitHub Actions ──린트 & 테스트 & 빌드──▶ ghcr.io/hyh326/guestbook:커밋해시
                                                             │ 이미지 pull
                                                             ▼
┌──────────────────── Kubernetes (minikube) ────────────────────┐
│ [Service: guestbook, NodePort 30080]                          │
│        │ selector: app=guestbook                              │
│ [Deployment: guestbook, replicas 2] ── Pod ── Pod  ◀── ConfigMap, Secret
│        │                                                      │
│ [Service: redis, ClusterIP 6379] ── [Deployment: redis] ── Pod │
└───────────────────────────────────────────────────────────────┘
        ▲                        ▲
사용자 ──브라우저──┘        Argo CD가 Git(guestbook/k8s)을 보고 동기화
```

## 2. 기술 스택

| 구분 | 사용한 것 |
|---|---|
| 앱 | Python 3.12, Flask 3.0.3, Redis (redis-py 5.0.7) |
| 컨테이너 | Docker, Docker Compose (nginx + web + Redis) |
| 오케스트레이션 | Kubernetes (minikube, docker 드라이버) |
| CI | GitHub Actions (`.github/workflows/build.yml`): ruff 린트 → unittest → 이미지 빌드 → ghcr.io push |
| 이미지 저장소 | GitHub Container Registry (ghcr.io) |
| CD | Argo CD (GitOps, 자동 동기화 + prune + selfHeal) |

## 3. 실행 방법

```bash
# 1. 클러스터 켜기
minikube start --driver=docker

# 2. 코드 받기
gh repo clone hyh326/devops
cd devops/guestbook

# 3. Secret 만들기 (실제 secret.yaml은 Git에 없음)
cp k8s/secret.yaml.example k8s/secret.yaml
nano k8s/secret.yaml          # REDIS_PASSWORD의 CHANGE_ME를 원하는 값으로 변경

# 4. 배포
kubectl apply -f k8s

# 5. 확인: guestbook Pod 2개, redis Pod 1개가 Running
kubectl get pods

# 6. 접속
minikube service guestbook
```

Argo CD로 배포하려면 Argo CD를 설치한 뒤(설치 과정은 [week13](../week13/README.md) 참고) 저장소 루트에서 실행한다.

```bash
kubectl apply -f argocd-application.yaml
```

## 4. 배포 절차

```
코드 PR 및 merge
  ↓
GitHub Actions (린트, 테스트, 빌드)
  ↓
ghcr.io에 이미지 게시 (태그 = 커밋 해시, 예: 62028ac)
  ↓
deployment.yaml의 이미지 태그 변경 (PR merge)
  ↓
Argo CD가 Git 변경을 감지
  ↓
Kubernetes 롤링 업데이트
```

- main은 보호 규칙이 걸려 있어 직접 push할 수 없고, PR과 `build` 검사 통과가 필요하다.
- 이미지는 main에서 실행된 CI에서만 push된다. PR에서는 빌드까지만 한다.
- CI가 이미지를 올려도 Git의 `image:`가 바뀌지 않으면 배포되지 않는다. 배포는 이미지 태그를 바꾸는 PR로 한다.
- 되돌리기는 `git revert`로 한다. `kubectl set image`나 `rollout undo`는 selfHeal이 Git 상태로 되돌린다.

실제 예: 제목을 `CI/CD`로 바꾸는 코드 PR(#13) → 이미지 `62028ac` → 태그 변경 PR(#14) → Argo CD `Synced · Healthy`

## 5. 설정 (ConfigMap / Secret)

**ConfigMap `guestbook-config`** (`k8s/configmap.yaml`)

| 키 | 값 | 설명 |
|---|---|---|
| `APP_TITLE` | `황유현의 방명록` | 화면 제목 |
| `THEME_COLOR` | `#16a34a` | 화면 색 |
| `REDIS_HOST` | `redis` | Redis Service 이름 |
| `REDIS_PORT` | `6379` | Redis 포트 |

**Secret `guestbook-secret`**

| 키 | 설명 |
|---|---|
| `REDIS_PASSWORD` | 수업용 비밀번호 |

- Deployment에서 `envFrom`으로 둘 다 환경 변수로 넣는다.
- Secret은 암호화가 아니라 base64 인코딩이라 누구나 풀 수 있다. 그래서 `secret.yaml`은 `.gitignore`로 제외하고 `secret.yaml.example`(`CHANGE_ME`)만 올렸다.
- probe: liveness `/healthz`, readiness `/readyz` (포트 5000)
- resources: requests `cpu 100m, memory 64Mi`, limits `cpu 500m, memory 128Mi`

**설정 바꿔서 해본 것**

| 항목 | 바꾼 것 | 결과 |
|---|---|---|
| APP_TITLE | `황유현의 방명록`으로 변경 | 화면 제목이 바뀜 |
| THEME_COLOR | `#e11d48`로 변경 후 재시작 | 화면 색이 바뀜 |
| replicas | Git에서 2 → 4로 PR merge | Argo CD가 Pod를 4개로 맞춤 |
| Probe 경로 | liveness를 없는 경로 `/devops`로 변경 | CrashLoopBackOff → `deployment.yaml` 다시 apply해 원복 |
| 이미지 태그 | 제목 코드 수정 → Actions가 빌드·push | 새 태그 `62028ac` 확인 |

## 6. 트러블슈팅 기록

### 1) main에서 실행된 CI가 ghcr.io 로그인에서 실패
- 증상: replicas 4 PR(#9, `4ce42bb`) merge 후 main에서 실행된 CI가 35초 만에 실패
- 확인: `gh run view --log-failed` → 린트·테스트는 통과, `ghcr.io 로그인` 단계에서 `503 Service Unavailable`. `gh run rerun --failed`도 `EOF`로 실패
- 원인: 내 코드가 아니라 이미지 저장소 ghcr.io의 일시적 장애
- 조치: 코드는 수정하지 않고, 회복 후 다시 실행
- 결과: 로그인·push 성공

### 2) 존재하지 않는 이미지 태그 배포 (직접 해본 실험)
- 증상: 태그를 `62028a`(c 하나 뺌)로 바꾼 PR(#15) merge → Argo CD는 `Synced`인데 `Degraded`
- 확인: `kubectl describe pod <이름>`의 Events → 이미지 `not found`, 새 Pod `ImagePullBackOff`. 기존 Pod가 계속 응답해서 서비스는 유지됨
- 원인: Git에 적힌 태그가 틀림. Argo CD는 Git대로 정확히 배포했다
- 조치: `kubectl set image`로 고쳤지만 selfHeal이 바로 Git 상태로 되돌림 → Git에서 태그를 고치는 PR(#16)
- 결과: `Synced · Healthy`로 복구

### 3) PR 검사가 오지 않아 merge가 막힘
- 증상: PR(#7)에서 `gh pr checks`가 계속 `no checks reported`, 보호 규칙 때문에 merge 거부
- 확인: `gh run list`에 실행 자체가 없었고, `mergeable`은 `UNKNOWN`. 수동 실행(`gh workflow run`)은 바로 돌았음
- 원인: GitHub가 PR 이벤트를 늦게 처리함 (약 18분 지연)
- 조치: 실습 동안만 "Require status checks to pass"를 끄고("PR 필수"는 유지), 실습 후 다시 켬
- 결과: merge 완료, 보호 규칙 원복 확인

### 4) liveness probe 경로를 틀리게 했을 때
- 증상: 앱은 정상인데 `RESTARTS`가 계속 올라가다 `CrashLoopBackOff`
- 확인: `kubectl describe pod <이름>` Events → `Liveness probe failed: HTTP probe failed with statuscode: 404`
- 원인: liveness 경로를 없는 주소 `/devops`로 바꿈
- 조치: `kubectl apply -f k8s/deployment.yaml`로 원래 설정 다시 적용
- 결과: Pod 정상 Running

## 느낀 점

- Docker·Compose: 어디서 실행해도 같은 환경이고, 앱과 Redis를 한 번에 실행할 수 있다.
- Kubernetes: Pod가 죽어도 정해 둔 개수와 상태를 알아서 유지한다.
- GitHub Actions: merge 전에 린트·테스트로 깨진 코드를 막아 준다.
- Argo CD: Git 내용대로 유지하고, 직접 바꾼 것은 되돌린다.
- 다시 프로젝트를 진행한다면: 막혔을 때 바로 캡처하고 증상·확인·원인·조치 순서로 기록부터 하겠다.
