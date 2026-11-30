# 방명록 (DevOps)

Flask와 Redis를 이용한 방명록 애플리케이션을 Docker와 Kubernetes로 실행하고, GitHub Actions와 Argo CD를 이용하여 CI/CD 환경을 구축한 프로젝트이다. Prometheus와 Grafana를 통해 서비스의 자원 사용량을 모니터링하였다.


## 1. 아키텍처

```
코드 수정
    |
    v
GitHub (저장소)
    |
    | PR + Branch Protection
    v
GitHub Actions (검사, 테스트, 빌드)
    |
    v
GHCR (이미지 저장소)
    |
    | Git의 이미지 태그 변경 및 PR
    v
Argo CD (자동 동기화)
    |
    v
Kubernetes (minikube)
    |
    |-- Service: guestbook (NodePort)
    |       |
    |       |-- Deployment: guestbook
    |              |-- Pod 1 (Flask)
    |              |-- Pod 2 (Flask)
    |
    |-- Service: redis (ClusterIP)
    |       |
    |       |-- Deployment: redis
    |              |-- Pod (Redis)
    |
    |-- ConfigMap / Secret
    |
    v
Prometheus / Grafana (모니터링)
```

사용자는 브라우저를 통해 방명록에 접속하며, 여러 guestbook Pod는 동일한 Redis를 사용하여 데이터를 공유한다.


## 2. 기술 스택

| 기술 | 사용 목적 |
|---|---|
| Python / Flask | 방명록 웹 애플리케이션 개발 |
| Redis | 방명록 데이터 저장 및 공유 |
| Docker | 컨테이너 이미지 생성 및 실행 |
| Docker Compose | 여러 컨테이너 실행 및 관리 |
| Kubernetes | 컨테이너 배포 및 운영 |
| minikube | 로컬 쿠버네티스 환경 구축 |
| Git / GitHub | 소스 코드 및 변경 이력 관리 |
| GitHub Actions | 코드 검사, 테스트, 이미지 빌드 자동화 |
| GHCR | 컨테이너 이미지 저장 |
| Ruff / unittest | 코드 검사 및 기능 테스트 |
| Argo CD | GitOps 기반 자동 배포 |
| Helm | 쿠버네티스 패키지 설치 및 관리 |
| Prometheus | 메트릭 수집 |
| Grafana | CPU 및 메모리 사용량 시각화 |


## 3. 실행 방법

실행 환경
* Windows / WSL (Ubuntu)
* Docker Desktop
* kubectl
* minikube
* GitHub CLI

### 3-1. 클러스터 실행

Docker Desktop을 실행한 후 WSL 터미널에서 진행한다.

```bash
minikube start --driver=docker
kubectl get nodes
```

### 3-2. 저장소 복제

```bash
git clone https://github.com/ybin6/devopsC.git
cd devopsC/guestbook
```

이미 저장소가 있다면 기존 저장소를 사용한다.

### 3-3. 쿠버네티스 배포

Redis 비밀번호가 설정된 guestbook-secret이 필요하다.
Secret 설정 후 아래 명령어를 실행한다.

```bash
kubectl apply -f k8s
kubectl get pods
```

guestbook Pod 2개와 Redis Pod 1개가 모두 1/1 Running인지 확인한다.

### 3-4. 방명록 접속

```bash
minikube service guestbook
```

출력된 주소로 접속하여 방명록 글 등록 및 조회 기능을 확인한다.

### 3-5. Argo CD 접속

Argo CD 설치 및 애플리케이션 등록이 완료된 상태에서 실행한다.

```bash
kubectl port-forward svc/argocd-server -n argocd 8443:443
```

접속 주소: https://localhost:8443

### 3-6. Grafana 접속

Prometheus 및 Grafana 설치가 완료된 상태에서 실행한다.

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

접속 주소: http://localhost:3000

Dashboards -> Kubernetes / Compute Resources / Pod
에서 guestbook의 CPU 및 메모리 사용량을 확인한다.


## 4. 배포 절차

### CI (지속적 통합)

코드 수정
-> 브랜치 생성 및 커밋
-> git push
-> PR 생성
-> GitHub Actions 실행
-> Ruff 코드 검사 및 unittest 테스트
-> 이미지 빌드
-> 검사 통과 후 main 머지
-> GHCR 이미지 게시

브랜치 보호 규칙을 설정하여 검사에 실패한 코드가 main에 합쳐지는 것을 방지하였다.

### CD (지속적 배포)

1. GHCR에 게시된 이미지의 커밋 태그 확인
2. deployment.yaml의 image 태그 변경
3. PR 생성 및 main에 머지
4. Argo CD가 Git의 변경 사항 감지
5. 새로운 Pod 생성 및 기존 Pod 종료
6. 브라우저에서 변경된 결과 확인

직접 kubectl set image를 실행하지 않고 Git의 변경 사항을 통해 배포할 수 있다.

### GitOps

* Git을 원하는 상태의 기준으로 사용
* automated - Git 변경 시 자동 동기화
* selfHeal - 직접 변경한 클러스터 설정을 Git 기준으로 복구
* prune - Git에서 삭제된 관리 대상 리소스를 클러스터에서도 삭제
* git revert - 이전 변경 사항을 취소하여 롤백


## 5. 설정

### ConfigMap

일반적인 환경변수를 이미지와 분리하여 관리한다.

| 환경변수 | 설정값 |
|---|---|
| APP_TITLE | 방명록 (k8s) |
| THEME_COLOR | #16a34a |
| REDIS_HOST | redis |
| REDIS_PORT | 6379 |

### Secret

* REDIS_PASSWORD 등 민감한 정보를 관리
* 실제 비밀번호는 Git에 공개하지 않음
* base64는 암호화가 아닌 인코딩 방식

### 리소스 설정

| 구분 | requests | limits |
|---|---|---|
| CPU | 100m | 500m |
| 메모리 | 64Mi | 128Mi |

### 헬스체크

* livenessProbe (/healthz)
  - 컨테이너가 정상적으로 살아있는지 확인
  - 반복적으로 실패하면 컨테이너 재시작

* readinessProbe (/readyz)
  - 요청을 받을 준비가 되었는지 확인
  - 실패하면 Service의 요청 전달 대상에서 제외




## 6. 트러블슈팅 기록

### 문제: Redis 연결 실패로 인한 Pod 준비 상태 오류

#### 증상

minikube를 다시 실행한 후 guestbook Pod가 Running 상태이지만 READY가 계속 0/1로 표시되었고, 브라우저에서 방명록에 정상적으로 접속할 수 없었다.

#### 확인

```bash
kubectl get pods
kubectl describe pod <Pod이름>
kubectl logs <Pod이름>
```

describe 명령어에서 다음 오류를 확인하였다.

```
Readiness probe failed: HTTP probe failed with statuscode: 503
```

로그에서는 /healthz는 200을 반환하지만 /readyz는 503을 반환하는 것을 확인하였다.

또한 앱 시작 시 Redis 연결에 실패한 로그를 확인하였다.

```
Temporary failure in name resolution
Redis 연결 실패
```

#### 원인

방명록 애플리케이션이 처음 실행될 때 Redis 서비스의 이름을 해석하지 못하여 연결에 실패하였다.

Redis에 처음 연결하지 못하면 메모리 모드로 실행되며, 기존 코드에는 자동 재연결 기능이 없어 Redis가 정상화된 이후에도 readiness 검사를 통과하지 못하였다.

#### 조치

Redis에 직접 ping 요청을 보내 연결이 가능한 상태인지 확인하였다.

Redis 연결이 정상인 것을 확인한 후 Deployment를 재시작하였다.

```bash
kubectl rollout restart deployment guestbook
kubectl get pods -w
```

#### 결과

새로운 guestbook Pod 2개가 모두 1/1 Running 상태로 변경되었으며, 브라우저에서 방명록에 정상적으로 접속할 수 있었다.

#### 배운 점

Running 상태라고 해서 반드시 서비스를 제공할 준비가 된 것은 아니라는 것을 알게 되었다.

livenessProbe와 readinessProbe의 차이를 실제 오류를 통해 이해하였으며, 단순히 재시작하는 것보다 명령어와 로그를 이용하여 원인을 확인하는 과정이 중요하다는 것을 느꼈다.




## 7. 프로젝트를 통해 느낀 점

처음에는 Docker와 Kubernetes 명령어를 따라 실행하는 것에 집중하였지만, 실습을 진행하면서 각 기술이 어떤 역할을 하고 서로 어떻게 연결되는지 이해할 수 있었다.

특히 Redis 연결 실패 문제를 해결하는 과정에서 오류 메시지와 로그를 확인하는 것이 중요하다는 것을 느꼈다.

GitHub Actions와 Argo CD를 사용하면서 기존에 직접 수행했던 이미지 빌드와 배포 과정을 자동화할 수 있다는 점이 인상적이었다.

또한 Grafana에서 방명록에 부하를 주기 전과 후의 CPU 사용량 변화를 관찰하면서 배포뿐만 아니라 서비스 운영 및 모니터링도 중요하다는 것을 알게 되었다.

추후에는 Redis 연결 실패 시 자동으로 재연결할 수 있는 기능을 추가하고, 이미지 태그 변경 과정도 자동화하여 더욱 안정적인 CI/CD 환경을 구축하고 싶다.
