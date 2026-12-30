--     
------                       -------
MemoryPressure   False   Wed, 30 Dec 2026 09:32:31 +0900   Tue, 29 Dec 2026 18:03:
34 +0900   KubeletHasSufficientMemory   kubelet has sufficient memory available     
DiskPressure     False   Wed, 30 Dec 2026 09:32:31 +0900   Tue, 29 Dec 2026 18:03:
34 +0900   KubeletHasNoDiskPressure     kubelet has no disk pressure
PIDPressure      False   Wed, 30 Dec 2026 09:32:31 +0900   Tue, 29 Dec 2026 18:03:
34 +0900   KubeletHasSufficientPID      kubelet has sufficient PID available        
Ready            True    Wed, 30 Dec 2026 09:32:31 +0900   Tue, 29 Dec 2026 18:03:
45 +0900   KubeletReady                 kubelet is posting ready status
Addresses:
InternalIP:  192.168.65.3
Hostname:    docker-desktop
Capacity:
cpu:                4
ephemeral-storage:  1055762868Ki
hugepages-1Gi:      0
hugepages-2Mi:      0
memory:             3967540Ki
pods:               110
Allocatable:
cpu:                4
ephemeral-storage:  972991057538
hugepages-1Gi:      0
hugepages-2Mi:      0
memory:             3865140Ki
pods:               110
System Info:
Machine ID:                 36c254d5c12a467a9586e6f02ce68861
System UUID:                36c254d5c12a467a9586e6f02ce68861
Boot ID:                    4551cfc6-860c-4f20-9062-039369bd63e2
Kernel Version:             6.18.58.1-microsoft-standard-WSL2
OS Image:                   Docker Desktop
Operating System:           linux
Architecture:               amd64
Container Runtime Version:  docker://29.10.2
Kubelet Version:            v1.36.1
Non-terminated Pods:          (9 in total)
Namespace                   Name                                      CPU Requests
CPU Limits  Memory Requests  Memory Limits  Age
  ---------                   ----                                      ------------
  ----------  ---------------  -------------  ---
kube-system                 coredns-589f44dc88-97bkm                  100m (2%)   
0 (0%)      70Mi (1%)        170Mi (4%)     15h
kube-system                 coredns-589f44dc88-px5cf                  100m (2%)   
0 (0%)      70Mi (1%)        170Mi (4%)     15h
kube-system                 etcd-docker-desktop                       100m (2%)   
0 (0%)      100Mi (2%)       0 (0%)         15h
kube-system                 kube-apiserver-docker-desktop             250m (6%)   
0 (0%)      0 (0%)           0 (0%)         15h
kube-system                 kube-controller-manager-docker-desktop    200m (5%)   
0 (0%)      0 (0%)           0 (0%)         15h
kube-system                 kube-proxy-j742p                          0 (0%)      
ephemeral-storage  0 (0%)      0 (0%)
hugepages-1Gi      0 (0%)      0 (0%)
hugepages-2Mi      0 (0%)      0 (0%)
Events:
Type    Reason          Age   From             Message
  ----    ------          ----  ----             -------
Normal  RegisteredNode  15h   node-controller  Node docker-desktop event: Register
ed Node docker-desktop in Controller
Normal  RegisteredNode  17m   node-controller  Node docker-desktop event: Register
ed Node docker-desktop in Controller
PS C:\Users\hmk35>kubectl describe node docker-desktop
Name:               docker-desktop
Roles:              control-plane
Labels:             beta.kubernetes.io/arch=amd64
beta.kubernetes.io/os=linux
kubernetes.io/arch=amd64
kubernetes.io/hostname=docker-desktop
kubernetes.io/os=linux
node-role.kubernetes.io/control-plane=
node.kubernetes.io/exclude-from-external-load-balancers=    
Annotations:        node.alpha.kubernetes.io/ttl: 0
volumes.kubernetes.io/controller-managed-attach-detach: true
CreationTimestamp:  Tue, 29 Dec 2026 18:03:45 +0900
Taints:             <none>
Unschedulable:      false
Lease:
HolderIdentity:  docker-desktop
AcquireTime:     <unset>
RenewTime:       Wed, 30 Dec 2026 09:34:06 +0900
Conditions:
Type             Status  LastHeartbeatTime                 LastTransitionTime     
Reason                       Message
  ----             ------  -----------------                 ------------------     
           ------                       -------
MemoryPressure   False   Wed, 30 Dec 2026 09:34:04 +0900   Tue, 29 Dec 2026 18:03:
34 +0900   KubeletHasSufficientMemory   kubelet has sufficient memory available     
DiskPressure     False   Wed, 30 Dec 2026 09:34:04 +0900   Tue, 29 Dec 2026 18:03:
34 +0900   KubeletHasNoDiskPressure     kubelet has no disk pressure
PIDPressure      False   Wed, 30 Dec 2026 09:34:04 +0900   Tue, 29 Dec 2026 18:03:
34 +0900   KubeletHasSufficientPID      kubelet has sufficient PID available        
Ready            True    Wed, 30 Dec 2026 09:34:04 +0900   Tue, 29 Dec 2026 18:03:
45 +0900   KubeletReady                 kubelet is posting ready status
Addresses:
InternalIP:  192.168.65.3
Hostname:    docker-desktop
Capacity:
cpu:                4
ephemeral-storage:  1055762868Ki
hugepages-1Gi:      0
hugepages-2Mi:      0
memory:             3967540Ki
pods:               110
Allocatable:
cpu:                4
ephemeral-storage:  972991057538
hugepages-1Gi:      0
hugepages-2Mi:      0
memory:             3865140Ki
pods:               110
System Info:
Machine ID:                 36c254d5c12a467a9586e6f02ce68861
System UUID:                36c254d5c12a467a9586e6f02ce68861
Boot ID:                    4551cfc6-860c-4f20-9062-039369bd63e2
Kernel Version:             6.18.58.1-microsoft-standard-WSL2
OS Image:                   Docker Desktop
Operating System:           linux
Architecture:               amd64
Container Runtime Version:  docker://29.10.2
Kubelet Version:            v1.36.1
Non-terminated Pods:          (9 in total)
Namespace                   Name                                      CPU Requests
CPU Limits  Memory Requests  Memory Limits  Age
  ---------                   ----                                      ------------
  ----------  ---------------  -------------  ---
kube-system                 coredns-589f44dc88-97bkm                  100m (2%)   
0 (0%)      70Mi (1%)        170Mi (4%)     15h
kube-system                 coredns-589f44dc88-px5cf                  100m (2%)   
0 (0%)      70Mi (1%)        170Mi (4%)     15h
kube-system                 etcd-docker-desktop                       100m (2%)   
0 (0%)      100Mi (2%)       0 (0%)         15h
kube-system                 kube-apiserver-docker-desktop             250m (6%)   
0 (0%)      0 (0%)           0 (0%)         15h
kube-system                 kube-controller-manager-docker-desktop    200m (5%)   
0 (0%)      0 (0%)           0 (0%)         15h
kube-system                 kube-proxy-j742p                          0 (0%)      
0 (0%)      0 (0%)           0 (0%)         15h
kube-system                 kube-scheduler-docker-desktop             100m (2%)   
0 (0%)      0 (0%)           0 (0%)         15h
kube-system                 storage-provisioner                       0 (0%)      
0 (0%)      0 (0%)           0 (0%)         15h
kube-system                 vpnkit-controller                         0 (0%)      
0 (0%)      0 (0%)           0 (0%)         15h
Allocated resources:
(Total limits may be over 100 percent, i.e., overcommitted.)
Resource           Requests    Limits
  --------           --------    ------
cpu                850m (21%)  0 (0%)
PS C:\Users\hmk35> ^C
PS C:\Users\hmk35> ^C
PS C:\Users\hmk35> ^C
PS C:\Users\hmk35> kubectl cluster-info
Kubernetes control plane is running at https://127.0.0.1:6443
CoreDNS is running at https://127.0.0.1:6443/api/v1/namespaces/kube-system/service
s/kube-dns:dns/proxy

PS C:\Users\hmk35> kubecl config current-context
kubecl : 'kubecl' 용어가 cmdlet, 함수, 스크립트 파일 또는 실행할 수 있는 프로그램
이름으로 인식되지 않습니다. 이름이 정확한지 확인하고 경로가 포함된 경우 경로가   
올바른지 검증한 다음 다시 시도하십시오.
위치 줄:1 문자:1
+ kubecl config current-context
+ ~~~~~~
    + CategoryInfo          : ObjectNotFound: (kubecl:String) [], CommandNotFoun  
   dException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\Users\hmk35> kubectl config current-context
docker-desktop
PS C:\Users\hmk35> kubectl get namespaces
NAME              STATUS   AGE
default           Active   16h
kube-node-lease   Active   16h
kube-public       Active   16h
kube-system       Active   16h
PS C:\Users\hmk35> kubectl get ns
NAME              STATUS   AGE
default           Active   16h
kube-node-lease   Active   16h
kube-public       Active   16h
kube-system       Active   16h
PS C:\Users\hmk35> kubectl get all -n kube-system
NAME                                         READY   STATUS    RESTARTS      AGE
pod/coredns-589f44dc88-97bkm                 1/1     Running   1 (52m ago)   16h  
pod/coredns-589f44dc88-px5cf                 1/1     Running   1 (52m ago)   16h  
pod/etcd-docker-desktop                      1/1     Running   2 (52m ago)   16h  
pod/kube-apiserver-docker-desktop            1/1     Running   3 (14m ago)   16h  
pod/kube-controller-manager-docker-desktop   1/1     Running   4 (51m ago)   16h  
pod/kube-proxy-j742p                         1/1     Running   1 (52m ago)   16h  
pod/kube-scheduler-docker-desktop            1/1     Running   7 (16m ago)   16h
pod/storage-provisioner                      1/1     Running   5 (16m ago)   16h  
pod/vpnkit-controller                        1/1     Running   1 (52m ago)   16h

NAME               TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)
AGE
service/kube-dns   ClusterIP   10.96.0.10   <none>        53/UDP,53/TCP,9153/TCP  
16h

NAME                        DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   N
ODE SELECTOR            AGE
daemonset.apps/kube-proxy   1         1         1       1            1k
ubernetes.io/os=linux   16h

NAME                      READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/coredns   2/2     2            2           16h

NAME                                 DESIRED   CURRENT   READY   AGE
replicaset.apps/coredns-589f44dc882         2         2       16h
PS C:\Users\hmk35> --     
------                       -------
MemoryPressure   False   Wed, 30 Dec 2026 09:32:31 +0900   Tue, 29 Dec 2026 18:03:
34 +0900   KubeletHasSufficientMemory   kubelet has sufficient memory available     
DiskPressure     False   Wed, 30 Dec 2026 09:32:31 +0900   Tue, 29 Dec 2026 18:03:
34 +0900   KubeletHasNoDiskPressure     kubelet has no disk pressure
PIDPressure      False   Wed, 30 Dec 2026 09:32:31 +0900   Tue, 29 Dec 2026 18:03:
34 +0900   KubeletHasSufficientPID      kubelet has sufficient PID available        
Ready            True    Wed, 30 Dec 2026 09:32:31 +0900   Tue, 29 Dec 2026 18:03:
45 +0900   KubeletReady                 kubelet is posting ready status
Addresses:
InternalIP:  192.168.65.3
Hostname:    docker-desktop
Capacity:
cpu:                4
ephemeral-storage:  1055762868Ki
hugepages-1Gi:      0
hugepages-2Mi:      0
memory:             3967540Ki
pods:               110
Allocatable:
cpu:                4
ephemeral-storage:  972991057538
hugepages-1Gi:      0
hugepages-2Mi:      0
memory:             3865140Ki
pods:               110
System Info:
Machine ID:                 36c254d5c12a467a9586e6f02ce68861
System UUID:                36c254d5c12a467a9586e6f02ce68861
Boot ID:                    4551cfc6-860c-4f20-9062-039369bd63e2
Kernel Version:             6.18.58.1-microsoft-standard-WSL2
OS Image:                   Docker Desktop
Operating System:           linux
Architecture:               amd64
Container Runtime Version:  docker://29.10.2
Kubelet Version:            v1.36.1
Non-terminated Pods:          (9 in total)
Namespace                   Name                                      CPU Requests
CPU Limits  Memory Requests  Memory Limits  Age
  ---------                   ----                                      ------------
  ----------  ---------------  -------------  ---
kube-system                 coredns-589f44dc88-97bkm                  100m (2%)   
0 (0%)      70Mi (1%)        170Mi (4%)     15h
kube-system                 coredns-589f44dc88-px5cf                  100m (2%)   
0 (0%)      70Mi (1%)        170Mi (4%)     15h
kube-system                 etcd-docker-desktop                       100m (2%)   
0 (0%)      100Mi (2%)       0 (0%)         15h
kube-system                 kube-apiserver-docker-desktop             250m (6%)   
0 (0%)      0 (0%)           0 (0%)         15h
kube-system                 kube-controller-manager-docker-desktop    200m (5%)   
0 (0%)      0 (0%)           0 (0%)         15h
kube-system                 kube-proxy-j742p                          0 (0%)      
ephemeral-storage  0 (0%)      0 (0%)
hugepages-1Gi      0 (0%)      0 (0%)
hugepages-2Mi      0 (0%)      0 (0%)
Events:
Type    Reason          Age   From             Message
  ----    ------          ----  ----             -------
Normal  RegisteredNode  15h   node-controller  Node docker-desktop event: Register
ed Node docker-desktop in Controller
Normal  RegisteredNode  17m   node-controller  Node docker-desktop event: Register
ed Node docker-desktop in Controller
PS C:\Users\hmk35>kubectl describe node docker-desktop
Name:               docker-desktop
Roles:              control-plane
Labels:             beta.kubernetes.io/arch=amd64
beta.kubernetes.io/os=linux
kubernetes.io/arch=amd64
kubernetes.io/hostname=docker-desktop
kubernetes.io/os=linux
node-role.kubernetes.io/control-plane=
node.kubernetes.io/exclude-from-external-load-balancers=    
Annotations:        node.alpha.kubernetes.io/ttl: 0
volumes.kubernetes.io/controller-managed-attach-detach: true
CreationTimestamp:  Tue, 29 Dec 2026 18:03:45 +0900
Taints:             <none>
Unschedulable:      false
Lease:
HolderIdentity:  docker-desktop
AcquireTime:     <unset>
RenewTime:       Wed, 30 Dec 2026 09:34:06 +0900
Conditions:
Type             Status  LastHeartbeatTime                 LastTransitionTime     
Reason                       Message
  ----             ------  -----------------                 ------------------     
           ------                       -------
MemoryPressure   False   Wed, 30 Dec 2026 09:34:04 +0900   Tue, 29 Dec 2026 18:03:
34 +0900   KubeletHasSufficientMemory   kubelet has sufficient memory available     
DiskPressure     False   Wed, 30 Dec 2026 09:34:04 +0900   Tue, 29 Dec 2026 18:03:
34 +0900   KubeletHasNoDiskPressure     kubelet has no disk pressure
PIDPressure      False   Wed, 30 Dec 2026 09:34:04 +0900   Tue, 29 Dec 2026 18:03:
34 +0900   KubeletHasSufficientPID      kubelet has sufficient PID available        
Ready            True    Wed, 30 Dec 2026 09:34:04 +0900   Tue, 29 Dec 2026 18:03:
45 +0900   KubeletReady                 kubelet is posting ready status
Addresses:
InternalIP:  192.168.65.3
Hostname:    docker-desktop
Capacity:
cpu:                4
ephemeral-storage:  1055762868Ki
hugepages-1Gi:      0
hugepages-2Mi:      0
memory:             3967540Ki
pods:               110
Allocatable:
cpu:                4
ephemeral-storage:  972991057538
hugepages-1Gi:      0
hugepages-2Mi:      0
memory:             3865140Ki
pods:               110
System Info:
Machine ID:                 36c254d5c12a467a9586e6f02ce68861
System UUID:                36c254d5c12a467a9586e6f02ce68861
Boot ID:                    4551cfc6-860c-4f20-9062-039369bd63e2
Kernel Version:             6.18.58.1-microsoft-standard-WSL2
OS Image:                   Docker Desktop
Operating System:           linux
Architecture:               amd64
Container Runtime Version:  docker://29.10.2
Kubelet Version:            v1.36.1
Non-terminated Pods:          (9 in total)
Namespace                   Name                                      CPU Requests
CPU Limits  Memory Requests  Memory Limits  Age
  ---------                   ----                                      ------------
  ----------  ---------------  -------------  ---
kube-system                 coredns-589f44dc88-97bkm                  100m (2%)   
0 (0%)      70Mi (1%)        170Mi (4%)     15h
kube-system                 coredns-589f44dc88-px5cf                  100m (2%)   
0 (0%)      70Mi (1%)        170Mi (4%)     15h
kube-system                 etcd-docker-desktop                       100m (2%)   
0 (0%)      100Mi (2%)       0 (0%)         15h
kube-system                 kube-apiserver-docker-desktop             250m (6%)   
0 (0%)      0 (0%)           0 (0%)         15h
kube-system                 kube-controller-manager-docker-desktop    200m (5%)   
0 (0%)      0 (0%)           0 (0%)         15h
kube-system                 kube-proxy-j742p                          0 (0%)      
0 (0%)      0 (0%)           0 (0%)         15h
kube-system                 kube-scheduler-docker-desktop             100m (2%)   
0 (0%)      0 (0%)           0 (0%)         15h
kube-system                 storage-provisioner                       0 (0%)      
0 (0%)      0 (0%)           0 (0%)         15h
kube-system                 vpnkit-controller                         0 (0%)      
0 (0%)      0 (0%)           0 (0%)         15h
Allocated resources:
(Total limits may be over 100 percent, i.e., overcommitted.)
Resource           Requests    Limits
  --------           --------    ------
cpu                850m (21%)  0 (0%)
PS C:\Users\hmk35> ^C
PS C:\Users\hmk35> ^C
PS C:\Users\hmk35> ^C
PS C:\Users\hmk35> kubectl cluster-info
Kubernetes control plane is running at https://127.0.0.1:6443
CoreDNS is running at https://127.0.0.1:6443/api/v1/namespaces/kube-system/service
s/kube-dns:dns/proxy

PS C:\Users\hmk35> kubecl config current-context
kubecl : 'kubecl' 용어가 cmdlet, 함수, 스크립트 파일 또는 실행할 수 있는 프로그램
이름으로 인식되지 않습니다. 이름이 정확한지 확인하고 경로가 포함된 경우 경로가   
올바른지 검증한 다음 다시 시도하십시오.
위치 줄:1 문자:1
+ kubecl config current-context
+ ~~~~~~
    + CategoryInfo          : ObjectNotFound: (kubecl:String) [], CommandNotFoun  
   dException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\Users\hmk35> kubectl config current-context
docker-desktop
PS C:\Users\hmk35> kubectl get namespaces
NAME              STATUS   AGE
default           Active   16h
kube-node-lease   Active   16h
kube-public       Active   16h
kube-system       Active   16h
PS C:\Users\hmk35> kubectl get ns
NAME              STATUS   AGE
default           Active   16h
kube-node-lease   Active   16h
kube-public       Active   16h
kube-system       Active   16h
PS C:\Users\hmk35> kubectl get all -n kube-system
NAME                                         READY   STATUS    RESTARTS      AGE
pod/coredns-589f44dc88-97bkm                 1/1     Running   1 (52m ago)   16h  
pod/coredns-589f44dc88-px5cf                 1/1     Running   1 (52m ago)   16h  
pod/etcd-docker-desktop                      1/1     Running   2 (52m ago)   16h  
pod/kube-apiserver-docker-desktop            1/1     Running   3 (14m ago)   16h  
pod/kube-controller-manager-docker-desktop   1/1     Running   4 (51m ago)   16h  
pod/kube-proxy-j742p                         1/1     Running   1 (52m ago)   16h  
pod/kube-scheduler-docker-desktop            1/1     Running   7 (16m ago)   16h
pod/storage-provisioner                      1/1     Running   5 (16m ago)   16h  
pod/vpnkit-controller                        1/1     Running   1 (52m ago)   16h

NAME               TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)
AGE
service/kube-dns   ClusterIP   10.96.0.10   <none>        53/UDP,53/TCP,9153/TCP  
16h

NAME                        DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   N
ODE SELECTOR            AGE
daemonset.apps/kube-proxy   1         1         1       1            1k
ubernetes.io/os=linux   16h

NAME                      READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/coredns   2/2     2            2           16h

NAME                                 DESIRED   CURRENT   READY   AGE
replicaset.apps/coredns-589f44dc882         2         2       16h
PS C:\Users\hmk35> 