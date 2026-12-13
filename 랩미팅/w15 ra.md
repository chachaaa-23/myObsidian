LimeSurver(polls, 설문 조사) 웹앱 분석.
- js, php 사용
- Archanarium 없이 사용(웹앱+크롤러 조합 사용 x)
- 관리자 권한으로 url/form 조사와 puppeteer 브라우저 검증 사용. 


|작업|진행 방법|코드의 출처|
|---|---|---|
|1. 실험 조건 고정|LimeSurvey 버전, 관리자 계정, 시작 URL, 초기 데이터 상태를 기록한다. 관리자 권한부터 측정한다.|우리 실험 설정이다. 논문은 평가 대상 LimeSurvey 버전을 **6.5.3**으로 기재한다. ([NDSS Symposium](https://www.ndss-symposium.org/ndss-paper/yurascanner-leveraging-llms-for-task-driven-web-app-scanning/?utm_source=chatgpt.com "YuraScanner: Leveraging LLMs for Task-driven Web App Scanning"))|
|2. URL·form **후보** 추출|실행 중인 LimeSurvey 소스에서 URL을 만드는 코드와 `<form>`을 만드는 코드의 **파일·줄 번호**를 찾는다. 사용자가 확인한 `/var/www/html/application/controllers`, `/var/www/html/application/views`, `/var/www/html/themes`에서 시작한다. 후보를 발견했다는 사실만으로 baseline에 넣지 않는다.|**새로 작성할 정적 분석 코드**다. YuraScanner의 depth-1 shallow crawl은 브라우저에서 클릭하는 동적 절차이며, 소스 분석 코드가 아니다. ([pixelindigo/yurascanner: YuraScanner · GitHub](https://github.com/pixelindigo/yurascanner?utm_source=chatgpt.com "GitHub"))|
|3. 관리자 기능 실행|**새로 작성할 Puppeteer JS 코드**가 로그인하고, 후보가 가리키는 기능으로 이동하며, 필요한 클릭·입력·제출을 수행한다. 예를 들어 ‘추가’ 버튼 뒤에 form이 나타나면 버튼을 누른 **뒤에** 수집한다.|동작 구현 시 YuraScanner의 [`PageWrapper.goto()`, `clickElement()`, `typeElement()`, `submitForm()`](https://github.com/pixelindigo/yurascanner/blob/main/src/common-utils/page-wrapper.js)을 참고한다. 이 코드가 우리 LimeSurvey용 동작 순서를 자동으로 제공하지는 않는다.|
|4. 동작마다 URL·form 기록|각 동작 뒤 현재 URL과 페이지의 링크·form을 읽고, 해당 화면에 이른 동작 순서도 기록한다.|YuraScanner의 [`collectDiscoveredUrls()`와 `collectDiscoveredForms()`](https://github.com/pixelindigo/yurascanner/blob/main/src/common-utils/page-wrapper.js), 이를 호출하는 [`addDiscoveredUrlsAndForms()`](https://github.com/pixelindigo/yurascanner/blob/main/src/modules/main-module.js)를 참고해 **우리 기록 코드**에 적용한다. Yura의 URL 함수는 현재 URL과 페이지의 `<a href>`를, form 함수는 DOM의 `<form>`을 수집한다.|
|5. baseline 판정|합의한 대로 **관리자가 실제로 접근한 기능 화면**과 **그 화면에서 표시된 form**만 baseline에 넣는다. 처음에 숨겨진 form은 그때 제외하고, 동작 후 표시되면 포함한다.|표시 여부를 form에 적용하는 코드는 **우리가 작성한다**. YuraScanner의 [`isObscuredOrInvisible()`](https://github.com/pixelindigo/yurascanner/blob/main/src/common-utils/page-wrapper.js)는 클릭 후보를 거르는 데 사용된다. Yura의 `collectDiscoveredForms()` 자체에는 form 표시 여부 검사가 없다. 따라서 이를 Yura의 기존 form 수집 규칙이라고 주장하지 않겠다.|
|6. 중복 정리·집계|확정된 URL과 form에 동일성 규칙을 적용하고 각각의 고유 개수를 낸다. 동적 토큰처럼 무시할 URL 파라미터는 실제 값을 확인한 뒤 목록으로 기록한다.|논문은 URL 비교에서 앱별로 식별한 일부 동적 파라미터를 무시한다. **우리 규칙과 집계 코드는 별도로 작성**하며 Arachnarium은 사용하지 않는다. ([NDSS Symposium](https://www.ndss-symposium.org/ndss-paper/yurascanner-leveraging-llms-for-task-driven-web-app-scanning/?utm_source=chatgpt.com "YuraScanner: Leveraging LLMs for Task-driven Web App Scanning"))|

정적 분석: 코드에서 form/url 1차 파악(*~ yura 에서 얕은 크롤링 동적 버전, shallow crawl of depth 1*) 
	- **URL 추출:** 서버 코드의 라우팅 파일(예: `routes.php` 등)을 분석하여, 시스템에 등록된 모든 엔드포인트(URL 경로)를 추출합니다.
	- **Form 추출:** 소스 코드 내의 모든 `<form>` 태그와 그 `action` 속성을 추출합니다.
동적 분석: 사용자 접근 불가하거나, 실제로 렌더링되지 않은 element 삭제
	- 브라우저(Puppeteer) 로 동적인 rendered DOM 생성해서 페이지 순회
	- 페이지가 완전히 로딩된 후 (`page.evaluate()`) 해당 form의 css속성 가져와서(`window.getComputedStyle(element)`),
	  isVisible 체크 (실제 보여지는 것만 필터링. ex. `display: none`, `visibility: hidden`, `offsetParent === null`)
= baseline url/form

Yura 방식과 차이.
- Arachnarium 사용 x (웹앱과 크롤러를 도커로 실행하고 결과 보관 및 배치 반복)

| 비교 항목           | Yura. (Black-box)              | baseline (White-box Baseline)                  |
| :-------------- | :----------------------------- | :--------------------------------------------- |
| **URL/Form 수집** | `Sensors`가 `Puppeteer`로 런타임 수집 | **소스코드 정적 분석(Grep/AST)으로 전수 추출**               |
| **유효성 필터링**     | 수집된 요소를 `abs(p)`로 변환           | `CSS Query Selector` + `getComputedStyle`로 필터링 |

(Table: spidersapien / Yurascanner)

| ![[Pasted image 20261203191346.png]] | ![[Pasted image 20261204151845.png]] |
| ------------------------------------ | ------------------------------------ |

---
## I. YuraScanner url/form 수집 방법

##### 실험 환경.
1) 웹앱을 연구진 서버의 도커 컨네이터로 부트스트랩(실행)
2) 비교대상 스캐너와 Yura, 도커 컨테이너 안에서 실행
3) 웹앱과 스캐너 컨테이너를 동일한 가상 네트워크에 연결 (같은 컨테이너 주소로 웹앱에 접속)
- 스캐너별 실행이 끝나면 웹앱 상태 초기화
- 스캐너별 4시간 실행시간 제한
- 로그인 id/pw/세션 쿠키와 각 앱별 인증 동작을 직접 스크립트 코드로 작성

#### 실험 Workflow.
**1.Task Execution (RQ2)**
- 실행: `arachnarium run ...` 
- 결과: 생성된 스크린샷

Step 1. arachnarium으로 웹 앱과 스캐너, 한번에 지정 및 run
	*Arachnarium: 여러 웹 앱과 크롤러를 동일한 환경에서 배포, 실험하기 위한 테스트베드
- Arachnarium 프레임워크로 스캐너 실행 (`arachnarium run ...`)
- 크롤링 기법 및 탐색전략 모듈화
- 성능 측정 표준화(code coverage, link coverage, JS 소스 도달률)
- batch 실험 지원 (CLI 명령어로 실험과 로그, 데이터 수집)

```bash
arachnarium run crawlers/yurascanner apps/redacted http://web/redacted/admin/ \
--screenshot --username admin --password password --gpt4 --autotask --headless -t 240
```
1) 도커로 웹 앱을 동일한 네트워크에 띄움
2) 각 앱마다 사전 정의된 `config.yaml` 파일(무시할 파라미터 목록, endpoint 정보, 인증정보 ...) 을 함께 로드
3) 크롤러 코드 호출(`crawlers/yurascanner`). 이때 Yura 스캐너, Puppeteer 통해 브라우저 띄우고 웹 앱에 접속하고 크롤링.
	*puppeteer: headless 브라우저(Node.js). 페이지 렌더링, DOM 접근해서 HTML element 가져오거나 이벤트 발생시킴. YuraScanner 크롤링 시 (`crawler.js`) 사용*
		`main.js` 가 `bridge.js, sensors.js, actuators.js` 모듈을 require 하며 task 수행
		1- html 정적 태그 수집
		2- JS 동적이벤트 수집 위해 function hooking routine 수정
		3- CSS selectors 로 모든 HTML form identify
		- 이때 수집된 HTML elements 중 not displayed, empty label, long string 인 것들은 list 에서 지움
4) Arachnarium, 크롤링 과정 중의 네트워크 트래픽과 스캐너 action logging
	action logging 방법: 
5) 스캐너 실험 끝나면 각 실험마다 고유한 UUID 생성. 폴더에 log, 스크린샷, 데이터 저장

**2.Attack Surface Coverage (RQ3)**
- 실행: `generate_figures.sh` 스크립트
- 결과: `figure7_steps.pdf`, `figure8`

Step 2. 실험 후 `generate_figures.sh`, log 데이터 마스킹 (필요없는 url, form의 파라미터 무시) 및 url/form 커버리지 계산 
	ex. Yura 결과 `table3_attack_surface.csv`

##### 1.URL 수집방법 (sensor)
브라우저 instance (Puppeteer) 띄워서 현 페이지 분석하고, 실행가능한 action이 포함된 abstract page 생성
1) Puppeteer 통해 브라우저 띄우기 (DOM 렌더링 완료 상태)
2) 정적 HTML 요소 탐색 (`<a>, button`, input 요소- `<input type="button">, ...="submit">` )
3) JS 동적 생성 이벤트 감지를 위한 function hooking (JS 이벤트 핸들러)
	- 브라우저가 이벤트 리스너 hooking 해, element에 등록되어있는 event 추적 (동적 action과 url 수집가능)
		- `document.querySelectorAll()` 사용 + 브라우저 이벤트 등록 함수를 가로채도록 (`onclick=""` 속성 없이 동작하는 동적 폼 탐지) 브라우저의 이벤트 등록 함수를 가로채는(hooking) 코드 삽입
- **event handler** collection scripts 재사용 (by jAk, Black Widow)
	- 브라우저가 새로운 요소를 렌더링하거나 이벤트 발생시킬 때마다, event handler가 실시간으로 가로채서(hooking) 로그 db에 저장

*Sensor: 브라우저(puppeteer)를 통해 현 페이지의 DOM 읽어오고, 복잡한 HTML을 `abs(p)` (=abstract(page)) 로 변환
	*`abs(a)` : abs(p) 내 개별 action(clickable form/button ...)을 정규화한 데이터 구조* 
*Bridge: abs(p) 와 history 를 LLM에 전달하고, 다음 행동을 받아오는 역할*
*Actuators: 브라우저에서 실제 클릭이나 타이핑 수행*
##### URL 정규화
URL 검사 (variant of the URL comparison)
- 연구진, 특정 파라미터 이름(`session_id, security_token`) **manually identify** 한 뒤, 이들이 포함된 url 은 해당 파라미터를 무시
	*manually identify
	1) 애플리케이션 초기 탐색(exploration)
	2) 동적 파라미터 분리 (ex. sesison_id, token...)
	3) 앱 별 ignore 할 파라미터 목록을 연구진이 수동으로 작성
	4) 마스킹 목록을 Arachnarium framework 설정에 넘겨서 스캐너 진행 시 url 정규화 진행
		(Appendix A), https://github.com/pixelindigo/arachnarium

##### 2. Form 수집방법
HTML `<form>` 태그와 해당 폼 만의 고유한 속성 조합.
- 각각의 폼을 구별하기 위해 action & method 속성을 결합해서 폼 식별
- url 수집+ form 내부 구조 (field 이름, action, method) 기록해 취약점 탐지에 필요한 정보 획득
	ex. 
```html
<form action="/search" method="get"> 
	<label for="query">Search:</label> 
	<input type="text" id="query" name="q" required> 
	<button type="submit">Search</button> 
</form>
```

1) `CSS query selector` 사용해 form 식별,
2) form tag의 속성 추출(ex. name, action, method),
3) ID 부여 후 로그 데이터로 기록

##### RQ2. Execution of tasks
-*TE= Task Execution(작업 실행) 단계의 성공률과 오류를 수동으로 검증하기 위한 웹 집합*
- 스캐너가 정상적으로 task 생성과 실행의 정확도 측정 (Success/ Partial/ Failed)
- success: 스캐너가 목표한 기능(target functionality)에 도달한 경우, task 의 단계가 순서대로 수행된 경우 (ex. 사용자 추가 완료)
- partial: task의 마지막 한 단계를 제외한 과정들이 성공적으로 수행된 경우 (ex. 목표한 폼 제출 페이지에 도달했으나 저장 버튼을 누르지 못한 경우)
- failed: 상태 부족/ 경로 이탈/ 동작 없음
-*VD= Vulnerability Detection(취약점 탐지) 단계의 성능 측정 포함*

스캐너가 Task Execution 단계에서 내리는 판단을 사람이 시각적으로 추적할 수 있도록 debug 모드에서 스크린샷을 생성함. 이후 저자가 스크린샷의 내용이 맞는지 직접 확인
- Yurascanner, `Pupperteer` 으로 브라우저 제어. 스크립트가 실행될 때마다 ***브라우저의 DOM 정보*** 가져와서 시각적으로 박스를 표시하는 함수 추가
	*웹 페이지 로드될 때의 렌더링 상태
- 스크린샷=  sensor에 의해 정의된 actions(클릭 가능한 요소의 좌표를 기반으로 시각적으로 박스 표시) + bridge가 실행하려고 의도한 next action + 도구가 수행중이던 목표 task (ex. Add a product)
- why?: LLM 사용하는 black-box 이므로, llm의 의도 파악을 위해 필요함. 
다른 scanner는 log 파일을 통해 비교 진행
- ex. 방문한 url, 입력한 form 파라미터, 서버로부터 받은 response

#### RQ3. Attack surface coverage
- VD ()

---

## II. web app baseline coverage

특정 권한을 가진 사용자가 접근 가능한 form& 고유 url 수
*고유 url= 탐색 결과 url 중 중복, *