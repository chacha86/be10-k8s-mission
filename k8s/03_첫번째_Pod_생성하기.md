# 3강 - 첫 번째 Pod 생성하기

## 1. Pod란?

Kubernetes에서 생성하고 배포할 수 있는 가장 작은 단위

- 하나 이상의 컨테이너 포함
- 같은 Pod 내 컨테이너끼리 `localhost`로 통신 가능
- 스토리지(볼륨) 공유 가능
- 임시적인 리소스로 삭제되면 Pod 내부 데이터도 사라짐

**컨테이너가 아닌 Pod 단위로 관리하는 이유**

관련 컨테이너를 하나의 단위로 묶어 함께 스케줄링하고 네트워크 및 스토리지를 공유하기 위해서

## 2. Pod 생성 및 상태 확인

```bash
# nginx Pod 생성
kubectl run nginx-pod --image=nginx:latest

# Pod 목록 조회
kubectl get pods

# Pod 상태 실시간 확인
kubectl get pods -w
```

- `run`: Pod 생성 및 실행
- `nginx-pod`: Pod 이름
- `--image`: 사용할 컨테이너 이미지 지정
- `-w`: 상태 변화 실시간 확인

실행 결과: `nginx-pod`가 `1/1 Ready`, `Running` 상태

`Ctrl + C`를 누르면 실시간 조회만 종료되고 Pod는 계속 실행

## 3. Pod 상세 정보 확인

```bash
kubectl describe pod nginx-pod
```

Pod의 상세 정보 확인

- 실행 중인 Node
- 컨테이너 상태 및 이미지 정보
- Pod IP 주소
- 최근 이벤트 및 실행 과정

실행 결과:
- Node: `docker-desktop`
- Pod IP: `10.1.0.10`
- Status: `Running`
- Container Ready: `True`

## 4. Pod 내부 접속 및 설정 확인

```bash
# Pod 내부 쉘 접속
kubectl exec -it nginx-pod -- bash

# nginx 설정 파일 확인
cat /etc/nginx/nginx.conf

# 컨테이너에서 나가기
exit
```

- `exec`: Pod 내부에서 명령어 실행
- `-i`: 입력 유지
- `-t`: 터미널 연결
- `--`: 컨테이너 내부에서 실행할 명령어 구분
- `bash`: Bash 쉘 실행

## 5. Pod 로그 확인

```bash
# 로그 조회
kubectl logs nginx-pod

# 실시간 로그 조회
kubectl logs nginx-pod -f

# 마지막 50줄 조회
kubectl logs nginx-pod --tail=50
```

컨테이너에서 출력하는 로그 확인

- `-f`: 새로운 로그가 출력될 때마다 실시간 확인
- `--tail=50`: 마지막 50줄만 조회

## 6. Pod 삭제

```bash
kubectl delete pod nginx-pod

# 삭제 여부 확인
kubectl get pods
```

생성한 Pod 삭제 및 삭제 여부 확인

## 핵심 개념

- **Pod**: Kubernetes의 최소 배포 단위
- **명령형 방식**: `kubectl run`처럼 명령어로 리소스를 직접 생성하는 방식
- **임시적(Ephemeral)**: Pod는 삭제되거나 재생성될 수 있는 임시 리소스
- **kubectl exec**: Pod 내부에서 명령어 실행
- **kubectl logs**: 컨테이너 로그 조회

영구적인 데이터 저장이 필요한 경우 PersistentVolume 사용
````