# 5강 - Multi-Container Pod

## 1. Multi-Container Pod란?

하나의 Pod에 여러 컨테이너를 함께 배치하는 방식

일반적으로 하나의 Pod에는 하나의 컨테이너를 배치하지만, 밀접하게 협력하는 컨테이너는 같은 Pod에 배치

같은 Pod에 배치하는 경우:
- 항상 함께 배포되어야 하는 경우
- 네트워크 및 스토리지를 공유해야 하는 경우
- 스케일링 단위가 같은 경우

## 2. Multi-Container 패턴

- **Sidecar**: 메인 애플리케이션을 보조 (로그 수집기, 프록시)
- **Ambassador**: 외부 시스템과의 통신을 대리 (DB 프록시)
- **Adapter**: 메인 애플리케이션의 출력을 다른 형식으로 변환 (로그 포맷 변환)

## 3. Sidecar 패턴 실습

nginx 메인 컨테이너와 로그 수집용 사이드카 컨테이너를 하나의 Pod에서 실행

- `main-app`: nginx 실행 및 로그 생성
- `log-sidecar`: nginx 로그 파일을 읽어 출력
- `emptyDir`: 두 컨테이너가 공유하는 임시 볼륨

### emptyDir

- Pod 생성 시 빈 디렉토리 생성
- 같은 Pod 내 여러 컨테이너에서 공유 가능
- Pod 삭제 시 데이터도 삭제

### Pod 생성 및 확인

```bash
kubectl apply -f multi-container-pod.yaml

kubectl get pods
```

`READY 2/2`: Pod에 포함된 두 컨테이너 모두 준비된 상태

### 특정 컨테이너 로그 조회

```bash
kubectl logs multi-container-pod -c log-sidecar
```

- `-c`: 로그를 조회할 컨테이너 지정

실습 결과: nginx에 요청한 기록이 사이드카 로그에 출력되는 것 확인

```text
127.0.0.1 - - [30/Dec/2026:02:14:38 +0000] "GET / HTTP/1.1" 200 615
```

### 특정 컨테이너 접속

```bash
kubectl exec -it multi-container-pod -c main-app -- bash
```

`-c` 옵션으로 접속할 컨테이너 지정

### Pod 삭제

```bash
kubectl delete -f multi-container-pod.yaml
```

## 핵심 개념

- **Multi-Container Pod**: 하나의 Pod에서 여러 컨테이너 실행
- **Sidecar**: 메인 컨테이너를 보조하는 컨테이너
- **emptyDir**: 같은 Pod 내 컨테이너 간 공유 가능한 임시 볼륨
- **-c**: 여러 컨테이너 중 특정 컨테이너 지정