# 2강 : kubectl 기본 명령어

## 작업 1: 클러스터 상태 확인
```bash
kubectl get nodes                      # 노드 목록
kubectl describe node docker-desktop   # 노드 상세 정보
kubectl cluster-info                   # API 서버, CoreDNS 주소
kubectl config current-context         # 지금 연결된 클러스터
```

## 작업 2: 네임스페이스 확인
```bash
kubectl get namespaces                 # 줄여서 kubectl get ns
kubectl get all -n kube-system         # 시스템 컴포넌트 확인
```
