# 6강. Deployment 실습

## 문제 하. 장터 앱을 띄우고 지워 보기

### 1. market Deployment 생성

기존 `nginx-deployment.yaml`을 복사해 `market.yaml` 생성

**수정 사항**
- Deployment 이름: `market`
- `replicas`: `3` (Pod 하나가 삭제되어도 2개 유지)
- `app` 라벨: `market`
- 이미지: `nginx:1.25` 유지

```bash
kubectl apply -f market.yaml
kubectl get deployment
kubectl get rs
kubectl get pods
```

**확인 결과**
- `market` Deployment, ReplicaSet 1개, Pod 3개 생성
- 기존 `nginx-deployment`와 별개로 관리

### 2. Pod 삭제

```bash
kubectl delete pod market-bfd48c646-mszc4
kubectl get pods
```

**확인 결과**
- 삭제한 Pod 대신 새로운 Pod 생성
- 기존 이름 `market-bfd48c646-mszc4` → 새 이름 `market-bfd48c646-wjwd4`
- Pod 개수 3개 유지

### 3. ReplicaSet 삭제

```bash
kubectl delete rs market-bfd48c646
kubectl get rs
kubectl get pods
```

**확인 결과**
- Deployment는 유지
- ReplicaSet과 Pod 3개 다시 생성

### 4. Deployment 삭제

```bash
kubectl delete deployment market
kubectl get deployment
```

**확인 결과**
- `market` Deployment 및 하위 ReplicaSet, Pod 삭제
- 기존 `nginx-deployment`는 별개이므로 유지

### 핵심 정리

- Deployment: ReplicaSet 관리
- ReplicaSet: Pod 개수 유지
- Pod 삭제 → ReplicaSet이 새 Pod 생성
- ReplicaSet 삭제 → Deployment가 새 ReplicaSet 생성
- Deployment 삭제 → 하위 ReplicaSet과 Pod 삭제

**핵심:** Kubernetes는 선언한 원하는 상태를 유지하기 위해 삭제된 하위 리소스를 자동으로 다시 생성.

---
## 문제 중. 동료가 만든 정산 파일 검토하기

### 1. 기존 설정 적용 및 오류 확인

```bash
kubectl apply -f payout.yaml
kubectl get deployment
kubectl get rs
kubectl get pods
```

### 2. 잘못된 설정 및 수정 이유

- `replicas: 3` → `1`: 정산 작업이 중복 실행되지 않도록 Pod를 1개만 실행
- `selector.matchLabels.app: market` → `payout`: Deployment가 정산 앱 Pod를 관리하도록 변경
- `template.metadata.labels.app: market` → `payout`: 생성되는 Pod의 라벨을 selector와 일치시킴
- `image: nginx:1.25` → 실제 정산 애플리케이션 이미지: Nginx가 아닌 정산 프로그램을 실행해야 하므로 변경

### 3. 수정한 파일 재적용

기존 Deployment의 `selector`는 변경할 수 없으므로 삭제 후 재생성

```bash
kubectl delete deployment payout
kubectl apply -f payout.yaml
```

### 4. 실행 결과 확인

```bash
kubectl get deployment
kubectl get rs
kubectl get pods
```

**확인 결과**
- payout Deployment: `1/1`
- ReplicaSet: `1/1`
- Pod: 1개 Running
- 기존 `nginx-deployment`는 별개로 유지

### 핵심 정리

- `replicas`: 실행할 Pod 개수
- `selector`: 관리할 Pod를 선택하는 기준
- `template.metadata.labels`: 생성할 Pod에 부여하는 라벨
- Deployment 생성 후 `selector` 변경 불가(immutable)
- `selector` 변경 시 기존 Deployment 삭제 후 재생성