# 13주차 - 깃옵스(GitOps), 모니터링, 배포 전략

12주차까지는 CI가 만든 이미지를 `kubectl set image`로 손으로 배포했다. 이번 주에는 Argo CD를 설치해서 Git에 적힌 상태를 클러스터가 자동으로 따라가게 만들었다. Git으로 replicas를 바꾸고, 손으로 바꾼 것이 되돌아오는 것(selfHeal), Git에서 지운 것이 클러스터에서도 지워지는 것(prune), 이미지 태그를 바꾸는 PR만으로 배포되는 것을 확인했다. 마지막으로 존재하지 않는 이미지 태그를 Git에 적으면 어떻게 되는지 직접 실험했고, `kubectl top`으로 CPU와 메모리를 읽었다.

- Argo CD 애플리케이션 설정: `argocd-application.yaml` (저장소 루트, `guestbook/k8s`를 감시)
- 파이프라인: 코드 PR → GitHub Actions(린트, 테스트, 빌드) → ghcr.io → 이미지 태그 PR → Argo CD → 쿠버네티스

## 1. GitOps란
- Git이 곧 진실(single source of truth)이다. 클러스터에 있어야 할 상태를 Git에 적고, 클러스터는 언제나 Git과 같게 맞춘다.
- Git은 원하는 상태(desired), 클러스터는 현재 상태(actual), Argo CD는 둘을 계속 비교하고 맞추는 감시자다.

| | 푸시 방식 (CI가 직접 배포) | 풀 방식 (GitOps, Argo CD) |
|---|---|---|
| 클러스터를 바꾸는 주체 | 바깥의 CI 서버 | 클러스터 안의 Argo CD |
| 필요한 권한 | CI에 클러스터 접속 권한을 줘야 함 | 바깥에 줄 권한 없음 |
| 방화벽 뒤 클러스터 | 접속할 수 없음 | 안에서 밖(GitHub)으로 나감 |
| 배포 기록 | 파이프라인 로그를 따로 관리 | Git 히스토리 |
| 누가 손으로 고치면 | 따로 감지·복구 체계 필요 | 감지하고 되돌림(selfHeal) |
| 되돌리기 | 이전 파이프라인 다시 실행 | `git revert` |

- 내 minikube는 노트북 안에 있어서 깃허브의 러너가 직접 접속하기 어렵다. 풀 방식은 클러스터 안에서 밖으로 나가므로 이런 환경에 맞다.
- 용어: Sync(동기화, 둘을 같게 맞추기), Drift(실제 상태가 Git의 선언에서 벗어난 것), Prune(Git에서 지운 것을 클러스터에서도 지우기), Self-heal(손으로 바꾼 것을 Git 기준으로 되돌리기)

## 2. Argo CD 설치와 접속
- `argocd` 네임스페이스를 만들고 공식 YAML을 `--server-side --force-conflicts`로 적용했다. `-n argocd`가 빠지면 default에 섞여 설치된다.
- 파드 7개가 모두 Running이 될 때까지 약 1분 걸렸다.

![argocd 파드](images/argocd-pods.png)

- `kubectl port-forward svc/argocd-server -n argocd 8443:443`로 연결했다. 첫 비밀번호는 Secret `argocd-initial-admin-secret`에 있어서 `base64 -d`로 읽었다(11주차의 Secret과 같은 원리).
- 브라우저 경고는 Argo CD가 스스로 만든 인증서라서 나온다.

![인증서 경고](images/argocd-cert-warning.png)

![로그인 후 첫 화면](images/argocd-login.png)

## 3. 애플리케이션 등록: 손으로 한 배포가 되돌아감
- `argocd-application.yaml`: 저장소 `hyh326/devops`의 `main` 브랜치, `guestbook/k8s` 폴더를 default 네임스페이스에 맞추고, `automated`(자동 동기화)에 `prune: true`, `selfHeal: true`를 켰다.
- 이 파일은 `guestbook/k8s` 바깥(저장소 루트)에 둔다. 안에 두면 Argo CD가 자기 설정까지 관리하게 된다.
- 등록 전: 클러스터는 12주차에 `kubectl set image`로 바꾼 `c6a250d` 이미지였고, Git의 `deployment.yaml`에는 `v1`이 적혀 있었다.

![등록 전 이미지 비교](images/before-image.png)

![등록 전 브라우저 (new)](images/before-browser.png)

- 등록하자마자 Argo CD가 Git 기준으로 맞춰서 이미지가 `v1`으로 돌아갔고, 제목 뒤의 `new`가 사라졌다. ConfigMap의 제목 `황유현의 방명록`은 Git에 커밋되어 있어서 그대로 남았다. Git에 있는 것은 남고, Git에 없는 손 배포는 인정되지 않았다.

![Argo CD 애플리케이션](images/argocd-app.png)

![등록 후 이미지 v1, Synced Healthy](images/after-image.png)

![등록 후 브라우저 (new 사라짐)](images/after-browser.png)

- 등록 설정도 PR로 Git에 기록했다(#8). 이미 `kubectl apply`로 등록했기 때문에 이 기록은 자동으로 등록되지는 않는다.

## 4. 실습 1~3: Git으로 바꾸기, 손으로 바꾸기, 되돌리기
- 실습 1: `deployment.yaml`의 replicas를 2에서 4로 바꾸는 PR(#9)을 머지만 했는데 파드가 4개가 되었다. `kubectl scale`은 치지 않았다.

![replicas 4 (Argo CD)](images/scale-four-argocd.png)

![replicas 4 (파드)](images/scale-four-pods.png)

- 실습 2: `kubectl scale deployment guestbook --replicas=10`으로 손으로 늘렸더니, 6초 뒤 확인했을 때 이미 새로 생긴 6개가 모두 Terminating이었다. Git에 4개라고 적혀 있어서 selfHeal이 바로 되돌린 것이다. Git에 없는 변경은 인정되지 않는다.

![selfHeal](images/selfheal.png)

- 실습 3: 실습 1의 커밋을 `git revert`하는 PR(#10)을 머지하자 파드가 2개로 돌아왔다. 되돌린 기록도 커밋으로 남는다.

![revert 후 파드](images/revert-pods.png)

- 이때 Argo CD의 SYNC STATUS는 Synced였지만 LAST SYNC가 `Sync error`였다. 메시지는 `counter cannot decrease in value`였는데, 우리 YAML이 아니라 Argo CD 내부 메트릭 기록 쪽 메시지로 보였다. 클러스터 상태(replicas 2)는 Git과 같았고, SYNC 버튼으로 다시 동기화하자 `Sync OK`가 되었다. 정확한 내부 원인은 확인하지 못했다.

![다시 동기화 후 Sync OK](images/argocd-sync-ok.png)

| | `kubectl rollout undo` | `git revert` + Argo CD |
|---|---|---|
| 되돌리는 곳 | 클러스터에서 직접 | Git (클러스터에 자동 반영) |
| 기록 | 클러스터 안의 revision 번호 | 커밋 (누가, 언제, 왜) |
| 리뷰 | 없음 | PR로 리뷰 가능 |
| Argo CD 사용 시 | selfHeal이 Git 상태로 다시 돌림 | 그대로 유지 |

## 5. 실습 4: prune
- `guestbook/k8s/hello.yaml`(ConfigMap)을 추가하는 PR(#11)을 머지하자 클러스터에 `hello`가 생겼다.

![hello 추가 (Argo CD)](images/prune-add-argocd.png)

![hello 추가 (터미널)](images/prune-add.png)

- 파일을 `git rm`으로 지우는 PR(#12)을 머지하자 클러스터에서도 사라졌다(`NotFound`). `kubectl delete`는 치지 않았다. `prune: true`가 없으면 자동 동기화가 지워진 리소스를 정리하지 않는다. 클러스터에서 무언가 지울 때도 Git에서 지운다.

![hello 삭제](images/prune-remove.png)

## 6. 실습 5: 이미지 태그 PR만으로 배포
1. 제목의 `new`를 `CI/CD`로 바꾸는 코드 PR(#13)을 머지했다. 머지 커밋 `62028ac`가 이미지 태그가 된다.
2. 깃허브의 push 이벤트가 밀려 있어서 교안에 나온 수동 실행 `gh workflow run build.yml --ref main`으로 이미지를 빌드·푸시했다.

![수동 실행으로 이미지 게시](images/cicd-run.png)

3. `deployment.yaml`의 `image:`를 `v1`에서 `62028ac`로 바꾸는 PR(#14)을 머지했다. 이 커밋이 곧 배포 기록이다.

![이미지 태그 diff](images/image-diff.png)

4. Argo CD가 변경을 감지해 롤링 업데이트로 새 파드를 띄웠고, 제목이 `황유현의 방명록 CI/CD`로 바뀌었다.

![새 이미지 배포 후 브라우저](images/cicd-browser.png)

- 내가 한 것은 코드 PR과 태그 PR 두 번의 머지뿐이고, `kubectl set image`는 치지 않았다.
- 이미지를 ghcr.io에 올리는 것만으로는 Git의 `image:`가 바뀌지 않는다. Argo CD는 Git과 클러스터를 비교하므로 태그를 Git에 적는 단계가 꼭 필요하다(이번 실습에서는 사람이 직접 했고, CI가 이 PR까지 만들게 자동화할 수도 있다).

## 7. 직접 해본 실험: 존재하지 않는 이미지 태그를 Git에 적으면?
교안의 기말 대비 시나리오(Synced + Degraded)를 내 클러스터에서 확인해 보려고, 태그에서 한 글자를 뺀 `62028a`를 PR(#15)로 머지했다.

- 증상: Argo CD는 `Synced`인데 APP HEALTH가 `Progressing`이었다. 새 파드는 빨간 하트(`ImagePullBackOff`, `0/1`)였고, 약 10분 뒤 `Degraded`로 바뀌었다. Deployment는 기본 10분(`progressDeadlineSeconds: 600`)을 기다린 뒤 실패로 판정하기 때문이다.

![Synced + Progressing](images/typo-argocd.png)

![Degraded](images/typo-degraded.png)

![ImagePullBackOff](images/typo-pods.png)

- 그래도 방명록은 열렸다. 새 파드가 준비되지 않아 롤링 업데이트가 멈췄고, 옛 파드 2개가 계속 응답했기 때문이다.
- 확인: `kubectl describe pod`의 Events에서 `Failed to pull image "ghcr.io/hyh326/guestbook:62028a"`, `not found`를 확인했다(3단 루틴의 2단계).

![describe Events](images/typo-describe.png)

- 손으로 고치기: `kubectl set image ...:62028ac`를 치자 `image updated`가 나왔지만, 바로 다음 확인에서 이미 `62028a`로 돌아가 있었다. selfHeal이 Git에 적힌 틀린 값으로 되돌린 것이다.

![set image가 즉시 되돌아감](images/typo-selfheal.png)

- 조치: 태그를 `62028ac`로 고치는 PR(#16)을 머지하자 `Synced`, `Healthy`로 돌아오고 `ImagePullBackOff` 파드가 사라졌다.

![Git 수정 후 정상](images/typo-fixed.png)

- 배운 점: Argo CD는 Git에 적힌 대로 정확히 배포할 뿐, 내용이 맞는지는 판단하지 않는다(Synced + Degraded). GitOps에서는 맞는 값이든 틀린 값이든 Git이 기준이라, 고치는 곳도 Git이어야 한다.

## 8. 모니터링
- 배포는 끝이 아니라 시작이다. 측정할 수 없으면 개선할 수 없다.
- `minikube addons enable metrics-server`로 metrics-server를 켜고 `kubectl top`으로 읽었다.

![평소 사용량](images/top-pods.png)

- `kubectl run load --image=busybox ...`로 방명록 첫 화면을 계속 요청하는 부하 파드를 띄웠다. 확인 후 `kubectl delete pod load`로 꼭 지웠다(지우지 않으면 클러스터 안에서 계속 돈다).

![부하 중 사용량](images/top-load.png)

| | 평소 | 부하 중 | limits |
|---|---|---|---|
| guestbook CPU | 1m | 225~227m | 500m |
| guestbook 메모리 | 27~28Mi | 29~30Mi | 128Mi |
| redis CPU | 7m | 41m | 없음 |

- 1m은 CPU 1개의 0.1%(1밀리코어), 227m은 약 23%다. CPU가 크게 올랐지만 limits의 절반 정도라 여유가 있었다. 메모리 limits를 넘으면 OOM kill, CPU limits를 넘으면 느려진다(throttling).
- 메모리는 거의 변하지 않았다. 요청 처리는 CPU 일이고, redis도 방문 횟수를 기록하느라 CPU가 같이 올랐다.
- Prometheus와 Grafana 대시보드는 시간 관계상 실습하지 않고 교안으로 정리했다.

| 종류 | 무엇 | 도구 | 예 |
|---|---|---|---|
| 메트릭 | 시간에 따른 숫자 | Prometheus | CPU 80%, 요청 1200/초 |
| 로그 | 텍스트 기록 | Loki, ELK | ERROR: DB 연결 실패 |
| 트레이스 | 요청 하나의 여정 | Jaeger | 이 요청이 3초 걸린 이유 |

- 골든 시그널: 지연(latency), 트래픽(traffic), 에러(errors), 포화(saturation)
- Prometheus는 앱의 `/metrics`를 주기적으로 가져오는 Pull 방식(probe와 같은 원리), Grafana는 그 숫자를 대시보드로 보여주고, Alertmanager는 조건을 넘으면 알린다. 알림은 사람이 무언가 해야 할 때만 울리게 한다.

## 9. 배포 전략
| 전략 | 비유 | 방법 | 감당할 것 |
|---|---|---|---|
| Recreate | 가게 문 닫고 인테리어 | 옛 Pod 전부 내리고 새 Pod | 그 사이 서비스 중단 |
| RollingUpdate (기본값) | 직원을 한 명씩 교대 | 새 Pod를 늘리고 옛 Pod를 줄임 | 잠깐 두 버전이 섞임 |
| Blue/Green | 새 매장을 차려 두고 간판만 교체 | v2를 다 띄워 두고 Service selector를 한 번에 전환 | 두 환경 유지 비용 |
| Canary | 손님 일부만 새 메뉴 | 일부에게만 v2, 지켜본 뒤 늘림 | 지켜볼 모니터링 |

- A/B 테스트는 배포 전략이 아니라 배포 위에서 하는 실험이다. Canary는 "새 버전이 안전한가", A/B 테스트는 "어느 쪽이 더 좋은가"를 묻는다.
- 실험 7에서 본 것처럼 RollingUpdate는 새 Pod가 준비되지 않으면 멈춰서 옛 Pod가 계속 서비스한다.

## 10. 막혔던 것과 해결
**PR 검사가 오지 않아 머지가 막힘**
- 증상: Argo CD 설정을 기록하는 PR(#7)에서 `gh pr checks`가 계속 `no checks reported`였고, 보호 규칙 때문에 머지가 거부되었다.
- 확인: `gh run list`에 이 PR의 실행이 아예 없었다. `gh pr view`의 `mergeable`은 `UNKNOWN`이었고, 깃허브 상태 페이지는 정상이었다. 수동 실행(`gh workflow run ... --ref ops/argocd-app`)은 바로 돌았다.
- 원인: 내 네트워크가 아니라 깃허브가 PR 이벤트를 늦게 처리하고 있었다. PR #7의 실행은 약 18분 늦게 들어왔다.
- 조치: PR 재오픈, 빈 커밋, 새 PR(#8)을 시도했다. 남은 실습 PR이 많아서 보호 규칙의 "Require status checks to pass"만 실습 동안 끄고("PR 필수"는 유지), 13주차 실습이 끝난 뒤 다시 켰다.

![지연된 실행과 머지 거부](images/ci-delayed.png)

![보호 규칙 원복](images/ruleset-restored.png)

**main 실행이 ghcr.io 로그인에서 실패**
- 증상: PR #9를 머지한 뒤 main에서 돈 실행이 35초 만에 빨간X였다.
- 확인: `gh run view --log-failed`를 아래에서 위로 읽으니 린트와 테스트는 통과했고, `ghcr.io 로그인` 단계에서 `503 Service Unavailable`이 났다. `gh run rerun --failed`로 다시 돌렸을 때는 `EOF`(응답 없이 연결 끊김)로 실패했다.
- 원인: 내 코드가 아니라 이미지 저장소(ghcr.io)의 일시적인 문제였다.
- 조치: 코드를 고치지 않고 기다렸다가, 실습 5에서 수동 실행으로 이미지를 다시 빌드했을 때 로그인과 푸시가 정상이었다.
- 배운 점: 빨간X가 떠도 어느 단계에서 실패했는지를 보면 내 잘못인지 외부 문제인지 구분할 수 있다. 무작정 코드를 고치면 멀쩡한 코드를 망가뜨릴 수 있다.

![1차 실패 503](images/main-push-fail.png)

![재실행 실패 EOF](images/main-push-rerun-fail.png)

**기타**
- 터널(`minikube service`)이 돌고 있는 탭에 명령을 쳐서 실행되지 않았다. 터미널을 작업용, Argo CD 연결용, 방명록 터널용, 관찰용으로 나눠 썼다.
- PR #8은 커밋이 2개라 `gh pr create --fill`이 브랜치 이름으로 제목(`ops/argocd app 2`)을 만들었다.

## 11. 정리 (기말 대비)
- GitOps는 "Git이 곧 진실"이다. 클러스터에 있어야 할 상태를 Git에 적고, 클러스터는 언제나 Git과 같게 맞춘다.
- 풀 방식은 클러스터 안의 Argo CD가 Git을 지켜보다가 가져와 적용한다. 바깥에 클러스터 권한을 줄 필요가 없다.
- prune은 Git에서 지운 오브젝트를 클러스터에서도 지우고, selfHeal은 손으로 바꾼 것을 Git 상태로 되돌린다.
- drift는 클러스터가 Git의 선언에서 벗어난 상태다. Argo CD는 OutOfSync로 표시하고, selfHeal이 켜져 있으면 다시 Synced로 만든다.
- Synced + Degraded는 Git대로 정확히 배포했지만 내용이 틀린 경우다(예: 없는 이미지 태그). 3단 루틴으로 원인을 찾고 Git을 고친다.
- CI가 이미지를 올려도 Git의 `image:`가 바뀌지 않으면 Argo CD는 배포하지 않는다.
- GitOps에서 되돌리기는 `git revert`다. `kubectl rollout undo`나 `set image`는 selfHeal이 다시 Git 상태로 돌린다.
- 메트릭은 숫자(무엇이 이상한가), 로그는 텍스트(왜 이상한가), 트레이스는 요청의 여정이다. Prometheus는 수집(Pull), Grafana는 시각화, Alertmanager는 알림이다.
- `kubectl top`의 1m은 1밀리코어(CPU 1개의 0.1%), Mi는 메비바이트다. requests, limits와 비교해 여유를 판단한다.
- Blue/Green은 새 버전을 다 띄워 두고 한 번에 전환, Canary는 일부에게 먼저 보내고 늘린다.
