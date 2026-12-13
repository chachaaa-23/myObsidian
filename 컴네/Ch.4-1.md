📍 Chapter 4. Network Layer: Data Plane > 1. Network layer: overview (슬라이드 p.4–12)

**1. 이 중간 주제의 큰 흐름 (Big Picture)**

네트워크 계층은 송신 호스트의 데이터를 수신 호스트까지 전달하는 역할을 합니다. 이를 위해 **각 라우터에서 패킷을 내보내는 forwarding**과 **출발지부터 목적지까지 경로를 결정하는 routing**이 필요합니다. PPT는 이 역할을 data plane과 control plane으로 구분하고, control plane을 구현하는 두 가지 방식을 비교합니다. 마지막에는 이러한 전달 과정에서 무엇을 보장할 수 있는지 살펴보고, 인터넷의 **best-effort service**가 보장하지 않는 것과 성공한 이유를 설명합니다. Chapter_4-1.pdf

**2. 소주제별 PPT 원문 인용 및 개념 풀이**

**▸ Network-layer services and protocols — p.4**

> **PPT 원문:**  
> “transport segment from sending to receiving host”  
> “sender: encapsulates segments into datagrams, passes to link layer”  
> “receiver: delivers segments to transport layer protocol”

**풀이:** 앞서 transport layer에서 만든 **segment를 상대 호스트까지 운반**하는 것이 network layer의 역할입니다.

- **송신 호스트:** segment를 **datagram 안에 담는 encapsulation**을 수행하고 link layer로 넘깁니다.
- **수신 호스트:** 도착한 datagram에 담긴 segment를 transport layer protocol에 전달합니다.

> **PPT 원문:**  
> “network layer protocols in every Internet device: hosts, routers”  
> “examines header fields in all IP datagrams passing through it”  
> “moves datagrams from input ports to output ports to transfer datagrams along end-end path”

**풀이:** 네트워크 계층은 **호스트와 라우터 모두에** 있습니다. 경로 중간의 라우터는 자신을 통과하는 IP datagram의 **header fields**를 확인하고, 들어온 datagram을 적절한 출력 포트로 옮깁니다. 이 동작이 경로상의 라우터마다 이어지면서 송신지에서 수신지까지 전달됩니다.

**▸ Two key network-layer functions — p.5**

> **PPT 원문:**  
> “forwarding: move packets from a router’s input link to appropriate router output link”  
> “routing: determine route taken by packets from source to destination”  
> “routing algorithms”

**풀이:** 방금 본 전달 과정에는 범위가 다른 두 작업이 있습니다.

|구분|하는 일|PPT의 여행 비유|
|---|---|---|
|**forwarding**|라우터의 입력 링크로 들어온 패킷을 적절한 출력 링크로 이동|“process of getting through single interchange” — 한 교차로를 통과하기|
|**routing**|출발지에서 목적지까지 패킷이 지나갈 경로 결정|“process of planning trip from source to destination” — 여행 전체 경로 계획하기|

**routing algorithm이 전체 경로를 결정하고, 각 라우터의 forwarding이 그 경로를 따라 패킷을 이동시키는 관계**로 이해하면 됩니다.

**▸ Network layer: data plane, control plane — p.6**

> **PPT 원문 — Data plane:**  
> “local, per-router function”  
> “determines how datagram arriving on router input port is forwarded to router output port”

**풀이:** **data plane**은 **개별 라우터 안에서 수행되는 기능**입니다. 지금 입력 포트에 도착한 datagram을 어느 출력 포트로 보낼지 다룹니다. 앞에서 배운 **forwarding**에 해당합니다.

> **PPT 원문 — Control plane:**  
> “network-wide logic”  
> “determines how datagram is routed among routers along end-end path from source host to destination host”

**풀이:** **control plane**은 **네트워크 전체의 경로를 결정하는 논리**입니다. 패킷이 송신 호스트에서 수신 호스트까지 어떤 라우터들을 거쳐 갈지 다룹니다.

> **PPT 원문:**  
> “two control-plane approaches:”  
> “traditional routing algorithms: implemented in routers”  
> “software-defined networking (SDN): implemented in (remote) servers”

**풀이:** 여기서 다음 질문이 나옵니다. **이 경로 결정 기능을 어디에 구현할 것인가?** PPT는 라우터들에 구현하는 방식과 원격 서버에 구현하는 SDN 방식을 제시합니다.

**▸ Per-router control plane — p.7**

> **PPT 원문:**  
> “Individual routing algorithm components in each and every router interact in the control plane”

**풀이:** **각각의 라우터에 routing algorithm 구성 요소가 있고, 이들이 서로 상호작용**합니다.

그림에서 위쪽 control plane에는 라우터별 routing algorithm이 있습니다. 아래쪽 data plane에서는 그렇게 구성된 전달 정보를 이용하여 실제 패킷을 출력 포트로 보냅니다. 따라서 **각 라우터가 경로 결정에 참여하면서 패킷 전달도 수행**하는 구조입니다.

**▸ Software-Defined Networking (SDN) control plane — p.8**

> **PPT 원문:**  
> “Remote controller computes, installs forwarding tables in routers”

**풀이:** SDN에서는 **remote controller가 forwarding table을 계산하고 라우터에 설치**합니다.

여기서 **forwarding table**은 라우터가 패킷을 어디로 내보낼지 판단할 때 사용하는 표입니다. controller가 이 표를 준비해 주면, 라우터의 data plane은 설치된 표에 따라 패킷을 전달합니다.

앞선 방식과 비교할 핵심은 **forwarding을 위한 정보를 누가 계산하느냐**입니다.

|방식|PPT에서 제시하는 control plane 동작|
|---|---|
|**Per-router control plane**|각 라우터의 routing algorithm 구성 요소들이 상호작용|
|**SDN control plane**|remote controller가 forwarding table을 계산하여 라우터에 설치|

**▸ Network service model — p.9**

> **PPT 원문:**  
> “What service model for ‘channel’ transporting datagrams from sender to receiver?”

**풀이:** 지금까지는 **어떻게 전달하는가**를 봤습니다. 이제는 **전달할 때 어떤 서비스를 보장하는가**를 묻습니다. PPT는 datagram 하나에 대한 보장과 여러 datagram의 흐름에 대한 보장을 구분합니다.

> **PPT 원문 — individual datagrams:**  
> “guaranteed delivery”  
> “guaranteed delivery with less than 40 msec delay”

**풀이:**

- **guaranteed delivery:** 개별 datagram의 도착을 보장합니다.
- **less than 40 msec delay:** 도착뿐 아니라 **40밀리초보다 작은 지연 시간**까지 보장합니다.

> **PPT 원문 — a flow of datagrams:**  
> “in-order datagram delivery”  
> “guaranteed minimum bandwidth to flow”  
> “restrictions on changes in inter-packet spacing”

**풀이:**

- **in-order:** 여러 datagram이 보낸 순서대로 도착하도록 보장합니다.
- **minimum bandwidth:** 해당 데이터 흐름에 최소한의 대역폭을 보장합니다.
- **inter-packet spacing:** 연속된 패킷 사이의 시간 간격이 얼마나 변할 수 있는지를 제한합니다.

이 항목들은 **제공할 수 있는 서비스의 예시**입니다. 다음 슬라이드에서 인터넷이 실제로 무엇을 보장하는지 비교합니다.

**▸ Network-layer service model — p.10–11**

> **PPT 원문:**  
> “Internet ‘best effort’ service model”  
> “No guarantees on:”  
> “i. successful datagram delivery to destination”  
> “ii. timing or order of delivery”  
> “iii. bandwidth available to end-end flow”

**풀이:** 인터넷의 **best effort**는 전달을 시도하지만, 다음 사항을 보장하지 않습니다.

- datagram이 목적지에 **성공적으로 도착하는 것**
- **전달 시점이나 도착 순서**
- 송신지부터 수신지까지의 흐름이 이용할 수 있는 **대역폭**

**보장하지 않는다는 것은 반드시 실패한다는 뜻이 아니라, 해당 조건을 항상 충족한다고 약속하지 않는다는 뜻**입니다.

p.11의 비교표는 다음과 같습니다. 표 안의 표현은 PPT 원문입니다.

|Network Architecture|Service Model|Bandwidth|Loss|Order|Timing|
|---|---|---|---|---|---|
|Internet|best effort|none|no|no|no|
|ATM|Constant Bit Rate|Constant rate|yes|yes|yes|
|ATM|Available Bit Rate|Guaranteed min|no|yes|no|
|Internet|Intserv Guaranteed (RFC 1633)|yes|yes|yes|yes|
|Internet|Diffserv (RFC 2475)|possible|possibly|possibly|no|

**표 읽는 법:** 열 제목은 **“Quality of Service (QoS) Guarantees ?”**입니다. 따라서 `Loss: no`는 **손실이 없다는 뜻이 아니라 손실에 대한 보장이 없다는 뜻**입니다.

- **ATM Constant Bit Rate:** 일정한 전송률과 손실·순서·타이밍에 대한 보장이 있습니다.
- **ATM Available Bit Rate:** 최소 대역폭과 순서는 보장하지만, 손실·타이밍은 보장하지 않습니다.
- **Intserv Guaranteed:** 표의 네 항목 모두 보장합니다.
- **Diffserv:** 대역폭·손실·순서는 보장이 가능할 수 있고, 타이밍은 보장하지 않습니다.

이 페이지에서는 각 방식의 세부 구현보다 **서비스마다 보장하는 항목이 다르다**는 비교가 중심입니다.

**▸ Reflections on best-effort service: — p.12**

보장 항목이 적은데도 인터넷의 best effort는 왜 성공했을까요? PPT는 네 가지 이유를 제시합니다.

> **PPT 원문:**  
> “simplicity of mechanism has allowed Internet to be widely deployed adopted”

**풀이:** 메커니즘이 단순했기 때문에 인터넷을 널리 구축하고 채택할 수 있었습니다.

> **PPT 원문:**  
> “sufficient provisioning of bandwidth allows performance of real-time applications (e.g., interactive voice, video) to be ‘good enough’ for ‘most of the time’”

**풀이:** 충분한 대역폭을 마련하면 음성·영상 같은 실시간 애플리케이션도 **대부분의 시간 동안 충분히 괜찮은 성능**을 얻을 수 있습니다. 엄격한 보장 없이도 실제 사용에 필요한 성능을 얻는다는 설명입니다.

> **PPT 원문:**  
> “replicated, application-layer distributed services (datacenters, content distribution networks) connecting close to clients’ networks, allow services to be provided from multiple locations”

**풀이:** 데이터센터나 콘텐츠 배포 네트워크처럼 서비스를 여러 위치에 복제·분산하고, 클라이언트 네트워크 가까이 연결하면 **여러 위치에서 서비스를 제공**할 수 있습니다.

> **PPT 원문:**  
> “congestion control of ‘elastic’ services helps”

**풀이:** 네트워크 상황에 맞춰 전송량을 조절할 수 있는 서비스의 **congestion control**도 도움이 됩니다.

> **PPT 원문:**  
> “It’s hard to argue with success of best-effort service model”

**풀이:** PPT는 위의 요소들이 함께 작동하면서 **best-effort service model이 실제로 성공했다**는 평가로 이 중간 주제를 마무리합니다. Chapter_4-1.pdf

**3. 수식 및 핵심 메커니즘 해부**

이 범위에는 **계산 수식이나 유도 과정은 없습니다.** p.9의 `less than 40 msec delay`는 지연 시간 보장의 예이며, 단위는 **밀리초(ms)**입니다.

핵심 동작은 p.4–8을 연결하면 다음 순서로 이해할 수 있습니다.

1. **전달 정보 준비:** 각 라우터의 routing algorithm들이 상호작용하거나, SDN의 remote controller가 forwarding table을 계산·설치합니다.
2. **송신:** 송신 호스트가 segment를 datagram에 담아 link layer로 넘깁니다.
3. **중간 전달:** 각 라우터가 datagram의 header를 확인하고 입력 포트에서 적절한 출력 포트로 전달합니다.
4. **수신:** 수신 호스트가 segment를 transport layer protocol에 전달합니다.

**4. 흐름 정리 및 다음 연결고리**

이번에는 네트워크 전체에서 **경로를 결정하는 역할과 실제 패킷을 전달하는 역할**, 그리고 전달 서비스가 보장하는 범위를 배웠습니다. 다음에는 라우터 내부로 들어가 **입력 포트에 도착한 패킷이 실제로 어떻게 출력 포트까지 이동하는지** 살펴봅니다.

---

📍 Chapter 4. Network Layer: Data Plane > 2. What’s inside a router (슬라이드 p.14–35)

**1. 이 중간 주제의 큰 흐름 (Big Picture)**

앞에서는 forwarding을 “입력 링크에서 적절한 출력 링크로 패킷을 이동시키는 기능”으로 배웠습니다. 이번에는 라우터 내부에서 **입력 포트가 출력 위치를 결정하고, switching fabric이 패킷을 실제로 옮기는 과정**을 살펴봅니다. 처리하거나 내보내는 속도보다 패킷이 빠르게 들어오면 대기열이 생기고, 버퍼가 부족하면 손실이 발생합니다. 따라서 마지막에는 **어떤 패킷을 버릴지 결정하는 buffer management**와 **어떤 패킷을 먼저 보낼지 결정하는 scheduling**으로 이어집니다. Chapter_4-1.pdf

**2. 소주제별 PPT 원문 인용 및 개념 풀이**

**▸ Router architecture overview — p.14**

> **PPT 원문:**  
> “routing, management control plane (software) operates in millisecond time frame”  
> “forwarding data plane (hardware) operates in nanosecond timeframe”

**풀이:** 라우터 그림은 다음 구성 요소를 보여줍니다.

|구성 요소|그림에서의 역할|
|---|---|
|**router input ports**|패킷이 들어오는 곳|
|**high-speed switching fabric**|입력 포트와 출력 포트를 연결하여 패킷을 옮기는 내부 구조|
|**router output ports**|패킷이 나가는 곳|
|**routing processor**|routing·management를 담당하는 control plane|

PPT는 **control plane은 소프트웨어에서 밀리초 단위**, **data plane은 하드웨어에서 나노초 단위**로 동작한다고 대비합니다. 패킷을 실제로 옮기는 forwarding은 매우 빠르게 처리해야 한다는 의미입니다.

**▸ Input port functions — p.15–16**

> **PPT 원문:**  
> “physical layer: bit-level reception”  
> “link layer: e.g., Ethernet”  
> “using header field values, lookup output port using forwarding table in input port memory (‘match plus action’)”

**풀이:** 입력 포트 안에서도 순서가 있습니다.

1. **line termination:** 물리 계층에서 비트를 수신합니다.
2. **link layer protocol (receive):** Ethernet 같은 링크 계층의 수신 처리를 합니다.
3. **lookup, forwarding:** 헤더 값을 입력 포트 메모리의 forwarding table과 대조하여 출력 포트를 찾습니다.
4. **queueing:** 바로 switching fabric으로 넘길 수 없으면 기다립니다.

PPT가 이를 **“decentralized switching”**이라고 부르는 이유는, 출력 포트를 찾는 작업을 **각 입력 포트에 있는 테이블을 이용해 수행**하기 때문입니다.

> **PPT 원문:**  
> “goal: complete input port processing at ‘line speed’”  
> “input port queuing: if datagrams arrive faster than forwarding rate into switch fabric”

**풀이:** **line speed**는 링크에서 들어오는 속도를 따라잡으며 처리한다는 뜻입니다. 도착 속도가 fabric으로 넘기는 속도보다 빠르면 입력 포트에 패킷이 쌓입니다.

> **PPT 원문:**  
> “destination-based forwarding: forward based only on destination IP address (traditional)”  
> “generalized forwarding: forward based on any set of header field values”

**풀이:** 테이블을 조회할 때 무엇을 기준으로 비교하는지도 구분합니다.

- **destination-based forwarding:** 목적지 IP 주소만 기준으로 사용합니다.
- **generalized forwarding:** 여러 헤더 필드 값을 기준으로 사용할 수 있습니다.

이어서 PPT는 먼저 **목적지 IP 주소를 이용하는 방식**을 구체적으로 설명합니다.

**▸ Destination-based forwarding — p.17–18**

p.17의 forwarding table은 목적지 주소의 범위와 출력 인터페이스를 연결합니다.

|Destination Address Range — PPT 원문|Link Interface|
|---|--:|
|`11001000 00010111 00010000 00000000` through `11001000 00010111 00010111 11111111`|0|
|`11001000 00010111 00011000 00000000` through `11001000 00010111 00011000 11111111`|1|
|`11001000 00010111 00011001 00000000` through `11001000 00010111 00011111 11111111`|2|
|`Otherwise`|3|

**풀이:** 도착한 패킷의 목적지 주소가 어느 범위에 들어가는지 확인하고, 해당 인터페이스로 보냅니다.

> **PPT 원문:**  
> “Q: but what happens if ranges don’t divide up so nicely?”

p.18에는 다음 범위가 추가됩니다.

|추가된 Destination Address Range — PPT 원문|Link Interface|
|---|--:|
|`11001000 00010111 00010000 00000100` through `11001000 00010111 00010000 00000111`|3|

**풀이:** 이 작은 범위는 기존 **인터페이스 0의 넓은 범위 안에 포함**됩니다. 넓은 범위 안에 별도로 처리해야 하는 더 작은 범위가 있을 때, 어떤 규칙을 선택할지가 문제가 됩니다. 다음 슬라이드가 그 선택 기준을 제시합니다.

**▸ Longest prefix matching — p.19–22**

> **PPT 원문:**  
> “when looking for forwarding table entry for given destination address, use longest address prefix that matches destination address.”

**풀이:** **prefix**는 주소의 앞부분입니다. 여러 항목이 목적지 주소와 일치하면, **앞에서부터 더 많은 비트를 지정한 항목**을 선택합니다.

PPT의 테이블은 다음과 같습니다. `*`는 해당 위치의 비트 값에 관계없이 일치한다는 표시입니다.

|Destination Address Range — PPT 원문|일치시켜야 하는 앞부분 길이|Link interface|
|---|--:|--:|
|`11001000 00010111 00010*** ********`|21비트|0|
|`11001000 00010111 00011000 ********`|24비트|1|
|`11001000 00010111 00011*** ********`|21비트|2|
|`otherwise`|위 항목에 해당하지 않을 때|3|

**PPT의 첫 번째 예시**

> `11001000 00010111 00010110 10100001`

앞 16비트가 일치하고, 세 번째 묶음 `00010110`의 앞 5비트가 `00010`입니다. 따라서 첫 번째 항목과 일치하여 **인터페이스 0**을 선택합니다.

**PPT의 두 번째 예시**

> `11001000 00010111 00011000 10101010`

이 주소는 다음 두 항목에 모두 일치합니다.

- `00011000`까지 지정한 **인터페이스 1의 항목: 24비트 일치**
- `00011***`로 지정한 **인터페이스 2의 항목: 21비트 일치**

따라서 **더 긴 prefix인 24비트 항목을 선택하여 인터페이스 1**로 보냅니다. p.19–22는 이 테이블과 예시를 반복하며 match를 보여주는 슬라이드입니다.

**▸ Switching fabrics — p.23–24**

출력 포트를 찾았다면, 이제 패킷을 그곳으로 실제로 옮겨야 합니다.

> **PPT 원문:**  
> “transfer packet from input link to appropriate output link”  
> “switching rate: rate at which packets can be transfer from inputs to outputs”  
> “often measured as multiple of input/output line rate”  
> “N inputs: switching rate N times line rate desirable”

**풀이:** **switching fabric**은 라우터 내부의 이동 통로이고, **switching rate**는 입력에서 출력으로 패킷을 옮길 수 있는 속도입니다.

입력 포트가 \(N\)개이고 각각 속도 \(R\)로 들어오면, 모두 합쳐 \(NR\)만큼 들어올 수 있습니다. 그래서 그림에는 fabric의 이상적인 속도를 **“rate: NR, ideally”**라고 표시합니다.

p.24는 구현 방식 세 가지를 제시합니다.

> **PPT 원문:**  
> “memory” · “bus” · “interconnection network”

**▸ Switching via memory — p.25**

> **PPT 원문:**  
> “traditional computers with switching under direct control of CPU”  
> “packet copied to system’s memory”  
> “speed limited by memory bandwidth (2 bus crossings per datagram)”

**풀이:** 초기 라우터는 CPU가 스위칭을 직접 제어하며 패킷을 시스템 메모리에 복사했습니다.

**입력 포트 → 메모리 → 출력 포트**로 옮기므로 datagram 하나가 버스를 두 번 통과합니다. 따라서 메모리로 데이터를 옮길 수 있는 속도가 스위칭 속도를 제한합니다.

**▸ Switching via a bus — p.26**

> **PPT 원문:**  
> “datagram from input port memory to output port memory via a shared bus”  
> “bus contention: switching speed limited by bus bandwidth”  
> “32 Gbps bus, Cisco 6500: sufficient speed for access routers”

**풀이:** 입력 포트 메모리에서 출력 포트 메모리로 **공유 버스**를 이용해 옮깁니다.

여러 입력 포트가 같은 통로를 사용하려고 하면 **bus contention**, 즉 버스 사용 경쟁이 발생합니다. 이 때문에 버스의 대역폭이 스위칭 속도를 제한합니다. PPT는 Cisco 6500의 **32 Gbps 버스**를 access router에 충분한 속도의 사례로 제시합니다.

**▸ Switching via interconnection network — p.27**

> **PPT 원문:**  
> “Crossbar, Clos networks, other interconnection nets initially developed to connect processors in multiprocessor”  
> “multistage switch: nxn switch from multiple stages of smaller switches”

**풀이:** 여러 프로세서를 연결하기 위해 개발된 **Crossbar·Clos 등의 연결 구조**를 스위칭에 이용합니다. 작은 스위치들을 여러 단계로 연결하여 큰 스위치를 만들 수도 있습니다.

PPT 그림은 **3×3 crossbar**와 **작은 스위치들로 만든 8×8 multistage switch**를 보여줍니다.

> **PPT 원문 — exploiting parallelism:**  
> “fragment datagram into fixed length cells on entry”  
> “switch cells through the fabric, reassemble datagram at exit”

**풀이:** 병렬 처리를 활용하는 과정은 다음과 같습니다.

1. 입구에서 datagram을 **고정 길이 cell**로 나눕니다.
2. cell들을 fabric을 통해 이동시킵니다.
3. 출구에서 다시 datagram으로 조립합니다.

**▸ Input port queuing — p.28**

> **PPT 원문:**  
> “If switch fabric slower than input ports combined → queueing may occur at input queues”  
> “queueing delay and loss due to input buffer overflow!”

**풀이:** 여러 입력 포트에서 들어오는 패킷을 fabric이 충분히 빠르게 옮기지 못하면 **입력 대기열**이 생깁니다. 기다리는 동안 지연이 발생하고, 입력 버퍼가 넘치면 패킷을 잃습니다.

> **PPT 원문:**  
> “Head-of-the-Line (HOL) blocking: queued datagram at front of queue prevents others in queue from moving forward”

**풀이:** **대기열 맨 앞의 패킷이 막혀서 뒤의 패킷까지 진행하지 못하는 현상**입니다.

PPT 그림에서는 두 빨간 패킷이 같은 출력 포트로 가려고 해서 하나만 이동합니다. 이동하지 못한 빨간 패킷이 대기열 맨 앞에 남으면서, 그 뒤의 초록 패킷도 나아가지 못합니다. 초록 패킷 입장에서는 **앞 패킷 때문에 기다리는 상황**입니다.

**▸ Output port queuing — p.29–30**

> **PPT 원문:**  
> “Buffering required when datagrams arrive from fabric faster than link transmission rate.”  
> “buffering when arrival rate via switch exceeds output line speed”  
> “queueing (delay) and loss due to output port buffer overflow!”

**풀이:** 입력 쪽을 잘 통과해도 **출력 포트에서 다시 대기**할 수 있습니다. fabric에서 한 출력 포트로 패킷들이 몰리는데, 해당 출력 링크가 그만큼 빠르게 내보내지 못하기 때문입니다.

그림은 fabric의 속도를 \(NR\), 출력 링크의 속도를 \(R\)로 표시합니다. 출력 포트에서는 **buffer → link layer protocol (send) → line termination** 순서로 진행합니다.

> **PPT 원문:**  
> “Drop policy: which datagrams to drop if no free buffers?”  
> “Scheduling discipline chooses among queued datagrams for transmission”

**풀이:** 대기열이 생기면 두 가지 결정을 해야 합니다.

|결정|질문|
|---|---|
|**Drop policy**|버퍼가 부족할 때 어떤 패킷을 버릴까?|
|**Scheduling discipline**|기다리는 패킷 중 무엇을 다음에 보낼까?|

p.29는 혼잡과 버퍼 부족으로 손실이 생길 수 있음을 강조하고, **“Priority scheduling – who gets best performance, network neutrality”**라는 문구로 우선순위가 성능 배분·네트워크 중립성과 연결된다는 점도 제시합니다.

**▸ Buffer Management — p.31**

> **PPT 원문:**  
> “drop: which packet to add, drop when buffers are full”  
> “tail drop: drop arriving packet”  
> “priority: drop/remove on priority basis”

**풀이:** 버퍼가 가득 찼을 때 어떤 패킷을 받아들이거나 버릴지 결정합니다.

- **tail drop:** 새로 도착한 패킷을 버립니다.
- **priority:** 우선순위를 기준으로 패킷을 버리거나 버퍼에서 제거합니다.

> **PPT 원문:**  
> “marking: which packets to mark to signal congestion (ECN, RED)”

**풀이:** 혼잡을 알리기 위해 어떤 패킷에 표시할지도 다룹니다. 여기서는 **ECN, RED라는 이름과 혼잡 신호라는 역할**이 제시됩니다.

그림은 이 구조를 **queue = waiting area**, **link = server**로 추상화합니다. 패킷은 대기 공간에서 기다리고, 링크가 처리할 수 있을 때 하나씩 나갑니다.

**▸ Packet Scheduling: FCFS — p.32**

> **PPT 원문:**  
> “Packet scheduling: deciding which packet to send next on link”  
> “FCFS: packets transmitted in order of arrival to output port”  
> “also known as: First-in-first-out (FIFO)”

**풀이:** **FCFS(First Come, First Served)**는 출력 포트에 먼저 도착한 패킷부터 보냅니다. 먼저 줄을 선 사람이 먼저 서비스를 받는 방식이며, **FIFO**라고도 부릅니다.

PPT는 scheduling 방식으로 **first come, first served / priority / round robin / weighted fair queueing**을 나열한 뒤 차례로 설명합니다.

**▸ Scheduling policies: priority — p.33**

> **PPT 원문:**  
> “arriving traffic classified, queued by class”  
> “any header fields can be used for classification”  
> “send packet from highest priority queue that has buffered packets”  
> “FCFS within priority class”

**풀이:**

1. 헤더 필드를 이용해 도착한 패킷을 **class별로 분류**합니다.
2. 각 class의 대기열에 넣습니다.
3. 패킷이 있는 대기열 중 **가장 높은 우선순위 대기열**에서 선택합니다.
4. **같은 우선순위 안에서는 FCFS**로 처리합니다.

PPT 예시의 전송 순서는 **1 → 3 → 2 → 4 → 5**입니다. 전체 도착 순서만 따르는 FCFS와 달리, 높은 우선순위 패킷 3이 낮은 우선순위 패킷 2보다 먼저 선택됩니다.

**▸ Scheduling policies: round robin — p.34**

> **PPT 원문:**  
> “arriving traffic classified, queued by class”  
> “any header fields can be used for classification”  
> “server cyclically, repeatedly scans class queues, sending one complete packet from each class (if available) in turn”

**풀이:** **Round Robin(RR)**도 class별 대기열을 사용합니다. 이 대기열들을 **차례대로 반복 방문하면서, 패킷이 있으면 완전한 패킷 하나씩** 보냅니다.

여러 줄을 번갈아 방문하여 한 명씩 처리하는 방식입니다. PPT의 기준은 **각 class에서 패킷 하나씩**입니다.

**▸ Scheduling policies: weighted fair queueing — p.35**

> **PPT 원문:**  
> “generalized Round Robin”  
> “each class, i, has weight, wi, and gets weighted amount of service in each cycle”  
> “minimum bandwidth guarantee (per-traffic-class)”

**풀이:** **Weighted Fair Queuing(WFQ)**은 RR을 일반화하여, class마다 **weight(가중치)**를 주고 그 비율에 따라 서비스를 배분합니다.

PPT 그림에는 \(w_1,w_2,w_3\)가 표시되어 있습니다. 모든 class를 동일한 비중으로 취급하는 대신, 가중치에 따른 몫을 배분하여 **traffic class별 최소 대역폭 보장**을 제공합니다. Chapter_4-1.pdf

**3. 수식 및 핵심 메커니즘 해부**

**① Switching fabric의 이상적인 처리 속도 — p.23**

**PPT 원형:**

\[ NR \]

PPT는 그림에 **“rate: NR, ideally”**라고 표기합니다.

|기호|의미|단위|
|---|---|---|
|\(N\)|입력 포트 수|개수|
|\(R\)|각 입력·출력 링크의 전송률|전송률 단위. 예: bit/s|
|\(NR\)|\(N\)개 입력의 전송률을 합친 값|\(R\)과 같은 단위|

**의미 풀이:** 포트마다 \(R\)의 속도로 동시에 들어올 수 있으므로 전체 입력은 \(N\)배가 됩니다. \(N\)이나 \(R\)이 커지면 이를 따라잡는 데 필요한 fabric의 처리 속도도 커집니다. 다만 특정 출력 링크로 패킷이 몰리는 경우의 출력 대기열은 별도로 발생할 수 있습니다.

**② WFQ의 서비스 배분 비율 — p.35**

**PPT 원형:**

\[ \frac{w_i}{\sum_j w_j} \]

|기호|의미|단위|
|---|---|---|
|\(i\)|현재 살펴보는 class|구분 번호|
|\(w_i\)|class \(i\)의 가중치|비율 계산에 쓰는 상대값|
|\(j\)|합산 대상 class를 가리키는 번호|구분 번호|
|\(\sum_j w_j\)|class들의 가중치 합|상대값|
|전체 분수|class \(i\)가 받는 서비스의 비율|무차원|

**의미 풀이:** 전체 가중치 합에서 자신의 가중치가 차지하는 몫입니다. 다른 가중치가 일정할 때 \(w_i\)가 커지면 자신의 몫이 커집니다. 자신의 \(w_i\)가 일정한 상태에서 다른 class의 가중치가 커지면 자신의 몫은 작아집니다.

**③ 패킷 하나가 라우터를 통과하는 순서**

|순서|처리|
|---|---|
|1|입력 포트에서 물리·링크 계층 수신 처리|
|2|헤더와 forwarding table을 비교하여 출력 포트 결정|
|3|바로 이동할 수 없다면 입력 대기열에서 대기|
|4|switching fabric을 통해 출력 포트로 이동|
|5|출력 링크보다 빨리 도착하면 출력 버퍼에서 대기|
|6|buffer management로 버퍼 관리, scheduling으로 다음 전송 패킷 선택|
|7|출력 포트에서 링크·물리 계층 송신 처리|

**4. 흐름 정리 및 다음 연결고리**

이번에는 라우터가 **출력 포트를 찾고, 패킷을 이동시키고, 대기 중인 패킷을 관리하는 과정**을 배웠습니다. 다음에는 이 과정에서 라우터가 읽는 **IP datagram의 구조와 IP 주소**, 그리고 NAT·IPv6를 살펴봅니다.
