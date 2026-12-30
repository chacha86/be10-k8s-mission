Windows PowerShell
Copyright (C) Microsoft Corporation. All rights reserved.

새로운 크로스 플랫폼 PowerShell 사용 https://aka.ms/pscore6

PS C:\Users\hmk35> cd Windows PowerShell
>> Copyright (C) Microsoft Corporation. All rights reserved.
>>
>> 새로운 크로스 플랫폼 PowerShell 사용 https://aka.ms/pscore6
Set-Location : 'PowerShell' 인수를 허용하는 위치 매개 변수를 찾을 수 없습니다.
위치 줄:1 문자:1
+ cd Windows PowerShell
+ ~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : InvalidArgument: (:) [Set-Location], ParameterBindi 
   ngException
    + FullyQualifiedErrorId : PositionalParameterNotFound,Microsoft.PowerShell.Co 
   mmands.SetLocationCommand

C : 'C' 용어가 cmdlet, 함수, 스크립트 파일 또는 실행할 수 있는 프로그램 이름으로
인식되지 않습니다. 이름이 정확한지 확인하고 경로가 포함된 경우 경로가 올바른지 검
증한 다음 다시 시도하십시오.
위치 줄:2 문자:12
+ Copyright (C) Microsoft Corporation. All rights reserved.
+            ~
    + CategoryInfo          : ObjectNotFound: (C:String) [], CommandNotFoundExcep  
      tion
    + FullyQualifiedErrorId : CommandNotFoundException

새로운 : '새로운' 용어가 cmdlet, 함수, 스크립트 파일 또는 실행할 수 있는 프로그램
이름으로 인식되지 않습니다. 이름이 정확한지 확인하고 경로가 포함된 경우 경로가 올  
바른지 검증한 다음 다시 시도하십시오.
위치 줄:4 문자:1
+ ~~~
    + CategoryInfo          : ObjectNotFound: (새로운:String) [], CommandNotFoundE 
xc    eption
+ FullyQualifiedErrorId : CommandNotFoundException

PS C:\Users\hmk35> cd C:\Users\hmk35\k8s-exam
PS C:\Users\hmk35\k8s-exam> cd k8s-demo
cd : 'C:\Users\hmk35\k8s-exam\k8s-demo' 경로는 존재하지 않으므로 찾을 수 없습니다.
위치 줄:1 문자:1
+ CategoryInfo          : ObjectNotFound: (C:\Users\hmk35\k8s-exam\k8s-demo:S  
+ FullyQualifiedErrorId : PathNotFound,Microsoft.PowerShell.Commands.SetLocat  
ionCommand
PS C:\Users\hmk35\k8s-exam> cd k8s demo
Set-Location : 'demo' 인수를 허용하는 위치 매개 변수를 찾을 수 없습니다.
+ cd k8s demo
+ ~~~~~~~~~~~
    + CategoryInfo          : InvalidArgument: (:) [Set-Location], ParameterBindi  
   ngException
    + FullyQualifiedErrorId : PositionalParameterNotFound,Microsoft.PowerShell.Co  
   mmands.SetLocationCommand

PS C:\Users\hmk35\k8s-exam> cd k8s-demo
PS C:\Users\hmk35\k8s-exam\k8s-demo> kubectl apply -f namespace.yaml
namespace/demo-app created
PS C:\Users\hmk35\k8s-exam\k8s-demo> kubectl apply -f backend-deployment.yaml      
deployment.apps/backend created
service/backend-service created
PS C:\Users\hmk35\k8s-exam\k8s-demo> kubectl apply -f frontend-deployment.yaml     
deployment.apps/frontend created
service/frontend-service created
PS C:\Users\hmk35\k8s-exam\k8s-demo> kubectl get all -n demo-app
NAME                            READY   STATUS    RESTARTS   AGE
pod/backend-5d6cbbf66-4jkb9     1/1     Running   0          79s
pod/backend-5d6cbbf66-6sngw     1/1     Running   0          79s
pod/frontend-5fc46d6bdd-hz54b   1/1     Running   0          51s
pod/frontend-5fc46d6bdd-qbhfz   1/1     Running   0          51s

    AGE
service/backend-service    ClusterIP      10.111.15.207   <none>        8080/TCP   
79s
service/frontend-service   LoadBalancer   10.103.14.61    localhost     80:30399/TC
P   51s

NAME                       READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/backend    2/2     2            2           79s
deployment.apps/frontend   2/2     2            2           51s

NAME                                  DESIRED   CURRENT   READY   AGE
replicaset.apps/backend-5d6cbbf66     2         2         2       79s
replicaset.apps/frontend-5fc46d6bdd   2         2         2       51s
PS C:\Users\hmk35\k8s-exam\k8s-demo> kubectl exec -n demo-app -it \
>>   $(kubectl get pod -n demo-app -l app=frontend -o jsonpath='{.items[0].metadata
.name}') \X
>>   -- curl backend-service:8080X
위치 줄:2 문자:90
+ ... n demo-app -l app=frontend -o jsonpath='{.items[0].metadata.name}') \
  식 또는 문에서 예기치 않은 '\' 토큰입니다.
  위치 줄:3 문자:5
+   -- curl backend-service:8080
+     ~
단항 연산자 '--' 뒤에 식이 없습니다.
위치 줄:3 문자:6
+   -- curl backend-service:8080
+      ~~~~
식 또는 문에서 예기치 않은 'curl' 토큰입니다.
+ CategoryInfo          : ParserError: (:) [], ParentContainsErrorRecordExcep  
tion
+ FullyQualifiedErrorId : UnexpectedToken

PS C:\Users\hmk35\k8s-exam\k8s-demo> kubectl exec -n demo-app -it \
>>   $(kubectl get pod -n demo-app -l app=frontend -o jsonpath='{.items[0].metadata
.name}') \
>>   -- curl backend-service:8080
+ ... n demo-app -l app=frontend -o jsonpath='{.items[0].metadata.name}') \
+                                                                         ~        
식 또는 문에서 예기치 않은 '\' 토큰입니다.
위치 줄:3 문자:5
+   -- curl backend-service:8080
+     ~
단항 연산자 '--' 뒤에 식이 없습니다.
위치 줄:3 문자:6
+   -- curl backend-service:8080
+      ~~~~
식 또는 문에서 예기치 않은 'curl' 토큰입니다.
+ CategoryInfo          : ParserError: (:) [], ParentContainsErrorRecordExcep  
tion
+ FullyQualifiedErrorId : UnexpectedToken

PS C:\Users\hmk35\k8s-exam\k8s-demo> kubectl exec -n demo-app deploy/frontend -- cu
rl -fsS http://backend-service:8080
Hello from Backend!
PS C:\Users\hmk35\k8s-exam\k8s-demo>