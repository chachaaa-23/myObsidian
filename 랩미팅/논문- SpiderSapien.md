:Client-Centric Web Scanner
(26-2 w7 Oct 13th, RA 미팅)

*semantic tag: 사람이 이해하기 쉽도록 태그 이름만 봐도 역할을 알 수 있는 태그
	ex. `header, section, footer, ...`
*non-semantic tag: 태그 자체에 역할 x, 영역 나누거나 스타일 적용을 위한 컨테이너 역할 
	ex. js 동적생성, `div, span`

## 0. Abstract

1. immersive interaction
scanner, deeply explore modern web application
	-> immersive interaction (몰입형 상호작용) 구현을 위해 
	client-centric (사용자 중심)의 고수준 피드백 채널 결합
2. crawling loop 구성
	- 1) 상호작용 가능 요소 감지
	- 2) UI 상호작용 순서 정렬
	- 3) form 해결을 위한 LLM 사용

## 1.Introduction

**기존방식**.
기존 crawler, HTML parsing 해 static link 따라가는 데 집중 (+ request parameter, form input 과 같은 기본 상호작용)

**문제점.**
Scanner, 다단계 상태 흐름 탐색, 
실제 app에서 다단계 user step으로 발생가능한 backend service input 구성 필요해짐

-> 사용자에게 노출되는 것과 다른 abstraction 수준에서 app을 관찰, 조작함
~ immersive interaction 의 중요성 대두
	-> client가 실제로 웹 사용하는 것과 비슷하게 feedback channel 활용해, crawling loop 설계

**SpiderSapien**.

1. detecting interactable elements
2. ordering UI interactions
3. complex form solving using LLMs

**기존연구와 차별점.**
blackbox crawling loop around user-facing browser feedback 재설계

**Evaluation.** 
기존 방식에 비해 더 많은 웹 탐색 가능, 더 많은 웹 취약점 찾기가능

## 2. Challenges

**Interaction Strategy.**
블랙박스 크롤러와 탐색할 요소 간의 interaction(상호작용) 전략

1)**상호작용 가능한 요소 탐지.**
Detecting Interactable Elements.

client-side JS code 로 인해서 현대 웹 앱, 복잡해짐
	- ex1. html semantic 적게쓰고 non-semantic 많이 쓰게 됨. 이해 어려워짐
	- ex2. js event listener 통해서 element 와 상호작용 처리 x, 부모 element나 전역 handler 에서 처리. 이해 어려워짐

-> 렌더링된 DOM의 runtime 신호 활용
- cursor 상태, tabindex, 시각적 활성화

2)**상호작용 순서.**

now interactable form과 non-interactable elements 간의 차이를 인지 x
-> form을 조기에 닫아버림, 더 상호작용할 기회 없어짐

JS 설정을 안 막아둬서 scanner 가 숨겨놓은 button까지 클릭해버림
-> interactable element 를 찾는것과 동시에,
현재 상호작용 가능한 요소가 주어진 client-side state 에서 무엇인지도 분석해야함
- random 요소 일부 넣어서 무작위성 보장, helps to not stuck in state.

**3)LLM-based Form Solving**

단순 버튼 클릭만으로는 deep state 진입 어려운 현대 web app.
-> 텍스트 입력이 필요한 UI form 도 존재함. 
	- html semantic attribute 통해 scanner 입력 도움을 줄수 있긴 함 (but optional, 제한적)
server-side code 에서 input value 에 대해 validation check 진행할텐데, value를 막 생성하는 것 만으로는 상호작용 알아내기 어려움

## 3. Method

flow.
seed URL -> 현재 page에서 user 가 인식 가능한 signal만 대상으로, browser와 상호작용 가능한 element 찾기

**A. Motivating Example**
문제 1) `button` HTML element 가 아니라 `label` element 사용
	button 을 눌러서 다음페이지로 넘어가야 하는데, non-sementic element 사용
문제 2) `label` 에  직접 event listener 등록 x
	JQuery libarary 의 global event handler 사용
문제 3) 버튼 클릭 후, form 에서 새롭게 보이고 상호작용 가능한 요소 prioritize
	else, scanner, modal 뒤의 차단된 element들과 interact 하려고 시도함
	, not trigger their event listeners, form disappear
	, prevent future form interaction
문제 4) form 제출 단계에서 특정 format의 input value 입력해야 함
	data validation challenges 추가

**B. Client-side Crawling**

**1. Interactable Element Discovery (상호작용 가능한 요소 탐색)**
- 상호작용 가능한 element를 얼마나 식별 가능한지에 따라 scanner 성능 달라짐

기본적인 semantic HTML input type 사용 (`a, button, form, input, ...`)
**+runtime 에 상호작용 가능성을 나타내는 element 지속적으로 추가하기**
-> A 예제의 step1 과정에서 non-semantic element `label` 을 button 으로 인식할 수 있게 해줌

app 개발자들이 실제 인간 유저에게 web app을 어떻게 사용해야하는지 hint 를 주는것에서 착안 (but not always generalized...)
=> HTML 유형이나 framework 관계없이 (non-semantic element, 비표준 DOM 구조, JS framework 달라도),

**element의 `cursor` 동작과 `tabindex` 검사해서, interactable element 추가 식별**
- ex1) element click 가능한지 확인 -> non-semantic element 인 user interface element 위에 마우스 가져갔을 시, cursor 모양으로 바뀌는지 확인
- ex2) element가 click 가능한지 확인 -> pointer 값이나 음수가 아닌 tabindex 값 확인 (`div` tag 인데  `tabindex=1`)
- ex3) React 같은 framework 사용한 SPA(Single Page Application) 에서 `a` tag가 아닌 `div`가 click 이벤트 받는 경우 -> 해당 `div` 에 click event listener 가 직접 연결 x 어도, cursor= pointer 이고 tabindex 존재한다면, interactable 후보로 포함. 
	렌더링된 browser DOM 상태를 바탕으로 interactable 확장
- ex4) `span` 으로 구현된 버튼, 실제 HTML tag는 `button` 이 아닌경우 -> pointer cursor 여부, tabindex 존재여부 확인
- ex5) `div` 로 edit 기능 영역 구현되있는 경우 -> cursor=text, tabindex >=0, 실제 입력 가능한 영역으로 표시되는지 확인 - input flow 구축

런타임 가시성 검사해, list of interactable elements 정리-> prioritize active element
- interactable element set - 현재 표시/활성화된 요소만!
- 다른 요소 아래 숨겨진 요소, 클릭/상호작용 불가함

최적화.
현재 DOM에 있는 element 우선순위 지정
- 전체 app에 걸친 얕은 crawling x,
- client 측의 깊은 crawling 수행가능

-> DOM 모델링할 필요 x, 브라우저에 의해 렌더링된 그대로, 직접 사용

**2. Crawling Strategy**
2단계 crawling 접근방식 사용
step 1, 2 순환해가며 test coverage 달성. 
App 특정 부분에 갇히기 방지를 위해 randomization 
- 1) new edge 등장이후 충반한 반복 횟수 경과 시, 무작위 링크 선택
- 2) new form 없을 시, 무작위 링크 선택
Prioritize active elements ~> DFS 전략 유사

step 1) short, shallow scan
- 새로운 link 찾기
- state graph 따라가면서 app의 새로운 page 나 state 찾기
- 임계치까지 진행
step 2) main phase
- 사용자가 할 법한 행동을 우선순위에 따라서 선택, 행동. 필요시 payload 삽입
- ex) link 따라가기, client-side의 interactable element 클릭, form 입력, payload 삽입
	- 우선순위: new actions, 현 페이지의 active elements, input elements

현재 상황에서의 best option을 즉시 판단 및 실행. crawler 별도 종료할 필요 없이 탐색(exploration)과 취약점 공격(exploitation) 동시에 진행 
- <-> ZAP, YaraScanner

**C. LLM-based Input Generation**

ex. form 입력 field, "소요시간", 예상되는 input 유형은 당연히 numeric 이지만,
	표준 HTML 문법으로 `type="number"` 정의 x
	App 내부의 custom JS 코드를 통해 validation 검사 진행

-> black-box scanner, HTML 속성만 파악가능. 복잡한 server-side 제약, 숨겨진 custom logic 추론 어려움
-> input field 채우지 못하게 되면, deep state 탐색 어려움 발생

=> LLM 활용. form의 HTML 구조와 주변 context 읽어냄 

구현.
scanner, form 찾음 
-> {해당 form의 HTML, 필수항목 element, regex pattern }을, LLM form이 해결 module에 제공 
-> LLM, prompt 통해 (selector, value) pair 생성 (어느 element에 어느 value 입력해야 하는지) 
-> LLM, form 제출이 app에 위험한 변화 일으킬 가능성 있는지 prompt 로 판단 / 올바른 submit button 인지 판단
-> scanner, form 제출

ex. "number of hours" 라는 field 이름 읽어냄 -> LLM, form 의 중요요소 요약-> numeric value 기대하고 있는 것 추론 - 적절한 숫자 값 생성, form 통과

**D. Implementation**

- Black Window scanner 확장 (open source, 기존 crawling loop의 element discovery, interaction ordering logic 교체)
- python, 
- langChain 사용해 LLM 관련코드 구현
- gemini 2.5 Flash (temp 1.7)

## 4. Evaluation

**A. 평가 과정**
목표: cliend-side interaction 잘 탐색해서,  new state 에 도달하고, black-box 관점에서 web app 잘 탐색하기.

조건.
PHP application, client-side 기능 존재
다양한 JS framework (Bootstrap, react, vue.js)

6개의 black-box scanner: Zap, YuraScanner, Black Ostrich, ...
각 scanner당 8시간동안 실행

측정지표.
code coverage, 
- PHP 사용해 수집된 server측에서 실행된 LoC(고유 코드 라인, unique Line of Code) 기준으로 정의
- scanner, app의 넓고 깊은 기능 찾아냈는지 여부
발견된 XSS 취약점의 수

<<<<<<< HEAD
**B. 평가 결과**
=======
==**B. 평가 결과**
>>>>>>> origin/main

1) Coverage
- Client-side crawling 에 집중하면, server-side code 의 deep scan 가능
예외: `TinyFileManager` 웹사이트에서 ZAP, SpiderSapien 보다 우수한 성능 보임
-> 정상 server-code 뿐만아니라 오류또한 trigger (ex. 유효하지 않은 CSRF 토큰)
<-> SpiderSapien, form 제출을 올바르게 했는지 추적하므로 위 오류 방지

2) Vulnerability
- 각 스캐너가 발견한 XSS 취약점 (수동 확인)
- SpiderSapien, 현대 application 다수에서 xss 취약점 발견 못하는것 확인 가능
예외: `TinyFileManager`에서 Arachni, 취약점 더 발견함
-> 공유 payload 재사용하므로 오탐률 높은 scanner

**C. 최신 연구 기술**
EvoCrawl(crawling 수행 시 취할 action 최적화하여 정하는 idea), YuraScanner(LLM idea) 비교

특이점: SpiderSapien, `HotCRP` app 에서 deep state 에 유일하게 달성 (복잡한 form 생성 필요- 논문 제출 후 리뷰생성)

**D. 반복 평가**
SpiderSapien, YuraScanner 반복 실험 진행

1) Coverage
- 비교적 근소, 최댓값과 비교 시 10% 정도 차이 존재
특이점: SpiderSapien, `Piwigo` 업데이트하려고 시도하다가 state 파괴하고 App 고장냄
- 너무 깊게 들어가서 app을 파괴해버리는 유일한 scanner

2) Velnerability
- 대부분 동일

<<<<<<< HEAD
**E. State Depth 사례**
=======
==**E. State Depth 사례**==
>>>>>>> origin/main
연구목표:  coverage, 취약점 수 증가 + Application의 deep state 도달하는 것.

**F. Client-side Coverage**
현대 App, JS 에 의존하므로 client-side coverage 도 확인
(기존의 server-side coverage 와 차이)
- Chrome DevTools의 내장 프로파일러 사용해 scanner 에서 byte 수준의 coverage metric 수집
- 각 작업 전후의 coverage 수집
SpiderSapien, 평균 287% 향상 (5%~1020%)

**G. non-semantic Interactable elements**
spidersapien의 scanner log 기반으로, 발견한 고유 interactable element 수 계산

<<<<<<< HEAD
**H. Ablation Study 결과**
=======
==**H. Ablation Study 결과**==
>>>>>>> origin/main
*Ablation Study (제거 연구): 시스템의 특정 구성 요소나 기능, 전체 성능에 얼마나 기여하는지 확인하기 위해, 하나씩 제거해보는 방법론

1. SS-LLM+ ELM
LLM form 해결 제거
2. SS-ELM+ LLM
개선된 interactable element 제거

coverage.
- 기본 SpiderSapien: 42-32% 향상
- (1) SS-LLM+ ELM: 
- (2) SS-ELM+ LLM: base, (1) 비교 시, 성능 하락
	- tag button 발견 어려움, 
	- scanner, element 감지 못함

vulnerability.
- 기본 SpiderSapien: best 성능
- (1) SS-LLM+ ELM: 4 App, 28개 XSS
- (2) SS-ELM+ LLM: 3 App, 27개 XSS
<<<<<<< HEAD

## 5. Analysis/Discussion

## 6. Related Work

=======

~추가로 LLM model 변경 (Gemini 2.5 flash-lite, flash, pro)
, temperature (0.0, 1.0, 1.7, 2.0) 변경
, form solving 과정에서의 LLM 호출비용 (토큰 수)

## 5. Analysis/Discussion

**A. Black-box crawling 의 미래**

LLM form 해결 -> 기존 휴리스틱 대체
interactable element detection -> 기존보다 정확한 식별 기능

한계 1) 더 작은 모델을 포함한 LLM, 이미 form 해결에 능숙함
한계 2) Yurascanner 의 완전 LLM 접근 방식보다 낮은 성능인 SpiderSapien
	추정원인) 작업 해결기의 단일 path 설정, LLM page 추상화 표현 방식

**B. Intended code paths**

본 연구의 접근방식: 개발자가 user가 따르기를 기대하는 app 내 경로에 대한 탐색을 개선하는 것
<-> ZAP 과 같은 fuzzing 과 다름
	- 오류 관련 코드 경로를 찾기위해 의도되지 않은 값으로 Application 접근
	~ App 의 deep state 탐색하기 어렵고, 취약점 놓칠 수 있다는 단점 보안하는 SpiderSapien

**C. State Destruction**
본 연구, app을 부수고 복구할 수 없는 program state 를 만드는 유일한 system 임 (deep state 접근)
- YuraScanner 도 비슷한 문제 발생함

-> state-destroying action 방지 필요함 (LLM approach, reset state, use 휴리스틱...)

**D. osCommerse Coverage**
일반 scanner에 비해, 많은 커버리지 달성 x 
bc. App 특성, shallow and broad surface
- limited evaluation time, DFS 한계

**E. FN and Length of Scan**

한계 1: 평가 시간, App state 파괴(재현 어려워짐)

한계2: 전체 form element 를 바꿔도 server-side 검증이 있어서 전체 form 제출 어려움
-> 부분적인 element 만 업데이트해서 form 제출하는 **공격** 여전히 가능함

## 6. Related Work

본 연구: client-side interface 와 올바르게 상호작용하여, structured input 생성하는 것.

>>>>>>> origin/main
## 7. Conclusion



