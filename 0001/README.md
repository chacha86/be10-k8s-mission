# 0001 — Docker Desktop Kubernetes 설치 확인

확인 일시: 2026-12-30 09:50 KST

Docker Desktop에서 Kubernetes 클러스터를 활성화한 뒤 `kubectl`로 동작 상태를 확인했다.

## 확인 결과

| 항목 | 결과 |
| --- | --- |
| 현재 컨텍스트 | `docker-desktop` |
| Kubernetes 버전 | `v1.36.1` |
| 노드 | `docker-desktop` 1개, `Ready` |
| API 서버 준비 상태 | `ok` |
| CoreDNS Deployment | `2/2` Available, rollout 완료 |
| 시스템 Pod | `kube-system`의 Pod 9개 모두 `Running` |

## 확인 명령

```powershell
kubectl config current-context
kubectl cluster-info
kubectl get nodes -o wide
kubectl get --raw=/readyz
kubectl get deployments -A
kubectl get pods -A
kubectl rollout status deployment/coredns -n kube-system --timeout=30s
```

주요 출력(필요한 열만 발췌):

```text
> kubectl config current-context
docker-desktop

> kubectl get nodes -o wide
NAME             STATUS   ROLES           VERSION
docker-desktop   Ready    control-plane   v1.36.1

> kubectl get --raw=/readyz
ok

> kubectl get deployments -A
NAMESPACE     NAME      READY   UP-TO-DATE   AVAILABLE
kube-system   coredns   2/2     2            2

> kubectl rollout status deployment/coredns -n kube-system --timeout=30s
deployment "coredns" successfully rolled out
```

`default` 네임스페이스에 아직 애플리케이션을 배포하지 않았으므로 해당 네임스페이스에 Pod가 없는 것은 정상이다.
