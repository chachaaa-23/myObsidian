# I. 웹서비스 생성

작업 관리 웹서비스 (기본 CRUD 기능)
- ZAP - Spider Crawling 과 Scanning 을 통한 HTTP traffic 생성 및 한계 확인
- Kanboard, Leantime 과 비슷한 작업 관리 웹 앱
- Piwigo의 비표준 `label` 요소와 event delegate
- HotCRP의 Multi-step workflow

##### 기술 구성
- Frontend: React+TypeScript
- Page, Server API: Vinext의 페이지·API routes
- DB접근: Drizzle ORM 
- 데이터 저장: Cloudflare D1(SQLite) ( `.wrangler/state` 사용한 로컬 DB )

##### 기능 및 흐름
> 작업 목록 → 생성 화면 → 제목·설명·예상 시간·상태 입력 → 저장 → 상세 조회 → 수정 → 삭제

- 작업 검색·상태 필터, 서버 입력 검증, 삭제 전 확인
- 일반 링크·버튼·폼, `type="number"`를 사용하는 기본형
- 작업 생성, 수정 시 저장버튼 `label` , 상위 `form` 에서 이벤트 처리
- button 으로 input modal 열기, 모달 바깥 클릭, 닫기, escape 시 미저장 입력 초기화
- 유효한 입력 확인을 위해 에상 시간 체크 및 서버에서 숫자, 범위, 단위 검증

![[Pasted image 20261031214300.png]]

![[Pasted image 20261031214311.png]]

##### 평가
SpiderSapien 의 개선점 및 평가방식을 바탕으로 ZAP fuzzing 결과 evaluate
	 1) Detect interactable element (non-semantic HTML, 상위 element 나 전역 handler 에서 element interaction 처리)
	2) Interaction order (non-interactable element like hidden button, 화면 위의 또 다른 창) 
	3) LLM-Based form solving (form 제출 이후에만 도달할 수 있는 state)

##### ZAP 의 탐색 한계 확인 가능한 부분
- interactable element 발견 (`label` 요소)
- interaction order (modal 열기- 입력, 저장하기 전에 닫으면 상태 깨짐)
-  유효한 입력 생성 (input field 에 유효한 값을 넣었는지 여부)
- 상태 의존 기능 탐색
- 정상 경로와 오류 경로 탐색 (400 response 여부 확인)

# II. ZAP Crawling, Traffic 생성

![[Pasted image 20261101161721.png]]


# III. ZAP 외부 연동 가능성

