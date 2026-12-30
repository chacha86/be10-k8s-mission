PS C:\Users\hmk35> ku
<a href="http://nginx.org/">nginx.org</a>.<br/>

</body>
</html>
PS C:\Users\hmk35> kubectl apply -f nginx-service-nodeport.yaml
error: the path "nginx-service-nodeport.yaml" does not exist
PS C:\Users\hmk35> kubectl apply -f nginx-service-nodeport.yaml
error: the path "nginx-service-nodeport.yaml" does not exist
PS C:\Users\hmk35> cd k8s-exam
PS C:\Users\hmk35\k8s-exam> kubectl apply -f nginx-service-nodeport.yaml
service/nginx-nodeport created
PS C:\Users\hmk35\k8s-exam> kubectl get service nginx-nodeport
NAME             TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE      
nginx-nodeport   NodePort   10.104.106.221   <none>        80:30080/TCP   41s      
PS C:\Users\hmk35\k8s-exam> curl http://localhost:30080

보안 경고: 스크립트 실행 위험
Invoke-WebRequest는 웹 페이지의 내용을 구문 분석합니다. 페이지를 구문 분석할 때 웹
페이지 내 스크립트 코드가 실행될 수 있습니다.
권장 조치:
-UseBasicParsing 스위치를 사용하여 스크립트 코드 실행을 방지합니다.

      계속하시겠습니까?

[Y] 예(Y)  [A] 모두 예(A)  [N] 아니요(N)  [L] 모두 아니요(L)  [S] 일시 중단(S)  
[?] 도움말(기본값은 "N"):Y


StatusCode        : 200
StatusDescription : OK
Content           : <!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style...
RawContent        : HTTP/1.1 200 OK
Connection: keep-alive
Accept-Ranges: bytes
Content-Length: 615
Content-Type: text/html
Date: Wed, 30 Dec 2026 16:38:55 GMT
ETag: "661e8b67-267"
Last-Modified: Tue, 16 Apr 2024 ...
Forms             : {}
Headers           : {[Connection, keep-alive], [Accept-Ranges, bytes], [Content-Le
ngth, 615], [Content-Type, text/html]...}
Images            : {}
InputFields       : {}
Links             : {@{innerHTML=nginx.org; innerText=nginx.org; outerHTML=<A href
="http://nginx.org/">nginx.org</A>; outerText=nginx.org; tagNa
me=A; href=http://nginx.org/}, @{innerHTML=nginx.com; innerTex
t=nginx.com; outerHTML=<A href="http://nginx.com/">nginx.com</
A>; outerText=nginx.com; tagName=A; href=http://nginx.com/}}   
ParsedHtml        : mshtml.HTMLDocumentClass
RawContentLength  : 615



PS C:\Users\hmk35\k8s-exam>