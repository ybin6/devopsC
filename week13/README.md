## 내용 정리

## 목표
* GitOps의 개념과 기존 배포 방식의 차이를 설명할 수 있다
* Argo CD로 Git 저장소와 클러스터를 동기화할 수 있다
* 배포 전략과 A/B 테스트의 차이를 설명할 수 있다
* 모니터링의 필요성과 메트릭, 로그의 차이를 설명할 수 있다
* CPU 및 메모리 사용량을 확인할 수 있다


## GitOps
* Git + Operations (Git으로 운영)
* Git에 원하는 상태를 기록하고 클러스터의 상태를 Git과 일치하도록 유지
* SSOT (Single Source of Truth) - Git이 곧 진실

Push 방식
* 외부 CI 서버가 클러스터에 직접 명령
* 클러스터 접속 및 배포 권한 필요
* 배포 기록을 별도로 관리

Pull 방식
* 클러스터 내부의 Argo CD가 Git을 감시하고 변경 사항을 적용
* 외부 CI 서버에 클러스터 접근 권한을 줄 필요 없음
* Git에 배포 변경 기록이 남음

Git - 원하는 상태
클러스터 - 현재 상태
Argo CD - 두 상태를 비교하고 맞추는 감시자

-> 관찰 -> 비교 -> 조치


## Argo CD
* Git에 기록된 설정을 쿠버네티스에 동기화하는 도구

관련 용어
* Sync - 동기화
* Drift - 실제 상태가 Git에 선언된 상태와 달라지는 것
* Prune - Git에서 삭제된 관리 대상 리소스를 클러스터에서도 삭제
* SelfHeal - 직접 변경한 설정을 Git 기준으로 복구

argocd-application.yaml 구조

```
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: guestbook
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/ybin6/devopsC.git
    targetRevision: main
    path: guestbook/k8s
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

automated - 자동 동기화
prune - Git에서 삭제하면 클러스터에서도 삭제
selfHeal - 손으로 변경하면 원복

-> 저장소 루트에 작성
-> kubectl apply -f argocd-application.yaml로 최초 등록


Argo CD 화면
* Healthy - 정상 작동
* Progressing - 변경 진행 중
* Degraded - 문제 발생
* Missing - Git에는 있지만 클러스터에는 없음
* Synced - Git과 클러스터가 일치
* OutOfSync - Git과 클러스터가 불일치

Synced + Degraded
-> Git과 일치하지만 Git의 설정 자체가 잘못된 경우

Refresh - 상태 다시 확인
Sync - 원하는 상태를 실제로 적용


## GitOps 실습

Git 변경하기
replicas: 2 -> 4로 수정 후 PR 및 머지
-> kubectl로 직접 변경하지 않아도 Pod 4개 생성

SelfHeal
kubectl scale deployment guestbook --replicas=10
-> Git에는 4개로 기록되어 있으므로 다시 4개로 복구

롤백
git revert "$SCALE_COMMIT" --no-edit
-> PR 및 머지
-> Pod 4개에서 2개로 복구

kubectl rollout undo - 클러스터에서 직접 복구
git revert - Git의 변경 사항을 취소하는 커밋 생성
-> GitOps 환경에서는 git revert 사용

prune
hello.yaml 생성 -> PR -> 머지 -> ConfigMap 생성
hello.yaml 삭제 -> PR -> 머지 -> ConfigMap 삭제

kubectl get cm hello
-> 삭제 후 NotFound 출력


이미지 배포
1. 방명록 제목에 CI/CD 문구 추가
2. PR 생성 및 머지
3. GitHub Actions가 이미지 빌드 및 게시
4. deployment.yaml의 이미지 태그 변경
5. PR 생성 및 머지
6. Argo CD가 감지하여 롤링 업데이트

-> 직접 kubectl set image를 사용하지 않음
-> 이미지 게시만으로 자동 배포되는 것은 아님
-> Git에 기록된 이미지 태그도 변경해야 함


## 배포 전략

Recreate - 기존 버전을 모두 종료한 후 새 버전 실행
* 서비스 중단 발생

Rolling Update - 기존 Pod를 순차적으로 새로운 Pod로 교체
* 쿠버네티스 기본 배포 방식

Blue/Green - 기존 버전과 새로운 버전을 동시에 준비한 후 전환
* 빠른 롤백 가능
* 추가 자원 필요

Canary - 일부 사용자에게 새 버전을 제공한 후 점차 확대
* 장애 발생 시 영향 최소화

A/B 테스트 - 사용자 그룹별로 다른 기능이나 화면을 제공하여 효과 비교

Canary - 새로운 버전이 안전한가?
A/B 테스트 - 어느 버전이 더 효과적인가?


## 모니터링
* 시스템의 상태를 지속적으로 관찰
* 장애 발생 및 자원 부족 확인

관측 수단
* Metrics - CPU, 메모리, 요청 수 등의 숫자 데이터
* Logs - 프로그램의 실행 기록
* Traces - 요청이 여러 서비스를 거치는 경로와 시간

Golden Signals
* Latency - 응답 지연
* Traffic - 요청량
* Errors - 오류
* Saturation - 자원 포화 정도

Prometheus - 메트릭 수집 및 저장
Grafana - 데이터를 그래프로 시각화
Alertmanager - 조건에 따라 알림 전달


## CPU 및 메모리 사용량 확인

```
minikube addons enable metrics-server
kubectl top nodes
kubectl top pods
```

1m - 1밀리코어 (CPU 1개의 0.1%)
Mi - 메비바이트

requests - 자원 요청량
limits - 자원 제한량

메모리 limit 초과 -> OOMKilled
CPU limit 초과 -> Throttling (느려짐)


## Grafana

Helm - 쿠버네티스의 패키지 관리 도구

```
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

localhost:3000 접속
Dashboards -> Kubernetes / Compute Resources / Pod

namespace: default
pod: guestbook
시간 범위: Last 15 minutes

부하 걸어보기

```
kubectl run load --image=busybox --restart=Never -- sh -c "while true; do wget -q -O /dev/null http://guestbook/; done"
```

-> 방명록에 지속적으로 요청
-> CPU 사용량 증가 확인

실습 후 반드시 부하 제거

```
kubectl delete pod load
```

로그는 Pod가 삭제되면 사라질 수 있음
-> 별도의 로그 수집 도구 필요

알림 - 일정 조건이 충족되면 관리자에게 전달


## CI/CD 전체 과정

코드 수정 -> PR -> 검사 및 테스트 -> 머지
-> 이미지 자동 빌드 및 GHCR 게시 (GitHub Actions)
-> 이미지 태그 변경 -> PR -> 머지
-> 자동 배포 (Argo CD)
-> 서비스 운영 및 모니터링 (Prometheus, Grafana)

사람 - 코드 작성, 리뷰, 승인
시스템 - 검사, 테스트, 빌드, 배포, 상태 관리

-> 반복 작업을 자동화하고 변경 기록을 Git에 남김
