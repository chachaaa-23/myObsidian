📍 Chapter 5. Network Layer: Control Plane > intra-ISP routing: OSPF (슬라이드 p.3–9)
## 1. 이 중간 주제의 큰 흐름 (Big Picture)

앞에서 배운 LS와 DV는 라우터들이 경로를 계산하는 방법이지만, PPT는 지금까지의 네트워크를 모든 라우터가 같고 구조가 평평한 것으로 단순화했다고 지적한다. 실제 인터넷은 목적지가 매우 많고 각 네트워크가 자체 라우팅을 관리하므로 라우터를 **autonomous system(AS)**으로 묶는다. 이때 **AS 내부**의 경로를 정하는 프로토콜 가운데 OSPF는 LS 정보를 알리고 Dijkstra 알고리즘으로 forwarding table을 계산한다. 마지막에는 하나의 AS 안에서도 영역을 나눠 LS 정보의 전파 범위를 제한하는 **Hierarchical OSPF**를 배운다.

## 2. 소주제별 PPT 원문 인용 및 개념 풀이

### ▸ Making routing scalable — p.3

> **PPT 원문:** “our routing study thus far - idealized”
> 
> “all routers identical”
> 
> “network ‘flat’”
> 
> “… not true in practice”

**쉬운 풀이:** 앞의 LS·DV 그래프 예제에서는 라우터를 같은 종류의 노드로 놓고 전체를 한 장의 평평한 지도로 보았다. 실제 인터넷에 그 모습을 그대로 적용하기 어렵다는 문제 제기다.

> **PPT 원문 — scale:** “billions of destinations”
> 
> “can’t store all destinations in routing tables!”
> 
> “routing table exchange would swamp links!”

**쉬운 풀이:** 목적지가 수십억 개라면 모든 라우터의 표에 목적지를 전부 넣을 수 없고, 그런 표를 서로 교환하는 통신량도 링크에 큰 부담이 된다. PPT가 **라우팅의 규모 문제**를 제기하는 이유다.

> **PPT 원문 — administrative autonomy:** “Internet: a network of networks”
> 
> “each network admin may want to control routing in its own network”

**쉬운 풀이:** 인터넷은 여러 네트워크가 연결된 구조이고, 각 네트워크의 관리자는 자기 네트워크 안의 라우팅을 통제하고 싶어 한다. 따라서 규모뿐 아니라 **관리 주체가 다르다**는 점도 반영해야 한다.

### ▸ Internet approach to scalable routing — p.4

> **PPT 원문:** “aggregate routers into regions known as ‘autonomous systems’ (AS) (a.k.a. ‘domains’)”

**쉬운 풀이:** 여러 라우터를 하나의 **AS**, 즉 관리 영역으로 묶는다. 이후에는 **영역 안에서 경로를 정하는 문제**와 **영역 사이에서 경로를 정하는 문제**로 나눠 생각할 수 있다. 여기서 묶이는 대상은 각 호스트의 IP 인터페이스가 아니라 **라우터들의 라우팅 관리 영역**이다.

> **PPT 원문 — intra-AS (aka ‘intra-domain’):** “routing among within same AS (‘network’)”
> 
> “all routers in AS must run same intra-domain protocol”
> 
> “routers in different AS can run different intra-domain routing protocols”

**쉬운 풀이:** **intra-AS**는 같은 AS 안의 라우터끼리 경로를 정하는 일이다. 한 AS의 라우터들은 같은 내부 라우팅 프로토콜을 실행해야 하지만, **다른 AS**는 자신에게 맞는 다른 내부 프로토콜을 선택할 수 있다. 이것이 앞 페이지의 관리 자율성과 연결된다.

> **PPT 원문 — inter-AS (aka ‘inter-domain’):** “routing among AS’es”
> 
> “gateways perform inter-domain routing (as well as intra-domain routing)”
> 
> “gateway router: at ‘edge’ of its own AS, has link(s) to router(s) in other AS’es”

**쉬운 풀이:** **inter-AS**는 서로 다른 AS 사이의 경로를 다룬다. **gateway router**는 자기 AS의 가장자리에서 다른 AS의 라우터와 연결되며, AS 내부 라우팅과 AS 간 라우팅에 모두 관여한다. 목적지가 자기 AS 밖에 있다면 어떤 gateway를 통해 내보낼지를 알아야 한다.

### ▸ Interconnected ASes — p.5

> **PPT 원문:** “forwarding table configured by intra- and inter-AS routing algorithms”
> 
> “intra-AS routing determine entries for destinations within AS”
> 
> “inter-AS & intra-AS determine entries for external destinations”

**쉬운 풀이:** 그림의 AS1·AS2·AS3 내부에는 각각 자기 AS용 라우팅이 있고, AS 사이에는 inter-AS 라우팅이 연결된다. **내부 목적지**에 대한 표 항목은 AS 내부 경로 계산으로 정한다. **외부 목적지**라면 AS 간 라우팅으로 어느 방향의 AS에 도달할지 알아야 하고, AS 내부 라우팅으로 그 방향의 gateway까지 가는 출력 경로를 정해야 한다. 그래서 외부 목적지의 forwarding table 항목에는 **두 종류의 라우팅 결과**가 함께 쓰인다.

### ▸ Inter-AS routing: a role in intradomain forwarding — p.6

> **PPT 원문:** “suppose router in AS1 receives datagram destined outside of AS1”
> 
> “router should forward packet to gateway router in AS1, but which one?”

**쉬운 풀이:** AS1의 라우터가 외부 목적지의 패킷을 받았다고 하자. AS1에 외부로 이어지는 출구가 여러 개면 **어느 gateway로 향해야 하는지**가 먼저 정해져야 한다. 같은 AS 안에서 패킷을 전달하는 상황에도 AS 간 정보가 필요한 이유다.

> **PPT 원문:** “AS1 inter-domain routing must: 1. learn which destinations reachable through AS2, which through AS3”
> 
> “2. propagate this reachability info to all routers in AS1”

**쉬운 풀이:** 먼저 AS1은 목적지가 **AS2 쪽으로 도달 가능한지, AS3 쪽으로 도달 가능한지**를 배워야 한다. 그다음 이 **도달 가능성 정보(reachability info)**를 AS1의 모든 라우터에 알려야 한다. 그러면 내부 라우터도 외부 목적지의 패킷을 적절한 gateway 쪽으로 전달할 수 있다. 도달 가능성을 실제로 어떤 프로토콜로 배우고 전파하는지는 다음 중간 주제 BGP에서 이어진다.

### ▸ Intra-AS routing: routing within an AS — p.7

> **PPT 원문:** “most common intra-AS routing protocols:”
> 
> “RIP: Routing Information Protocol [RFC 1723]”
> 
> “classic DV: DVs exchanged every 30 secs”
> 
> “no longer widely used”

**쉬운 풀이:** **RIP**는 앞에서 배운 **DV(distance vector)** 계열의 예다. PPT에 따르면 각 라우터의 DV를 **30초마다** 교환하며, 현재 이 강의 자료에서는 널리 쓰이지 않는 프로토콜로 소개한다.

> **PPT 원문:** “EIGRP: Enhanced Interior Gateway Routing Protocol”
> 
> “DV based”
> 
> “formerly Cisco-proprietary for decades (became open in 2013 [RFC 7868])”

**쉬운 풀이:** **EIGRP**도 DV 기반 프로토콜이다. PPT는 오랫동안 Cisco의 독점 방식이었다가 **2013년에 공개**되었다는 이력을 함께 제시한다.

> **PPT 원문:** “OSPF: Open Shortest Path First [RFC 2328]”
> 
> “link-state routing”
> 
> “IS-IS protocol (ISO standard, not RFC standard) essentially same as OSPF”

**쉬운 풀이:** **OSPF**는 LS(link state) 방식의 intra-AS 프로토콜이다. PPT는 **IS-IS**도 OSPF와 본질적으로 비슷한 방식이며, IS-IS는 RFC가 아니라 **ISO 표준**이라는 점을 덧붙인다. 이 페이지의 핵심 구분은 **RIP·EIGRP는 DV 계열, OSPF는 LS 계열**이라는 것이다.

### ▸ OSPF (Open Shortest Path First) routing — p.8

> **PPT 원문:** “‘open’: publicly available”
> 
> “classic link-state”

**쉬운 풀이:** **Open**은 PPT의 표현대로 공개되어 이용 가능한 프로토콜이라는 뜻이다. **Shortest Path First**는 앞에서 살펴본 LS 기반 최단 비용 경로 계산과 이어진다.

> **PPT 원문:** “each router floods OSPF link-state advertisements (directly over IP rather than using TCP/UDP) to all other routers in entire AS”
> 
> “multiple link costs metrics possible: bandwidth, delay”

**쉬운 풀이:** 각 라우터는 자기 링크의 상태 정보를 담은 **link-state advertisement**를 AS의 다른 라우터들에 **flood**한다. `flood`는 한 이웃에게만 보여주고 끝내는 것이 아니라 정보를 차례로 퍼뜨려 **AS 전체의 라우터들이 알게 하는 방식**이다. PPT는 이 광고가 **TCP나 UDP를 이용하지 않고 IP 위에서 직접 전달**된다고 설명한다. 링크의 비용을 정하는 지표로 **대역폭(bandwidth)**이나 **지연(delay)**을 사용할 수 있다.

> **PPT 원문:** “each router has full topology, uses Dijkstra’s algorithm to compute forwarding table”
> 
> “security: all OSPF messages authenticated (to prevent malicious intrusion)”

**쉬운 풀이:** 각 라우터가 광고를 통해 **AS 전체의 연결 구조**를 알면, 지난 중간 주제의 **Dijkstra 알고리즘**으로 자기 forwarding table을 계산한다. PPT는 OSPF 메시지를 인증하여 **악의적인 침입을 막는 것**도 특징으로 적는다.

### ▸ Hierarchical OSPF — p.9

> **PPT 원문:** “two-level hierarchy: local area, backbone.”
> 
> “link-state advertisements flooded only in area, or backbone”
> 
> “each node has detailed area topology; only knows direction to reach other destinations”

**쉬운 풀이:** 큰 AS를 **local area**와 이를 잇는 **backbone**의 두 수준으로 나눈다. LS 광고를 자기 **area 안 또는 backbone 안**에서만 퍼뜨리므로 각 노드는 **자기 area의 상세한 연결 구조**를 알고, 다른 area의 목적지는 **어느 방향으로 가야 하는지**를 안다. p.8의 ‘entire AS에 광고’라는 기본 OSPF 설명을 이 계층 구조에서의 **광고 범위**로 구체화한 페이지다.

> **PPT 원문 — area border routers:** “‘summarize’ distances to destinations in own area, advertise in backbone”

**쉬운 풀이:** **area border router**는 자신의 area 안에 있는 목적지들의 거리를 **요약**해서 backbone에 알리는 경계 역할을 한다. 모든 다른 area의 내부 연결 정보를 세세히 알리는 대신 도달 방향을 알리는 흐름과 연결된다.

> **PPT 원문 — local routers:** “flood LS in area only”
> 
> “compute routing within area”
> 
> “forward packets to outside via area border router”

**쉬운 풀이:** **local router**는 자기 area에서 LS 정보를 퍼뜨리고, 그 area 안의 경로를 계산한다. 목적지가 area 밖이면 패킷을 **area border router**를 거쳐 보낸다.

> **PPT 원문 — backbone router:** “runs OSPF limited to backbone”
> 
> **PPT 원문 — boundary router:** “connects to other ASes”

**쉬운 풀이:** **backbone router**는 backbone에서 OSPF를 실행하는 라우터다. **boundary router**는 다른 **AS**와 연결된다. 따라서 **area border**는 같은 AS 안에서 local area와 backbone 사이를 잇는 경계이고, **boundary router**는 이 AS와 다른 AS 사이의 연결을 맡는 경계다.

## 3. 수식 및 핵심 메커니즘 해부

이 중간 주제 p.3–9에는 새로운 수식이 제시되지 않는다. OSPF는 앞 중간 주제에서 배운 **Dijkstra의 최소 비용 경로 계산**을 AS 내부에 적용한다. PPT의 순서대로 동작을 연결하면 다음과 같다.

|순서|PPT에서 설명하는 동작|무슨 문제를 해결하나|
|--:|---|---|
|1|라우터들을 AS로 묶고 intra-AS / inter-AS를 구분한다 (p.3–4).|규모와 네트워크별 관리 자율성|
|2|외부 목적지의 도달 가능성을 배우고 AS 내부에 전파한다 (p.5–6).|외부 패킷을 어느 gateway로 보낼지 결정|
|3|AS 안에서는 OSPF의 LS 광고를 flood하고 각 라우터가 전체 topology로 Dijkstra를 실행한다 (p.7–8).|자기 forwarding table 계산|
|4|Hierarchical OSPF에서는 LS 광고를 area 또는 backbone 안으로 제한한다 (p.9).|큰 AS 내부의 정보를 계층적으로 다룸|

**숫자·기호:** `AS`는 autonomous system, `DV`는 distance vector, `LS`는 link state다. p.7의 **30 secs**는 RIP의 DV 교환 주기이고 단위는 **초**다. p.9의 **two-level**은 local area와 backbone의 **두 계층**을 가리키며, 비용 수식의 변수나 시간 단위가 아니다.

## 4. 흐름 정리 및 다음 연결고리

AS로 나누면 **AS 안의 경로**와 **AS 사이의 경로**를 별도로 다루게 된다. OSPF는 앞서 배운 LS·Dijkstra를 AS 내부에 적용하며, 다음 중간 주제 **routing among ISPs: BGP**는 AS 사이의 도달 가능성을 어떻게 알리고 경로를 선택하는지 설명한다.

📍 Chapter 5. Network Layer: Control Plane > routing among ISPs: BGP (슬라이드 p.11–23
## 1. 이 중간 주제의 큰 흐름 (Big Picture)

앞 중간 주제에서 OSPF로 **같은 AS 안**의 경로를 계산했지만, 목적지가 다른 AS에 있다면 어느 AS를 통해 갈 수 있는지도 알아야 한다. 
PPT는 **BGP**가 목적지 네트워크의 도달 가능성과 경로를 AS 사이에 알리고, 각 AS 안에도 그 정보를 퍼뜨린다고 설명한다. 이때 관리자는 단순히 비용만 비교하지 않고 **어떤 경로를 받아들일지, 다른 AS에 광고할지**를 정책으로 정한다. 마지막에는 외부 경로 정보와 내부 OSPF 경로가 합쳐져 forwarding table의 출력 인터페이스가 정해지는 과정을 본다.

## 2. 소주제별 PPT 원문 인용 및 개념 풀이

### ▸ Internet inter-AS routing: BGP — p.11

> **PPT 원문:** “BGP (Border Gateway Protocol): the de facto inter-domain routing protocol”
> 
> “‘glue that holds the Internet together’”

**쉬운 풀이:** **BGP**는 AS와 AS 사이의 라우팅에 쓰이는 프로토콜이다. 앞 절의 OSPF가 **한 AS 내부의 길**을 계산했다면, 여기서는 **AS 경계를 넘어 목적지에 도달할 길**을 다룬다.

> **PPT 원문:** “allows subnet to advertise its existence, and the destinations it can reach, to rest of Internet: ‘I am here, here is who I can reach, and how’”

**쉬운 풀이:** 어떤 네트워크가 **자신이 존재하며 어떤 목적지에 도달할 수 있는지**를 다른 네트워크에 알린다는 뜻이다. 이 정보가 있어야 다른 AS가 그 목적지로 패킷을 보낼 경로를 고려할 수 있다.

> **PPT 원문:** “eBGP: obtain subnet reachability information from neighboring ASes”
> 
> “iBGP: propagate reachability information to all AS-internal routers.”
> 
> “determine ‘good’ routes to other networks based on reachability information and policy”

**쉬운 풀이:** **eBGP**는 **이웃 AS에서** 목적지 네트워크에 대한 도달 가능성을 배우는 역할이다. **iBGP**는 그렇게 얻은 정보를 **자기 AS의 라우터들에게** 전파한다. 여러 길이 가능하면 **도달 가능성**과 **정책**을 함께 고려하여 선택한다.

### ▸ eBGP, iBGP connections — p.12

> **PPT 원문:** “eBGP connectivity”
> 
> “logical iBGP connectivity”
> 
> “gateway routers run both eBGP and iBGP protocols”

**쉬운 풀이:** 그림은 **AS 1·AS 2·AS 3**의 경계 라우터 사이에 **eBGP 연결**, 같은 AS의 라우터 사이에 **논리적 iBGP 연결**을 표시한다. 예를 들어 경계 라우터는 다른 AS에서 정보를 받고(**eBGP**) 그 결과를 자기 AS에 알릴(**iBGP**) 수 있어 두 프로토콜을 모두 실행한다. `logical`이라는 그림 표시는 **iBGP 연결 관계**를 그린 것이며, 각 선을 물리적 한 홉 링크로 읽을 필요는 없다.

### ▸ BGP basics — p.13

> **PPT 원문:** “BGP session: two BGP routers (‘peers’) exchange BGP messages over semi-permanent TCP connection”
> 
> “advertising paths to different destination network prefixes (BGP is a ‘path vector’ protocol)”

**쉬운 풀이:** BGP 라우터 둘을 **peers**라고 부르고, 둘은 **지속적으로 유지되는 TCP 연결** 위에서 BGP 메시지를 주고받는다. 메시지는 어떤 **목적지 네트워크 prefix**로 갈 수 있는 경로를 알린다. PPT가 BGP를 **path vector**라고 부르는 것은 광고에 경로 정보가 담긴다는 점을 나타낸다.

> **PPT 원문:** “when AS3 gateway 3a advertises path AS3,X to AS2 gateway 2c”
> 
> “AS3 promises to AS2 it will forward datagrams towards X”

**쉬운 풀이:** 그림의 **X**가 목적지 네트워크라고 하자. AS3의 **3a**가 AS2의 **2c**에게 `AS3, X`를 광고하면, AS3을 통해 X 쪽으로 데이터그램을 전달해 주겠다는 의미다. 광고를 받은 AS2는 **X를 향하는 후보 경로** 하나를 배운다.

### ▸ Path attributes and BGP routes — p.14

> **PPT 원문:** “BGP advertised route: prefix + attributes”
> 
> “prefix: destination being advertised”
> 
> “AS-PATH: list of ASes through which prefix advertisement has passed”
> 
> “NEXT-HOP: indicates specific internal-AS router to next-hop AS”

**쉬운 풀이:** BGP가 알리는 하나의 **route**는 **어디로 가는가(prefix)**와 **그 길을 설명하는 속성(attributes)**으로 구성된다. **AS-PATH**는 그 prefix 광고가 거쳐 온 AS들의 목록이어서, 예제의 `AS2, AS3, X`처럼 어느 AS를 따라 목적지 X로 향하는지 읽을 수 있다. **NEXT-HOP**은 다음 AS로 향할 때 기준이 되는 **구체적인 라우터**를 가리킨다. 내부 라우터는 이를 바탕으로 어느 출구 쪽으로 갈지 정해야 한다.

> **PPT 원문:** “gateway receiving route advertisement uses import policy to accept/decline path (e.g., never route through AS Y).”
> 
> “AS policy also determines whether to advertise path to other other neighboring ASes”

**쉬운 풀이:** 경계 라우터는 받은 길을 **받아들일지(import policy)** 판단한다. PPT 예시처럼 특정 AS를 통과하는 길은 거부할 수 있다. 받아들인 길을 **다른 이웃 AS에 다시 알릴지**도 AS의 정책으로 결정한다. 따라서 길을 배웠다는 사실만으로 모든 이웃에게 그 길을 반드시 광고하는 것은 아니다.

### ▸ BGP path advertisement — p.15

> **PPT 원문:** “AS2 router 2c receives path advertisement AS3,X (via eBGP) from AS3 router 3a”
> 
> “based on AS2 policy, AS2 router 2c accepts path AS3,X, propagates (via iBGP) to all AS2 routers”
> 
> “based on AS2 policy, AS2 router 2a advertises (via eBGP) path AS2, AS3, X to AS1 router 1c”

**쉬운 풀이:** 경로 광고를 순서대로 따라가면 **AS3의 3a → AS2의 2c(eBGP) → AS2 내부(iBGP) → AS2의 2a → AS1의 1c(eBGP)**다. AS2가 X까지 도달할 수 있음을 AS1에 알릴 때는 경로가 **`AS2, AS3, X`**로 표현된다. PPT는 AS2의 **정책에 따라** 받아들이고 광고한다고 반복해서 표시한다.

### ▸ BGP path advertisement (more) — p.16

> **PPT 원문:** “gateway router may learn about multiple paths to destination”
> 
> “AS1 gateway router 1c learns path AS2,AS3,X from 2a”
> 
> “AS1 gateway router 1c learns path AS3,X from 3a”
> 
> “based on policy, AS1 gateway router 1c chooses path AS3,X and advertises path within AS1 via iBGP”

**쉬운 풀이:** AS1의 **1c**는 X로 가는 길을 두 개 배운다. 하나는 **AS2를 거쳐 AS3으로 가는 길**, 다른 하나는 **AS3으로 바로 가는 길**이다. PPT 그림에서는 **AS1 정책**에 따라 `AS3, X`를 선택해 AS1 안에 알린다. 이 단계에서 **‘X는 1c를 통해 간다’**는 정보가 AS1 내부 라우터에 퍼진다.

### ▸ BGP path advertisement (more) — p.17–18

> **PPT p.17 원문:** “1a, 1b, 1d learn via iBGP from 1c: ‘path to X goes through 1c’”
> 
> “at 1d: OSPF intra-domain routing: to get to 1c, use interface 1”
> 
> “at 1d: to get to X, use interface 1”

**쉬운 풀이:** **BGP**가 AS1 내부 라우터 **1d**에게 **X로 가는 출구가 1c**라고 알려준다. 이제 **OSPF**가 1d에서 1c까지 가는 내부 경로의 첫 출력 링크를 계산한다. 그림에서 그 링크가 **interface 1**이므로, 1d의 표에는 **목적지 `1c` → interface 1**, **목적지 `X` → interface 1**이 들어간다. 목적지가 외부에 있어도 현재 라우터에서의 **출력 인터페이스**는 내부 경로 계산과 결합해 결정된다.

> **PPT p.18 원문:** “at 1a: OSPF intra-domain routing: to get to 1c, use interface 2”
> 
> “at 1a: to get to X, use interface 2”

**쉬운 풀이:** 같은 X로 가더라도 출발 라우터가 **1a**라면 1c로 향하는 첫 링크가 **interface 2**다. 그래서 1a의 forwarding table은 **`1c`와 `X` 모두 interface 2**로 보낸다. 앞 슬라이드의 1d와 번호가 다른 까닭은 **로컬 인터페이스 번호가 라우터마다 따로 정해져 있기 때문**이다. p.18 본문의 일부 `at 1d` 문구는 p.17 내용이 반복되어 있지만, p.18 그림의 표와 새로 추가된 `at 1a` 설명은 1a의 interface 2를 보여준다.

### ▸ Hot potato routing — p.19

> **PPT 원문:** “2d learns (via iBGP) it can route to X via 2a or 2c”
> 
> “hot potato routing: choose local gateway that has least intra-domain cost (e.g., 2d chooses 2a, even though more AS hops to X): don’t worry about inter-domain cost!”

**쉬운 풀이:** AS2의 라우터 **2d**는 X로 나갈 수 있는 출구 **2a와 2c**를 모두 안다. **hot potato routing**은 **자기 AS 안에서 출구까지의 비용이 더 낮은 gateway**를 고르는 것이다. PPT 그림에서는 OSPF 내부 비용이 **2a 쪽 201, 2c 쪽 263**이어서 **2a를 선택**한다. X까지 거치는 AS 수가 더 많아도 **일단 자기 AS에서 더 빨리 내보내는 선택**이라는 뜻이다. p.22에서는 이를 여러 경로 선택 기준 중 **세 번째**로 배치한다.

### ▸ BGP: achieving policy via advertisements — p.20

> **PPT 원문:** “ISP only wants to route traffic to/from its customer networks (does not want to carry transit traffic between other ISPs – a typical ‘real world’ policy)”
> 
> “A advertises path Aw to B and to C”
> 
> “B chooses not to advertise BAw to C!”

**쉬운 풀이:** 그림에서 **A·B·C는 provider**, **w는 A의 customer**다. A는 w까지 가는 길 `Aw`를 B와 C에 알린다. 하지만 B가 그 길을 C에도 `BAw`로 광고하면 **C → B → A → w**의 트래픽이 B를 통과할 수 있다. PPT는 B가 **자기 고객과 무관한 두 ISP 사이의 중간 전달(transit traffic)**을 맡고 싶어 하지 않으므로 광고하지 않는다고 설명한다.

> **PPT 원문:** “B gets no ‘revenue’ for routing CBAw, since none of C, A, w are B’s customers”
> 
> “C does not learn about CBAw path”
> 
> “C will route CAw (not using B) to get to w”

**쉬운 풀이:** B가 광고를 생략하면 C는 **B를 경유하는 길 자체를 배우지 못한다**. 그래서 C는 그림의 **`C → A → w`** 경로를 사용한다. 이 사례는 **BGP 경로 광고 여부가 트래픽 흐름을 바꾼다**는 것을 보여준다.

### ▸ BGP: achieving policy via advertisements (more) — p.21

> **PPT 원문:** “A,B,C are provider networks”
> 
> “x,w,y are customer (of provider networks)”
> 
> “x is dual-homed: attached to two networks”
> 
> “policy to enforce: x does not want to route from B to C via x”
> 
> “.. so x will not advertise to B a route to C”

**쉬운 풀이:** **dual-homed**는 그림의 고객 네트워크 **x가 두 네트워크에 연결**되어 있다는 뜻이다. 그러나 x는 **B에서 온 패킷을 x를 경유해 C로 전달하는 통로**가 되고 싶지 않다. 그래서 **B에게 ‘나를 통해 C로 갈 수 있다’는 경로를 광고하지 않는다**. 앞 페이지의 B와 마찬가지로, **광고하지 않음**이 원치 않는 transit을 막는 정책 수단이다.

### ▸ BGP route selection — p.22

> **PPT 원문:** “router may learn about more than one route to destination AS, selects route based on:”
> 
> “1. local preference value attribute: policy decision”
> 
> “2. shortest AS-PATH”
> 
> “3. closest NEXT-HOP router: hot potato routing”
> 
> “4. additional criteria”

**쉬운 풀이:** 같은 목적지 AS로 향하는 후보가 여럿이면 PPT의 **순서**대로 선택 기준을 적용한다. 먼저 **local preference**라는 정책 값, 그다음 **AS-PATH의 길이**, 그다음 **내부 비용으로 더 가까운 NEXT-HOP**을 본다. 앞의 hot potato 예시는 **세 번째 기준**에 해당한다. 마지막에는 PPT가 구체적으로 열거하지 않은 **추가 기준**도 적용될 수 있다고 적는다. 따라서 경로 선택 전체를 단순히 최단 내부 거리 하나로 설명하면 안 된다.

### ▸ Why different Intra-, Inter-AS routing ? — p.23

> **PPT 원문 — policy:** “inter-AS: admin wants control over how its traffic routed, who routes through its network”
> 
> “intra-AS: single admin, so policy less of an issue”

**쉬운 풀이:** **AS와 AS 사이**에서는 네트워크 관리자가 자기 트래픽이 어디로 가고 **누가 자기 네트워크를 통과하는지** 통제하려 한다. **하나의 AS 내부**는 관리 주체가 같으므로 이러한 AS 간 정책 문제가 상대적으로 작다.

> **PPT 원문 — scale:** “hierarchical routing saves table size, reduced update traffic”
> 
> **PPT 원문 — performance:** “intra-AS: can focus on performance”
> 
> “inter-AS: policy dominates over performance”

**쉬운 풀이:** AS로 나누는 **계층 구조**는 라우팅 표의 크기와 갱신 트래픽을 줄이는 데도 도움이 된다. 내부 경로는 **성능**에 집중할 수 있는 반면, AS 사이의 선택은 앞의 transit·광고 예제처럼 **정책**이 성능보다 우선한다는 것이 PPT의 정리다.

## 3. 수식 및 핵심 메커니즘 해부

이 중간 주제 p.11–23에는 별도의 수학적 **수식이 없다**. 아래의 `AS3,X`, `AS2,AS3,X`, `CAw`는 비용 계산식이 아니라 PPT의 **경로 표기**다. `X`는 예제의 **목적지 네트워크**, `AS1`·`AS2`·`AS3`은 **autonomous system**, `1a`·`1c`·`2a`·`2c`·`2d`·`3a`는 그림 속 **라우터 이름**이고 물리적 단위는 없다. `201`·`263`은 p.19 그림에 표기된 **OSPF 링크 비용**이며 PPT는 그 비용의 물리 단위를 지정하지 않는다.

|단계|PPT 예제의 메시지·판단|라우터에서 일어나는 일|
|--:|---|---|
|1|`AS3, X`를 AS3의 3a가 AS2의 2c에 **eBGP**로 광고 (p.13, 15)|AS2가 X의 도달 가능성을 배움|
|2|AS2의 2c가 정책에 따라 수락하고 **iBGP**로 내부에 전파 (p.15)|AS2의 다른 라우터도 그 외부 경로를 알게 됨|
|3|AS2의 2a가 `AS2, AS3, X`를 AS1의 1c에 **eBGP**로 광고 (p.15)|AS1이 AS2 경유 후보를 배움|
|4|AS1의 1c는 3a에게서 `AS3, X`도 배우고 정책에 따라 이를 선택해 **iBGP**로 알림 (p.16)|AS1 내부 라우터가 X로 갈 출구 1c를 앎|
|5|OSPF가 내부의 1d·1a에서 **1c로 가는 출력 인터페이스**를 계산 (p.17–18)|1d는 X에 interface 1, 1a는 X에 interface 2를 사용|

**경로 선택과 광고 정책의 차이:** p.22는 **배운 경로 중 어느 것을 고를지**의 우선순위를 제시한다. p.20–21은 **선택한 경로라도 이웃에게 광고할지**를 정책으로 제어하는 사례다. 따라서 어떤 길이 실제로 존재해도, 다른 AS가 그 길을 광고받지 못하면 후보로 삼을 수 없다.

## 4. 흐름 정리 및 다음 연결고리

BGP로 **외부 목적지까지의 경로와 출구**를 배우고, OSPF로 **그 출구까지의 AS 내부 출력 인터페이스**를 정한다. PPT는 이어서 라우터별로 제어 기능을 실행하는 방식에서 벗어나 제어를 논리적으로 모으는 **SDN control plane**으로 넘어간다.