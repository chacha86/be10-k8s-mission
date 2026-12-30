PS C:\Users\hmk35>mk




/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh   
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
pod "nginx-pod" deleted from default namespace
PS C:\Users\hmk35> mkdir -p
mkdir : 'Path' 매개 변수에 대한 인수가 누락되었습니다. 유형이 'System.String[]'인   
매개 변수를 지정하고 다시 시도하십시오.
위치 줄:1 문자:7
+       ~~
    + CategoryInfo          : InvalidArgument: (:) [mkdir], ParameterBindingExcept  
      ion
    + FullyQualifiedErrorId : MissingArgument,mkdir

PS C:\Users\hmk35>
PS C:\Users\hmk35>
PS C:\Users\hmk35> mkr^C
PS C:\Users\hmk35> mkdir -p k8s-exam


    디렉터리: C:\Users\hmk35


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----      2026-12-30  오전 10:32                k8s-exam


PS C:\Users\hmk35> cd k8s-exam
PS C:\Users\hmk35\k8s-exam> apiVersion: v1        # ① Kubernetes API 버전
>> kind: Pod# ② 리소스 종류
>> metadata:# ③ 메타데이터 (이름, 라벨 등)
>>   name: nginx-pod
>>   labels:
>>     app: nginx
apiVersion: : 'apiVersion:' 용어가 cmdlet, 함수, 스크립트 파일 또는 실행할 수 있는
프로그램 이름으로 인식되지 않습니다. 이름이 정확한지 확인하고 경로가 포함된 경우 경
로가 올바른지 검증한 다음 다시 시도하십시오.
위치 줄:1 문자:1
+ apiVersion: v1        # ① Kubernetes API 버전
+ ~~~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (apiVersion::String) [], CommandNotF  
   oundException
    + FullyQualifiedErrorId : CommandNotFoundException

kind: : 'kind:' 용어가 cmdlet, 함수, 스크립트 파일 또는 실행할 수 있는 프로그램 이
름으로 인식되지 않습니다. 이름이 정확한지 확인하고 경로가 포함된 경우 경로가 올바른
지 검증한 다음 다시 시도하십시오.
위치 줄:2 문자:1
+ kind: Pod             # ② 리소스 종류
+ ~~~~~
    + CategoryInfo          : ObjectNotFound: (kind::String) [], CommandNotFoundEx  
   ception
    + FullyQualifiedErrorId : CommandNotFoundException

metadata: : 'metadata:' 용어가 cmdlet, 함수, 스크립트 파일 또는 실행할 수 있는 프로
그램 이름으로 인식되지 않습니다. 이름이 정확한지 확인하고 경로가 포함된 경우 경로가
올바른지 검증한 다음 다시 시도하십시오.
위치 줄:3 문자:1
+ metadata:             # ③ 메타데이터 (이름, 라벨 등)
+ ~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (metadata::String) [], CommandNotFou  
   ndException
    + FullyQualifiedErrorId : CommandNotFoundException

name: : 'name:' 용어가 cmdlet, 함수, 스크립트 파일 또는 실행할 수 있는 프로그램 이
름으로 인식되지 않습니다. 이름이 정확한지 확인하고 경로가 포함된 경우 경로가 올바른
지 검증한 다음 다시 시도하십시오.
위치 줄:4 문자:3
+ CategoryInfo          : ObjectNotFound: (name::String) [], CommandNotFoundEx  
ception
+ FullyQualifiedErrorId : CommandNotFoundException

labels: : 'labels:' 용어가 cmdlet, 함수, 스크립트 파일 또는 실행할 수 있는 프로그램
이름으로 인식되지 않습니다. 이름이 정확한지 확인하고 경로가 포함된 경우 경로가 올  
바른지 검증한 다음 다시 시도하십시오.
위치 줄:5 문자:3
+   labels:
+   ~~~~~~~
    + CategoryInfo          : ObjectNotFound: (labels::String) [], CommandNotFound  
Exception
+ FullyQualifiedErrorId : CommandNotFoundException

app: : 'app:' 용어가 cmdlet, 함수, 스크립트 파일 또는 실행할 수 있는 프로그램 이름  
으로 인식되지 않습니다. 이름이 정확한지 확인하고 경로가 포함된 경우 경로가 올바른지
검증한 다음 다시 시도하십시오.
위치 줄:6 문자:5
+     app: nginx
+     ~~~~
  eption

PS C:\Users\hmk35\k8s-exam> notepad .\nginx-pod.yaml
PS C:\Users\hmk35\k8s-exam> Get-Content .\nginx-pod.yaml
apiVersion: v1        # ??Kubernetes API 踰꾩쟾
kind: Pod             # ??由ъ냼??醫낅쪟
metadata:             # ??硫뷀??곗씠??(?대쫫, ?쇰꺼 ??
name: nginx-pod
labels:
app: nginx
environment: dev
containers:
- name: nginx
  ports:
    - containerPort: 80
      requests:
      memory: "64Mi"
      cpu: "100m"
      limits:
      memory: "128Mi"
      cpu: "200m"
      PS C:\Users\hmk35\k8s-exam> kubectl apply -f nginx-pod.yaml
      pod/nginx-pod created
      PS C:\Users\hmk35\k8s-exam> pod/nginx-pod configured
      pod/nginx-pod : 'pod/nginx-pod' 용어가 cmdlet, 함수, 스크립트 파일 또는 실행할 수   
      있는 프로그램 이름으로 인식되지 않습니다. 이름이 정확한지 확인하고 경로가 포함된 경
      우 경로가 올바른지 검증한 다음 다시 시도하십시오.
      위치 줄:1 문자:1
+ ~~~~~~~~~~~~~
   tFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\Users\hmk35\k8s-exam> kubectl apply -f nginx-pod yaml
See 'kubectl apply -h' for help and examples
PS C:\Users\hmk35\k8s-exam> kubectl apply -f nginx-pod.yaml
pod/nginx-pod unchanged
PS C:\Users\hmk35\k8s-exam> ^C
PS C:\Users\hmk35\k8s-exam> kubectl apply -f nginx-pod.yaml
The Pod "nginx-pod" is invalid: spec: Forbidden: pod updates may not change fields o
ther than `spec.containers[*].image`,`spec.initContainers[*].image`,`spec.activeDead
lineSeconds`,`spec.tolerations` (only additions to existing tolerations),`spec.termi
nationGracePeriodSeconds` (allow it to be set to 1 if it was previously negative)   
@@ -109,7 +109,6 @@
"Env": null,
"Resources": {
"Limits": {
-     "cpu": "200m",
      "memory": "128Mi"
  },
  "Requests": {

PS C:\Users\hmk35\k8s-exam> kubectl apply -f nginx-pod.yaml
pod/nginx-pod unchanged
PS C:\Users\hmk35\k8s-exam> kubectl get pods -o wide
NAME        READY   STATUS    RESTARTS   AGE   IP          NODE             NOMINATE
D NODE   READINESS GATES
nginx-pod   1/1     Running   0          12m   10.1.0.11   docker-desktop   <none>  
<none>
PS C:\Users\hmk35\k8s-exam> kubectl get pod nginx-pod -o yaml
apiVersion: v1
kind: Pod
metadata:
annotations:
kubectl.kubernetes.io/last-applied-configuration: |
{"apiVersion":"v1","kind":"Pod","metadata":{"annotations":{},"labels":{"app":"
nginx","environment":"dev"},"name":"nginx-pod","namespace":"default"},"spec":{"conta
iners":[{"image":"nginx:1.25","name":"nginx","ports":[{"containerPort":80}],"resourc
es":{"limits":{"cpu":"200m","memory":"128Mi"},"requests":{"cpu":"100m","memory":"64M
i"}}}]}}
creationTimestamp: "2026-12-30T01:49:58Z"
generation: 1
labels:
app: nginx
environment: dev
name: nginx-pod
namespace: default
resourceVersion: "12397"
uid: 618d6ddb-1eaa-48d1-8478-c15255990ba2
spec:
containers:
- image: nginx:1.25
  imagePullPolicy: IfNotPresent
  name: nginx
  ports:
    - containerPort: 80
      protocol: TCP
      resources:
      limits:
      cpu: 200m
      memory: 128Mi
      requests:
      cpu: 100m
      memory: 64Mi
      terminationMessagePath: /dev/termination-log
      terminationMessagePolicy: File
      volumeMounts:
    - mountPath: /var/run/secrets/kubernetes.io/serviceaccount
      name: kube-api-access-clxjj
      readOnly: true
      dnsPolicy: ClusterFirst
      enableServiceLinks: true
      nodeName: docker-desktop
      preemptionPolicy: PreemptLowerPriority
      priority: 0
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      serviceAccount: default
      serviceAccountName: default
      terminationGracePeriodSeconds: 30
      tolerations:
- effect: NoExecute
  key: node.kubernetes.io/not-ready
  operator: Exists
  tolerationSeconds: 300
- effect: NoExecute
  key: node.kubernetes.io/unreachable
  operator: Exists
  tolerationSeconds: 300
  volumes:
- name: kube-api-access-clxjj
  projected:
  defaultMode: 420
  sources:
    - serviceAccountToken:
      expirationSeconds: 3607
      path: token
    - configMap:
      items:
        - key: ca.crt
          path: ca.crt
          name: kube-root-ca.crt
    - downwardAPI:
      items:
        - fieldRef:
          apiVersion: v1
          fieldPath: metadata.namespace
          path: namespace
          status:
          allocatedResources:
          cpu: 100m
          memory: 64Mi
          conditions:
- lastProbeTime: null
  lastTransitionTime: "2026-12-30T01:50:02Z"
  observedGeneration: 1
  status: "True"
  type: PodReadyToStartContainers
- lastProbeTime: null
  lastTransitionTime: "2026-12-30T01:49:58Z"
  observedGeneration: 1
  status: "True"
  type: Initialized
- lastProbeTime: null
  lastTransitionTime: "2026-12-30T01:51:11Z"
  observedGeneration: 1
  status: "True"
  type: Ready
- lastProbeTime: null
  lastTransitionTime: "2026-12-30T01:51:11Z"
  observedGeneration: 1
  status: "True"
  type: ContainersReady
- lastProbeTime: null
  lastTransitionTime: "2026-12-30T01:49:58Z"
  observedGeneration: 1
  status: "True"
  type: PodScheduled
  containerStatuses:
- allocatedResources:
  cpu: 100m
  memory: 64Mi
  containerID: docker://b63c0e091be389e3dc5a8776edd78dc4d03a4faeec68c227be7ab3d24c
  5393ab
  image: nginx:1.25
  imageID: docker-pullable://nginx@sha256:a484819eb60211f5299034ac80f6a681b06f89e6
  5866ce91f356ed7c72af059c
  lastState: {}
  name: nginx
  ready: true
  resources:
  limits:
  cpu: 200m
  memory: 128Mi
  requests:
  cpu: 100m
  memory: 64Mi
  restartCount: 0
  state:
  running:
  startedAt: "2026-12-30T01:51:10Z"
  volumeMounts:
    - mountPath: /var/run/secrets/kubernetes.io/serviceaccount
      name: kube-api-access-clxjj
      readOnly: true
      recursiveReadOnly: Disabled
      hostIP: 192.168.65.3
      hostIPs:
- ip: 192.168.65.3
  observedGeneration: 1
  phase: Running
  podIP: 10.1.0.11
  podIPs:
- ip: 10.1.0.11
  qosClass: Burstable
  resources:
  limits:
  cpu: 200m
  memory: 128Mi
  requests:
  cpu: 79m
  memory: 64Mi
  startTime: "2026-12-30T01:49:58Z"
  PS C:\Users\hmk35\k8s-exam> kubectl delete -f nginx-pod.yaml
  pod "nginx-pod" deleted from default namespace
  PS C:\Users\hmk35\k8s-exam> 