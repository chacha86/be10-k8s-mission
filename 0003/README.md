# 0003 첫 번째 Pod 생성하기

## 1. nginx Pod 생성 및 상태 확인

```bash
kubectl run nginx-pod --image=nginx:latest
kubectl get pods
kubectl get pods -w
```

`nginx-pod`의 READY가 `1/1`이고 STATUS가 `Running`이면 화면을 캡처한다.
`Ctrl+C`를 누르면 상태 조회만 종료되고 Pod는 계속 실행된다.

```bash
# Pod가 배치된 노드와 컨테이너 상태, 이벤트 확인
kubectl describe pod nginx-pod
```

## 2. 컨테이너에 접속해 nginx 설정 확인

로컬 터미널에서 컨테이너의 셸을 연다.

```bash
kubectl exec -it nginx-pod -- bash
```

컨테이너 안에서 설정 파일을 확인한 뒤 로컬 터미널로 돌아온다.

```bash
cat /etc/nginx/nginx.conf
exit
```

## 3. 로그 확인 및 실습용 Pod 삭제

로컬 터미널에서 로그를 확인하고 필요한 화면을 캡처한 뒤, 이번 실습에서 만든 Pod를 삭제한다.

```bash
kubectl logs nginx-pod
kubectl delete pod nginx-pod
kubectl get pods
```
