# 0002 — Kubernetes 클러스터 상태 확인

제공한 PowerShell 실행 결과를 바탕으로 Docker Desktop Kubernetes 클러스터의 노드, 네임스페이스, 시스템 워크로드를 확인했다.

## 실행 명령

```powershell
kubectl get nodes
kubectl describe node docker-desktop
kubectl cluster-info
kubectl config current-context
kubectl get namespaces
kubectl get all -n kube-system
```

## 확인 결과

| 항목 | 결과 |
| --- | --- |
| 현재 컨텍스트 | `docker-desktop` |
| 컨트롤 플레인 | `https://kubernetes.docker.internal:6443`에서 실행 중 |
| 노드 | `docker-desktop` 1개, `Ready`, Kubernetes `v1.36.1` |
| 노드 상태 | `Ready=True`, `MemoryPressure=False`, `DiskPressure=False`, `PIDPressure=False` |
| 노드 할당 가능 자원 | CPU 8개, 메모리 `7923940Ki`, Pod 110개 |
| 네임스페이스 | `default`, `kube-node-lease`, `kube-public`, `kube-system` 모두 `Active` |
| 시스템 Pod | `kube-system`의 Pod 9개 모두 `Running` |
| CoreDNS | Deployment `2/2` Available, ReplicaSet `2/2` Ready |
| kube-proxy | DaemonSet `1/1` Ready |
| DNS Service | `kube-dns` ClusterIP `10.96.0.10` |

## 주요 출력

아래는 제공한 실행 결과에서 상태 확인에 필요한 부분을 발췌한 것이다.

```text
> kubectl get nodes
NAME             STATUS   ROLES           AGE   VERSION
docker-desktop   Ready    control-plane   16h   v1.36.1

> kubectl describe node docker-desktop
Name:            docker-desktop
Roles:           control-plane
Unschedulable:   false
Conditions:
  MemoryPressure   False
  DiskPressure     False
  PIDPressure      False
  Ready            True
Allocatable:
  cpu:     8
  memory:  7923940Ki
  pods:    110
Non-terminated Pods: (9 in total)

> kubectl cluster-info
Kubernetes control plane is running at https://kubernetes.docker.internal:6443
CoreDNS is running at https://kubernetes.docker.internal:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

> kubectl config current-context
docker-desktop

> kubectl get namespaces
NAME              STATUS
default           Active
kube-node-lease   Active
kube-public       Active
kube-system       Active

> kubectl get all -n kube-system
pod/coredns-589f44dc88-8ncb8                 1/1   Running
pod/coredns-589f44dc88-vz56q                 1/1   Running
pod/etcd-docker-desktop                      1/1   Running
pod/kube-apiserver-docker-desktop            1/1   Running
pod/kube-controller-manager-docker-desktop   1/1   Running
pod/kube-proxy-p7d5p                         1/1   Running
pod/kube-scheduler-docker-desktop            1/1   Running
pod/storage-provisioner                      1/1   Running
pod/vpnkit-controller                        1/1   Running
service/kube-dns                             ClusterIP   10.96.0.10
daemonset.apps/kube-proxy                    1/1 Ready
deployment.apps/coredns                      2/2 Available
replicaset.apps/coredns-589f44dc88          2/2 Ready
```

노드가 스케줄 가능한 `Ready` 상태이고 시스템 워크로드가 정상 실행 중임을 확인했다.
