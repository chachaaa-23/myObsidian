ZAP 세션 확인하기

```bash
cd ~/Desktop/Sangeun/hotcrp-lab || exit
ZAP=http://127.0.0.1:8090

docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
curl --noproxy '*' -sS -o /dev/null -w 'HotCRP HTTP %{http_code}\n' \
  <http://127.0.0.1:8088/>

# API 키를 사용하던 환경이면 입력하고, 키가 없으면 Enter
read -rsp 'ZAP API key: ' ZAP_API_KEY
echo

zap_view() {
  curl --noproxy '*' -sS --max-time 5 \
    -H "X-ZAP-API-Key: $ZAP_API_KEY" "$ZAP/JSON/$1/"
  echo
}

zap_view core/view/version
zap_view core/view/sessionLocation
zap_view core/view/sites
zap_view context/view/contextList
zap_view ascan/view/scans
```

ZAP daemon 조작 시 ZAP API Key 조회 방법.

```bash
ZAP_API_KEY=$(python3 -c 'import xml.etree.ElementTree as ET; from pathlib import Path; print(ET.parse(Path.home()/".ZAP/config.xml").findtext("./api/key") or "")')
[ -n "$ZAP_API_KEY" ] && echo "API 키 읽음"
```

기존 컨테이너 확인

```bash
docker ps -a --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

기존 컨테이너 3개가 모두 꺼져 있다면, **DB → PHP → 웹서버 순서로 키기**

```
docker start mcnl-hotcrp-db-1
docker start mcnl-hotcrp-php-1
docker start mcnl-hotcrp-web-1
```

실행 상태와 HTTP 응답을 확인.

```
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
curl --noproxy '*' --max-time 10 -sS -o /dev/null -w 'HTTP %{http_code}\n' <http://127.0.0.1:8088/>
```

**`200` 또는 `302`가 나오면 접속 가능한 상태야.** DB가 준비되는 데 시간이 걸릴 수 있으니 `502`가 뜨면 10초 뒤 `curl`을 다시 실행해.

---

## 1. ZAP 각 세션 파일의 의미

|파일|의미|생성 목적|
|---|---|---|
|`hotcrp-auth-session.session`|기본 인증 세션|Browser Based Authentication 및 여러 Spider 실험에 사용|
|`hotcrp-scan4-snapshot.session`|Client Spider Scan 4 백업|중지된 Scan 4와 당시 누적 HTTP History 보존|
|`standard-spider-scan0/.../hotcrp.session`|Standard Spider 실험 세션|Standard Spider Scan 0 결과 저장|
|`client-spider-scan10/.../session-recovery/hotcrp-auth-session.session`|Scan 10 복구용 백업|기존 세션이 비정상 종료되었을 때 복구하기 위해 보존|
|**`client-spider-scan10/.../session-working.u3Lr5N/hotcrp-auth-session.session`**|**Scan 10 복구 작업용 사본**|**원본을 변경하지 않고 ZAP으로 열어 HAR를 추출하기 위한 세션**|

## 2. 지금까지 확인된 주요 실험 결과

|실험|확인된 결과|
|---|---|
|Client Spider Scan 4|약 50% 진행 후 중지, HAR 5,276건 보존|
|**Client Spider Scan 10**|**누적 HAR 20,795건 복구**|
|Scan 10 JS Coverage|35.47% (320,840 / 904,426 Bytes)|
|**Standard Spider Scan 0**|**세션 파일 존재, 세부 Coverage는 별도 확인 필요**|

특히 Scan 10에서는 세션을 복구하는 과정에서 원본을 직접 수정하지 않고 `session-recovery`와 `session-working`으로 나눠 작업했어.

⇒ Client spider : scan 10

⇒ Standard Spider: Scan 0

## 3. `.session` 외에도 중요한 파일들

ZAP Session은 `.session` 파일 하나로 구성되지 않을 수 있어.

|파일|역할|
|---|---|
|`.session`|세션의 기본 파일|
|`.session.data`|HTTP History 등 주요 데이터가 들어 있는 데이터베이스 파일|
|`.session.properties`|세션 관련 속성|
|`.session.script`|세션 관련 스크립트 데이터|
|`.session.lck`|세션 사용 중 잠금 파일|
|`.session.backup`|백업 파일|

주의: `.session`만 복사하거나 삭제하면 데이터가 온전히 보존되지 않을 수 있어. 관련 파일들을 하나의 세트로 관리해야 해.

---

HAR 파일 확인하기

## 1. 이미 저장된 HAR 전체 확인

GPU 서버에서 다음 명령어를 실행해.

```
cd ~/Desktop/Sangeun/hotcrp-lab

find results -type f -iname '*.har' \
  -printf '%TY-%Tm-%Td %TH:%TM | %9s bytes | %p\n' \
  | sort
```

이렇게 하면 저장된 HAR의 날짜, 크기, 경로가 출력돼.

## 2. Spider별 파일만 확인

```
echo "===== Standard Spider ====="
find results/standard-spider-* -type f \
  \( -name '*.har' -o -name '*.session' -o -name '*.json' \) \
  2>/dev/null | sort

echo "===== Client Spider ====="
find results/client-spider-* -type f \
  \( -name '*.har' -o -name '*.session' -o -name '*.json' \) \
  2>/dev/null | sort
```