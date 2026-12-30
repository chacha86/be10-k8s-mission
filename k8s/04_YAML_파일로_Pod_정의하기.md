
# 4강 - YAML 파일로 Pod 정의하기

## 1. YAML 파일을 사용하는 이유

Pod 생성 및 관리 방식

- **명령형(Imperative)**: 명령어로 리소스를 직접 생성 및 관리
  - 예: `kubectl run nginx --image=nginx`
  - 빠르고 간단하지만 설정을 별도로 기록해야 함
- **선언형(Declarative)**: YAML 파일에 원하는 상태를 정의하고 적용
  - 예: `kubectl apply -f pod.yaml`
  - 버전 관리 및 동일한 환경 재현에 유리

실무에서는 Git을 통한 설정 관리가 가능한 선언형 방식 주로 사용

## 2. Pod YAML 파일 작성

```bash
vi nginx-pod.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
    environment: dev
spec:
  containers:
  - name: nginx
    image: nginx:1.25
    ports:
    - containerPort: 80
    resources:
      requests:
        memory: "64Mi"
        cpu: "100m"
      limits:
        memory: "128Mi"
        cpu: "200m"
```

### YAML 구조

- `apiVersion`: Kubernetes API 버전
  - Pod: `v1`
  - Deployment: `apps/v1`
- `kind`: 생성할 리소스 종류
  - Pod, Deployment, Service 등
- `metadata`: 리소스 이름, 라벨 등 메타데이터
- `spec`: 리소스의 원하는 상태 및 설정
  - `containers`: Pod에 포함할 컨테이너 목록
  - `name`: 컨테이너 이름
  - `image`: 사용할 컨테이너 이미지
  - `containerPort`: 컨테이너 포트 정보

## 3. Labels (라벨)

리소스를 식별하고 그룹화하기 위한 키-값 쌍

```yaml
labels:
  app: nginx
  environment: dev
```

Service, Deployment 등이 특정 조건에 맞는 Pod를 선택할 때 활용

```bash
# app 라벨로 Pod 조회
kubectl get pods -l app=nginx

# environment 라벨로 Pod 조회
kubectl get pods -l environment=dev
```

- `-l`: Label selector
- 지정한 라벨과 값이 일치하는 리소스 조회

## 4. requests와 limits

컨테이너의 CPU 및 메모리 리소스 설정

```yaml
resources:
  requests:
    memory: "64Mi"
    cpu: "100m"
  limits:
    memory: "128Mi"
    cpu: "200m"
```

- `requests`: 컨테이너 실행에 필요한 리소스 양. Pod 스케줄링 기준
- `limits`: 컨테이너가 사용할 수 있는 리소스 상한

### CPU 단위

- `1` = CPU 1개
- `500m` = CPU 0.5개
- `100m` = CPU 0.1개
- `1000m` = CPU 1개

### 리소스 제한 초과 시

- CPU: 스로틀링으로 사용량 제한
- Memory: OOM Kill 발생 가능

## 5. 선언형 방식으로 Pod 관리

### Pod 생성 및 설정 적용

```bash
kubectl apply -f nginx-pod.yaml
```

- `apply`: YAML 파일에 정의된 원하는 상태 적용
- `-f`: 파일 경로 지정
- 리소스가 없으면 생성, 이미 존재하면 변경 사항 적용

실행 결과:
- 최초 생성: `pod/nginx-pod created`
- 기존 리소스 변경: `pod/nginx-pod configured`

### Pod 상태 조회

```bash
# 기본 정보 조회
kubectl get pods

# 추가 정보 조회
kubectl get pods -o wide
```

`-o wide`로 추가 확인 가능한 정보:
- `IP`: Pod에 할당된 내부 IP
- `NODE`: Pod가 실행 중인 Node

### Pod YAML 조회

```bash
kubectl get pod nginx-pod -o yaml
```

Kubernetes가 자동으로 추가한 필드를 포함한 Pod 설정 및 상태 확인

### Pod 삭제

```bash
kubectl delete -f nginx-pod.yaml
```

YAML 파일에 정의된 리소스 삭제

하나의 YAML 파일에 여러 리소스가 정의되어 있다면 해당 리소스 모두 삭제

## 핵심 개념

- **명령형**: 명령어로 리소스를 직접 생성 및 관리
- **선언형**: YAML 파일에 원하는 상태를 정의하고 적용
- **Label**: 리소스 식별 및 그룹화에 사용하는 키-값 쌍
- **requests**: 스케줄링 시 필요한 리소스 양
- **limits**: 컨테이너의 CPU 및 메모리 사용 상한
- **kubectl apply -f**: YAML 파일의 설정 적용
- **kubectl delete -f**: YAML 파일에 정의된 리소스 삭제