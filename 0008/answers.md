# 8강 풀이

## 고장 내 보기 : 없는 버전 올리기
- 예상: 새 Pod는 못 뜨고, 돌고 있던 Pod 3개는 그대로 남는다.
- 실제: 새 Pod 하나가 `ErrImagePull` 상태로 멈췄고 옛 Pod 3개는 계속 `Running`이었다.
- Events의 까닭: `docker.io/library/nginx:9.99: not found`
- `maxUnavailable: 0`이라 새 Pod가 준비되기 전에는 옛 Pod를 끄지 않는다. `kubectl rollout undo`로 되돌렸다.

## 롤백할 때 주의할 점
- `undo`로 1.25로 돌아간 뒤에는 리비전 1이 3으로 바뀐다. 이때 `--to-revision=2`를 실행하면 1.26이 된다.

## 문제 상 : 배포하는 동안에도 정산은 하나만
`payout-before.yaml`(기본값) → `payout.yaml`(`Recreate`)

```bash
kubectl get pods -l app=payout -w                          # 터미널 1
kubectl set image deployment/payout payout=nginx:1.26      # 터미널 2
```

1. **가장 많을 때 2개.** 기본값은 `maxSurge: 25%`(올림해서 1), `maxUnavailable: 25%`(내림해서 0)이다. 그래서 새 Pod가 `Running`이 된 뒤에야 옛 Pod가 꺼진다.
2. **`strategy.type: Recreate`로 고쳤다.** 옛 Pod가 끝난 뒤에 새 Pod가 만들어지는 것을 확인했다.
3. **배포하는 동안 앱이 잠깐 멈춘다.** 정산은 새벽 1시에만 돌고 손님이 접속하는 앱이 아니므로 그 시간을 피해 배포하면 괜찮다. 새 버전이 뜨지 못하면 고칠 때까지 정산 앱이 없는 상태가 된다는 점은 조심해야 한다.
4. **아니다.** `Recreate`는 배포할 때만 겹치지 않게 해 준다. 다음 경우에는 여전히 두 번 정산될 수 있다.
   - 돈을 보낸 뒤 완료 기록을 남기기 전에 Pod가 죽고, 다시 뜬 Pod가 또 계산할 때
   - Pod를 직접 지우거나 노드가 끊겨서, 옛 Pod가 끝나기 전에 새 Pod가 뜰 때
   - 누군가 `replicas`를 늘릴 때

   그래서 앱에서도 막아야 한다. 예: 정산 날짜와 판매자를 묶어 DB에 유니크 제약을 걸어 같은 정산이 두 번 저장되지 않게 한다.
