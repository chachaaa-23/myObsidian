**일자:** 2026-11-17  
**목표:** ZAP Client Spider가 HotCRP에 자동 로그인하고, 인증 세션으로 보호된 페이지에 접근하는지 확인

## 1. 실험 환경

|항목|구성|
|---|---|
|실행 환경|GPU 서버 `mcnl-gpu` (Ubuntu), SSH/CLI|
|대상 서비스|HotCRP `http://127.0.0.1:8088` (Docker)|
|ZAP|2.17.0, Daemon Mode (`127.0.0.1:8090`)|
|브라우저|Firefox 158.0, `firefox-headless`|
|WebDriver|`/snap/bin/geckodriver`|
|ZAP Context / User|`HotCRP-Auth` / `HotCRP-Admin`|
|인증 방식|Browser Based Authentication, 로그인 URL `/signin`|

- Chrome/ChromeDriver 버전 불일치 문제를 피하기 위해 Firefox Headless로 전환함.
- 원격 ZAP GUI 실행 시 RDP 연결이 끊겨 GUI 대신 Daemon + API 방식으로 진행함.
- 기존 설정을 저장한 세션 파일 `~/Desktop/Sangeun/hotcrp-lab/hotcrp-auth-session.session`으로 복원함. API 키와 인증 비밀번호는 문서에 기록하지 않음.

## 2. 수행 과정

1. ZAP Daemon의 세션 저장 후 재실행: `-session .../hotcrp-auth-session.session`
    
2. Context 복원 확인: `contextList` → `HotCRP-Auth`
    
3. 인증 브라우저 변경: `browserId=firefox-headless` (`setAuthenticationMethod` → `Result: OK`)
    
4. 인증된 Client Spider 실행: 다음 설정으로 **Scan ID `0`** 시작
    
    ```
    browser=firefox-headless
    url=http://127.0.0.1:8088/
    contextName=HotCRP-Auth
    userName=HotCRP-Admin
    maxCrawlDepth=1
    numberOfBrowsers=1
    scopeCheck=STRICT
    ```
    
5. 진행 상태 확인: `/JSON/clientSpider/view/status/?scanId=0` → `status=100` (완료)
    
6. ZAP HTTP 메시지 분석 및 세션 쿠키 재사용을 통한 인증 상태 비교
    

## 3. 관측 결과

|검증 항목|관측값|
|---|---|
|해당 테스트에서 조회된 HTTP 메시지|16개|
|로그인 요청|`POST /signin` 1회|
|로그인 리다이렉트|`POST /signin` → `302 Found` → `/`|
|이후 홈페이지 응답|`GET /` → 최종 `200 OK`|
|홈페이지 요청의 Cookie 헤더|존재 (2개 `GET /` 200 응답에서 확인)|
|쿠키 없이 `/profile` 접근|**401 Unauthorized**|
|Spider 세션 쿠키로 `/profile` 접근|**200 OK**|

**판정:** ZAP의 Firefox Headless가 로그인 세션을 확보했으며, 해당 쿠키로 인증이 필요한 `/profile`에 접근할 수 있음을 확인함. HTML 내 `signout` 문자열은 확인됐으나 실제 `<a>` 링크로는 발견되지 않아, 최종 판정은 **401 대 200 응답 차이**에 근거함.

## 4. 후속 실험

- `maxCrawlDepth=5`로 Authenticated Client Spider 본실험 수행 (아직 실행 결과 미확인).
- 비인증 실험과 **고유 URL / Endpoint / 인증 페이지 Coverage** 비교.
- 기존 ZAP 세션 메시지와 신규 스캔 요청을 구분하여 누적 집계를 방지하고, 필요시 Logged-in Indicator 설정.