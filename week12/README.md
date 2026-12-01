# 12주차 - 깃허브 액션 (CI)

방명록 저장소에 깃허브 액션 워크플로를 추가해서, 코드를 올리면 린트, 테스트, 이미지 빌드, ghcr.io 푸시가 자동으로 실행되게 만들었다. 일부러 코드를 세 번 고장 내서 빨간X가 어디서 나는지 확인했고, main 브랜치 보호 규칙으로 검사를 통과하지 못한 코드가 main에 합쳐지지 않게 막았다.

- 워크플로: `.github/workflows/build.yml` (저장소 루트)
- 테스트: `guestbook/tests/test_app.py`
- PR: #3(CI 추가), #4(빨간X 실험), #5(머지 차단 실험)

## 1. CI와 CD
- CI(지속적 통합): 코드를 합칠 때마다 자동으로 검사하고 빌드해서 오류를 일찍 발견한다. 브랜치 보호 규칙과 같이 쓰면 검사에 실패한 코드가 main에 들어가는 것을 막을 수 있다.
- CD: Delivery는 언제든 배포할 수 있는 상태를 유지하는 것이고, Deployment는 검증된 변경을 운영 환경까지 자동으로 반영하는 것이다.
- 이번 주는 CI까지 했다. 쿠버네티스 반영은 아직 `kubectl set image`로 손으로 했고, 이걸 자동화하는 것이 다음 주(ArgoCD)다.

## 2. 테스트 코드 (실습 1-1)
- `test_health`: `/healthz`가 200과 `status: ok`를 돌려주는지 확인
- `test_add_and_read`: 글을 하나 등록(302 리다이렉트)한 뒤 `/api/entries`에서 글이 1개이고 내용이 `hello`인지 확인
- `setUp`은 테스트마다 먼저 실행되어 메모리 방명록을 비운다. 그래서 테스트끼리 영향을 주지 않는다.
- `app.test_client()`는 서버를 켜지 않고 요청을 보낼 수 있는 가짜 브라우저다.
- `assertEqual(실제, 기대)`가 다르면 실패하고 종료 코드가 1이 되어 CI에서 빨간X가 된다.
- push 전에 파이썬 컨테이너로 린트와 테스트를 먼저 돌려봤다.

![로컬 검사 통과](images/local-test.png)

| | test_app.py | build.yml |
|---|---|---|
| 역할 | 앱 기능을 검사하는 시험 문제와 정답 | 그 시험을 언제, 어디서, 어떤 순서로 볼지 정한 지시서 |
| 언어 | 파이썬 | YAML |
| 위치 | `guestbook/tests/` | `.github/workflows/` |

## 3. 워크플로 (실습 1-2)
| 용어 | 뜻 | 이번 워크플로에서 |
|---|---|---|
| workflow | `.github/workflows/`의 yml 파일 하나 | `build.yml` |
| trigger(`on`) | 언제 실행할지 | main push(`guestbook/**` 변경 시), main 대상 PR, 수동 실행(`workflow_dispatch`) |
| job | 새 서버에서 시작하는 작업 단위 | `build` |
| step | job 안의 한 단계(`uses` 또는 `run`) | 코드 가져오기 → Python 준비 → 린트 → 테스트 → QEMU/Buildx → 로그인 → 태그 결정 → 빌드 & 푸시 |
| runner | 실제로 실행되는 서버 | `ubuntu-latest` (깃허브가 빌려주고 끝나면 사라짐) |

- `uses:`는 남이 만든 액션(부품)을 가져다 쓰는 것이고, `run:`은 직접 쓴 명령을 실행하는 것이다.
- 순서는 린트 → 테스트 → 빌드다. 싸고 빠른 검사부터 하고, 앞 단계가 실패하면 그 아래 단계는 모두 건너뛴다. 그래서 고장 난 이미지는 아예 만들어지지 않는다.
- `permissions`는 필요한 것만 준다(`contents: read`, `packages: write`). ghcr.io 로그인에는 깃허브가 실행마다 자동으로 만들어주는 임시 열쇠 `secrets.GITHUB_TOKEN`을 썼다.
- PR에서는 빌드만 하고 푸시하지 않는다. 아직 main에 합쳐지지 않은 코드이기 때문이다. main에 머지된 뒤에만 ghcr.io에 올린다.
- 이미지 태그는 커밋 해시 7자리(`type=sha`)와 `latest`다. `latest`만 쓰면 계속 덮어써져서 문제가 생겼을 때 어느 버전이었는지 알 수 없다.
- 확인용으로 `index.html`의 제목 뒤 `v2`를 `new`로 바꿨다.

![PR 검사 통과](images/pr-checks.png)

![PR 때는 검사만, 머지 후 main에서 푸시까지](images/run-list.png)

## 4. CI가 만든 이미지를 쿠버네티스로 (실습 1-3)
![Actions 탭](images/actions-green.png)

![ghcr.io에 커밋 해시 태그로 올라간 이미지](images/packages-sha.png)

- 머지 커밋 `c6a250d`가 그대로 이미지 태그가 되었다(`ghcr.io/hyh326/guestbook:c6a250d`).
- 나는 `docker build`나 `docker push`를 하지 않았다. 내가 한 것은 git push, PR, 머지뿐이고, 이미지를 만들어 올린 것은 깃허브 액션이다.
- 프로젝트 과제로 ConfigMap의 `APP_TITLE`을 `황유현의 방명록`으로 바꾸고, CI가 만든 이미지로 교체했다.

![set image](images/set-image.png)

![새 이미지와 내 제목이 적용된 화면](images/browser-new.png)

- 제목의 `new`는 CI가 만든 새 이미지라는 증거이고, `황유현의 방명록`은 ConfigMap 값이다. 이미지와 설정을 따로 바꿀 수 있다.

## 5. 빨간X에서 초록✓으로 (실습 2)
| | 문법 검사 | 린트 | 테스트 |
|---|---|---|---|
| 묻는 것 | 파이썬이 읽을 수 있는가 | 읽을 수는 있지만 버그 가능성은 없는가 | 의도한 대로 동작하는가 |
| 코드 실행 | X | X | O (함수 호출) |
| 일부러 낸 고장 | `def broken(:` | `print(APP_TITL)` | `/healthz`가 500 |
| 실패한 단계 | 코드 검사(Lint) | 코드 검사(Lint) | 앱 동작 테스트 |

![문법 오류](images/fail-syntax.png)

- `invalid-syntax`, `app.py:137`, `exit code 1`. 괄호가 안 닫혀서 파이썬이 읽을 수 없다.

![린트가 잡은 오타](images/fail-lint.png)

- `F821 Undefined name APP_TITL`, `app.py:89:11`. `python3 -m compileall`은 통과한 코드인데 린트가 찾아냈다. 그대로 배포했다면 첫 화면에서 500 에러가 났을 것이다.

![테스트가 잡은 오류](images/fail-test.png)

- 이번에는 린트는 통과하고 앱 동작 테스트에서 `AssertionError: 500 != 200`으로 실패했다. 그대로 배포했다면 liveness probe가 계속 실패해서 컨테이너가 재시작을 반복했을 것이다.

![고친 뒤 초록✓](images/fix-green.png)

- 깃허브 액션은 화면 출력이 아니라 명령의 종료 코드로 성공과 실패를 판단한다. 0이면 성공, 0이 아니면 실패다.
- 로그는 아래에서 위로 읽는다. 맨 아래 `exit code 1`(결과) → 파일:줄:칸(위치) → 오류 메시지(원인) 순서로 올라간다.
- 테스트를 통과했다고 버그가 없는 것은 아니다. 테스트한 부분만 보장하므로 기능을 추가할 때 테스트도 함께 늘려야 한다.

## 6. main 브랜치 보호 (실습 2-4, 2-5)
- 룰세트 `main 보호`: PR 필수(승인 0명), 상태 검사 `build` 통과 필수

![룰세트 설정](images/ruleset.png)

![main에 직접 push하면 거부됨](images/push-rejected.png)

- `GH013: Repository rule violations`, `Changes must be made through a pull request`, `Required status check "build" is expected`로 거부되었다.

![깨진 코드 PR은 머지 버튼이 꺼짐](images/merge-blocked.png)

![고친 뒤 머지 버튼이 켜짐](images/merge-enabled.png)

- 검사에 실패한 PR은 머지 버튼 자체가 비활성화된다. CI의 진짜 가치는 빌드보다 main 브랜치를 지키는 것이다.
- 이제 주차별 README도 브랜치 → PR → 머지로 올리고, 태그는 머지가 끝난 main에 단다(스쿼시 머지는 커밋을 새로 만들기 때문).

## 7. 막혔던 것과 해결
- 실습 2에서 "문법 오류 고치기"를 건너뛰고 "오타 넣기"부터 실행했다. 두 번째 빨간X 로그에서 `def broken(:`의 줄 번호가 137에서 138로 바뀐 것을 보고, 고치지 않은 채 한 줄이 추가됐다는 것을 알았다. `git log`에 `문법 오류 수정` 커밋이 없는 것으로 확인했고, 마지막 줄 지우기(`sed '$ d'`) 대신 그 줄 내용으로 찾아 지웠다(`sed '/^def broken(:$/d'`).
- 교안대로 `git revert HEAD`를 했다면 HEAD가 `문법 오류 수정`이라 문법 오류가 되살아났을 것이다. 그래서 오타 줄만 직접 지웠다.
- PR에서 돈 실행은 목록에 커밋 메시지가 아니라 PR 제목으로 표시되어 전부 `문법 오류 확인`으로 보였다. 시간(가장 최근)으로 구분했다.
- `gh pr checks` 표의 URL이 터미널 폭 때문에 잘려서 열면 404가 났다. Actions 탭에서 직접 확인했다.

## 8. 정리 (기말 대비)
- CI는 합칠 때마다 자동으로 검사, 빌드해서 오류를 일찍 찾고, 브랜치 보호 규칙이 실패한 코드의 머지를 막는다.
- workflow(파일 하나), trigger(`on`, 언제), job(새 서버의 작업 단위), step(`uses`/`run` 한 단계), runner(실행 서버)
- 성공과 실패는 종료 코드로 판단한다(0이면 초록✓).
- 문법 검사는 "읽을 수 있는가", 린트는 "읽을 수 있지만 버그는 없는가"(`ruff --select=E9,F`), 테스트는 "의도대로 동작하는가"다.
- `GITHUB_TOKEN`은 실행마다 자동 발급되고 끝나면 만료된다. ghcr.io 푸시에는 따로 시크릿을 만들 필요가 없지만 `permissions`는 줘야 한다.
- PR에서는 푸시하지 않고 main 머지 후에만 이미지를 게시한다.
- `latest`만 쓰지 말고 커밋 해시 태그로 추적한다.
- Actions 로그는 아래에서 위로 읽는다.
