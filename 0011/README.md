Copyright (C) Microsoft Corporation. All rights reserved.
새로운 크로스 플랫폼 PowerShell 사용 https://aka.ms/pscore6
PS C:\Users\hmk35> kubectl delete -f nginx-service-nodeport.yaml
error: the path "nginx-service-nodeport.yaml" does not exist
PS C:\Users\hmk35>
PS C:\Users\hmk35>
PS C:\Users\hmk35>
PS C:\Users\hmk35>
PS C:\Users\hmk35> kubectl apply -f nginx-service-lb.yaml
error: the path "nginx-service-lb.yaml" does not exist
PS C:\Users\hmk35> kubectl apply -f nginx-service-lb.yaml
cd : 'C:\Users\hmk35\s8k-test' 경로는 존재하지 않으므로 찾을 수 없습니다.
위치 줄:1 문자:1
+ ~~~~~~~~~~~
   et-Location], ItemNotFoundException
   ionCommand
PS C:\Users\hmk35> cd k8s-exam
error: no objects passed to apply
PS C:\Users\hmk35\k8s-exam> ^C
PS C:\Users\hmk35\k8s-exam> kubectl delete -f nginx-service-nodeport.yaml
PS C:\Users\hmk35\k8s-exam> kubectl delete service nginx-service
service "nginx-service" deleted from default namespace
error: no objects passed to apply
PS C:\Users\hmk35\k8s-exam> kubectl apply -f nginx-service-lb.yaml
service/nginx-lb created
PS C:\Users\hmk35\k8s-exam> kubectl get service nginx-lb
NAME       TYPE           CLUSTER-IP    EXTERNAL-IP   PORT(S)        AGE
nginx-lb   LoadBalancer   10.96.26.20   <pending>     80:32192/TCP   27s
PS C:\Users\hmk35\k8s-exam> ^C
PS C:\Users\hmk35\k8s-exam> kubectl get service nginx-lb
NAME       TYPE           CLUSTER-IP    EXTERNAL-IP   PORT(S)        AGE
nginx-lb   LoadBalancer   10.96.26.20   <pending>     80:32192/TCP   3m11s
PS C:\Users\hmk35\k8s-exam> kubectl describe service nginx-lb
Name:                     nginx-lb
Namespace:                default
Labels:                   <none>
Annotations:              <none>
Selector:                 app=nginx
Type:                     LoadBalancer
IP Family Policy:         SingleStack
IP:                       10.96.26.20
Port:                     <unset>  80/TCP
TargetPort:               80/TCP
NodePort:                 <unset>  32192/TCP
Endpoints:                10.1.0.61:80,10.1.0.56:80,10.1.0.54:80
Session Affinity:         None
External Traffic Policy:  Cluster
Internal Traffic Policy:  Cluster
Events:                   <none>
PS C:\Users\hmk35\k8s-exam> kubectl apply -f nginx-service-lb.yaml
service/nginx-lb configured
PS C:\Users\hmk35\k8s-exam> kubectl get service nginx-lb
NAME       TYPE           CLUSTER-IP    EXTERNAL-IP   PORT(S)          AGE
nginx-lb   LoadBalancer   10.96.26.20   localhost     8080:32192/TCP   5m55s       
PS C:\Users\hmk35\k8s-exam>