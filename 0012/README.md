service "nginx-lb" deleted from default namespace
x-lb
Error from server (NotFound): services "nginx-service" not found
Error from server (NotFound): services "nginx-lb" not found
PS C:\Users\hmk35\k8s-exam> kubectl delete deployment nginx-deployment
deployment.apps "nginx-deployment" deleted from default namespace
PS C:\Users\hmk35\k8s-exam> kubectl apply -f app-configmap.yaml
configmap/app-config created
PS C:\Users\hmk35\k8s-exam> kubectl apply -f pod-with-configmap.yaml
pod/app-pod created
PS C:\Users\hmk35\k8s-exam> kubectl exec -it app-pod --bash
error: unknown flag: --bash
See 'kubectl exec --help' for usage.
PS C:\Users\hmk35\k8s-exam> kubectl exec -it app-pod -- bash
root@app-pod:/# echo $APP_ENV
root@app-pod:/# echo $DATABASE_HOST
db-service
root@app-pod:/# ^C
bash: $'\003': command not found
root@app-pod:/# :q
bash: :q: command not found
root@app-pod:/# exit
exit
command terminated with exit code 127
PS C:\Users\hmk35\k8s-exam> kubectl exec app-pod -- env | grep APP
으로 인식되지 않습니다. 이름이 정확한지 확인하고 경로가 포함된 경우 경로가 올바른  
위치 줄:1 문자:31
+                               ~~~~
    + CategoryInfo          : ObjectNotFound: (grep:String) [], CommandNotFoundEx  
      ception
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\Users\hmk35\k8s-exam> kubectl exec app-pod -- printenv APP_E
command terminated with exit code 1
PS C:\Users\hmk35\k8s-exam> kubectl exec app-pod -- printenv APP_E
command terminated with exit code 1
PS C:\Users\hmk35\k8s-exam> kubectl exec -it app-pod -- bash
root@app-pod:/#kubectl exec app-pod -- printenv APP_ENV
bash: kubectl: command not found
root@app-pod:/#exit
exit
command terminated with exit code 127
PS C:\Users\hmk35\k8s-exam> 