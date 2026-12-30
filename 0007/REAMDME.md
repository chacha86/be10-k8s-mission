error: the server doesn't have a resource type "nginx-deployment"
error: the server doesn't have a resource type "nginx-deployment"
deployment.apps "nginx-deployment" deleted from default namespace
PS C:\Users\hmk35\k8s-exam> kubectl delete -f market-bfd48c646-bpqxs
error: the path "market-bfd48c646-bpqxs" does not exist
deployment.apps "market" deleted from default namespace
PS C:\Users\hmk35\k8s-exam> \
\ : '\' 용어가 cmdlet, 함수, 스크립트 파일 또는 실행할 수 있는 프로그램 이름으로 인
식되지 않습니다. 이름이 정확한지 확인하고 경로가 포함된 경우 경로가 올바른지 검증한
다음 다시 시도하십시오.
위치 줄:1 문자:1
+ ~
  ion
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\Users\hmk35\k8s-exam> kubectl apply -f nginx-deployment.yaml
deployment.apps/nginx-deployment created
deployment.apps/nginx-deployment scaled
error: unknown shorthand flag: '1' in -1
See 'kubectl get --help' for usage.
PS C:\Users\hmk35\k8s-exam> ^C
PS C:\Users\hmk35\k8s-exam> kubectl get pods -l app=nginx -w
nginx-deployment-66465c6c5d-2cs9s   1/1     Running   0          3m59s
nginx-deployment-66465c6c5d-dvv99   1/1     Running   0          41s
nginx-deployment-66465c6c5d-xqbk9   1/1     Running   0          3m59s
deployment.apps/nginx-deployment configured
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-66465c6c5d-2cs9s   1/1     Running   0          9m2s
nginx-deployment-66465c6c5d-xqbk9   1/1     Running   0          9m2s
PS C:\Users\hmk35\k8s-exam> kubectl delete pod ^C
PS C:\Users\hmk35\k8s-exam> kubectl delete pod nginx-deployment-66465c6c5d-2cs9s    
pod "nginx-deployment-66465c6c5d-2cs9s" deleted from default namespace
PS C:\Users\hmk35\k8s-exam> kubectl get pods -l app=nginx
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-66465c6c5d-6rx8r   1/1     Running   0          10m
nginx-deployment-66465c6c5d-b26q8   1/1     Running   0          17s
nginx-deployment-66465c6c5d-xqbk9   1/1     Running   0          10m
PS C:\Users\hmk35\k8s-exam> kubectl apply -f nginx-deployment.yaml
deployment.apps/nginx-deployment configured
PS C:\Users\hmk35\k8s-exam> kubectl get replicaasets -l app=nginx-deployment        
error: the server doesn't have a resource type "replicaasets"
No resources found in default namespace.
PS C:\Users\hmk35\k8s-exam> kubectl get replicasets -l app=deployment      
No resources found in default namespace.
+           ~
식 또는 문에서 예기치 않은 '2' 토큰입니다.
위치 줄:1 문자:19
+ 2         2       16m
+                   ~~~
식 또는 문에서 예기치 않은 '16m' 토큰입니다.
+ CategoryInfo          : ParserError: (:) [], ParentContainsErrorRecordExcept  
ion
+ FullyQualifiedErrorId : UnexpectedToken

PS C:\Users\hmk35\k8s-exam> PS C:\Users\hmk35\k8s-exam>kubectl get rs nginx-deployme
nt-66465c6c5d
Get-Process : 'get' 인수를 허용하는 위치 매개 변수를 찾을 수 없습니다.
위치 줄:1 문자:1
+ PS C:\Users\hmk35\k8s-exam>kubectl get rs nginx-deployment-66465c6c5d
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : InvalidArgument: (:) [Get-Process], ParameterBinding  
   Exception
    + FullyQualifiedErrorId : PositionalParameterNotFound,Microsoft.PowerShell.Com  
   mands.GetProcessCommand

PS C:\Users\hmk35\k8s-exam>





