Windows PowerShell


PS C:\Users\hmk35> cd C:\Users\hmk35\k8s-exam
PS C:\Users\hmk35\k8s-exam> kubectl apply -f nginx-deployment.yaml
PS C:\Users\hmk35\k8s-exam> kubectl get pods -l app=nginx
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-66465c6c5d-8rcrh   1/1     Running   0          2m2s
nginx-deployment-66465c6c5d-b4bp9   1/1     Running   0          2m2s
nginx-deployment-66465c6c5d-hhcnv   1/1     Running   0          2m2s
PS C:\Users\hmk35\k8s-exam> kubectl apply -f nginx-service-clusterip.yaml
service/nginx-service created
PS C:\Users\hmk35\k8s-exam> kubectl get services
NAME            TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)   AGE
kubernetes      ClusterIP   10.96.0.1        <none>        443/TCP   6m33s
nginx-service   ClusterIP   10.100.153.208   <none>        80/TCP    17s
PS C:\Users\hmk35\k8s-exam> kubectl describe service nginx-service
Name:                     nginx-service
Namespace:                default
Labels:                   <none>
Annotations:              <none>
Selector:                 app=nginx
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.100.153.208
IPs:                      10.100.153.208
Port:                     <unset>  80/TCP
TargetPort:               80/TCP
Endpoints:                10.1.0.41:80,10.1.0.42:80,10.1.0.43:80
Session Affinity:         None
Internal Traffic Policy:  Cluster
Events:                   <none>
PS C:\Users\hmk35\k8s-exam> ^C
PS C:\Users\hmk35\k8s-exam> kubectl describe pod nginx-deployment-66465c6c5d-hhcnv
Name:             nginx-deployment-66465c6c5d-hhcnv
Namespace:        default
Priority:         0
Service Account:  default
Node:             docker-desktop/192.168.65.3
Start Time:       Wed, 30 Dec 2026 16:14:09 +0900
Labels:           app=nginx
pod-template-hash=66465c6c5d
Annotations:      <none>
Status:           Running
IP:               10.1.0.41
IPs:
IP:           10.1.0.41
Controlled By:  ReplicaSet/nginx-deployment-66465c6c5d
Containers:
nginx:
Container ID:   docker://244d590c3aea7d8385895d8b38468caf2ddd1dc2e9cced56af6941
7091f88b37
Image:          nginx:1.25
Image ID:       docker-pullable://nginx@sha256:a484819eb60211f5299034ac80f6a681
b06f89e65866ce91f356ed7c72af059c
Port:           80/TCP
Host Port:      0/TCP
State:          Running
Started:      Wed, 30 Dec 2026 16:14:19 +0900
Ready:          True
Restart Count:  0
Limits:
cpu:     200m
memory:  128Mi
Requests:
cpu:        100m
memory:     64Mi
Environment:  <none>
Mounts:
/var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-pzttn (ro)
Conditions:
Type                        Status
PodReadyToStartContainers   True
Initialized                 True
Ready                       True
ContainersReady             True
PodScheduled                True
Volumes:
kube-api-access-pzttn:
Type:                    Projected (a volume that contains injected data from m
ultiple sources)
TokenExpirationSeconds:  3607
ConfigMapName:           kube-root-ca.crt
Optional:                false
DownwardAPI:             true
QoS Class:                   Burstable
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 3
00s
node.kubernetes.io/unreachable:NoExecute op=Exists for
300s
Type    Reason     Age    From               Message
Normal  Created    4m37s  kubelet            spec.containers{nginx}: Container cr
eated
Normal  Started    4m34s  kubelet            spec.containers{nginx}: Container st
arted
PS C:\Users\hmk35\k8s-exam> kubectl run curl-test --image=curlimages/curl -it --rm
--restart=Never -- curl nginx-service
failed to try resolving symlinks in path "/var/log/pods/default_curl-test_9297c2f2-
b213-403a-899a-85abbb4a6d1f/curl-test/0.log": lstat /var/log/pods/default_curl-test
_9297c2f2-b213-403a-899a-85abbb4a6d1f/curl-test/0.log: no such file or directorypod
"curl-test" deleted from default namespace
pod default/curl-test terminated (ContainerCannotRun)
unable to find user curl_user: no matching entries in passwd file
PS C:\Users\hmk35\k8s-exam> ^C
PS C:\Users\hmk35\k8s-exam> kubectl run curl-test --image=curlimages/curl:8.12.1 --
restart=Never -it --rm -- -fsS --max-time 10 http://nginx-service
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and        
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
All commands and output from this session will be recorded in container logs, inclu
ding credentials and sensitive information passed through the command prompt.      
If you don't see a command prompt, try pressing enter.
warning: couldn't attach to pod/curl-test, falling back to streaming logs: Internal
 error occurred: unable to upgrade connection: container curl-test not found in pod
 curl-test_default
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and        
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
pod "curl-test" deleted from default namespace
PS C:\Users\hmk35\k8s-exam> 