# 2강 - kubectl 기본 명령어

## 1. Node 조회

```bash
kubectl get nodes
```

클러스터에 등록된 Node 목록과 상태 확인

실행 결과: `docker-desktop` Node가 `Ready` 상태

## 2. Node 상세 정보 조회

```bash
kubectl describe node docker-desktop
```

Node의 상세 정보 확인

- `Conditions`: Node 상태 및 리소스 부족 여부
- `Capacity`: Node 전체 리소스
- `Allocatable`: Pod에 할당 가능한 리소스
- `Non-terminated Pods`: 실행 중인 Pod 목록
- `Events`: 관련 이벤트

실행 결과:
- `Ready`: True
- MemoryPressure, DiskPressure, PIDPressure: 모두 False
- 실행 중인 Pod: 9개

## 3. 클러스터 정보 확인

```bash
kubectl cluster-info
```

Kubernetes Control Plane과 CoreDNS 주소 확인

## 4. 현재 Context 확인

```bash
kubectl config current-context
```

현재 kubectl 명령의 대상 Context 확인

실행 결과: `docker-desktop`

## 5. Namespace 조회

```bash
kubectl get ns
```

클러스터에 생성된 Namespace 목록 확인

- `default`: 기본 Namespace
- `kube-system`: Kubernetes 시스템 리소스
- `kube-public`: 공개 리소스
- `kube-node-lease`: Node 상태 정보 관리

## 6. Namespace의 리소스 조회

```bash
kubectl get all -n kube-system
```

`kube-system` Namespace에 속한 주요 리소스 확인

실행 결과:
- Pod: 9개 (모두 Running)
- Service: `kube-dns`
- DaemonSet: `kube-proxy`
- Deployment: `coredns`
- ReplicaSet: `coredns`

※ `get all`은 모든 리소스가 아닌 주요 리소스 조회