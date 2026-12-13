*attack surface coverage: Yura 논문에서, black-box 환경에서 크롤러가 수집한 고유한 리소스(url, form) 개수 측정

*attack surface characterization(특성화): 해당 form에 도달하기까지 몇번의 action(클릭) 이 수행되었는지 depth

## 1. HotCRP Original Coverage

admin 로그인 상태에서 정상적으로 접근 가능한 url/form 조사.

- SpiderSapien 논문처럼 유효한 admin 계정과 CSRF 토큰 사용한 상태로 측정 진행.
    
    *YuraScanner 논문은 웹사이트의 baseline url/ form 산정하지 않고, 스캐너들이 발견한 것을 비교함
    

#### **측정 방법.**

일반적인 admin 사용자가 접근 가능한 고유 url/from 개수 측정.

- 블랙박스 크롤러(PlayWright)로 URL·폼 후보를 수집하고, 브라우저 동작으로 접근 가능성을 검증한 뒤, 소스코드와 실제 화면을 대조해 기록

Docker 환경에 Nginx, PHP 백엔드, MariaDB로 구성된 HotCRP를 배포하고, 호스트의 루프백 주소(`localhost:8088`)를 통해 접근하여 실험.

PlayWright(브라우저 자동화 라이브러리) 사용해, 웹사이트 돌아다니며 발견한 url/form 기록하는 파이썬 스크립트 활용

**step1. 정상 사용자가 접근 가능한 url/form 후보와 접근 조건 정리**

|역할|방문 URL|form|
|---|---|---|
|관리자|482|1,799|
|일반 로그인 유저|5|4|

- php 코드, js 가 생성하는 ui& request 검색
- 검색 패턴을 regex 형태로 만들고, 파일 목록을 순회하며 비교
- 추출 결과와 실제 라우팅, 권한 코드와 대조

1. 고정된 admin 계정 및 설정에서 브라우저 테스트 진행,

- ghk
- index: 별칭: home  
    signout: 폼 전송 목적지로 관측  
    resetpassword: 정상 진입 조건 확인 필요  
    authorize: 정상 진입 조건 확인 필요  
    api: 정상 진입 조건 확인 필요  
    checkupdates: 정상 진입 조건 확인 필요  
    doc: 다운로드로 관측  
    mergeaccounts: 정상 진입 조건 확인 필요  
    oauth: 정상 진입 조건 확인 필요  
    scorechart: 정상 진입 조건 확인 필요

1. 정상 접근을 검증하고 중복 판정 기준을 적용해서 Original attack surface 측정