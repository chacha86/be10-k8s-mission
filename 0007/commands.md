# 7강 : 스케일링

```bash
# 명령어로 스케일링 (replicas: 3 인 6강 파일로 시작)
kubectl apply -f 0006/nginx-deployment.yaml
kubectl scale deployment nginx-deployment --replicas=5
kubectl get pods -l app=nginx -w
kubectl scale deployment nginx-deployment --replicas=3

# YAML 수정으로 스케일링 (이 폴더의 파일은 replicas: 2)
kubectl apply -f 0007/nginx-deployment.yaml

# 자동 복구 테스트
kubectl delete pod <pod-name>
kubectl get pods -l app=nginx
```

- `kubectl scale`은 빠르지만 파일에는 기록이 남지 않는다. 운영에서는 YAML을 고쳐 `apply`한다.
