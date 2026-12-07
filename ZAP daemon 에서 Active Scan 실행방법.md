https://www.zaproxy.org/docs/api/?python#using-active-scan
https://hackviser.com/tactics/tools/owasp-zap#23-start-an-active-scan-through-the-api

사전 설정: ZAP daemon 백그라운드 실행 중, api key 설정 완료
-> curl 명령어로 active scan 실행하기

"This command starts an active scan against a target URL in a running ZAP daemon.  
`curl "http://127.0.0.1:8080/JSON/ascan/action/scan/?url=https://example.com"  

_(이 명령어는 실행 중인 ZAP 데몬에서 대상 URL에 대한 Active Scan을 시작합니다.)_
	**출처:** Hackviser - OWASP ZAP (23. Start an Active Scan Through the API)

### Start Active Scanner ()

```shell
# To start the the active scan
$ curl "http://localhost:8080/JSON/ascan/action/scan/?apikey=<ZAP_API_KEY>&url=<TARGET_URL>&recurse=true&inScopeOnly=&scanPolicyName=&method=&postData=&contextId="

# To view the the status of active scan
$ curl "http://localhost:8080/JSON/ascan/view/status/?apikey=<ZAP_API_KEY>&scanId=<SCAN_ID>"

# To view the alerts of active scan
$ curl "http://localhost:8080/JSON/core/view/alerts/?apikey=<ZAP_API_KEY>&baseurl=<TARGET_URL>&start=0&count=10"

# To stop the active scan
$ curl "http://localhost:8080/JSON/ascan/action/stop/?apikey=<ZAP_API_KEY>&scanId=<SCAN_ID>"
```

The [scan](https://www.zaproxy.org/docs/api/?shell#ascanactionscan) endpoint runs the active scanner against the given URL or Context. Optionally, the 'recurse' parameter can be used to scan URLs under the given URL, the parameter 'inScopeOnly' can be used to constrain the scan to URLs that are in scope (ignored if a Context is specified). The parameter 'scanPolicyName' allows to specify the scan policy (if none is given it uses the default scan policy). The parameters 'method' and 'postData' allow to select a given request in conjunction with the given URL.

유의사항
- **사전 URL 등록 필수:** ZAP의 Active Scanner는 스스로 크롤링을 하지 않고, ZAP 내부의 **Sites Tree**에 이미 등록된 URL에 대해서만 공격 페이로드를 전송합니다.
- 데몬 모드에서는 브라우저를 수동으로 띄워 트래픽을 통과시키기 어려우므로, `ascan`을 호출하기 전에 먼저 Spider를 돌리거나 최소한 대상 URL에 한 번 접근시켜 Sites Tree에 노드를 생성해야 합니다.

```shell
$ curl "http://localhost:8080/JSON/ascan/action/scan/?apikey=9effa83bb636222488cc7c0b87b45ba6a9ad9c8d4f4aff93&url=http://127.0.0.1:8088/&recurse=true&inScopeOnly=&scanPolicyName=&method=&postData=&contextId="
```