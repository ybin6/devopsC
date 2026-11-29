## 내용 정리

## 목표
* CI와 CD의 차이를 설명할 수 있다
* CI가 해결하려는 문제를 설명할 수 있다
* workflow, job, step, trigger의 구조를 설명할 수 있다
* 푸시 시 자동으로 검사, 테스트, 빌드, 이미지 게시를 수행할 수 있다
* 오류 발생 후 수정하여 CI를 통과할 수 있다
* 브랜치 보호 규칙으로 잘못된 코드가 main에 합쳐지는 것을 막을 수 있다


## CI / CD

기존 배포 방식
코드 수정 -> docker build -> docker push -> kubectl set image

문제점
* 배포할 때마다 명령어를 반복해서 입력해야 함
* 오류가 있는 코드가 배포되면 서비스 장애 발생 가능

-> 자동화 시스템에게 맡기기


CI (Continuous Integration, 지속적 통합)
* 코드를 합칠 때마다 자동으로 검사 및 빌드
* 작은 변경 사항을 자주 통합하고 오류를 일찍 발견
* 브랜치 보호 규칙과 함께 사용하면 잘못된 코드의 머지를 방지

CD
* Continuous Delivery (지속적 제공)
  - 언제든 배포 가능한 상태를 유지
  - 실제 배포 시 승인 단계가 있을 수 있음
* Continuous Deployment (지속적 배포)
  - 검증을 통과한 변경 사항을 운영 환경까지 자동으로 반영


파이프라인 (Pipeline)
코드 푸시
-> 소스 가져오기
-> 검사 및 테스트
-> 이미지 빌드
-> ghcr.io에 이미지 푸시 (CI)
-> 쿠버네티스에 자동 배포 (CD)

앞 단계에서 실패하면 뒤의 단계는 진행하지 않음


## 깃허브 액션 (GitHub Actions)
* 깃허브에서 제공하는 자동화 기능
* 내 노트북이 아닌 깃허브의 서버에서 실행

관련 용어
* workflow - 자동화 작업 전체 (.github/workflows/*.yml)
* trigger - 워크플로 실행 조건
* job - 작업 단위, 기본적으로 병렬 실행
* step - job 안에서 실행하는 하나의 단계
* runner - 워크플로를 실제로 실행하는 컴퓨터

워크플로 기본 구조

```
name: Build and Push Image
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: echo "Hello"
```

언제(on) -> 어디서(runs-on) -> 무엇을(steps)

* uses - 다른 사람이 만들어 놓은 액션 사용
* run - 직접 작성한 명령어 실행
* with - 액션에 필요한 설정값 전달
* @v7 - 액션의 주 버전 지정
* needs - job의 실행 순서 및 의존 관계 설정

trigger 종류
* push - 코드 푸시 시 실행
* pull_request - PR 생성 또는 변경 시 실행
* workflow_dispatch - 수동 실행
* schedule - 정해진 시간에 실행
* paths - 변경된 파일 경로에 따라 실행 여부 결정


## 종료 코드
깃허브 액션은 명령어의 종료 코드로 성공과 실패를 판단

* 0 - 성공 (초록색 체크)
* 0이 아닌 값 - 실패 (빨간색 X)

echo $? - 이전 명령어의 종료 코드 확인

-> 화면에 출력된 내용이 아닌 종료 코드로 판단
-> 실패하면 이후 단계는 진행하지 않음


## 문법 검사 / 린트 / 테스트

문법 검사 (compileall)
* 파이썬이 코드를 읽을 수 있는지 확인
* 예: def broken(:

린트 (Lint)
* 코드를 실행하지 않고 오류 가능성이나 품질 문제 확인
* 예: print(APP_TITL) - APP_TITLE 오타

```
ruff check . --select=E9,F
```

E9 - 심각한 오류 검사
F - 정의되지 않은 변수, 사용하지 않는 import 등 검사

테스트 (unittest)
* 코드를 실제로 실행하여 의도한 대로 동작하는지 확인
* 예: /healthz가 200이 아닌 500을 반환하는 경우

문법 검사 -> 린트 -> 테스트
-> 빠르고 비용이 적은 검사부터 진행
-> 테스트를 통과했다고 모든 버그가 없다는 의미는 아님


## 테스트 코드
guestbook/tests/test_app.py

* unittest - 파이썬 기본 테스트 도구
* unittest.TestCase - 테스트 묶음
* setUp - 각 테스트 실행 전에 호출
* app.test_client() - 서버를 직접 실행하지 않고 요청을 보내는 가상 브라우저
* assertEqual(실제값, 기대값) - 두 값이 같은지 확인

테스트 내용
1. /healthz 응답 코드가 200인지 확인
2. 방명록 글 등록 후 정상적으로 조회되는지 확인

```
python -m unittest discover -s tests -v
```

test_app.py - 무엇을 검사할 것인가
build.yml - 언제, 어디서, 어떻게 검사할 것인가
Dockerfile - 어떤 재료와 순서로 이미지를 만들 것인가


## 워크플로 작성
.github/workflows/build.yml
-> 저장소 루트에 작성

워크플로 실행 순서
1. 소스 코드 가져오기 (checkout)
2. Python 준비 (setup-python)
3. 코드 검사 (ruff)
4. 앱 동작 테스트 (unittest)
5. QEMU 준비
6. Buildx 준비
7. ghcr.io 로그인
8. 이미지 태그 결정
9. 이미지 빌드 및 푸시

QEMU - 서로 다른 CPU 아키텍처의 명령을 실행할 수 있도록 지원
Buildx - 멀티플랫폼 이미지 빌드
linux/amd64, linux/arm64 - 서로 다른 CPU 아키텍처 지원


워크플로 변수

* ${{ github.actor }} - 실행을 발생시킨 사용자 또는 봇
* ${{ github.repository_owner }} - 저장소 소유자
* ${{ github.event_name }} - 실행된 이벤트 종류
* ${{ github.ref }} - 브랜치 등의 참조 정보
* ${{ secrets.GITHUB_TOKEN }} - 깃허브에서 자동 발급하는 임시 토큰
* ${{ env.REGISTRY }} - 환경변수에 저장된 값
* ${{ steps.meta.outputs.tags }} - 이전 단계에서 생성한 태그 목록

환경변수 표현 방식 차이
* Compose : ${REDIS_PASSWORD}
* Kubernetes : $(REDIS_PASSWORD)
* GitHub Actions : ${{ secrets.GITHUB_TOKEN }}


## GHCR (GitHub Container Registry)
* 도커 이미지를 저장하는 레지스트리
* GITHUB_TOKEN을 이용하여 로그인 가능
* 토큰은 워크플로 실행 시 자동 발급되고 종료 후 만료

permissions
* contents: read - 저장소 코드 읽기 권한
* packages: write - 이미지 게시 권한

403 오류 발생 시
-> Package settings
-> Manage Actions access
-> 저장소 추가 및 Write 권한 확인


PR과 main의 차이
* PR - 코드 검사, 테스트, 이미지 빌드
* main - 코드 검사, 테스트, 이미지 빌드 및 GHCR 푸시

-> 아직 main에 합쳐지지 않은 코드는 이미지로 게시하지 않음
-> git push만 한다고 무조건 이미지가 생성되는 것은 아님
-> 워크플로 실행 조건과 검사 등을 모두 통과해야 함


## 이미지 태깅 전략

```
tags: |
  type=sha,prefix=,format=short
  type=raw,value=latest,enable={{is_default_branch}}
```

latest 태그
* 새로운 이미지가 게시될 때 계속 덮어써짐
* 이전 버전을 구분하기 어려움
* 문제 발생 시 롤백하기 어려움

커밋 해시 태그
* 이미지를 생성한 커밋을 추적할 수 있음
* short - 커밋 해시를 짧게 표현 (기본 7글자)
* 이전 이미지가 남아 있으면 롤백 가능

-> latest만 사용하는 것보다 커밋 해시나 버전을 함께 사용하는 것이 좋음


## 워크플로 확인

```
gh run list --limit 5
gh run watch
gh run view --log-failed
gh run rerun --failed
gh workflow run build.yml --ref main
```

* list - 최근 워크플로 실행 목록
* watch - 진행 상태 실시간 확인
* view --log-failed - 실패한 단계의 로그 확인
* rerun --failed - 실패한 job 다시 실행
* workflow run - 워크플로 수동 실행

CI가 생성한 이미지 배포

```
kubectl set image deployment/guestbook web=ghcr.io/ybin6/guestbook:태그
kubectl rollout status deployment/guestbook
```

-> 직접 docker build, docker push를 하지 않아도 이미지 생성
-> 쿠버네티스 배포는 아직 수동으로 진행 (다음 주 CD)


## 오류 발생 및 수정 실험

문법 오류
def broken(:
-> 문법 오류로 검사 실패

변수 이름 오타
print(APP_TITL)
-> 문법 검사 통과
-> 린트 검사 실패 (정의되지 않은 변수)

앱 동작 오류
/healthz의 응답 코드를 200에서 500으로 변경
-> 린트 검사 통과
-> unittest 실패 (500 != 200)

빨간 X -> 오류 확인 -> 코드 수정 -> 다시 push -> 초록 체크

로그 확인 방법
* 로그의 맨 아래부터 위로 올라가며 확인
* 종료 코드 확인
* 오류가 발생한 파일 및 줄 번호 확인
* 실제 오류 원인 확인

git revert HEAD --no-edit
-> 이전 커밋의 변경 사항을 취소하는 새 커밋 생성


## 브랜치 보호 (Branch Protection)
* 오류가 있는 코드가 main에 합쳐지는 것을 막는 설정
* CI 검사 실패와 머지 차단은 서로 다른 기능

설정 방법
Settings -> Rulesets 또는 Branches

* Require a pull request before merging
  - PR을 통해서만 main에 머지 가능
* Require status checks to pass
  - CI 검사를 통과해야 머지 가능
* Require approvals
  - 다른 사람의 승인 필요 (개인 실습에서는 끄기)

검사 실패 또는 검사 진행 중 -> 머지 불가
검사 성공 및 보호 규칙 충족 -> 머지 가능

-> main에 직접 push하는 것도 차단 가능
-> CI의 중요한 목적은 main 브랜치를 지키는 것


## PR 및 머지

```
git switch main && git pull --ff-only
git switch -c feature/작업이름
git add .
git commit -m "변경 내용"
git push -u origin HEAD
gh pr create --fill
gh pr checks --watch
gh pr merge --squash --delete-branch
git switch main && git pull --ff-only
```

* gh pr create --fill - 커밋 정보를 이용하여 PR 생성
* gh pr checks --watch - CI 검사 결과 실시간 확인
* --squash - 여러 커밋을 하나로 합쳐서 머지
* --delete-branch - 머지 후 작업 브랜치 삭제
* --ff-only - fast-forward 방식으로만 업데이트

브랜치 보호 규칙 설정 이후 README.md도
브랜치 생성 -> 수정 -> PR -> 검사 -> 머지 순서로 제출

태그는 머지가 끝난 main에 작성
-> squash merge는 새로운 커밋을 생성하기 때문


## 주요 오류
* Invalid workflow file - YAML 들여쓰기 및 키 이름 확인
* No module named 'app' - working-directory 확인
* NO TESTS RAN - 테스트 파일 위치 및 이름 확인
* denied / 403 - 패키지 쓰기 권한 확인
* manifest unknown - 이미지 태그 확인
* pending checks - CI 검사 진행 중
* base branch policy prohibits the merge - 브랜치 보호 조건 확인
* main push 거부 - 브랜치 보호 규칙 작동 중


## 현재까지의 아쉬운 점
코드 수정 -> PR -> 머지
-> 자동 검사 및 테스트
-> 자동 이미지 빌드 및 GHCR 게시

하지만 kubectl set image는 아직 직접 실행해야 함

다음 주
* Argo CD - Git에 정의된 배포 설정을 쿠버네티스에 동기화
* GitOps - Git에 기록된 상태를 운영의 기준으로 사용
* SSOT (Single Source Of Truth) - 단일 진실 공급원

-> CI에서 이미지 생성 및 게시
-> CD에서 실제 배포 자동화
