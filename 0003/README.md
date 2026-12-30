pod/coredns-589f44dc88-px5cf                 1/1     Running   1 (52m ago)   16h  
pod/etcd-docker-desktop                      1/1     Running   2 (52m ago)   16h  
pod/kube-apiserver-docker-desktop            1/1     Running   3 (14m ago)   16h  
pod/kube-controller-manager-docker-desktop   1/1     Running   4 (51m ago)   16h  
pod/kube-proxy-j742p                         1/1     Running   1 (52m ago)   16h  
pod/kube-scheduler-docker-desktop            1/1     Running   7 (16m ago)   16h  
pod/storage-provisioner                      1/1     Running   5 (16m ago)   16h  
pod/vpnkit-controller                        1/1     Running   1 (52m ago)   16h

NAME               TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)
16h
NAME                        DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   N
ODE SELECTOR            AGE
ubernetes.io/os=linux   16h

NAME                      READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/coredns   2/2     2            2           16h

NAME                                 DESIRED   CURRENT   READY   AGE
replicaset.apps/coredns-589f44dc88   2         2         2       16h
PS C:\Users\hmk35>
PS C:\Users\hmk35> d
d : 'd' 용어가 cmdlet, 함수, 스크립트 파일 또는 실행할 수 있는 프로그램 이름으로  
인식되지 않습니다. 이름이 정확한지 확인하고 경로가 포함된 경우 경로가 올바른지 검
증한 다음 다시 시도하십시오.
위치 줄:1 문자:1
+ d
+ ~
    + CategoryInfo          : ObjectNotFound: (d:String) [], CommandNotFoundExce  
      ption
      PS C:\Users\hmk35>kubectl describe pod nginx-pod
      Name:             nginx-pod
      Namespace:        default
      Priority:         0
      Service Account:  default
      Node:             docker-desktop/192.168.65.3    
      Start Time:       Wed, 30 Dec 2026 10:11:22 +0900
      Labels:           run=nginx-pod
      Annotations:      <none>
      Status:           Running
      IP:               10.1.0.10
      IPs:
      IP:  10.1.0.10
      Containers:
      nginx-pod:
      Container ID:   docker://4e197cfea4518da21d6072462ce0ff95d85facbea188912ba16a1
      e94a774fd82
      Image:          nginx:latest
      Image ID:       docker-pullable://nginx@sha256:d7651a0bea498cc758e97b83fd83bfd
      43971169f4a5ef8009ccda1cec48813e7
      Port:           <none>
      Host Port:      <none>
      State:          Running
      Started:      Wed, 30 Dec 2026 10:12:10 +0900
      Ready:          True
      Restart Count:  0
      Environment:    <none>
      Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-9xdcb (ro
      )
      Conditions:
      Type                        Status
      PodReadyToStartContainers   True
      Initialized                 True
      Ready                       True
      ContainersReady             True
      PodScheduled                True
      Volumes:
      kube-api-access-9xdcb:
      Type:                    Projected (a volume that contains injected data from
      multiple sources)
      TokenExpirationSeconds:  3607
      ConfigMapName:           kube-root-ca.crt
      Optional:                false
      Normal  Scheduled  3m6s   default-scheduler  Successfully assigned default/nginx-p
      od to docker-desktop
      Normal  Pulling    3m3s   kubelet            spec.containers{nginx-pod}: Pulling i
      mage "nginx:latest"
      Normal  Pulled     2m23s  kubelet            spec.containers{nginx-pod}: Successfu
      lly pulled image "nginx:latest" in 39.815s (39.815s including waiting). Image size:
      241018236 bytes.
      Normal  Created    2m18s  kubelet            spec.containers{nginx-pod}: Container
      created
      Normal  Started    2m18s  kubelet            spec.containers{nginx-pod}: Container
      started
      PS C:\Users\hmk35>kubectl exec -it nginx-pod -- bash
      root@nginx-pod:/#cat /etc/nginx.conf
      cat: /etc/nginx.conf: No such file or directory
      root@nginx-pod:/# cat /etc/nginx.conf
      cat: /etc/nginx.conf: No such file or directory
      root@nginx-pod:/# cat /etc/nginx/nginx.conf

user  nginx;
worker_processes  auto;

error_log  /var/log/nginx/error.log notice;
pid        /run/nginx.pid;


events {
worker_connections  1024;
}


    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '       
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;

    #gzip  on;

    include /etc/nginx/conf.d/*.conf;
}
root@nginx-pod:/# exit
exit
PS C:\Users\hmk35> kubectl logs nginx-pod
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform c
onfiguration
/docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.s
h
10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/def
ault.conf
10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/d
efault.conf
/docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh       
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh   
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh   
/docker-entrypoint.sh: Configuration complete; ready for start up
2026/12/30 01:12:11 [notice] 1#1: using the "epoll" event method
2026/12/30 01:12:11 [notice] 1#1: nginx/1.31.11
2026/12/30 01:12:11 [notice] 1#1: built by gcc 14.2.0 (Debian 14.2.0-19)
2026/12/30 01:12:11 [notice] 1#1: OS: Linux 6.18.58.1-microsoft-standard-WSL2       
2026/12/30 01:12:11 [notice] 1#1: getrlimit(RLIMIT_NOFILE): 1048576:1048576
2026/12/30 01:12:11 [notice] 1#1: start worker processes
2026/12/30 01:12:11 [notice] 1#1: start worker process 29
2026/12/30 01:12:11 [notice] 1#1: start worker process 30
2026/12/30 01:12:11 [notice] 1#1: start worker process 31
2026/12/30 01:12:11 [notice] 1#1: start worker process 32
PS C:\Users\hmk35> kubectl logs nginx-pod -f
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform c
onfiguration
/docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.s
h
10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/def
ault.conf
10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/d
efault.conf
/docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh       
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh   
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh   
/docker-entrypoint.sh: Configuration complete; ready for start up
2026/12/30 01:12:11 [notice] 1#1: using the "epoll" event method
2026/12/30 01:12:11 [notice] 1#1: nginx/1.31.11
2026/12/30 01:12:11 [notice] 1#1: built by gcc 14.2.0 (Debian 14.2.0-19)
2026/12/30 01:12:11 [notice] 1#1: OS: Linux 6.18.58.1-microsoft-standard-WSL2       
2026/12/30 01:12:11 [notice] 1#1: getrlimit(RLIMIT_NOFILE): 1048576:1048576
2026/12/30 01:12:11 [notice] 1#1: start worker processes
2026/12/30 01:12:11 [notice] 1#1: start worker process 29
2026/12/30 01:12:11 [notice] 1#1: start worker process 30
2026/12/30 01:12:11 [notice] 1#1: start worker process 31
h
10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/def
ault.conf
10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/d
efault.conf
/docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh       
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh   
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh   
/docker-entrypoint.sh: Configuration complete; ready for start up
2026/12/30 01:12:11 [notice] 1#1: using the "epoll" event method
2026/12/30 01:12:11 [notice] 1#1: nginx/1.31.11
2026/12/30 01:12:11 [notice] 1#1: built by gcc 14.2.0 (Debian 14.2.0-19)
2026/12/30 01:12:11 [notice] 1#1: OS: Linux 6.18.58.1-microsoft-standard-WSL2       
2026/12/30 01:12:11 [notice] 1#1: getrlimit(RLIMIT_NOFILE): 1048576:1048576
2026/12/30 01:12:11 [notice] 1#1: start worker processes
2026/12/30 01:12:11 [notice] 1#1: start worker process 29
2026/12/30 01:12:11 [notice] 1#1: start worker process 30
2026/12/30 01:12:11 [notice] 1#1: start worker process 31
2026/12/30 01:12:11 [notice] 1#1: start worker process 32
PS C:\Users\hmk35> kubectl delete pod nginx-pod
pod "nginx-pod" deleted from default namespace
PS C:\Users\hmk35>




