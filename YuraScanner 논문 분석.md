LLM form 측면에서,
Attack Surface Coverage 측정 관점에서 분석

## Abstract
- LLM 사용해서 semantic gap 해소-> 범용성

evaluation.
- 20개 웹 앱 대상
- 작업 추출, 실행 정확도, 취약점 탐지 초점

## I. Introduction

represent actions states, objectives at a semantic level aligned with these documents 
and query an LLM to guide exploration towards the objectives

semantic gap과 실제 web app 의 격차를 줄이기 위해,
-> employ sensors and actuators to process webpages, extract semantic information, execute the proposed actions in a real browser

to demonstrate, 
-> integrated the vulnerability detection engine of Black Widow into YuraScanner to detect XSS vulnerabilities using the forms discovered through our task-driven exoloration

evaluation 포인트,
task extraction and execution accuracy, ... measurement of the attack surface discovered and its characterization, and an assessment of the vulnerability detection benefits of our task driven crawling approach

*"we use common coverage metrics, such as URLs and forms, analyzing the unique and shared attack surface coverage offered by each approach"*
- 각각의 스캐닝 접근방식별로 unique 하게 발견하거나 Yura와 교집합인 urls과 form 수를 평가지표로 사용.

- ***new attack surface: yuraScanner에 의해서만 발견된 unique한 form과 url**
- *attack surface 측정 방법: black-box 환경에서 scanner 가 수집한 **고유한 리소스 개수(URL, form) 세기**
	1) url 기반 비교
	2) form 기반 측정: 고유한 form 개수
- *attack surface Characterization(특성화): 공격 표면이 웹 앱의 구조상 얼마나 깊고 복잡한 상태에 위치하는가?
	- 해당 form 에 도달하기까지 몇번의 action(클릭) 이 수행되었는지 (Depth)
- *form: `input`, `textarea`, `select`, ... 등 공격자가 XSS 가능한 곳. 

중복 제거 및 비교 (Pairwise Comparision): Yura와 비교 스캐너가 탐색한 form들의 집합 비교 (교집합, Yura 고유집합)
- *고유함: 해당 form이 위치한 url 주소와 DOM 구조상의 위치 결합

| 항목        | 방법                                                                                      | 위치         |
| --------- | --------------------------------------------------------------------------------------- | ---------- |
| URL 중복 처리 | 세션 식별자·보안 토큰 등 임의성이 있는 파라미터 이름을 수동 식별하고 비교에서 제외                                         | p.9, §V-D  |
| Form 측정   | 고유 form을 별도 지표로 집계. 이 문단에는 동일 form 판정 규칙의 세부사항이 없음                                      | p.9, §V-D  |
| 도구 간 비교   | YuraScanner를 \(A\), 비교 도구를 \(B\)로 두고 \(A\setminus B\), \(A\cap B\), \(B\setminus A\) 계산 | p.9, §V-D  |
| 비교 대상     | Black Widow, BFS, Random BFS. ZAP을 직접 비교한 실험은 아님                                        | p.8, §V-B2 |
| 조건 통제     | 실행당 최대 4시간, 실행 후 앱 상태 초기화, 인증정보·쿠키 및 수동 로그인 절차 제공                                       | p.8, §V-B3 |

YuraScanner Process.
1) task generation process (to create valid tasks)
2) identifying significant new attack surfaces despite generally discovering fewer unique aspects (broader, less focused approach)
- forms, URLs 에서 주로 발견
3) 새롭게 발견한 attack surface는 기존 tool보다 더 깊은 state 를 보임
~vulnerability detection 을 over Black Widow 통해 발견

## II. Background

Web Scanner 구조: web crawler(attack surface 발견) + attack module(발견한 지점 검사)
ZAP 과 같은 기존 scanner -> FIFO 정책의 BFS approach 사용, deeper app. state 접근 어려움

## III. Problem Statement

웹 앱의 multi-step task 및 복잡한 워크플로우를 처리하는 법 다룸,
task-driven crawlling이 알려지지 않은 보안 취약점 식별 가능한지?

RQ1. Automated Extraction of Task (task 자동 추출)
RQ2. Automated Execution of task (task 자동 실행)
- 목표 지향적 크롤러 - 현재와 과거 상태 기반으로 동작 수행
- LLM에게 history 를 포함한 one-shot prompting 사용해, 웹에서 다음 수행할 동작 식별

**RQ3. Attack Surface Coverage (공격 표면 커버리지)**
attack surface 크기 측정
- task-driven scanner가 제공하는 attack surface coverage 의 개선 사항이나 의미를 최신 스캐너와 비교해 정량화함
- coverage metric: 발견한 url, form 의 개수

RQ4. Characterization of the Attack Surface (공격 표면 특성화)
- 발견된 attack surface, task 실행 중 애플리케이션 state의 깊이와 복잡성과의 상관관계 분석
- 발견된 attack surface와 deep app. state 탐색능력과의 상관관계
- 예시) task 단계가 실행됨에 따른 attack surface 노출 정도, state에 민감한 task가 어디에 위치하는지, 보안 테스트에서 얼마나 접근 가능한지
RQ5. Vulnerability Detection(취약점 탐지)
- 기존 스캐너가 간과하는 영역에서의 보한 결함 식별 가능 
- 예시) 전자 상거래 결제 시, 안전하지 않은 결제 처리. multi-step forms에서의 불충분한 입력 검증
## IV. YuraScanner

YuraScanner, 시작 URL 에서 화면을 얕게 탐색하고(seed url에서 depth1 까지 탐색)
-> 보이는 웹앱 기능 (functionality) 바탕으로 (menu, link, button 등의 텍스트 수집) LLM 이 task를 생성해서 실행.
- task(수행 목표): LLM 자동 생성(ex. 논문 제출하기)
- state: 브라우저가 지금 렌더링한 페이지에서 url, 제목, 가능한 클릭 및 form 동작 추출하고 -> 이전 동작 기능과 함께 LLM 제공
	*로그인 세션 미리 세팅 필요함. LLM으로 생성된 task 가 실제 기능인지 평가 직접 검토.

A. task execution
- task 실행 == UI 동작의 시퀀스를 올바르게 선택하는 것 (ex. 마우스 클릭, 양식 제출)
--> 결정이 어떻게 내려지는지? / agent 를 위한 적절한 추상화 수준은 무엇인지?
- *추상화 수준: LLM 프롬프트에 웹 페이지와 행동 통합할 때, 불필요한 tag 제거, 행동의 text 설명 (ex. anchor, form) 유지, ...
~> 강화학습 접근 방식 사용 : 현재& 과거 상태를 기반으로 agent, 다음동작 결정 (상태-행동 매핑)

B. Tasks Catalog Generation

C. Vulnerability testing
use XSS engine of Black Widow

## V. Evaluation

A. Inplementation
- Yura input: 테스트 대상 web app.의 url
- LLM interface: OpenAI SDK (GPT-4)
-> 무작위로 선택된 20개 작업의 실행 성공률 비교.
- Debug Interface: 
	- 작업 실행 단계 동안 렌더링된 웹 페이지의 스크린샷을 디스크에 저장.
	- 작업 목표 파악을 위해 스크린샷에 작업 이름 덧씌움
- Security Test: Black Widow의 XSS 탐지 엔진과 Yura의 작업 기반 전략과 통합

B. Experiment Setup
- 21개의 웹 앱, from online catalogs of containerized app.
- Black Widow 같은 Randomized BFS 스캐너하고만 비교함 (나머지 vanilla BFS 보다 성능 나음)
웹 앱을 서버에서 Docker container로 bootstrap(초기화 및 기본환경 한번에 세팅) 함
- 스캐닝 4시간 제한

C. RQ2: Execution of Tasks 
- Yura 접근 방식이 얼마나 정확한지 
- 디버그 모드에서 Yura가 생성한 보강된 스크린샷의 모든 작업 실행을 수동으로 평가
	- missing state(선행되어야 하는 상태, 실행 안된상태), deviated(웹사이트의 목표 기능에 도달불가), no action(stop 명령만 실행됨)

--> Yura, 1818개 tasks 작업 중 1115개 task 가(61.3%), 완전히(667개) 혹은 부분적으로(448개) 실행됨
	703개 task 실패: 상태 누락, 작업 없음

D. RQ3: Attack Surface Coverage
- 새로 발견된 공격 표면 측정.
	~task-driven crawling 접근법을 사용하면 공격 표면이 증가한다
- 접근 방식을 사용할 때의 attack surface 증가 정도

방법.
1. psudorandom parameter(ex. 세션식별자, 보안토큰) 수동으로 식별하고 비교 과정에서 제외하는 url + unique form 기반 비교 진행. 
2. Yura와 다른 도구들의 커버리지, 쌍으로 비교 (A\ B, B\ A, A $\cap$ B )

E. RQ4. Characterization fo the New Attack Surface
- 공격 표면의 depth 측정, Yura가 발견할 수 있는 공격 표면의 특성
- 작업 목표를 달성하는데 집중하도록 하는 Yura. 
- 다른 크롤러보다는 다양한 form, url 발견은 어렵지만, 발견한 new attack surface가 다른 도구들보다 훨씬 깊음

방법.
Yura.가 발견한 attack surface 일부를 살펴보고, Yura.의 task state 실행에 따른 커버리지 증가 정도에 초점 둠 (실행한 step 수에 따른 task 수의 분포)

F. RQ5: Vulnerability Detection
- 20개 웹앱에서 XSS 취약점 탐지 살펴보기 (4시간)
- 관리자 섹션 대상으로 Yura, Black Widow 실행. 








