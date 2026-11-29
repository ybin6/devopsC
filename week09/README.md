## 1,kubectl get nodes 결과
![노드 확인](images/kubectl%20get%20nodes%20결과.png)


## 2,Pod 지운 뒤 새 Pod 태어난 get pods -w 화면 확인
![Pod 재생성](images/새%20Pod.png)


## 3,내 방명록이 쿠버네티스에서 뜬 브라우저 화면
![방명록](images/방명록.png)


## 4,"선언형"을 본인 언어로 한 줄(일상 속 예시 하나 포함, 선택 사항)
난방 24도로 설정하면 자동으로 유지되는 것처럼
자신이 원하는 결과를 미리 설정하면,
시스템이 그 상태를 자동으로 유지하는 것이다.









## 내용 정리

## 목표
* minikube 또는 kind를 설치 및 기동하고 kubectl get nodes를 사용할 수 있다
* 컴포즈의 한계와 오케스트레이션이 필요한 이유를 설명할 수 있다
* 선언형과 명령형의 차이를 설명할 수 있다
* kubectl 명령어를 이해할 수 있다
* 내 이미지를 쿠버네티스에서 실행할 수 있다


## 쿠버네티스
* 그리스어로 조타수(키잡이)라는 의미
* K와 s 사이의 글자가 8개이므로 k8s라고 표현
* 컨테이너화된 애플리케이션의 배포, 확장, 관리를 자동으로 처리하는 오픈소스 시스템

도커 컴포즈의 한계
1. 여러 서버에 컨테이너를 나누어 배치하기 어려움
2. 서버가 고장 나면 다른 서버로 자동 이동 불가능
3. 트래픽 증가 시 자동 확장 불가능
4. 무중단 배포를 직접 구현해야 함

docker run - 컨테이너 개별 실행
docker compose - 컴퓨터 1대에서 여러 컨테이너 관리
Kubernetes - 여러 서버에서 컨테이너를 자동으로 관리


## 오케스트레이션 (Orchestration)
* 원래 의미: 오케스트라를 위해 곡을 편성하고 지휘하는 것
* 여러 서버의 컨테이너들을 자동으로 배치하고 관리하는 것


## 설치 및 기동
* kubectl - 클러스터에 명령을 보내는 도구 (리모컨)
* minikube - 노트북 안에 쿠버네티스 클러스터를 만드는 도구
* kind - 도커 컨테이너 안에 클러스터를 만드는 도구

```
minikube start --driver=docker
minikube status
kubectl get nodes
```

-> Docker Desktop이 켜져 있어야 함
-> STATUS가 Ready이면 정상

minikube stop - 클러스터 중지
minikube delete - 클러스터 및 내부 리소스 삭제


## 명령형과 선언형
명령형 (Imperative)
* 어떻게 할 것인지 직접 지시
* 컨테이너가 삭제되면 직접 다시 생성

선언형 (Declarative)
* 어떤 상태를 원하는지 선언
* 원하는 상태를 지속적으로 유지

replicas: 3
-> Pod 3개가 있어야 한다고 선언
-> Pod가 삭제되면 자동으로 새로운 Pod 생성

일상 속 선언형
: 에어컨을 26도로 설정하면 현재 온도를 확인하면서 자동으로 온도를 조절하는 것

YAML - 원하는 상태를 작성한 문서


조정 루프 (Reconciliation Loop)
1. 관찰 - 현재 Pod 개수 확인
2. 비교 - 원하는 개수와 현재 개수 비교
3. 조치 - 부족한 Pod 생성
4. 다시 관찰

Desired State - 원하는 상태
Actual State - 현재 상태
Reconciliation - 두 상태의 차이를 조정하는 것


## 쿠버네티스 구조
* Cluster - 하나 이상의 노드로 구성된 쿠버네티스 관리 환경
* Control Plane - 클러스터를 관리하는 두뇌
* Node - 컨테이너가 실제로 실행되는 서버
* kubelet - 노드에서 Pod와 컨테이너의 실행 상태 관리
* Pod - 쿠버네티스의 최소 배포 단위

Control Plane 구성 요소
* API Server - 모든 요청을 받는 창구
* etcd - 클러스터의 상태를 저장하는 DB
* Scheduler - Pod를 어느 노드에 배치할지 결정
* Controller - 원하는 상태와 현재 상태를 비교하여 조정

kubectl 명령어 실행 과정
-> API Server에 요청
-> etcd에 상태 기록
-> Scheduler가 노드 결정
-> kubelet이 컨테이너 실행 및 상태 보고


## Pod
* 하나 이상의 컨테이너를 묶은 최소 배포 단위
* 같은 Pod 내부의 컨테이너는 IP와 포트를 공유
* 필요에 따라 동일한 볼륨 사용 가능
* 일반적으로 Pod 하나에 컨테이너 하나를 실행

Namespace
* 하나의 클러스터를 여러 구역으로 나누는 칸막이
* default - 기본 작업 구역
* kube-system - 쿠버네티스 시스템 구역

CoreDNS - 클러스터 내부의 전화번호부 역할


## kubectl 명령어

```
kubectl get pods mynginx -o wide
```

kubectl / 동사 / 리소스 종류 / 이름 / 옵션

* get - 리소스 조회
* describe - 상세 정보 확인
* logs - 로그 확인
* exec - 컨테이너 내부에서 명령어 실행
* run / create - 생성
* delete - 삭제

옵션
* -o wide : 상세 정보 출력
* -w : 실시간 상태 확인
* -A : 모든 네임스페이스
* -n : 특정 네임스페이스
* -l : 레이블로 선택

컨텍스트
: 현재 어느 클러스터에 명령을 보내는지 확인

kubectl config current-context - 현재 컨텍스트 확인
kubectl config get-contexts - 컨텍스트 목록 확인
kubectl config use-context minikube - 컨텍스트 변경


kubectl get pods 출력
* NAME - Pod 이름
* READY - 준비된 컨테이너 수 / 전체 컨테이너 수
* STATUS - 현재 상태
* RESTARTS - 재시작 횟수
* AGE - 생성 후 경과 시간

Pending -> ContainerCreating -> Running
Terminating - 종료 및 삭제 중


## Deployment와 자가 치유

```
kubectl run mynginx --image=nginx
kubectl create deployment mynginx --image=nginx --replicas=3
```

kubectl run
-> Pod 하나만 생성
-> Pod 자체를 삭제하면 다시 생성되지 않음

kubectl create deployment
-> 원하는 Pod 개수를 선언
-> Pod가 삭제되어도 자동으로 새로운 Pod 생성

Deployment - 복제본 개수와 업데이트 방식 관리
ReplicaSet - Pod 개수 유지

Deployment -> ReplicaSet -> Pod

자가 치유
: 삭제된 Pod를 되살리는 것이 아니라 새로운 Pod를 생성하는 것
-> 기존 Pod 내부에 임시 저장된 데이터는 사라짐
-> 데이터는 외부에 저장해야 함


scale - Pod 개수 변경

```
kubectl scale deployment mynginx --replicas=5
kubectl scale deployment mynginx --replicas=2
```

-> 변경된 Pod 개수를 지속적으로 유지


## 내 이미지 배포하기

```
kubectl create deployment guestbook --image=ghcr.io/ybin6/guestbook:v1
kubectl get pods -w
kubectl logs -l app=guestbook
kubectl port-forward deployment/guestbook 8080:5000
```

port-forward
* 내 컴퓨터의 8080 포트와 Pod의 5000 포트를 연결
* Ctrl+C를 누르면 연결 종료
* 연결된 Pod가 삭제되면 다시 실행해야 함

Deployment - Pod 개수를 유지
Service - Pod에 접근할 수 있는 안정적인 네트워크 경로 제공


## 오류 확인
get pods -> describe pod (Events) -> logs

* ImagePullBackOff - 이미지 다운로드 실패 (이미지 이름, 태그, 공개 여부 확인)
* Pending - 노드 자원 부족 또는 배치 대기
* address already in use - 이미 사용 중인 포트
* NotFound - 리소스가 존재하지 않거나 이름이 잘못됨
* connection refused - 클러스터 연결 실패 (minikube 실행 여부 확인)


## 현장에서의 쿠버네티스
관리형 쿠버네티스
* AWS EKS, Google GKE, Azure AKS
* Control Plane 관리를 클라우드 회사에 맡김

클러스터 구분
* dev - 개발 환경
* staging - 운영 전 테스트 환경
* prod - 실제 운영 환경

장애 발생 시
-> 알림 및 대시보드 확인
-> get pods, describe, logs로 상태 확인
-> 필요 시 롤백
-> 원인 분석 및 회고

쿠버네티스가 항상 정답은 아님
* 작은 서비스 - Docker Compose
* 많은 서비스와 큰 트래픽 - Kubernetes
