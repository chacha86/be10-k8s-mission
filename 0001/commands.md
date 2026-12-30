# 1강 : Docker Desktop에 Kubernetes 설치

1. Docker Desktop > Kubernetes 에서 클러스터 생성
2. Cluster type을 `kubeadm`으로 선택하고 적용
3. 화면에서 `Cluster: Active` 확인
4. 터미널에서 확인

```bash
kubectl config current-context
kubectl get nodes
kubectl get pods -n kube-system
```

- 노드 `docker-desktop`이 `Ready`이고, `kube-system`의 Pod가 모두 `Running`이면 설치된 것이다.
