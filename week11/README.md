
# DevOps 11주차 실습

## 1. Secret 확인

![Secret 디코딩](images/Secret.png)

Secret은 base64로 인코딩되어 있지만 암호화된 것은 아님
base64 -d를 사용하면 원래 비밀번호를 확인할 수 있으니
완전히 안전한 방법은 아님

## 2. ConfigMap 설정 변경

![ConfigMap 수정](images/ConfigMap.png)

![변경된 방명록](images/ConfigMap-2.png)

ConfigMap에서 제목과 색상을 변경하고 Deployment를
재시작하니 변경된 설정이 적용됨

## 3. readiness 실패 실험

![Redis 중지](<images/readiness 실패.png>)

![READY 0/1 확인](images/readiness-final.png)

Redis를 중지하자 guestbook의 READY가 0/1로 변경됨
앱은 실행 중이지만 요청을 받을 준비가 되지 않은 상태

## 4. liveness 실패 실험

![liveness](<images/liveness 실패.png>)
![liveness](<images/liveness 실패-2.png>)

livenessProbe의 경로를 잘못 설정하니 검사가 실패해
컨테이너가 재시작되고 RESTARTS가 증가함

## 5. 트러블슈팅 3단 루틴

1. get: Pod의 상태를 확인한다
2. describe: Pod의 Events를 확인하여 오류 원인을 찾는다
3. logs: 애플리케이션의 로그를 확인하여 문제를 파악한다










## 내용 정리

## 목표
* 설정을 이미지에서 분리해야 하는 이유를 설명할 수 있다
* Secret이 암호화가 아닌 인코딩임을 이해할 수 있다
* ConfigMap과 Secret을 만들어 Pod에 환경변수로 주입할 수 있다
* liveness/readiness probe를 설정하고 실패 시 동작을 설명할 수 있다
* 트러블슈팅 루틴을 수행할 수 있다


## 설정 분리
Build once, run anywhere
* 이미지는 하나만 만들고 환경에 따라 설정만 변경
* 이미지를 다시 빌드하지 않아도 설정 변경 가능
* 개발, 테스트, 운영 환경에서 같은 이미지 사용 가능

12-factor app
* 클라우드에서 잘 동작하는 앱을 만들기 위한 12가지 원칙
* 3번째 원칙 Config - 설정은 환경변수에 저장


무상태 (Stateless)
* 공유하거나 영구적으로 보관할 데이터를 Pod 내부에만 저장하지 않음
* Pod는 언제든 삭제되고 다시 생성될 수 있음

설정 -> ConfigMap / Secret
데이터 -> DB(Redis)
로그 -> 표준 출력

-> 여러 Pod가 동일한 DB를 사용하여 일관된 서비스 제공
-> 방명록 글이 나타났다 사라지는 문제 해결


## ConfigMap과 Secret

ConfigMap
* 일반 설정값을 저장하는 리소스
* 제목, 색상, DB 주소 등을 저장
* spec이 아닌 data에 작성
* data의 값은 문자열이어야 함

configmap.yaml 구조

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: guestbook-config
data:
  APP_TITLE: "방명록 (k8s)"
  THEME_COLOR: "#16a34a"
  REDIS_HOST: "redis"
  REDIS_PORT: "6379"
```

주의사항
* #으로 시작하는 값은 따옴표가 없으면 주석으로 처리
* 숫자도 문자열로 사용하려면 따옴표로 감싸기


Secret
* 비밀번호, 토큰, API 키 등 민감한 정보 저장
* base64 인코딩 자체는 암호화가 아님

secret.yaml 구조

```
apiVersion: v1
kind: Secret
metadata:
  name: guestbook-secret
type: Opaque
stringData:
  REDIS_PASSWORD: "CHANGE_ME"
```

type: Opaque - 일반적인 비밀 정보
stringData - 평문으로 작성하면 base64 형태의 data로 변환

Secret을 사용하는 이유
* kubectl get 화면에서 비밀번호가 바로 노출되지 않음
* 일반 설정과 비밀 정보를 분리하여 관리

-> 실제 서비스에서는 접근 권한 관리 및 암호화 필요
-> 실제 비밀번호가 들어있는 secret.yaml은 .gitignore로 제외


## 인코딩, 암호화, 해시
* 인코딩 - 데이터의 표현 방식 변경 (누구나 복원 가능)
* 암호화 - 키를 이용하여 데이터 보호 (키가 있어야 복호화 가능)
* 해시 - 데이터의 지문 생성 (원칙적으로 역연산을 통한 복원 불가)

base64 인코딩 및 디코딩

```
echo -n devops1234 | base64
echo ZGV2b3BzMTIzNA== | base64 -d
```

-n : 줄바꿈 제외
-d : 디코딩

Secret 값 확인

```
kubectl get secret guestbook-secret -o jsonpath='{.data.REDIS_PASSWORD}' | base64 -d; echo
```

-> 원래 비밀번호가 출력됨
-> base64는 암호화가 아니라는 것을 확인


## 환경변수 주입
envFrom - 모든 항목을 한꺼번에 주입

```
envFrom:
  - configMapRef:
      name: guestbook-config
  - secretRef:
      name: guestbook-secret
```

env + valueFrom - 필요한 항목만 선택하여 주입

```
env:
  - name: REDIS_PASSWORD
    valueFrom:
      secretKeyRef:
        name: guestbook-secret
        key: REDIS_PASSWORD
```

방명록 앱 - envFrom 사용
Redis - env + valueFrom 사용

Redis 배포
* Deployment와 Service를 redis.yaml에 작성
* --- 구분자로 여러 오브젝트를 하나의 YAML 파일에 작성 가능
* Redis는 외부에 공개할 필요가 없으므로 ClusterIP 사용
* 서비스 이름 redis, 포트 6379 사용

모든 guestbook Pod가 같은 Redis에 연결
-> Pod/Host가 변경되어도 방명록 글이 유지됨


## 설정 변경

```
kubectl edit configmap guestbook-config
kubectl rollout restart deployment guestbook
kubectl rollout status deployment guestbook
```

ConfigMap의 제목과 색상 변경
-> Pod 재시작
-> 이미지 재빌드 없이 변경된 설정 적용
-> 방명록 글도 유지

restart가 필요한 이유
* 환경변수는 컨테이너가 시작할 때 설정됨
* 이미 실행 중인 Pod의 환경변수는 자동으로 변경되지 않음

kubectl edit로 수정해도 로컬 YAML과 Git 기록에는 반영되지 않음
-> 팀 프로젝트에서는 파일 수정 + apply + Git 사용


## 자원 제한 (cgroup)

```
resources:
  requests:
    memory: "64Mi"
    cpu: "100m"
  limits:
    memory: "128Mi"
    cpu: "500m"
```

* requests - 컨테이너가 필요하다고 요청하는 자원량 (스케줄러가 배치 시 참고)
* limits - 컨테이너가 사용할 수 있는 자원의 제한

메모리 limits 초과 -> OOMKilled (컨테이너 종료 가능)
CPU limits 초과 -> Throttling (실행 속도가 느려짐)

m - 밀리코어 (1000m = CPU 1코어)
Mi - 메비바이트 (1Mi = 1024 * 1024 바이트)


## 헬스체크 (Probe)
앱이 실행 중이라고 해서 정상적으로 서비스를 제공하는 것은 아님
-> 쿠버네티스가 주기적으로 컨테이너의 상태를 검사

livenessProbe
* 살아있니?
* 컨테이너를 다시 시작할 필요가 있는지 확인
* /healthz 사용
* 실패 시 컨테이너 재시작

readinessProbe
* 요청을 받을 준비가 됐니?
* 해당 Pod에 요청을 보내도 되는지 확인
* /readyz 사용
* 실패 시 Service의 요청 전달 대상에서 제외 (재시작 X)

프로브 설정

```
livenessProbe:
  httpGet:
    path: /healthz
    port: 5000
  initialDelaySeconds: 5
  periodSeconds: 10
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /readyz
    port: 5000
  initialDelaySeconds: 3
  periodSeconds: 5
```

* initialDelaySeconds - 컨테이너 시작 후 첫 검사까지 대기 시간
* periodSeconds - 검사 간격
* failureThreshold - 연속 실패 허용 기준 (기본값 3)
* timeoutSeconds - 응답 대기 시간 (기본값 1초)

HTTP 응답 코드 200~399 -> 성공
404, 503 등 -> 실패


readiness 실패 실험
kubectl scale deployment redis --replicas=0

Redis 중단 -> /readyz 503 -> READY 0/1
-> STATUS는 Running
-> 컨테이너 재시작 없이 트래픽 차단

kubectl scale deployment redis --replicas=1
-> Redis 연결이 정상적으로 복구되면 READY 1/1


liveness 실패 실험
/healthz를 존재하지 않는 /devops 경로로 변경
-> 404 오류 발생
-> liveness 검사 실패
-> RESTARTS 증가
-> 반복 재시작 시 CrashLoopBackOff 발생 가능

patch - 실행 중인 리소스의 일부를 직접 수정
-> 원본 YAML 파일은 변경되지 않음
-> kubectl apply -f k8s/deployment.yaml로 원복


프로브를 사용한 롤링 업데이트
새로운 Pod 실행 -> readiness 검사 통과 -> READY 1/1
-> 요청 전달 -> 기존 Pod 종료

-> 준비되지 않은 Pod에 요청을 보내지 않아 무중단 배포의 안정성이 높아짐


## 트러블슈팅

3단 루틴
1. kubectl get pods - 현재 상태 확인
2. kubectl describe pod <Pod이름> - Events에서 오류 확인
3. kubectl logs <Pod이름> - 애플리케이션의 실제 오류 확인

kubectl logs <Pod이름> --previous
-> 재시작 이전의 컨테이너 로그 확인

kubectl get events --sort-by=.lastTimestamp
-> 이벤트를 시간순으로 확인

kubectl exec -it <Pod이름> -- sh
-> 컨테이너 내부 접속

kubectl exec <Pod이름> -- getent hosts redis
-> DNS 확인


주요 오류
* Pending - 자원 부족 또는 실행 대기
* ImagePullBackOff - 이미지 다운로드 실패
* CrashLoopBackOff - 반복적으로 종료 및 재시작
* CreateContainerConfigError - ConfigMap 또는 Secret 이름, 키 확인
* Running 0/1 - readiness 실패, DB 연결 확인
* RESTARTS 증가 - liveness 실패, 앱 오류, 메모리 초과 등
* OOMKilled - 메모리 제한 초과
* Ready인데 접속 불가 - Service selector 및 Endpoint 확인

Readiness probe failed 503 -> Redis 연결 확인
Liveness probe failed 404 -> probe 경로 확인
connection refused -> 포트 또는 앱 실행 상태 확인

AI에게 오류를 질문하기 전에
* get -> describe -> logs로 증거 수집
* 비밀번호, 토큰, Secret 값 제거
* AI의 답변이 맞는지 실제 실행 결과로 확인


## 현재까지의 아쉬운 점
코드 수정 -> 이미지 build -> push -> kubectl set image

* 모든 배포 과정을 사람이 직접 진행
* 반복 작업으로 인한 불편함
* 검증되지 않은 코드가 배포될 경우 장애 발생 가능

-> 빌드, 테스트, 배포를 자동화할 필요가 있음









