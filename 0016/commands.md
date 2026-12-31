# 16강 : 리소스 정리 및 유용한 명령어

15강의 `demo-app`을 다시 띄워 놓고 실행했다.

## 컨텍스트와 네임스페이스
```bash
kubectl config get-contexts
kubectl config set-context --current --namespace=demo-app   # -n 생략 가능
kubectl config set-context --current --namespace=default    # 되돌리기
kubectl get pods -A                                         # 모든 네임스페이스
```

## 디버깅
일부러 바로 종료되는 Pod(`crash-test`)를 만들어 확인했다.
```bash
kubectl run crash-test -n demo-app --image=busybox:1.36 -- sh -c "echo bye; exit 1"
kubectl logs crash-test -n demo-app --previous         # 재시작되기 전 로그
kubectl logs crash-test -n demo-app --all-containers
kubectl describe pod crash-test -n demo-app            # 맨 아래 Events 확인
kubectl get events -n demo-app --sort-by='.lastTimestamp'
kubectl top nodes                                      # Metrics Server 필요
```
- `kubectl top nodes`는 Metrics Server를 설치하지 않아 `Metrics API not available`이 나왔다.

## 백업과 정리
```bash
kubectl get deployment frontend -n demo-app -o yaml > backup.yaml
kubectl delete all -l app=frontend -n demo-app   # 라벨로 골라 삭제
kubectl delete all --all -n demo-app             # ConfigMap, Secret, PVC는 남는다
kubectl delete namespace demo-app                # 안의 리소스까지 모두 삭제
```

- `kubectl delete all -l app=frontend`를 실행했더니 Pod와 ReplicaSet만 지워지고 곧 다시 생겼다. `app: frontend` 라벨이 Pod 템플릿에만 있고 Deployment와 Service 자체에는 없기 때문이다. 라벨로 한 번에 지우려면 Deployment와 Service의 `metadata.labels`에도 같은 라벨을 붙여야 한다. (6강의 `nginx-deployment.yaml`에는 붙어 있다.)
