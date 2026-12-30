# 6강 문제 풀이

## 문제 하 : 장터 앱을 띄우고 지워 보기 (`market.yaml`)
- `replicas: 3` : 하나가 없어져도 두 개가 남아야 하므로 가장 적은 수는 3이다.

| 지운 것 | 예상 | 실제 |
|---|---|---|
| Pod 하나 | ReplicaSet이 새 Pod를 만들어 다시 3개 | 같음. 이름이 다른 Pod가 새로 생겨 3개 유지 |
| ReplicaSet | Deployment가 ReplicaSet을 다시 만들고 Pod 3개도 새로 생김 | 같음. ReplicaSet의 AGE가 새로 시작하고 Pod 3개가 모두 바뀜 |
| Deployment | 되살릴 주체가 없어 모두 사라짐 | 같음. Deployment, ReplicaSet, Pod가 모두 없음 |

위에서 관리하는 것이 남아 있으면 아래 것은 지워도 다시 생긴다.

## 문제 중 : 정산 파일 검토하기 (`payout-before.yaml` → `payout.yaml`)

| 고친 곳 | 전 | 후 | 까닭 |
|---|---|---|---|
| `replicas` | 3 | 1 | Pod마다 시계가 있어 3개면 정산도 세 번 돈다 |
| `selector.matchLabels.app` | market | payout | 정산 Deployment가 관리할 Pod는 정산 Pod다 |
| `template.metadata.labels.app` | market | payout | selector와 같아야 하고, `app: market`이면 장터 Pod로 섞여 장터 Service의 트래픽까지 받게 된다 |

- 고치기 전에는 `kubectl get pods -l app=market`에 장터 3개와 정산 3개가 함께 나왔다.
- 고친 파일을 바로 적용하면 `spec.selector ... field is immutable` 오류가 난다. selector는 만든 뒤 바꿀 수 없어서 Deployment를 지우고 다시 만들었다.
