# 9강 풀이

## 고장 내 보기 : 라벨 한 글자 틀리기 (`nginx-service-clusterip-broken.yaml`)

| 확인한 것 | 예상 | 실제 |
|---|---|---|
| `kubectl get pods` | 정상 | Pod 3개 모두 `Running` |
| `kubectl get svc` | 정상 | Service와 CLUSTER-IP가 평소처럼 보임 |
| `kubectl describe svc nginx-service` | 여기서 이상이 보임 | `Endpoints`가 비어 있음 |

- 클러스터 안에서 접속하면 `Could not connect to server`로 실패했다.
- selector와 라벨이 같은 Pod가 없어서 트래픽을 보낼 곳이 없는 상태다. 오류가 나지 않으므로 Service가 안 될 때는 `Endpoints`를 먼저 확인한다.
- `app: nginx`로 되돌리니 Endpoints에 Pod 3개의 IP가 다시 나왔다.
