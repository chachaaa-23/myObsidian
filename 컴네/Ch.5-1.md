📍 Chapter 5. Network Layer: Control Plane > 1. introduction (슬라이드 p.4–10)

출처: 교수님 강의 PPT _Network Layer: Control Plane (Part 1)_, p.4–10. 인용문은 PPT의 영어 원문이고, 각 **풀이**는 그 문장을 이해하기 위한 설명이다. p.3·7·11은 로드맵으로, p.7에서 routing protocols로 넘어간다.

## 1. 이 중간 주제의 큰 흐름 (Big Picture)

Chapter 4에서는 라우터가 받은 패킷을 **어느 출력 포트로 보낼지** 처리하는 data plane을 보았다. Chapter 5는 그 전달에 쓰는 경로와 forwarding table을 **어떻게 결정하는지**에 해당하는 control plane으로 이동한다. PPT는 먼저 각 라우터가 경로 결정에 참여하는 방식과 원격 controller가 테이블을 설치하는 방식을 비교한다. 이어서 좋은 경로란 무엇인지 묻고, 네트워크를 **라우터와 링크의 그래프**로 표현한 뒤, 뒤에서 배울 link state와 distance vector를 분류한다.

## 2. 소주제별 PPT 원문 인용 및 개념 풀이

### ▸ Network-layer functions — p.4

> **PPT 원문:** “forwarding: move packets from router’s input to appropriate router output”
> 
> “routing: determine route taken by packets from source to destination”

**풀이:** 이전 장에서 배운 두 기능을 다시 구분한다. **Forwarding**은 한 라우터에 도착한 패킷을 올바른 출력 포트로 내보내는 **data plane**의 기능이다. **Routing**은 패킷이 출발지부터 목적지까지 어느 경로를 거칠지 결정하는 **control plane**의 기능이다. 여행에 비유하면 경로를 정하는 일과 각 교차로에서 방향을 선택하는 일이 구분되는 셈이다.

> **PPT 원문:** “Two approaches to structuring network control plane:”
> 
> “per-router control (traditional)”
> 
> “logically centralized control (software defined networking)”

**풀이:** 같은 경로 결정 문제를 **누가 맡느냐**에 따라 두 방식으로 구분한다. 첫째는 각 라우터가 제어에 참여하는 전통적 방식이고, 둘째는 SDN에서 논리적으로 중앙화된 제어를 이용하는 방식이다. 여기서 ‘logically centralized’라는 PPT 표현은 제어 기능의 **논리적 배치**를 가리킨다. 서버가 물리적으로 반드시 한 대여야 한다는 뜻으로 넓혀 해석하지 않는다.

### ▸ Per-router control plane — p.5

> **PPT 원문:** “Individual routing algorithm components in each and every router interact in the control plane”

**풀이:** **각 라우터에 routing algorithm의 구성 요소**가 있고, 이들이 control plane에서 서로 상호작용한다. 그림에서 라우터마다 control plane과 data plane이 구분되어 있다. 이 방식에서는 라우터들이 경로 결정을 위해 서로 정보를 주고받고, 각자의 data plane은 도착한 패킷을 전달한다. ‘각자 정보를 교환하며 길을 정하는 사람들’에 비유할 수 있다.

### ▸ Software-Defined Networking (SDN) control plane — p.6

> **PPT 원문:** “Remote controller computes, installs forwarding tables in routers”

**풀이:** **remote controller가 forwarding table을 계산해서 라우터들에 설치**한다. 라우터의 data plane은 설치된 테이블을 이용해 패킷을 출력 포트로 보낸다. 그림은 control plane 쪽의 **Remote Controller**와 장비 쪽의 **CA**를 함께 표시한다. p.5와 비교할 때 기억할 점은 **테이블 계산·설치의 주체**가 바뀌었다는 것이다.

|비교|p.5의 per-router control|p.6의 SDN control|
|---|---|---|
|PPT의 주체|“Individual routing algorithm components in each and every router”|“Remote controller”|
|PPT의 동작|라우터의 구성 요소들이 상호작용|controller가 forwarding tables를 계산·설치|
|패킷 전달|각 라우터의 data plane|각 라우터의 data plane|

### ▸ Routing protocols — p.8

> **PPT 원문:** “Routing protocol goal: determine ‘good’ paths (equivalently, routes), from sending hosts to receiving host, through network of routers”
> 
> “path: sequence of routers packets traverse from given initial source host to final destination host”
> 
> “‘good’: least ‘cost’, ‘fastest’, ‘least congested’”
> 
> “routing: a ‘top-10’ networking challenge!”

**풀이:** **Path**는 패킷이 송신 호스트부터 수신 호스트까지 가는 동안 **차례로 지나가는 라우터들의 순서**다. Routing protocol은 그중 ‘좋은’ 경로를 정하려고 한다. PPT가 제시하는 ‘좋음’의 예는 **cost가 작음**, **빠름**, **혼잡이 적음**이다. 서로 다른 목적을 좋은 경로의 기준으로 삼을 수 있으므로, 다음 슬라이드는 경로의 비용을 숫자로 나타내는 방법을 소개한다. ‘top-10’이라는 표현은 routing을 어려운 네트워킹 과제로 강조한다.

### ▸ Graph abstraction: link costs — p.9

> **PPT 원문:** “graph: G = (N,E)”
> 
> “N: set of routers = { u, v, w, x, y, z }”
> 
> “E: set of links = { (u,v), (u,x), (v,x), (v,w), (x,w), (x,y), (w,y), (w,z), (y,z) }”
> 
> “ca,b: cost of direct link connecting a and b”
> 
> “e.g., cw,z = 5, cu,z = ∞”

**풀이:** 네트워크를 **그래프**로 바꾼다. 라우터는 점인 **node**, 라우터를 직접 잇는 연결은 **link**다. `N`은 라우터의 집합이고 `E`는 직접 연결된 라우터 쌍의 집합이다. `c_{a,b}`는 a와 b 사이 **직접 링크의 비용**이다. PPT의 예에서 w와 z 사이 직접 링크 비용은 5이고, u와 z 사이에는 직접 링크가 없으므로 비용을 무한대(`∞`)로 표시한다.

> **PPT 원문:** “cost defined by network operator: could always be 1, or inversely related to bandwidth, or inversely related to congestion”

**풀이:** 비용은 장비가 자동으로 정하는 단 하나의 고정된 값이 아니다. PPT에 따르면 **운영자가 정하며**, 모든 링크를 1로 놓거나, bandwidth·congestion과 반대 방향으로 관계를 갖도록 정할 수 있다. 따라서 이후 ‘가장 비용이 작은 경로’라는 표현을 볼 때 **어떤 기준으로 링크 비용을 정했는지**가 먼저 중요하다.

### ▸ Routing algorithm classification — p.10

> **PPT 원문:** “global or decentralized information?”
> 
> “global: all routers have complete topology, link cost info”
> 
> “‘link state’ algorithms”

**풀이:** **Link state**는 라우터들이 네트워크의 전체 연결 형태와 링크 비용을 알고 있다는 전제에서 경로를 계산하는 쪽이다. p.9의 전체 그래프를 각 라우터가 알고 있는 상황을 떠올리면 된다.

> **PPT 원문:** “decentralized: iterative process of computation, exchange of info with neighbors”
> 
> “routers initially only know link costs to attached neighbors”
> 
> “‘distance vector’ algorithms”

**풀이:** **Distance vector**는 각 라우터가 처음에는 **자신과 직접 연결된 이웃까지의 비용만** 알고, 이웃과 정보를 주고받으며 계산을 반복하는 쪽이다. 전체 지도를 처음부터 갖기보다 이웃의 소식을 듣고 자신의 경로 판단을 갱신하는 모습이다. 실제 계산 절차와 예제는 다음 중간 주제의 슬라이드에서 나온다.

> **PPT 원문:** “How fast do routes change?”
> 
> “dynamic: routes change more quickly” / “periodic updates or in response to link cost changes”
> 
> “static: routes change slowly over time”

**풀이:** PPT는 **정보를 어떻게 얻느냐**에 더해 **경로가 얼마나 빠르게 바뀌느냐**라는 분류 기준도 제시한다. Dynamic은 주기적 갱신이나 링크 비용 변화에 반응해 경로가 더 빠르게 바뀌는 경우이고, static은 시간이 지나도 경로가 천천히 바뀌는 경우다. 이 기준은 위의 global/decentralized 기준과 구분해서 읽는다.

## 3. 수식 및 핵심 메커니즘 해부

### 그래프와 링크 비용 — p.9

**PPT에 적힌 형태를 수식으로 옮기면:**

$$\[ G=(N,E) \]\[ N=\{u,v,w,x,y,z\} \]\[ E=\{(u,v),(u,x),(v,x),(v,w),(x,w),(x,y),(w,y),(w,z),(y,z)\} \]\[ c_{a,b}=\text{a와 b를 직접 연결하는 링크의 비용} \]\[ c_{w,z}=5,\qquad c_{u,z}=\infty \]$$

| 기호                 | PPT에서의 의미                | 단위                     |
| ------------------ | ------------------------ | ---------------------- |
| `G`                | 라우터와 링크를 나타내는 그래프        | 없음                     |
| `N`                | 라우터의 집합                  | 없음                     |
| `E`                | 직접 연결된 라우터 쌍, 즉 링크의 집합   | 없음                     |
| `u, v, w, x, y, z` | 예제의 라우터                  | 없음                     |
| `a, b`             | 임의의 두 라우터                | 없음                     |
| `c_{a,b}`          | a와 b의 직접 링크 비용           | PPT는 특정 물리 단위를 지정하지 않음 |
| `5`                | w와 z 사이 링크에 붙인 비용 값      | PPT는 단위를 지정하지 않음       |
| `∞`                | u와 z의 직접 링크가 없음을 나타내는 비용 | 숫자 단위가 아님              |

**의미 풀이:** p.8의 ‘좋은 경로’를 비교하려면 각 **직접 링크**에 비용이 있어야 한다. 그래프를 지나가는 경로들을 비교할 수 있도록 만든 숫자가 비용이다. PPT는 이 슬라이드에서 **경로의 총비용을 구하는 별도의 식을 아직 제시하지 않는다**. 어떤 링크에 비용 1을 붙일지, bandwidth·congestion을 어떻게 반영할지는 운영자의 비용 정의에 달려 있다.

### 두 방식의 처리 흐름 — p.4–6

|방식|control plane|data plane|
|---|---|---|
|Per-router|각 라우터의 routing algorithm 구성 요소들이 상호작용|패킷 헤더를 보고 출력 포트로 forwarding|
|SDN|Remote controller가 forwarding tables를 계산·설치|설치된 테이블에 따라 forwarding|

## 4. 흐름 정리 및 다음 연결고리

이번에는 **누가 경로와 forwarding table을 결정하는지**, **좋은 경로를 무엇으로 비교하는지**, **라우터·링크를 어떤 그래프로 나타내는지**를 배웠다. 다음 중간 주제인 **routing protocols**에서는 이 그래프와 링크 비용을 바탕으로 **link state와 distance vector가 실제로 경로를 계산하는 과정**을 따라간다.

📍 Chapter 5. Network Layer: Control Plane > 2. routing protocols (슬라이드 p.12–42)
## 1. 이 중간 주제의 큰 흐름 (Big Picture)

앞 절에서 좋은 경로를 선택하려면 네트워크를 라우터와 링크의 그래프로 보고 링크 비용을 비교해야 한다고 배웠다. 이번에는 **link state(LS)**가 전체 연결 정보로 출발지에서 각 목적지까지의 최소 비용 경로를 계산하는 방법을 먼저 본다. 이어서 **distance vector(DV)**가 이웃이 알려 준 비용만 이용해 자신의 예상 비용을 반복 수정하는 방법을 본다. 마지막에는 링크 비용이 변할 때 두 방법이 보이는 특성과 계산·메시지 비용, 오류 전파를 비교한다.

## 2. 소주제별 PPT 원문 인용 및 개념 풀이

### ▸ Dijkstra’s link-state routing algorithm — p.12

> **PPT 원문:** “centralized: network topology, link costs known to all nodes”
> 
> “accomplished via ‘link state broadcast’”
> 
> “all nodes have same info”

**풀이:** Dijkstra 계산의 출발 조건은 **각 라우터가 전체 연결 구조와 각 링크 비용을 알고 있다**는 것이다. PPT는 이를 link state broadcast를 통해 달성한다고 설명한다. 여기서 `centralized`는 **계산에 필요한 정보가 전체적으로 모여 있다는 분류**다. 앞 절에서 본 한 대의 SDN controller가 모든 경로를 계산한다는 뜻으로 읽지 않는다.

> **PPT 원문:** “computes least cost paths from one node (‘source’) to all other nodes”
> 
> “gives forwarding table for that node”
> 
> “iterative: after k iterations, know least cost path to k destinations”

**풀이:** 출발 라우터를 하나 정해 그 라우터에서 다른 라우터들까지 **최소 비용 경로**를 계산한다. 반복할 때마다 목적지 하나의 최소 비용이 확정되며, 결과는 **그 출발 라우터의 forwarding table**을 만드는 데 사용된다.

> **PPT 원문 — notation:** “cx,y: direct link cost from node x to y; = ∞ if not direct neighbors”
> 
> “D(v): current estimate of cost of least-cost-path from source to destination v”
> 
> “p(v): predecessor node along path from source to v”
> 
> “N': set of nodes whose least-cost-path definitively known”

**풀이:** `c_{x,y}`는 **바로 연결된 링크**의 비용이고, `D(v)`는 아직 바뀔 수 있는 **출발지→v 비용의 현재 추정치**다. `p(v)`는 그 경로에서 v에 **바로 앞서 오는 라우터**다. `N'`에 들어온 노드는 출발지에서 그 노드까지의 최소 비용이 **확정**되었다. `∞`는 이 문맥에서 직접 연결되지 않은 경우다.

### ▸ Dijkstra’s link-state routing algorithm — p.13

> **PPT 원문:** “N' = {u} /* compute least cost path from u to all other nodes */”
> 
> “if v adjacent to u ... then D(v) = cu,v ... else D(v) = ∞”
> 
> “find w not in N' such that D(w) is a minimum”
> 
> “add w to N'”
> 
> “update D(v) for all v adjacent to w and not in N' : D(v) = min ( D(v), D(w) + cw,v )”
> 
> “until all nodes in N'”

**풀이:** 출발지 u만 확정 집합에 넣고, **직접 연결된 이웃**의 비용을 먼저 기록한다. 그중 현재 비용이 가장 작은 노드 w를 확정한다. 그리고 w를 거쳐 가면 더 싸지는 이웃 v가 있는지 검사해 `D(v)`와 `p(v)`를 갱신한다. 모든 노드가 확정될 때까지 반복한다. 이는 **가장 싼 것으로 알려진 다음 노드 하나를 확정 → 그 노드를 경유하는 새 길을 비교**하는 과정이다.

### ▸ Dijkstra’s algorithm: an example — p.14–15

> **PPT p.14 원문:** “find a not in N' such that D(a) is a minimum”
> 
> “add a to N'”
> 
> “update D(b) for all b adjacent to a and not in N' : D(b) = min ( D(b), D(a) + ca,b )”

**풀이:** p.14의 `a,b`는 임의 노드 이름으로, p.13의 `w,v`와 같은 절차다. 예제 그래프에서 u의 초기 이웃 비용은 `D(x)=1`, `D(v)=2`, `D(w)=5`이고, y·z는 직접 연결되지 않았다. 먼저 x를 확정한 뒤 x를 경유해 y까지 **2**, w까지 **4**라는 경로를 찾는다. 다음 y를 확정하면 w의 비용을 **3**, z의 비용을 **4**로 낮춘다. 그림에서는 비용이 같은 후보가 있으면 한쪽을 선택해 다음으로 진행한다.

|단계|최소 비용이 확정된 `N'`|이 단계에서 읽을 변화|
|--:|---|---|
|0|`{u}`|직접 이웃 `x=1`, `v=2`, `w=5`; `y,z=∞`|
|1|`{u,x}`|x를 거쳐 `y=2`, `w=4`|
|2|`{u,x,y}`|y를 거쳐 `w=3`, `z=4`|
|3|`{u,x,y,v}`|v도 확정. 나머지 추정치 검사|
|4|`{u,x,y,v,w}`|w도 확정. z가 남음|
|5|`{u,x,y,v,w,z}`|모든 목적지까지 최소 비용 확정|

> **PPT p.15 원문:** “resulting least-cost-path tree from u”
> 
> “resulting forwarding table in u”
> 
> “route from u to v directly” / “route from u to all other destinations via x”

**풀이:** p.14에서 계산한 `p(v)`를 역으로 따라가면 **u를 뿌리로 하는 최소 비용 경로 트리**를 만들 수 있다. 그 트리에서 u의 **첫 번째 이동**만 뽑아 forwarding table을 만든다. PPT의 표는 **v로 가는 출력 링크 `(u,v)`**, **x·y·w·z로 가는 출력 링크 `(u,x)`**를 보여준다. 목적지까지의 전체 경로와 현재 라우터의 다음 출력 링크를 구분해야 한다.

### ▸ Dijkstra’s algorithm: another example — p.16

> **PPT 원문:** “construct least-cost-path tree by tracing predecessor nodes”
> 
> “ties can exist (can be broken arbitrarily)”

**풀이:** 두 번째 그래프에서는 `N'`가 **`u → uw → uwx → uwxv → uwxvy → uwxvyz`**로 자란다. 초기 직접 비용은 v=7, w=3, x=5이고 y·z는 아직 `∞`다. w가 확정되면 v의 비용이 **6 via w**, y의 비용이 **11 via w**로 바뀐다. x의 확정 뒤에는 z까지 **14 via x**가 보이고, v를 거치면 y가 **10 via v**, 이어 y를 거치면 z가 **12 via y**가 된다. `p(v)` 같은 선행 노드를 거꾸로 추적하여 경로 트리를 완성한다. 비용이 동일한 후보끼리 **tie**가 생기면 PPT는 임의로 하나를 선택할 수 있다고 적는다.

### ▸ Dijkstra’s algorithm: discussion — p.17

> **PPT 원문:** “each of n iteration: need to check all nodes, w, not in N'”
> 
> “n(n+1)/2 comparisons: O(n2) complexity”
> 
> “more efficient implementations possible: O(nlogn)”

**풀이:** 단순 구현에서는 매 반복마다 아직 확정되지 않은 노드를 훑어서 최소 추정 비용을 찾는다. PPT는 비교 횟수를 `n(n+1)/2`, 계산 복잡도를 `O(n²)`라고 쓴다. 더 효율적인 구현으로 `O(n log n)`도 가능하다고 언급한다.

> **PPT 원문:** “each router must broadcast its link state information to other n routers”
> 
> “O(n) link crossings to disseminate a broadcast message from one source”
> 
> “each router’s message crosses O(n) links: overall message complexity: O(n2)”

**풀이:** 계산 비용 외에, **모든 라우터가 동일한 링크 정보를 얻는 데 드는 통신 비용**도 있다. 한 라우터의 방송을 퍼뜨리는 데 `O(n)`의 링크 통과가 들고, 이런 메시지를 각 라우터가 보내므로 전체 메시지 복잡도를 PPT는 `O(n²)`로 나타낸다.

### ▸ Dijkstra’s algorithm: oscillations possible — p.18

> **PPT 원문:** “when link costs depend on traffic volume, route oscillations possible”
> 
> “routing to destination a, traffic entering at b, c, d with rates 1, e (<1), 1”
> 
> “link costs are directional, and volume-dependent”
> 
> “Solution” — “Not all routers run the LS algorithm at the same time”

**풀이:** 그림에서는 b·c·d에서 들어온 트래픽이 a를 향하며, 링크 비용은 **방향과 트래픽 양**에 따라 변한다. 모두가 현재 비용을 보고 경로를 바꾸면 해당 경로에 트래픽이 쏠려 비용이 다시 바뀌고, 다음 계산에서 다른 경로로 이동하는 일이 반복될 수 있다. 이를 **route oscillation**이라고 한다. PPT는 모든 라우터가 LS 알고리즘을 **동시에 실행하지 않기**를 해결 방안으로 제시한다. 그림의 `e`는 1보다 작은 트래픽률이고, 링크에 붙은 `1+e`, `2+e` 등의 값은 변화한 비용이다. 각 화살표의 전체 값을 외워 계산하기보다 **경로 변경 → 부하 변경 → 비용 변경 → 경로 재변경**의 순서를 먼저 이해하면 된다.

### ▸ Distance vector algorithm / Bellman-Ford equation — p.20

> **PPT 원문:** “Based on Bellman-Ford (BF) equation (dynamic programming)”
> 
> “Let Dx(y): cost of least-cost path from x to y.”
> 
> “Dx(y) = minv { cx,v + Dv(y) }”
> 
> “min taken over all neighbors v of x”

**풀이:** x에서 y로 갈 때 먼저 갈 수 있는 곳은 **x의 이웃 v 중 하나**다. ‘x→v 직접 링크 비용’과 ‘v가 알려 준 v→y 비용’을 더한 값들을 비교하고 가장 작은 것을 택한다. 즉 **어느 이웃을 첫 번째 홉으로 선택할까?**를 계산하는 식이다. 링크 비용과 경로 비용은 같은 비용 단위를 쓴다. PPT는 물리적 단위를 고정하지 않는다.

### ▸ Bellman-Ford Example — p.21

> **PPT 원문:** “Du(z) = min { cu,v + Dv(z), cu,x + Dx(z), cu,w + Dw(z) }”
> 
> “= min {2 + 5, 1 + 3, 5 + 3} = 4”
> 
> “node achieving minimum (x) is next hop on estimated least-cost path to destination (z)”

**풀이:** u가 z로 가려면 이웃 v·x·w 중 하나로 먼저 보내야 한다. v 쪽은 `2+5=7`, x 쪽은 `1+3=4`, w 쪽은 `5+3=8`이다. 최솟값 4를 주는 **x가 next hop**이 된다. 이웃이 보고한 값 `D_v(z)=5`, `D_x(z)=3`, `D_w(z)=3`을 u의 직접 링크 비용과 **더해** 비교한다.

### ▸ Distance vector algorithm — p.22–23

> **PPT 원문:** “from time-to-time, each node sends its own distance vector estimate to neighbors”
> 
> “under minor, natural conditions, the estimate Dx(y) converge to the actual least cost dx(y)”
> 
> “when x receives new DV estimate from any neighbor, it updates its own DV using B-F equation”
> 
> “Dx(y) ← minv{cx,v + Dv(y)} for each node y ∊ N”

**풀이:** 각 라우터는 여러 목적지까지 자신의 예상 비용을 목록으로 만들어 **이웃에게 보낸다**. 이웃이 보낸 목록이 오면 Bellman-Ford 식으로 자기 값을 다시 계산한다. PPT는 일정한 조건 아래에서 추정치 `D_x(y)`가 실제 최소 비용 `d_x(y)`로 **수렴**한다고 설명한다.

> **PPT p.23 원문:** “iterative, asynchronous: each local iteration caused by: local link cost change; DV update message from neighbor”
> 
> “distributed, self-stopping: each node notifies neighbors only when its DV changes”
> 
> “no notification received, no actions taken!”

**풀이:** 계산은 모두가 동시에 시작하는 고정된 한 차례가 아니라 **자기 링크의 비용 변화** 또는 **이웃의 갱신 메시지**가 들어올 때 일어난다. 재계산 결과 자기 DV가 바뀌었다면 이웃에게 보내고, 바뀌지 않았다면 더 퍼뜨리지 않는다. 따라서 할 일이 없어지면 통지도 멈춘다.

> **PPT의 각 노드 처리 순서:** “wait for (change in local link cost or msg from neighbor)” → “recompute DV estimates using DV received from neighbor” → “if DV to any destination has changed, notify neighbors”

### ▸ Distance vector: example / Distance vector example: iteration — p.24–31

> **PPT p.24 원문:** “All nodes have distance estimates to nearest neighbors (only)”
> 
> “A few asymmetries: missing link; larger cost”
> 
> “All nodes send their local distance vector to their neighbors”

**풀이:** `a`부터 `i`까지 9개 노드 그림에서 `t=0`에는 각 노드가 **자기 자신과 직접 이웃** 정도만 안다. 직접 연결되지 않은 목적지의 비용은 `∞`다. PPT는 누락된 링크와 더 큰 비용의 링크를 일부 넣었다. 예를 들어 a는 `D_a(a)=0`, `D_a(b)=8`, `D_a(d)=1`, 그 밖의 목적지는 처음에 `∞`로 표시된다.

> **PPT p.25–30 원문:** “receive distance vectors from neighbors” → “compute their new local distance vector” → “send their new local distance vector to neighbors”

**풀이:** p.25–27은 `t=1`에 **받기·계산하기·보내기**를 애니메이션처럼 나누어 보여주고, p.28–30은 `t=2`의 다음 반복을 보여준다. p.29에서는 새 경로 비용 `2`가 나타난다. p.31의 **“… and so on”**은 이런 반복이 계속됨을 뜻한다. DV는 이웃을 한 번씩 거치며 더 먼 목적지에 대한 정보를 알게 된다.

### ▸ Distance vector example: computation — p.32–36

> **PPT p.32 원문:** “b receives DVs from a, c, e”
> 
> **PPT p.33 원문:** “b receives DVs from a, c, e, computes:”

**풀이:** b의 직접 이웃은 a·c·e이고 링크 비용은 각각 **8·1·1**이다. 따라서 b는 각 목적지까지의 비용을 **a 경유, c 경유, e 경유**의 세 후보로 비교한다. 예를 들어 d로 가는 후보는 `8+1=9`(a 경유), `∞`(c 경유), `1+1=2`(e 경유)이므로 **`D_b(d)=2`**다. f와 h도 e 경유로 **2**, g·i는 이 시점에 **∞**다. a=8, c=1, e=1은 직접 이웃 경로가 유지된다.

> **PPT p.34 원문:** “c receives DVs from b”
> 
> **PPT p.35 원문:** “c receives DVs from b computes:”
> 
> “Dc(a) = min{cc,b+Db(a}} = 1 + 8 = 9”
> 
> “Dc(e) = min{cc,b+Db(e)} = 1 + 1 = 2”

**풀이:** c는 그림에서 b와 직접 연결되어 있으므로 **c→b 비용 1 + b가 알려 준 목적지 비용**으로 업데이트한다. 따라서 a까지 9, e까지 2라는 새 경로를 알 수 있다. p.35에는 **계산 줄과 아래 DV 요약의 값이 일부 맞지 않는 부분**이 있다. 예컨대 계산 줄에는 `D_c(d)=1+∞=∞`, `D_c(e)=1+1=2`라고 쓰였는데 같은 슬라이드의 하단 요약에는 d=2, e=∞로 표시된다. 이 경우 그림의 요약 값을 계산의 검증된 결과로 외우지 말고 **인접 이웃의 보고값을 더해 재계산하는 원리**를 따른다.

> **PPT p.36 원문:** “e receives DVs from b, d, f, h”
> 
> “Q: what is new DV computed in e at t=1?”

**풀이:** 이번에는 e가 이웃 **b·d·f·h**의 DV를 받아 같은 방식으로 계산하는 질문이다. e와 네 이웃 사이의 링크 비용이 모두 1인 그림을 따르면, `D_e(a)=1+D_d(a)=2`, `D_e(c)=1+D_b(c)=2`, `D_e(g)=1+D_d(g)=2` 또는 `1+D_h(g)=2`, `D_e(i)=1+D_f(i)=2` 또는 `1+D_h(i)=2`다. 직접 이웃 b·d·f·h는 각각 비용 1, 자기 자신은 0이다. p.36에 표시된 이웃 DV들의 일부 **표 머리글은 복사된 듯 다른 노드 기호로 적혀** 있으므로 값과 연결 그림을 기준으로 읽는다.

### ▸ Distance vector: another example — p.37–38

> **PPT p.37 원문:** “Dx(y) = min{cx,y + Dy(y), cx,z+ Dz(y)} = min{2+0 , 7+1} = 2”
> 
> “Dx(z) = min{cx,y+ Dy(z), cx,z+ Dz(z)} = min{2+1 , 7+0} = 3”

**풀이:** 노드 x·y·z 사이 직접 링크 비용이 **x–y=2, y–z=1, x–z=7**이다. 처음 x가 아는 z까지의 직접 비용은 7이지만, y가 `D_y(z)=1`을 알려 주면 **x→y→z 비용은 2+1=3**임을 알게 된다. 반면 y에 대해서는 x→y 직접 비용 2가 x→z→y의 7+1보다 작다. p.38은 노드들이 계속 정보를 주고받아 x의 벡터가 `[0,2,7]`에서 `[0,2,3]`으로, z의 x까지 비용은 7에서 3으로 바뀌고 더 이상 변화가 없어지는 모습을 표로 보여준다.

### ▸ Distance vector: state information diffusion — p.39

> **PPT 원문:** “Iterative communication, computation steps diffuses information through network”

|시각|PPT가 표시하는 c의 초기 상태 정보의 영향 범위|
|---|---|
|`t=0`|c만 알고 있음|
|`t=1`|1홉 떨어진 b에 전달·영향 가능|
|`t=2`|b뿐 아니라 a, e까지 2홉 범위|
|`t=3`|d, f, h까지 3홉 범위|
|`t=4`|g, i까지 4홉 범위|

**풀이:** PPT 그림의 `t`는 이 반복 예제를 읽기 위한 **단계 표기**다. 이웃에게만 정보를 보내므로 멀리 있는 라우터가 알기까지 여러 번의 통신과 계산이 필요하다. 한 번에 모든 노드가 c의 정보를 공유하지 않는다는 점이 LS의 전체 정보 가정과 다르다.

### ▸ Distance vector: link cost changes — p.40

> **PPT 원문:** “good news travels fast”
> 
> “t0: y detects link-cost change, updates its DV, informs its neighbors.”
> 
> “t1: z receives update from y, updates its table, computes new least cost to x, sends its neighbors its DV.”
> 
> “t2: y receives z’s update, updates its distance table. y’s least costs do not change, so y does not send a message to z.”

**풀이:** x–y 링크의 비용이 **50에서 1로 낮아지는** 그림이다. y는 좋은 경로를 발견해 z에게 알리고, z는 x까지의 비용을 갱신한다. 이후 y는 z의 보고를 받아도 더 나은 자신의 값이 생기지 않으므로 **추가 통지를 하지 않는다**. PPT의 원칙은 **“node detects local link cost change” → “updates routing info, recalculates local DV” → “if DV changes, notify neighbors”**다.

### ▸ Distance vector: link cost changes — p.41

> **PPT 원문:** “bad news travels slow” – “count-to-infinity problem”
> 
> “y sees direct link to x has new cost 60, but z has said it has a path at cost of 5. So y computes ‘my new cost to x will be 6, via z’”

**풀이:** 이번에는 x–y 직접 링크 비용이 **1에서 60으로 증가**한다. z가 이전에 알린 “나는 x까지 비용 5”라는 정보는 사실 **z→y→x**라는 옛 경로에 의존했다. 그런데 y는 그 내부 경로를 모르고 **z를 거쳐 x에 6으로 갈 수 있다**고 믿는다. z도 y가 알린 6을 믿고 7로 갱신한다. 이 두 노드의 추정치는 **6 → 7 → 8 → 9 → …**처럼 점점 커진다. 이웃이 알고 있다고 말한 길이 다시 자신을 거친다는 사실을 모르는 데서 생기는 문제다.

> **PPT 원문:** “Possible simple solutions is Poisoned reverse, but it’s not perfect”
> 
> “see text for solutions. Distributed algorithms are tricky!”

**풀이:** PPT는 **Poisoned reverse**를 가능한 간단한 대응으로 언급하지만 완전하지 않다고 명시한다. 이 슬라이드는 그 세부 절차를 설명하지 않으므로 1회독에서는 **비용 증가가 이웃 사이에 천천히 알려지는 원인**을 이해하면 된다.

### ▸ Comparison of LS and DV algorithms — p.42

|PPT 비교 기준|Link state(LS)|Distance vector(DV)|
|---|---|---|
|**message complexity**|“n routers, O(n2) messages sent”|“exchange between neighbors; convergence time varies”|
|**speed of convergence**|“O(n2) algorithm, O(n2) messages”; “may have oscillations”|“convergence time varies”; “may have routing loops”; “count-to-infinity problem”|
|**robustness**|“router can advertise incorrect link cost”; “each router computes only its own table”|“DV router can advertise incorrect path cost”; “each router’s table used by others: error propagate thru network”|

**풀이:** LS는 모두가 링크 정보를 알아야 하므로 전체에 정보를 알리는 메시지 비용이 있다. DV는 이웃 사이의 교환으로 시작하지만 수렴 시간은 상황에 따라 달라지고, 비용 상승 시 count-to-infinity가 생길 수 있다. 오류가 있는 라우터에 대해서 LS는 **잘못된 링크 비용을 광고할 수 있지만 각 라우터가 자신의 테이블을 계산**한다. DV에서는 **잘못 알린 경로 비용이 다른 라우터들의 테이블 계산에 사용되어 퍼질 수 있다**. PPT는 “I have a really low cost path to everywhere”라는 거짓 광고를 통한 **black-holing**도 예로 든다.

## 3. 수식 및 핵심 메커니즘 해부

### 3-1. Dijkstra의 기호와 갱신식 — p.12–13

**PPT 원형:**

$\[ N'=\{u\} \]\[ D(v)=c_{u,v}\quad\text{if }v\text{ adjacent to }u; \qquad D(v)=\infty\quad\text{otherwise} \]\[ D(v)=\min\bigl(D(v),D(w)+c_{w,v}\bigr) \]$

|기호|PPT 기준 의미|단위|
|---|---|---|
|`u`|이번 계산의 출발 노드|없음|
|`v, w`|목적지·이번에 최소 비용으로 확정할 노드|없음|
|`N'`|출발지로부터 최소 비용 경로가 확정된 노드들의 집합|없음|
|`c_{u,v}`, `c_{w,v}`|두 노드 사이 직접 링크의 비용|운영자가 정한 링크 비용 단위. PPT는 구체적인 단위를 지정하지 않음|
|`D(v)`, `D(w)`|출발지에서 해당 노드까지의 현재 최소 비용 추정치|링크 비용과 같은 단위|
|`p(v)`|v에 이르는 현재 경로에서 v 바로 앞의 노드|없음|
|`∞`|직접 연결이 없거나 아직 경로를 모름|수치적 단위 없음|

**왜 더하는가:** w까지 오는 경로에 w→v 링크를 **이어서 지나가면** 비용이 `D(w)+c_{w,v}`다. 이미 알고 있던 v까지의 비용 `D(v)`와 비교해서 더 작은 쪽을 남긴다. 값이 갱신되면 v의 선행 노드 `p(v)`도 w로 바뀐다. 이 계산은 **아직 `N'`에 속하지 않은 w의 이웃 v**에 한다.

### 3-2. 계산·방송 비용 — p.17

**PPT 원형:**

$\[ \frac{n(n+1)}{2}\ \text{comparisons}:\quad O(n^2) \]$
$\[ O(n\log n)\quad\text{(more efficient implementations possible)} \]$$\[ O(n)\ \text{link crossings per broadcast};$
$\quad O(n^2)\\text{overall message complexity} \]$

`n`은 라우터 또는 노드 수이고 단위는 **개**다. `n(n+1)/2`는 PPT가 제시한 비교 횟수이며 `O(n²)`는 n이 증가할 때 단순 구현의 비용이 대략 **n의 제곱 규모로 증가**함을 뜻한다. `O(n log n)`은 PPT가 제시한 더 효율적인 구현의 가능성이다. 방송의 `O(n)`은 **한 메시지가 링크를 가로지르는 규모**, 전체 `O(n²)`은 **라우터들이 모두 방송할 때의 규모**다. 이 수치들을 링크의 트래픽률이나 밀리초 단위의 실행 시간으로 바꾸어 읽지 않는다.

### 3-3. Bellman-Ford와 DV 갱신식 — p.20–22

**PPT 원형:**

$\[ D_x(y)=\min_v\{c_{x,v}+D_v(y)\} \]$
$\[ D_x(y)\leftarrow\min_v\{c_{x,v}+D_v(y)\}\quad\text{for each node }y\in N \]$

| 기호        | PPT 기준 의미                             | 단위                      |
| --------- | ------------------------------------- | ----------------------- |
| `x`       | 자기 DV를 계산하는 라우터                       | 없음                      |
| `y`       | 도달하려는 목적지 라우터                         | 없음                      |
| `v`       | x와 직접 연결된 이웃; 최솟값은 **모든 이웃 v**에 대해 계산 | 없음                      |
| `c_{x,v}` | x에서 이웃 v로 가는 직접 링크 비용                 | 링크 비용 단위, PPT에 특정 단위 없음 |
| `D_v(y)`  | 이웃 v가 알려 준 y까지의 추정 비용                 | 같은 비용 단위                |
| `D_x(y)`  | x가 가진 y까지의 추정 비용                      | 같은 비용 단위                |
| `d_x(y)`  | 수렴 뒤의 실제 최소 비용                        | 같은 비용 단위                |
| `N`       | 목적지 노드들의 집합                           | 없음                      |

**왜 이 식인가:** x가 목적지 y로 갈 때 첫 번째 링크는 반드시 **어떤 이웃 v**로 가는 링크여야 한다. 그 첫 링크의 비용과 v가 알고 있는 나머지 비용을 더한다. 최솟값을 만든 v가 **next hop**이다. `D_v(y)`가 줄거나 커지면 x의 선택도 달라질 수 있다.

**PPT p.21의 숫자 그대로:**

\[ D_u(z)=\min\{2+5,\ 1+3,\ 5+3\}=4 \]

v 경유 7, x 경유 4, w 경유 8이므로 **x가 next hop**이다.

### 3-4. DV 계산 예제의 적용 — p.33·35·37·41

**b가 d에 도달하는 p.33 예제:**

\[ D_b(d)=\min\{c_{b,a}+D_a(d),\ c_{b,c}+D_c(d),\ c_{b,e}+D_e(d)\} =\min\{9,\infty,2\}=2 \]

**x가 z에 도달하는 p.37 예제:**

\[ D_x(z)=\min\{c_{x,y}+D_y(z),\ c_{x,z}+D_z(z)\} =\min\{2+1,7+0\}=3 \]

**비용 증가의 p.41 예제:** y는 z가 과거에 알려 준 x까지의 비용 5를 더해 `1+5=6`으로 생각하고, z는 이어서 `1+6=7`로 계산한다. 각자의 보고가 상대방을 거치는 경로에 의존하므로 **6, 7, 8, 9, …**로 증가한다. 여기서 1은 y–z의 직접 링크 비용이다. y–x의 새 직접 비용은 **60**이지만, 처음에는 잘못된 경유 비용이 더 작아 보여 이웃을 선택한다.

**슬라이드 표기 확인:** p.35의 계산식과 결과 표가 불일치한다. 위 원리를 적용할 때는 `D_c(e)=1+1=2` 같은 **계산식의 항과 이웃의 DV**를 우선 확인해야 한다. 이 불일치를 무시한 채 표 전체를 정답으로 암기하면 값이 서로 충돌한다.

## 4. 흐름 정리 및 다음 연결고리

LS는 전체 링크 정보를 공유한 뒤 **각 라우터가 Dijkstra로 자신의 최소 비용 경로를 계산**한다. DV는 이웃의 예상 비용을 받아 **Bellman-Ford로 자신의 값을 반복 갱신**한다. 다음 중간 주제 **intra-ISP routing: OSPF**에서는 실제 인터넷에서 라우터를 AS 단위로 묶어 규모를 관리하고, 이 AS 내부에서 LS 방식을 이용하는 OSPF로 이어진다.

