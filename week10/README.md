## 1,replicas를 5로 늘리고 kubectl get pods 결과 캡처
![Pod 5개 확인](<images/replicas를 5로 늘리고 kubectl get pods.png>)


## 2,서비스를 통과한 요청에서 서로 다른 Pod hostname 기록
![서로 다른 Pod hostname 확인](<images/서로 다른 Pod hostname.png>)


## 3,Pod 하나를 강제 삭제
![Pod 삭제 전](<images/Pod 하나를 강제 삭제-1.png>)
![Pod 강제 삭제](<images/Pod 하나를 강제 삭제-2.png>)
![Pod 자동 복구](<images/Pod 하나를 강제 삭제-3.png>)


## 4,v1 → v2 롤링 업데이트 후 kubectl rollout history 결과 기록
![롤링 업데이트 기록](<images/롤링 업데이트.png>)


## 5,롤백 수행
![롤백 수행](<images/롤백 수행.png>)







## 내용 정리

## 목표
* Deployment, ReplicaSet, Pod의 계층 관계를 설명할 수 있다
* Service가 필요한 이유를 설명할 수 있다
* 레이블과 셀렉터로 오브젝트들이 연결되는 원리를 설명할 수 있다
* deployment.yaml, service.yaml을 작성하고 배포할 수 있다
* 스케일링, 롤링 업데이트, 롤백을 수행할 수 있다


## 핵심 오브젝트

Deployment
* 앱의 버전, 개수, 교체 방법 등을 관리
* 원하는 상태를 선언

ReplicaSet
* 동일한 Pod의 복제본 개수를 유지

Pod
* 실제 컨테이너가 실행되는 최소 배포 단위

Deployment(사장) -> ReplicaSet(매니저) -> Pod(직원)

-> Deployment만 만들면 나머지는 쿠버네티스가 자동으로 생성


## YAML
매니페스트(manifest) - 원하는 상태를 적은 YAML 파일

파일로 작성하는 이유
* Git에 변경 기록을 남길 수 있음
* 팀원과 공유하기 쉬움
* 다른 클러스터에서도 동일한 환경을 재현할 수 있음

deployment.yaml 구조

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: guestbook
spec:
  replicas: 2
  selector:
    matchLabels:
      app: guestbook
  template:
    metadata:
      labels:
        app: guestbook
    spec:
      containers:
        - name: web
          image: ghcr.io/ybin6/guestbook:v1
          ports:
            - containerPort: 5000
```

YAML에서 기억해야 할 4가지
* apiVersion - API 버전
* kind - 리소스 종류
* metadata - 이름표
* spec - 원하는 상태

template - Pod를 생성하는 설계도
-> template이 변경되면 새로운 ReplicaSet 생성
-> Pod가 삭제되면 같은 template으로 다시 생성


## 레이블과 셀렉터
* label - 오브젝트를 구분하는 이름표
* selector - 레이블을 이용하여 오브젝트를 선택하는 조건

일치해야 하는 부분
1. Deployment의 selector.matchLabels
2. Deployment의 template.metadata.labels
3. Service의 selector

-> 실습에서는 세 곳 모두 app: guestbook 사용
-> Deployment에서 불일치하면 apply 오류 발생
-> Service에서 불일치하면 생성은 가능하지만 접속 불가

kubectl get pods --show-labels - 레이블 확인
kubectl get pods -l app=guestbook - 특정 레이블의 Pod 조회


## Service
* 여러 Pod에 접근할 수 있는 대표 창구
* Pod가 삭제되고 새로 생성되면 IP가 변경됨
* Service의 이름과 IP는 Service가 유지되는 동안 고정
* selector를 이용하여 Pod를 찾고 요청을 자동으로 분배

서비스 타입
* ClusterIP - 클러스터 내부에서만 접근 (기본값)
* NodePort - 노드의 특정 포트로 외부에 노출
* LoadBalancer - 클라우드 로드밸런서 연결

service.yaml 구조

```
apiVersion: v1
kind: Service
metadata:
  name: guestbook
spec:
  type: NodePort
  selector:
    app: guestbook
  ports:
    - port: 80
      targetPort: 5000
      nodePort: 30080
```

포트 3가지
* nodePort - 외부에서 접근하는 노드의 포트 (30000~32767)
* port - Service의 포트
* targetPort - 실제 애플리케이션이 요청을 받는 포트

브라우저 -> nodePort(30080) -> port(80) -> targetPort(5000)

Service 주의사항
* apiVersion은 apps/v1이 아닌 v1
* selector에 matchLabels를 사용하지 않음

서비스 이름
* guestbook - 같은 네임스페이스에서 사용
* guestbook.default - 다른 네임스페이스에서도 사용 가능
* guestbook.default.svc.cluster.local - 전체 DNS 이름

-> CoreDNS에 서비스 이름이 등록됨
-> Pod의 IP가 변경되어도 서비스 이름으로 접근 가능


## YAML 배포
실행 전 검사
kubectl apply -f k8s/deployment.yaml --dry-run=server
-> 실제로 생성하지 않고 문법과 규칙 검사

```
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl get all
```

create - 새로 만들어라 (명령형)
-> 이미 존재하면 AlreadyExists 오류

apply - 원하는 상태가 되게 해라 (선언형)
-> created : 새로 생성
-> configured : 변경 사항 반영
-> unchanged : 변경 사항 없음

멱등성(idempotency)
: 같은 설정으로 apply를 여러 번 실행해도 결과가 같음

kubectl describe svc guestbook
-> Endpoints에서 연결된 Pod의 IP 확인
-> 비어있다면 레이블 및 Pod 준비 상태 확인


## 스케일링과 로드밸런싱
스케일링 - Pod 개수를 늘리거나 줄이는 것

```
kubectl scale deployment guestbook --replicas=4
kubectl get pods
minikube service guestbook
```

브라우저에서 여러 번 새로고침
-> Pod/Host 이름이 달라짐
-> Service가 여러 Pod에 요청을 자동으로 분배하기 때문

방명록 글이 사라졌다 나타나는 이유
-> 각 Pod가 데이터를 자신의 메모리에 따로 저장하기 때문
-> 공통으로 사용하는 DB가 필요

scale 명령어로 개수를 변경해도 YAML 파일은 변경되지 않음
-> 다시 apply하면 YAML에 작성된 개수로 돌아갈 수 있음
-> 팀 프로젝트에서는 YAML을 수정하고 Git에 기록하는 것이 좋음


## 롤링 업데이트 (Rolling Update)
* 기존 서비스를 유지하면서 새로운 버전으로 순차적으로 교체하는 방식
* template이 변경되면 새로운 ReplicaSet 생성

v2 이미지 생성 및 업로드

```
docker build -t ghcr.io/ybin6/guestbook:v2 .
docker push ghcr.io/ybin6/guestbook:v2
```

이미지 변경

```
kubectl set image deployment/guestbook web=ghcr.io/ybin6/guestbook:v2
kubectl rollout status deployment/guestbook
```

v1 Pod 2개 실행 중
-> v2 Pod 생성
-> v2 Pod 준비 완료
-> 기존 v1 Pod 종료
-> 반복하여 v2 Pod로 교체

-> 기존 ReplicaSet은 Pod 개수가 0인 상태로 남아 있음
-> 이후 롤백할 때 사용 가능

kubectl get rs - ReplicaSet 확인
kubectl get pods -w - Pod 교체 과정 실시간 확인


## 롤백 (Rollback)
새로운 버전에서 문제가 발생했을 때 이전 버전으로 되돌리는 것

```
kubectl rollout history deployment/guestbook
kubectl rollout undo deployment/guestbook
kubectl rollout status deployment/guestbook
```

-> 기존 ReplicaSet을 이용하여 이전 버전으로 복구
-> 이미지를 다시 빌드할 필요 없음
-> 롤백해도 이전 기록이 사라지지 않고 새로운 버전 번호가 생성됨

1(v1) -> 2(v2) -> 3(v1)

rollout 관련 명령어
* status - 배포 진행 상태 확인
* history - 배포 버전 기록 확인
* undo - 이전 버전으로 복구
* undo --to-revision=1 - 특정 버전으로 복구
* restart - 같은 설정으로 Pod를 순차적으로 재시작

annotate - 변경 이유를 주석으로 기록

```
kubectl annotate deployment/guestbook kubernetes.io/change-cause="v1: 롤백 완료"
```


## git revert와 git reset
git revert
* 기존 커밋 기록을 삭제하지 않음
* 이전 변경 사항을 취소하는 새로운 커밋 생성

git reset
* 커밋 기록의 기준점을 이전으로 이동
* --soft : 변경 사항을 스테이징 영역에 유지
* --hard : 작업 파일까지 이전 상태로 변경


## 오류 확인
* selector does not match template labels - 레이블 불일치
* ImagePullBackOff - 이미지 주소, 태그, 공개 여부 확인
* Service는 있지만 접속 불가 - Endpoints 및 selector 확인
* 연결 거부 - targetPort 확인
* provided port is already allocated - 이미 사용 중인 nodePort
* rollout status가 끝나지 않음 - 이미지 다운로드 및 Pod 상태 확인

get pods -> describe pod -> logs





