10시 ## I. Evaluation Setup

총 9개의 Open source PHP Web Application.
다양한 동적 UI와 Stateful Workflow 포함
선정기준 
- popularity, prior work, Client-Side Functionality

유의사항
- Crawling 이전에 자동 로그인 / 인증 함수 수정 진행. 로그인 문제 최소화
- CSP 등 일부 보호 기능 비활성화 (Kanboard)
- Evaluation Metrics: server-side code coverage, verified XSS
- Evaluation Time: App-Scanner 조합당 8시간 진행

## II. Web Application 별 주요 특징

#### 기본 정보
| Application     | Type               | Version     | Frontend          | Prior Work                                                                                                                                                                                   |
| --------------- | ------------------ | ----------- | ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| DokuWiki        | Wiki / CMS         | 2024-02-06b | jQuery            | EvoCrawl [9], Atropos [36]                                                                                                                                                                   |
| HotCRP          | Conference Manager | 9588ab0     | jQuery            | Black Widow [8], J. Dahse and T. Holz, “Static detection of second-order vulnerabilities in web applications, (USENIX Security Symposium, 2014) [28], EvoCrawl [9], Atropos [36]             |
| Kanboard        | Project Manager    | 1.2.40      | jQuery            | EvoCrawl [9], Atropos [36]                                                                                                                                                                   |
| Leantime        | Project Manager    | 3.3.3       | Bootstrap, jQuery | YuraScanner [10]                                                                                                                                                                             |
| Nextcloud       | Collaboration      | 33.0.0.16   | jQuery, Vue.js    | Atropos [36]                                                                                                                                                                                 |
| osCommerce      | E-commerce         | 4.14.63493  | Bootstrap, jQuery | Black Widow [8], SynthDB [40], “Static detection of second-order vulnerabilities in web applications” [28], intention-driven scanner [26]                                                    |
| Piwigo          | Photo Gallery      | 14.3.0      | jQuery            | Spider-Scents [19], jÄk [5], Atropos [36]                                                                                                                                                    |
| TinyFileManager | File Manager       | 2.6         | Bootstrap, jQuery | N/A                                                                                                                                                                                          |
| WordPress       | CMS                | 6.6.2       | jQuery, React     | Black Widow [8], SynthDB [40], Enemy of the State [3], Spider-Scents [19], jÄk [5], SoK: State of the Krawlers [11], WebFuzz [33], EvoCrawl [9], Atropos [36], intention-driven scanner [26] |
(출처: SpiderSapien, Appendix F, Table VIII–IX, p.17.)

#### 주요 기능 및 UI 특징
| Application     | Description            | 주요 기능              | UI 및 Workflow 특징                    |
| --------------- | ---------------------- | ------------------ | ----------------------------------- |
| DokuWiki        | CMS                    | Wiki 문서 작성 및 설정 관리 | 서버 측 **Form Validation**            |
| HotCRP          | Conference Manager     | 논문 제출, 심사위원 배정, 리뷰 | 다단계 **상태 의존성**                      |
| Kanboard        | Project Manager        | 프로젝트·작업 관리         | Modal, 복잡한 **Form**                 |
| Leantime        | Project Manager        | 프로젝트 계획 및 작업 관리    | 복잡한 프로젝트·작업 생성 **Form**             |
| Nextcloud       | Collaboration Platform | 파일 공유 및 협업         | 다수의 **Non-semantic Elements**       |
| osCommerce      | E-commerce             | 상품, 장바구니, 주문 관리    | Shallow & Broad **Structure** (BFS) |
| Piwigo          | Photo Album            | 사진·앨범 관리           | 비표준 `label` 버튼, jQuery 전역 이벤트       |
| TinyFileManager | File Explorer          | 파일 업로드·편집·삭제       | 상대적으로 얕은 기능, 특이한 제출 버튼              |
| WordPress       | CMS                    | 게시글·미디어·사용자 관리     | 콘텐츠 편집 UI 및 사용자 권한                  |

## III. Web Application 별 탐색 분석

### 종합 분석
| Web Application 특징         | 대표 앱                           | 주요 탐색 과제              | SpiderSapien의 접근                     |
| -------------------------- | ------------------------------ | --------------------- | ------------------------------------ |
| Multi-step Workflow        | **HotCRP**, Kanboard, Leantime | 이전 상태를 완료해야 다음 기능에 접근 | Recurrent Crawling, LLM Form Solving |
| Complex Form               | DokuWiki, Kanboard             | 유효한 입력값 및 검증 조건 해결    | LLM Form Solving                     |
| Non-semantic UI            | **Piwigo**, Nextcloud          | 비표준 클릭 요소 발견          | Runtime Element Discovery            |
| Broad & Shallow Structure  | osCommerce                     | 넓게 분포한 기능 탐색          | DFS 유사 전략의 한계 확인                     |
| Simple Function Structure  | **TinyFileManager**            | 정상 경로 및 오류 경로 탐색      | ZAP과 상호보완적 접근                        |
| **State Destruction** Risk | **Piwigo**                     | 위험한 관리 작업 실행 방지       | 위험 Form 탐지 및 상태 복구 필요                |
-> Web Application 구조에 따라 유리 / 불리한 탐색 전략이 달라짐


### 3-1. HotCRP

논문 제출부터 심사 및 평가까지 학술대회의 전체 심사 절차를 관리하는 시스템
- Multi-Step Workflow 처리 중요함.
- 주요 기능: 논문 제출, 심사위원 배정, 리뷰 작성, 리뷰 선호도 관리, 평가 결과 관리

![[Screenshot 2026-10-27 at 3.55.00 PM.png]]

#### 웹 탐색 흐름

HotCRP 논문 제출 -> 심사위원 배정 -> 리뷰 작성 과정
- Paper Submission 이 완료돼야 후속 기능에 접근 가능한 구조
- SpiderSapien 의 Recurrent Crawlling, LLM Form Solving 필요

#### 탐색 결과

**SpiderSapien Depth 4, YuraScanner Depth 3**
	*Depth 2: single action after the home page 로도 접근 가능*
	*Depth 3: deep application functionality 확인 가능*
	*Depth 4: SpiderSapien 만 도달*
- **YuraScanner 의 Single-pass Task Solving 한계 확인가능**

=> State Dependency 가 존재하는 Web App.에서 반복 탐색의 중요성 확인 가능. 

### 3-2. Piwigo

사진을 계층적인 앨범 구조로 관리, 파일 속성 및 갤러리 접근 권한을 설정할 수 있음
- 주요 기능: 사진 업로드, 앨범·태그 관리, 메타데이터 편집, 공개 범위 및 사용자 권한 설정.
- Non-semantic Elements 처리 중요
- State Destruction 발생

![[Screenshot 2026-10-27 at 4.43.53 PM.png]]

#### 웹 특징

- HTML `label` 요소로 버튼 구현 (non-semantic element)
	- 기존 semantic element 방식의 탐지 한계 존재
- jQuery 전역 event handler 사용 (상위 body에 연결됨)
-> SpiderSapien 의 `cursor`, `tabindex` 기반 탐지 장점

#### State Destruction

**개념**
: Scanner가 Web App을 탐색하는 과정에서 되돌릴 수 없는 프로그램 상태(irrecoverable program state) 를 생성하는 것
- 정상적인 탐색을 방해, 불가능하게 함. Web App 자체를 망가뜨림. 
- ex: SpiderSapien이 Piwigo 에서 애플리케이션 업데이트 가능 실행한 사례

#### SpiderSapien의 state destruction 발생 이유

- Piwigo의 전체 애플리케이션을 업데이트하려다가 실행 환경을 망가뜨림. 복구할 수 없는 상태가 만들어짐 
	(상세한 과정, 논문에 기재되어있지 않음.)

- SpiderSapien, Element discovery - Crawling strategy - LLM Form Solving 반복 과정에서 탐색 가치가 높은 버튼이 실제로는 '계정 삭제, 설정 변경' 등을 실행하는 버튼일 수 있기 때문이다. 
	- 유효한 세션과 입력을 사용한 정상 HTTP request 여도 항상 안전한 것은 아님 (traffic 생성에 필요한 환경 자체를 변경/ 파괴할 수 있음)
	- 위험한 action을 사전에 탐지/ 방지해야 함

유사한 사례: YuraScanner, 자신의 사용자 계정 삭제

### 3-3. TinyFileMananger

단일 PHP 파일 기반으로 구현되는 가벼운 웹 파일 관리자
- 주요 기능: 파일 업로드·다운로드, 파일·폴더 생성, 이름 변경, 압축, 편집, 삭제, 사용자별 접근 제어

![[Pasted image 20261027170442.png]]

#### TinyFM 에서 ZAP Code Coverage 가 높은 이유

파일 생성·수정·삭제 등 비교적 단순한 기능 구조의 Web Application
- SpiderSapien 의 유효한 form input 및 CSRF Token 처리
- ZAP 의 HTTP Parameter Fuzzing으로 오류 경로 탐색
	-> 잘못된 CSRF Token 관련 Server-Side 오류 처리 코드 실행하게 됨
	- 정상적인 사용자 행동 Intended Code Path 이 아니라, 비정상 입력으로 유발되는 Unintended Code Path 실행하는 경우 비중 높음

![[Screenshot 2026-10-27 at 5.13.34 PM.png]]

(출처: SpiderSapien, Fig. 3, p.8.)\