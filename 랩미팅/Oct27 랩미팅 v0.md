## 1. SpiderSapien - Web Application 분석

**Web Application**
- open source web application. client-side 기능 존재, 현대적 SPA(Single Page Application)/ 동적 UI 존재, PHP application (server-side code coverage 측정)
- 선정 기준: 인기도(popularity), 관련 선행 연구 포함

*We modify the applications to help scanners automatically authenticate, either by instrumenting the authentication function or by simulating an automatic login.
저자들은 스캐너들이 자동으로 인증할 수 있도록 애플리케이션의 인증 함수를 수정하거나 자동 로그인을 시뮬레이션했다.

따라서 HotCRP의 성능 평가를 해석할 때 SpiderSapien이 복잡한 로그인 문제까지 스스로 해결한 것으로 이해하면 안 된다. 연구의 초점은 인증 이후 애플리케이션의 깊은 기능을 얼마나 잘 탐색하는지에 있다.
*
##### Web App. 별 특징

| Application     | 평가에 사용된 version | FrontEnd Framework | verified XSS (by SpiderSapien) | 선행 연구                                                                                                                                                                                        |
| --------------- | --------------- | ------------------ | ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| DokuWiki        | `2024-02-06b`   | jQuery             | 0건                             | EvoCrawl [9], Atropos [36]                                                                                                                                                                   |
| HotCRP          | `9588ab0`       | jQuery             | 1건                             | Black Widow [8], Dahse와 Holz의 정적 분석 연구 [28], EvoCrawl [9], Atropos [36]                                                                                                                      |
| Kanboard        | `1.2.40`        | jQuery             | 1건                             | EvoCrawl [9], Atropos [36]                                                                                                                                                                   |
| Leantime        | `3.3.3`         | Bootstrap, jQuery  | 2건                             | YuraScanner [10]                                                                                                                                                                             |
| Nextcloud       | `33.0.0.16`     | jQuery, Vue.js     | 0건                             | Atropos [36]                                                                                                                                                                                 |
| osCommerce      | `4.14.63493`    | Bootstrap, jQuery  | 19건                            | Black Widow [8], SynthDB [40], Dahse와 Holz의 정적 분석 연구 [28], intention-driven scanner [26]                                                                                                     |
| Piwigo          | `14.3.0`        | jQuery             | 5건                             | Spider-Scents [19], jÄk [5], Atropos [36]                                                                                                                                                    |
| TinyFileManager | `2.6`           | Bootstrap, jQuery  | 1건                             | 논문 표에 선행 연구 없음                                                                                                                                                                               |
| WordPress       | `6.6.2`         | jQuery, React      | 3건                             | Black Widow [8], SynthDB [40], Enemy of the State [3], Spider-Scents [19], jÄk [5], SoK: State of the Krawlers [11], WebFuzz [33], EvoCrawl [9], Atropos [36], intention-driven scanner [26] |

## 1. Web Application의 주요 기능 및 특성

|Application|종류|주요 기능 및 특징|출처|
|---|---|---|---|
|DokuWiki|Wiki / CMS|Wiki 문서 작성·편집, 문서 이력 관리, 사용자 접근 권한, 확장 플러그인|[P] Appendix F, [O] DokuWiki|
|HotCRP|Conference Management|논문 제출, 심사위원 배정, 논문 리뷰, 평가 결과 및 권한 관리|[P] Section IV-E, [O] HotCRP|
|Kanboard|Project Management|Kanban Board, 프로젝트·작업 생성, 작업 상태 변경, Drag & Drop, 모달 폼|[P] Section III-A, [O] Kanboard|
|Leantime|Project Management|프로젝트 계획, 목표·마일스톤, 작업·하위 작업 관리, 아이디어 및 일정 관리|[P] Appendix B, [O] Leantime|
|Nextcloud|Collaboration Platform|파일 업로드·공유, 문서 공동 편집, 사용자별 접근 권한, 협업 도구|[P] Section I, [O] Nextcloud|
|osCommerce|E-commerce|상품 관리, 쇼핑카트, 주문 및 결제, 온라인 스토어 관리|[P] Section V-D, [O] osCommerce|
|Piwigo|Photo Gallery|사진 업로드, 앨범·태그 관리, 사진 메타데이터, 접근 권한 및 갤러리 설정|[P] Section III-A, [O] Piwigo|
|TinyFileManager|File Manager|파일 업로드·다운로드, 파일 편집·삭제, 폴더 관리, 압축 및 해제|[P] Appendix K, [O] TinyFileManager|
|WordPress|CMS / Blogging|게시글·페이지 작성, 미디어 관리, 댓글, 사용자 권한, 테마 및 플러그인|[P] Appendix F, [O] WordPress|

논문에서 사용한 버전 및 프레임워크는 기존 표에 작성한 대로 Appendix F, Table VIII–IX에 제시되어 있다.

#### 기능별 Web App 분류

## 2. Web Application별 크롤링 관점의 특징

아래 표는 단순한 기능 목록을 넘어서, Scanner가 어떤 사용자 행동을 수행해야 애플리케이션의 기능을 탐색할 수 있는지를 정리한 것이다.

|Application|UI 및 Workflow 특징|크롤링 관점의 핵심 분석|
|---|---|---|
|DokuWiki|Wiki 문서 및 설정 폼. 경로의 실제 존재 여부 등 서버 측 입력 검증이 존재|단순히 올바른 형식의 입력을 생성하는 것만으로는 복잡한 폼을 통과하지 못할 수 있음 [P]|
|HotCRP|논문 제출 이후 리뷰 배정 및 리뷰 기능이 열리는 다단계 Workflow|이전 단계의 데이터 및 상태가 다음 기능의 접근 가능 여부를 결정함 [P]|
|Kanboard|동적으로 등장하는 모달 폼, 프로젝트·작업 생성, Drag & Drop|모달 표시 상태, 클릭 순서, 복잡한 폼 입력이 탐색의 핵심 [P]|
|Leantime|프로젝트 생성 후 작업·마일스톤 등 관련 데이터를 관리하는 구조|유효한 프로젝트·작업 생성 폼을 해결해야 추가 기능에 접근 가능 [P]|
|Nextcloud|파일·문서·사용자를 대상으로 한 협업 UI, 다양한 동적 상호작용|비표준 클릭 요소가 많이 발견된 앱. 복잡한 클라이언트 측 기능의 탐색 대상 [P][I]|
|osCommerce|상품·주문·상점 관리 등 광범위한 기능|깊이보다 넓이가 큰 탐색 공간으로, BFS 계열 탐색이 유리할 수 있음 [P]|
|Piwigo|`label` 태그로 구현한 버튼과 jQuery 전역 이벤트 처리|HTML 태그나 개별 이벤트 리스너만 검사하면 실제 클릭 가능한 요소를 놓침 [P]|
|TinyFileManager|비교적 얕은 파일 조작 기능, 여러 제출 버튼을 가진 폼|첫 번째 버튼이 취소 버튼인 사례. 기본값을 활용하는 단순 탐색 전략도 효과적일 수 있음 [P]|
|WordPress|게시글 작성·편집, 관리자 메뉴, 미디어·사용자 관리|콘텐츠 작성과 상태 변경 요청, 역할별 접근 권한을 평가하기 좋은 환경 [O][I]|

핵심 관찰: SpiderSapien의 개선 효과를 설명하는 것은 단순히 특정 프레임워크(jQuery, React 등)의 사용 여부가 아니다. 특히 State Dependency, Dynamic UI, Non-semantic Elements, Form Validation이라는 네 가지 특성이 연구에서 반복적으로 중요하게 나타난다. 논문 Section II–III 및 Appendix B에서 이를 직접 다룬다

논문 자체가 구체적인 UI·폼 사례를 설명하는 부분은 Piwigo의 비표준 `label` 조작 요소, Kanboard의 모달과 복잡한 폼, HotCRP의 논문 제출 뒤 열리는 리뷰 기능입니다. 

논문에서 SpiderSapien에 특히 유리했던 앱들은 대체로 **사용자에게는 분명한 조작 요소지만 HTML 의미나 이벤트 리스너만으로는 찾기 어려운 UI**, 또는 **여러 단계를 거쳐야 드러나는 기능과 복잡한 폼**을 포함합니다. 다만 앱별 성과가 UI 구조만으로 결정된 것은 아니며, 탐색 전략·LLM의 입력 생성·실행 시간과 무작위성도 영향을 줍니다.

### 3.2. HotCRP — 학술대회 논문 심사 관리

![Rebuttal Phase | ICCAD 2026](https://images.openai.com/static-rsc-4/7Cqia1hUToB9eP0MCDmAD1khI41wzOvtxC7X_XCHICB7AruB8aTVVLebTa3T24YFX5k4rPXMo7BQnoF6CGQMlKus47nNR-Q32HE-aNVuRySfjCrbZ5OjdZkkXC_leZTmA6by-444JI-wSxvkyUUebXLLaIUEyEIzmwzeAM0WQzc?purpose=inline)

주요 기능: 논문 제출, 심사위원 배정, 리뷰 작성, 리뷰 선호도 관리, 평가 결과 관리.

HotCRP는 논문 제출부터 심사 및 평가까지 학술대회의 전체 심사 절차를 관리하는 시스템이다.

![](https://www.google.com/s2/favicons?domain=https://hotcrp.com&sz=32)

hotcrp.com

SpiderSapien 관점 [P]

HotCRP의 가장 중요한 특징은 기능 사이의 State Dependency(상태 의존성) 이다.

Paper Submission

논문 제출 완료

Review Assignment

제출된 논문에 심사위원 배정

Paper Review

실제 리뷰 페이지 접근 및 작성

SpiderSapien은 이러한 상태 의존성을 해결해 리뷰 페이지까지 도달했다. 반면 YuraScanner는 논문 제출을 완료하지 못해 이후 열리는 리뷰 기능을 놓쳤다.

논문의 상태 그래프에서 SpiderSapien은 121개 상태에 도달했으며, ZAP은 23개 상태에 도달했다. 단, 이는 논문에서 정의한 상태 분석 지표에 따른 수치다.

출처: SpiderSapien, Section IV-E, pp.9–11, Table III, Figure 5

### 3.7. Piwigo — 사진 및 앨범 관리


![Piwigo 2.10.0 | Release note](https://images.openai.com/static-rsc-4/XuLY7U33Zn0HZgqbT8ecvGfyUWtOK-VxGWMccutHauL0AoZtq88K_Uk8SfPgxE4k15QkESuDHKsJoyiKVp4UzgY0SHmT0POH8OxWNWIbvhrjadpSGq7Ge8Nz9lAjCdAyGtYF4FmR0-W_gZrxZETpmO6mlzzuY3yoSGEfuXZhA34?purpose=inline)

주요 기능: 사진 업로드, 앨범·태그 관리, 메타데이터 편집, 공개 범위 및 사용자 권한 설정.

Piwigo는 사진을 계층적인 앨범 구조로 관리하며, 파일 속성 및 갤러리 접근 권한을 설정할 수 있다.

SpiderSapien 관점 [P]

Piwigo는 SpiderSapien의 Non-semantic Interactable Element Discovery를 대표하는 사례다.

- 버튼처럼 보이는 요소가 실제로는 HTML `label` 태그로 구현된다.
    
- jQuery 이벤트 핸들러가 개별 요소가 아닌 상위 `body`에 연결된다.
    
- 따라서 HTML 태그와 요소별 이벤트 리스너만 이용하는 스캐너는 클릭 가능한 요소를 놓칠 수 있다.
    
- SpiderSapien은 CSS `cursor`, `tabindex` 등의 런타임 신호를 통해 이러한 요소를 발견한다.
    

반복 평가에서는 애플리케이션 업데이트를 실행해 State Destruction이 발생하기도 했다.

출처: SpiderSapien, Section III-A, p.4, Appendix B, p.15 및 Section V-C, p.12

### 3.8. TinyFileManager — 웹 기반 파일 관리자

![簡易ファイルアップローダ「Tiny File Manager」を Docker で起動する - Sig9 Memo v4.0](https://images.openai.com/static-rsc-4/XhVBc0oI9zY4G6gER1Knvs0pg0vHcpTyK9MuUrIuunCMuWF2LTGLB_6oiLvMAt57OamHlrOPQXZnPSjRdDc32P_BDY63oa_i5U46GWKRY7klCnouAgxR7UHujpJ3JrAT0VgU0sMaJGI25eSQ18O0LqxYD_DCgnW74VI8A8dSuUs?purpose=inline)

주요 기능: 파일 업로드·다운로드, 파일·폴더 생성, 이름 변경, 압축, 편집, 삭제, 사용자별 접근 제어.

단일 PHP 파일 기반으로 구현되는 가벼운 웹 파일 관리자다.

![](https://www.google.com/s2/favicons?domain=https://tinyfilemanager.github.io&sz=32)

tinyfilemanager.github.io+1

SpiderSapien 관점 [P]

- 기능이 비교적 단순하고 상태 깊이가 얕은 편이다.
    
- 일부 폼에서 첫 번째 버튼이 제출이 아니라 취소 버튼이다.
    
- SpiderSapien의 LLM은 올바른 Submit Button을 선택하는 데 도움을 준다.
    
- 반면 ZAP은 기본값을 활용하고 불필요한 필드를 건드리지 않는 휴리스틱을 통해 일부 상태에 더 잘 도달했다.
    
- ZAP이 발견한 잘못된 CSRF 토큰 관련 오류 경로가 서버 측 코드 커버리지를 높이기도 했다.
    

출처: SpiderSapien, Section IV-E, p.10, Section V-B, p.12 및 Appendix B, p.15.



| 애플리케이션              | SpiderSapien에 유리하게 작용한 구조·상황                                                                                                                                                                                     | 평가 결과와 해석                                                                                                                                                                                                                                                           |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Piwigo**          | 버튼처럼 보이지만 실제로는 `label` 요소인 조작부가 있고, 이벤트 핸들러가 요소 자체가 아니라 jQuery의 전역 핸들러에 연결된 사례가 논문에 설명됩니다. SpiderSapien은 태그 이름이나 요소별 이벤트 리스너에만 의존하지 않고 브라우저의 `cursor`, `tabindex`, 가시성 같은 런타임 신호를 사용하므로 이런 비표준 조작부를 발견할 수 있었습니다. | 논문은 Piwigo의 `label` 버튼을 기존 요소 탐지 방식의 ablation이 놓쳤고, 그 결과 폼 생성 및 XSS 탐색도 제한됐다고 설명합니다. SpiderSapien은 Piwigo에서 XSS 5건을 보고했습니다. 다만 반복 실행에서는 애플리케이션 업데이트 기능을 실행해 상태를 망가뜨렸고, 그 실행에서는 XSS 발견도 줄었습니다. 따라서 Piwigo는 새 요소 탐지의 장점을 잘 보여주는 동시에, 위험한 상태 변경을 통제해야 한다는 한계도 드러냅니다.   |
| **Kanboard**        | 논문은 프로젝트 관리 흐름의 예로 버튼 클릭 후 모달 폼이 나타나고, 모달 안의 요소를 먼저 처리해야 하는 상황을 설명합니다. 모달이 열린 뒤 배경 요소를 잘못 클릭하면 폼이 닫힐 수 있으므로, 현재 보이고 실제로 조작 가능한 요소를 우선하는 전략이 유리합니다.                                                               | 폼에는 표준 HTML의 `type="number"`나 정규식으로 표시되지 않은 숫자 입력 검증이 있었고, LLM 폼 해결은 이런 입력을 추론하는 데 도움이 됐습니다. 논문은 복잡한 폼을 일찍 해결해야 하는 앱으로 Kanboard를 들며, LLM을 제거한 ablation에서는 프로젝트와 작업을 만들지 못해 커버리지가 크게 낮아졌다고 설명합니다. SpiderSapien은 Kanboard에서 XSS 1건을 발견했고, 논문은 해당 취약점이 이후 수정됐다고 보고합니다. |
| **HotCRP**          | 논문에서 중요한 병목은 리뷰 기능이 논문 제출 이후에야 나타나는 다단계 의존성입니다. 즉, 표면적인 링크 탐색만으로는 리뷰 페이지에 도달하기 어렵고, 제출 폼을 성공적으로 완료한 다음 새로 드러난 상태를 다시 탐색해야 합니다.                                                                                   | SpiderSapien의 반복적 크롤링 루프와 LLM 폼 해결은 논문 제출 뒤의 리뷰 기능까지 이어지는 데 도움이 됐습니다. 저자들은 SpiderSapien이 HotCRP에서 스캐너들이 발견한 상태를 모두 찾았고, 깊이 4의 상태 중에는 SpiderSapien만 도달한 상태가 있었다고 보고합니다. 이는 단일 패스 방식의 작업 목록이 제출 후에 열리는 기능을 놓칠 수 있다는 논문의 설명과도 맞닿아 있습니다.                                |
| **Leantime**        | 프로젝트 관리 앱으로, 논문은 복잡한 폼을 일찍 해결해야 하는 사례로 Leantime을 듭니다. LLM을 제거하면 프로젝트·작업 생성이 막혀 탐색이 제한될 수 있습니다.                                                                                                                   | SpiderSapien은 본 평가에서 Leantime의 XSS 2건을 발견했지만, 반복 실행에서는 9건을 발견했습니다. 추가된 7건은 같은 취약 폼에서 나왔고, 한 실행에서는 사용자명 변경 뒤 LLM이 폼을 위험하다고 판단해 건너뛴 반면 다른 실행에서는 폼을 먼저 처리해 취약점을 찾았습니다. 이는 폼 처리 순서와 모델의 위험 판정, 탐색의 무작위성이 결과에 영향을 줄 수 있음을 보여줍니다.                                         |
| **TinyFileManager** | 이 앱은 다수 기능이 비교적 얕고 넓게 펼쳐져 있어, 깊이 우선에 가까운 SpiderSapien의 탐색 전략이 항상 유리하지는 않았습니다. 또한 폼에서 첫 번째 버튼이 제출이 아니라 취소인 특이한 사례가 있었고, LLM을 이용해 올바른 제출 버튼을 고르는 것이 도움이 됐습니다.                                                      | SpiderSapien은 XSS 1건을 찾았지만, Arachni는 표에서 3건을 보고했습니다. 다만 저자들은 Arachni의 보고 중 일부가 공유 payload 재사용에 따른 오탐일 가능성을 지적하고 수동 검증 결과 10건 중 3건만 확인했다고 설명합니다. 이 앱은 SpiderSapien의 장점만이 아니라, 간단한 휴리스틱이나 폭넓은 탐색이 더 잘 맞는 경우도 있음을 보여줍니다.                                               |
| **osCommerce**      | 이 앱은 기능이 얕고 넓게 분포해 있어 깊이 우선에 가까운 전략보다 제한 시간 안에 넓게 훑는 탐색이 유리할 수 있습니다. 논문은 이 특성이 SpiderSapien의 전략에 불리하게 작용했다고 분석합니다.                                                                                               | XSS 결과도 단순히 SpiderSapien 우세라고 요약하기 어렵습니다. SpiderSapien은 osCommerce에서 19건을 찾았지만 YuraScanner는 24건을 찾았으며, 이는 SpiderSapien의 일반적인 장점이 앱의 구조와 탐색 범위에 따라 달라질 수 있음을 보여줍니다.                                                                                                  |

### 종합 해석

가장 직접적인 이점은 **Piwigo처럼 비표준 HTML 요소와 전역 이벤트 처리에 의존하는 UI**에서 나타납니다. 이 경우 SpiderSapien의 런타임 기반 요소 탐지가 태그 목록이나 요소별 이벤트 리스너에 의존하는 접근보다 적합합니다.

반면 **Kanboard와 HotCRP처럼 폼을 성공적으로 통과해야 다음 상태가 열리는 앱**에서는 LLM 폼 해결과 반복 탐색이 핵심입니다. 저자들의 ablation 결과에서도 LLM 폼 해결과 요소 탐지를 각각 제거하면 평균 커버리지가 감소했으며, 복잡한 폼을 초기에 해결해야 하는 앱에서 LLM의 기여가 두드러졌습니다.

다만 이 결과를 “특정 프레임워크가 SpiderSapien에 유리했다”고 단정하기는 어렵습니다. 평가 앱 대부분은 jQuery를 사용하고 일부는 Bootstrap, Vue.js, React도 포함하지만, 논문은 프레임워크별 성능을 분리해 비교하지 않았습니다. 따라서 더 정확한 결론은 **프레임워크 이름 자체보다, 비표준 조작 요소·가려짐·다단계 상태·폼 검증 같은 상호작용 특성이 성능 차이를 설명하는 데 더 직접적인 근거**라는 것입니다.

## 4. 특징별 Web Application 분류

연구 보고서에서는 아래와 같이 애플리케이션을 교차 분류하면 SpiderSapien과 ZAP의 차이를 더욱 명확하게 설명할 수 있다.

|주요 탐색 과제|대표 Web Application|근거 및 핵심 특성|
|---|---|---|
|Multi-step Workflow|HotCRP, Kanboard, Leantime|앞선 작업이나 제출이 완료돼야 이후 기능 접근 가능|
|Complex Form Validation|DokuWiki, Kanboard, Leantime|입력 형식뿐 아니라 서버 상태, 값의 유효성 등을 검증|
|Dynamic UI Interaction|Kanboard, Piwigo|모달·클릭 가능 요소·이벤트 처리 방식으로 인해 동적 탐색 필요|
|Non-semantic Elements|Piwigo, Nextcloud, osCommerce|표준 HTML 의미만으로 발견하기 어려운 상호작용 요소|
|Broad Exploration Surface|osCommerce|많은 기능이 얕고 넓게 분포|
|Relatively Shallow Functions|TinyFileManager|파일 조작 기능이 비교적 얕고 단순|
|Content Editing / Management|DokuWiki, WordPress, Piwigo|문서·게시글·사진 등 사용자 생성 콘텐츠를 다룸|
|Permissions / Role-dependent Functions|HotCRP, WordPress, Nextcloud|사용자 역할·권한에 따라 이용 가능한 기능이 달라짐|

이 분류에서 마지막 두 행은 애플리케이션의 일반 기능을 기준으로 한 분류이며, 모든 기능에 대한 SpiderSapien의 탐색 성공을 의미하지 않는다.

애플리케이션별 Non-semantic Interactable Elements

SpiderSapien Appendix I, Table XI, p.18

![[애플리케이션별 Non-semantic Interactable Elements.png]]

---

### SpiderSapien vs. ZAP 코드 커버리지에 따른 웹사이트 특징

| 웹사이트            | SpiderSapien vs ZAP | 특징                          |
| --------------- | ------------------- | --------------------------- |
| HotCRP          | +406.66%            | 복잡한 다단계 Workflow            |
| Kanboard        | +83.45%             | 프로젝트·작업 생성 등 상태 의존 기능       |
| Piwigo          | +308.16%            | 비표준 HTML 클릭 요소              |
| TinyFileManager | -0.97%              | 상대적으로 단순한 기능, ZAP의 오류 경로 탐색 |
*출처: SpiderSapien, Table XII, p.19. 수치는 ZAP 대비 코드 커버리지 개선율이며, 전체 기능 탐색 성공률과 동일한 지표는 아님*


## 2. HotCRP Web Application 과 State Destruction

#### State Destruction
: Scanner가 Web App을 탐색하는 과정에서 irrecoverable program state 생성하는 것.  
	정상적인 탐색을 방해, 불가능하게 함. Web App 자체를 망가뜨림. 
- ex: SpiderSapien이 Piwigo 에서 애플리케이션 업데이트 가능 실행한 사례
- 비슷한 사례: YuraScanner, delete their user in the web application
*SpiderSapien p.12, Section V-C. State Destruction*

#### Piwigo Web App.

 구체적으로 무엇이 망가졌는가?

논문은 SpiderSapien이 Piwigo의 전체 애플리케이션을 업데이트하려다가 실행 환경을 망가뜨렸으며, 복구할 수 없는 상태가 만들어졌다고 설명한다.

#### 왜 SpiderSapien은 이러한 행동을 방지하지 못했을까?

핵심은 실행 가능한 UI 동작과 안전하게 실행해도 되는 UI 동작이 다르다는 것이다.

SpiderSapien은 크게 세 가지 과정을 수행한다.

1. Element Discovery: 브라우저에서 클릭하거나 입력할 수 있는 요소를 찾는다.
    
2. Crawling Strategy: 아직 수행하지 않은 동작, 현재 활성화된 요소, 입력 요소 등을 우선한다.
    
3. LLM Form Solving: 폼에 적합한 값을 생성하고 제출한다.
    

이 과정에서는 탐색 가치가 높은 버튼이 실제로는 계정 삭제, 설정 변경, 애플리케이션 업데이트를 실행하는 버튼일 수 있다.
#### 다른 State Destruction 사례

|애플리케이션 / 스캐너|실행된 동작|결과|
|---|---|---|
|Piwigo / SpiderSapien|전체 애플리케이션 업데이트|애플리케이션이 망가져 이후 탐색에 지장 발생|
|타 웹 앱 / YuraScanner|자신의 사용자 계정 삭제|이후 계정 기반 탐색에 필요한 사용자 상태 상실|
|DokuWiki / SpiderSapien|현재 사용자 제거 시도|위험한 동작을 차단하여 상태 파괴 예방|

DokuWiki의 경우는 오히려 SpiderSapien의 위험한 동작 회피 기능이 성공한 사례다.

출처: Section V-C, p.12.

SpiderSapien.pdf

연구적으로 중요한 의미: 정상적인 HTTP 요청이라고 해서 항상 안전한 것은 아니다. 유효한 세션과 입력을 사용하더라도 `Delete Account`, `Update Application` 같은 요청은 이후 트래픽 생성에 필요한 환경 자체를 변경하거나 파괴할 수 있다.

#### HotCRP Web App.
다단계 workflow 필요한 web app.
Login -> Paper SUbmission -> Review Assignment => Paper Review
- SpiderSapien, Paper Review 까지 도달했으나 YuraScanner, paper submission 완료하지 못해 이후 기능들 놓침

#### 2.2. 실제 사용자 Workflow

하나의 논문이 심사를 받기까지의 흐름을 예로 들어보자.

① Paper Submission

Author: 제목·초록 입력, 논문 PDF 업로드 및 제출

② Review Assignment

Chair: 제출된 논문에 심사위원 배정

③ Paper Review

Reviewer: 논문 검토, 평가 작성 및 리뷰 제출

④ Decision

Chair: 심사 결과 종합 및 채택 여부 결정

이것은 공식 매뉴얼에 따른 대표적인 운영 흐름이다. 실제 학회 설정에 따라 단계가 달라질 수 있고, 일부 리뷰는 별도 배정 없이 허용될 수도 있다.

특히 논문을 제출하는 Author와 심사위원을 배정하는 Chair, 리뷰를 작성하는 Reviewer는 일반적으로 서로 다른 역할이라는 점이 중요하다.

### 실제 논문 제출 폼 예시

![Submission Guidelines - Description Logics Workshop 2026](https://images.openai.com/static-rsc-4/SNlwEEPCtEvMzi8fn4e0JZy--QMnFYZrWSudE3beMUXV6ekLYb8YVBO6ZyU6z_aZ1OQx2iwaauUzApZinm9eoaXtJr-KUu52nWF9pdQRXht8Bcl_9us-iJV3Mx_rIF1RNZRP9xmWr4Rr-tY7PZ16x4LRtqt87QVbtJxA-BkNEFI?purpose=inline)

[dl-2026.github.io](https://dl-2026.github.io/submissions/?utm_source=chatgpt.com)

HotCRP 기반 DL 2026 학술대회의 논문 제출 UI 사례. SpiderSapien 실험 환경의 스크린샷은 아니다.

이와 같은 제출 폼에서는 제목(Title), 초록(Abstract), 저자(Authors), PDF 파일, 이해충돌(Conflict of Interest) 등의 데이터를 입력한다. 실제 필수 항목은 학회별 설정에 따라 달라질 수 있다.

![](https://www.google.com/s2/favicons?domain=https://hotcrp.com&sz=32)

hotcrp.com+1

## 2.3. 왜 HotCRP는 Web Scanner에게 어려운가?

단순한 게시판에서는 로그인 후 게시글 목록을 탐색하고 글을 클릭하는 것만으로도 상당수 기능에 접근할 수 있다.

반면 HotCRP는 이전 작업이 성공해야 이후 탐색할 수 있는 기능이 증가한다.

|상태|Scanner가 수행해야 하는 작업|실패 시 결과|
|---|---|---|
|Paper Submission|유효한 논문 정보와 파일을 제출|논문에 의존하는 후속 기능을 탐색하기 어려움|
|Review Assignment|제출된 논문에 리뷰어를 배정하는 기능에 접근|해당 리뷰 배정 흐름을 탐색할 수 없음|
|Paper Review|리뷰 페이지 접근 및 리뷰 폼 작성|리뷰 저장·제출 기능을 충분히 탐색하지 못함|

SpiderSapien 논문 Figure 5에서 확인되는 가장 중요한 차이는 다음과 같다.

SpiderSapien

Depth 4

YuraScanner

Depth 3

ZAP

Depth 2

논문 Table III의 최대 상태 깊이. 막대는 깊이 4를 기준으로 표현한 것이며, 코드 커버리지 비율은 아니다.

YuraScanner는 논문 제출 자체를 완료하지 못했고, 제출 뒤에 열리는 여러 배정 기능을 놓쳤다. 반면 SpiderSapien은 실제 Paper Review 페이지까지 접근했다.