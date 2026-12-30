# 3강 : 첫 번째 Pod 생성하기

## 작업 1: 명령형 방식으로 Pod 생성
```bash
kubectl run nginx-pod --image=nginx:latest
kubectl wait --for=condition=Ready pod/nginx-pod --timeout=180s   # 준비될 때까지 대기
kubectl get pods
kubectl describe pod nginx-pod
```

## 작업 2: Pod 내부 접속 및 삭제
```bash
kubectl exec -it nginx-pod -- bash     # 접속 후 cat /etc/nginx/nginx.conf, exit
kubectl exec nginx-pod -- cat /etc/nginx/nginx.conf   # 접속하지 않고 한 번에 확인
kubectl logs nginx-pod --tail=50
kubectl delete pod nginx-pod
kubectl get pods
```

- 직접 만든 Pod는 삭제하면 다시 생기지 않는다.
