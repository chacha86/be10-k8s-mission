font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at

</body>
</html>
100   615  100   615    0     0  41601      0 --:--:-- --:--:-- --:--:-- 47307      
PS C:\Users\hmk35\k8s-exam> kubectl logs multi-container-pod -c log-sidecar
127.0.0.1 - - [30/Dec/2026:02:19:54 +0000] "GET / HTTP/1.1" 200 615 "-" "curl/7.88.1
" "-"
PS C:\Users\hmk35\k8s-exam> kubectl delete -f multi-container-pod.yaml
pod "multi-container-pod" deleted from default namespace
PS C:\Users\hmk35\k8s-exam> kubectl apply -f nginx-deployment.yaml
deployment.apps/nginx-deployment created
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-66465c6c5d-cgk8d   1/1     Running   0          14s
nginx-deployment-66465c6c5d-khswm   1/1     Running   0          14s
PS C:\Users\hmk35\k8s-exam> kubectl delete pod^C
PS C:\Users\hmk35\k8s-exam> kubectl delete pod nginx-deployment-66465c6c5d-k9lvw    
pod "nginx-deployment-66465c6c5d-k9lvw" deleted from default namespace
PS C:\Users\hmk35\k8s-exam> kubectl get pods
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-66465c6c5d-2wdkk   1/1     Running   0          16s
nginx-deployment-66465c6c5d-cgk8d   1/1     Running   0          64s
nginx-deployment-66465c6c5d-khswm   1/1     Running   0          64s
PS C:\Users\hmk35\k8s-exam> kubectl get deployments
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   3/3     3            3           4m28s
PS C:\Users\hmk35\k8s-exam> kubectl get deploy
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   3/3     3            3           4m43s
PS C:\Users\hmk35\k8s-exam> kubectl get replicasets
NAME                          DESIRED   CURRENT   READY   AGE
nginx-deployment-66465c6c5d   3         3         3       4m49s
PS C:\Users\hmk35\k8s-exam> kubectl apply -f market.yaml
deployment.apps/market created
PS C:\Users\hmk35\k8s-exam> ^C
PS C:\Users\hmk35\k8s-exam> kubectl get pod    
NAME                                READY   STATUS    RESTARTS   AGE
market-bfd48c646-bpqxs              1/1     Running   0          2m5s
market-bfd48c646-g42hq              1/1     Running   0          2m5s
nginx-deployment-66465c6c5d-2wdkk   1/1     Running   0          13m
nginx-deployment-66465c6c5d-cgk8d   1/1     Running   0          14m
nginx-deployment-66465c6c5d-khswm   1/1     Running   0          14m
PS C:\Users\hmk35\k8s-exam> 