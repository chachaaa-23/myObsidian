📍 Chapter 4. Network Layer: Data Plane > 3. IP: the Internet Protocol (슬라이드 p.3–39)

## 1. 이 중간 주제의 큰 흐름 (Big Picture)

앞에서는 라우터가 패킷을 입력 포트에서 출력 포트로 옮기는 과정을 배웠다. 이제 그 패킷인 **IP datagram의 구조**, 목적지를 식별하는 **IP 주소**, 주소를 묶고 할당하는 **subnet·CIDR·DHCP**를 살펴본다. 이어서 주소를 계층적으로 묶어 경로 정보를 알리는 방법을 배우고, IPv4 주소 부족 문제에서 **NAT와 IPv6**로 연결된다. 마지막에는 IPv4와 IPv6가 함께 존재할 때 IPv6 패킷을 IPv4 안에 담아 전달하는 **tunneling**을 설명한다.

## 2. 소주제별 PPT 원문 인용 및 개념 풀이

### ▸ Network Layer: Internet — p.3

> **PPT 원문:** “IP protocol” — “datagram format”, “addressing”, “packet handling conventions”
> 
> “ICMP protocol” — “error reporting”, “router ‘signaling’”
> 
> “Path-selection algorithms: implemented in” — “routing protocols (OSPF, BGP)”, “SDN controller”

**풀이:** 그림은 인터넷 네트워크 계층의 역할들을 함께 보여준다. IP는 패킷 형식·주소·패킷 처리 규칙을 담당하고, 경로 선택 알고리즘은 forwarding table과 연결된다. ICMP는 오류 보고와 라우터의 signaling을 담당한다. 네트워크 계층 위에는 TCP·UDP, 아래에는 link layer와 physical layer가 있다. 이번 중간 주제에서는 이 중 **IP**를 따라간다.

### ▸ IP Datagram format — p.4

> **PPT 원문:** “payload data (variable length, typically a TCP or UDP segment)”
> 
> “Maximum length: 64K bytes” / “Typically: 1500 bytes or less”

**풀이:** datagram은 **전달에 필요한 정보가 담긴 header**와 **운반할 내용인 payload**로 구성된다. 그림의 가로 폭은 32 bits다. payload는 가변 길이이며 보통 TCP 또는 UDP segment다. PPT는 최대 길이를 64K bytes, 일반적인 길이를 1500 bytes 이하로 제시한다.

|PPT 필드명·설명 원문|쉬운 풀이|
|---|---|
|`ver`: “IP protocol version number”|IP 버전 번호|
|`head. len`: “header length(bytes)”|헤더의 길이를 나타내는 항목. 괄호는 PPT 표기를 보존한 것|
|`type of service`: “diffserv (0:5)”, “ECN (6:7)”|서비스 구분과 혼잡 알림에 관련된 비트 영역|
|`length`: “total datagram length (bytes)”|헤더와 데이터를 포함한 datagram 전체 길이|
|`16-bit identifier`, `flgs`, `fragment offset`: “fragmentation/reassembly”|나뉜 조각들을 식별하고 재조립하는 데 사용하는 정보|
|`time to live`: “remaining max hops (decremented at each router)”|앞으로 통과할 수 있는 최대 홉 수. 각 라우터에서 감소|
|`upper layer`: “upper layer protocol (e.g., TCP or UDP)”|payload를 어떤 상위 프로토콜로 넘길지 표시|
|`header checksum`|헤더의 오류 검사에 사용하는 값|
|`source IP address`: “32-bit source IP address”|32비트 송신지 주소|
|`destination IP address`: “32-bit destination IP address”|32비트 목적지 주소|
|`options (if any)`: “e.g., timestamp, record route taken”|timestamp나 지나온 경로 기록 등의 선택 정보|
|`payload data`|운반하는 실제 데이터|

> **PPT 원문:** “20 bytes of TCP”, “20 bytes of IP”, “= 40 bytes + app layer overhead for TCP+IP”

**풀이:** PPT 예시에서는 TCP와 IP 헤더만 합쳐도 40 bytes가 필요하다. 데이터 외에 전달·처리를 위한 부가 정보가 붙는다는 의미다. 계산은 3절에서 다시 풀어 쓴다.

### ▸ IP fragmentation/reassembly — p.5–6

> **PPT 원문:** “network links have MTU (max. transfer size) - largest possible link-level frame”
> 
> “different link types, different MTUs”
> 
> “large IP datagram divided (‘fragmented’) within net”
> 
> “one datagram becomes several datagrams” / “‘reassembled’ only at destination”
> 
> “IP header bits used to identify, order related fragments”

**풀이:** 링크마다 한 번에 운반할 수 있는 크기의 제한인 **MTU**가 다르다. 큰 datagram이 더 작은 크기만 통과시킬 수 있는 링크를 만나면 여러 조각으로 나뉜다. 나뉜 조각은 **목적지에서만 재조립**하며, IP 헤더의 식별자·위치 정보를 이용해 관련 조각을 맞춘다. 큰 짐을 여러 상자로 나누고, 같은 짐의 조각임을 표시한 뒤 도착지에서 합치는 모습이다.

> **PPT 원문:** “4000 byte datagram”, “MTU = 1500 bytes”, “1480 bytes in data field”, “offset = 1480/8”

|항목|원래 datagram|조각 1|조각 2|조각 3|
|---|--:|--:|--:|--:|
|`length`|4000|1500|1500|1040|
|`ID`|x|x|x|x|
|`offset`|0|0|185|370|
|`fragflag`|0|1|1|0|

**풀이:** 모든 조각의 ID가 같아 같은 원본에서 나왔음을 알 수 있다. `offset`은 원본 데이터 안에서 조각이 시작하는 위치이며, <mark style="background: #ABF7F7A6;">예제는 이를 8 bytes 단위로 표현</mark>한다. `fragflag=1`은 뒤에 조각이 더 있다는 표시이고, 마지막 조각은 0이다. 헤더를 제외한 데이터 크기와 offset 계산은 3절에서 단계별로 다룬다.

### ▸ IP addressing: introduction — p.7–9

> **PPT 원문:** “IP address: 32-bit identifier associated with each host or router interface”
> 
> “interface: connection between host/router and physical link”
> 
> “router’s typically have multiple interfaces”
> 
> “host typically has one or two interfaces (e.g., wired Ethernet, wireless 802.11)”

**풀이:** 주소가 연결되는 대상은 **interface**, 즉 호스트나 라우터가 물리 링크와 연결되는 지점이다. 라우터는 여러 링크를 연결하므로 보통 여러 인터페이스를 갖는다. 호스트도 유선 Ethernet과 무선 Wi-Fi처럼 인터페이스를 하나 또는 둘 가질 수 있다.

> **PPT 원문:** “dotted-decimal IP address notation:”
> 
> `223.1.1.1 = 11011111 00000001 00000001 00000001`

**풀이:** 32비트를 8비트씩 네 묶음으로 나누고 각 묶음을 십진수로 쓴 것이 점으로 구분된 주소다. 여기서는 각각 223, 1, 1, 1이다. p.7–8은 같은 주소·인터페이스 그림을 반복한다.

> **PPT 원문:** “wired Ethernet interfaces connected by Ethernet switches”
> 
> “wireless WiFi interfaces connected by WiFi base station”
> 
> “For now: don’t need to worry about how one interface is connected to another (with no intervening router)”

**풀이:** p.9는 유선 인터페이스는 Ethernet switch, 무선 인터페이스는 Wi-Fi base station을 통해 연결된다고 답한다. 그 구체적인 연결 방식은 Chapter 6에서 다루며, 지금은 **중간에 라우터를 거치지 않고 연결된 인터페이스들**이라는 점에 집중한다.

### ▸ Subnets — p.10–12

> **PPT 원문:** “device interfaces that can physically reach each other without passing through an intervening router”
> 
> “subnet part: devices in same subnet have common high order bits”
> 
> “host part: remaining low order bits”

**풀이:** **subnet**은 중간 라우터를 통과하지 않고 서로 도달할 수 있는 인터페이스들의 묶음이다. 같은 subnet의 주소들은 앞쪽 비트인 **subnet part**를 공유하고, 나머지 뒤쪽 비트가 **host part**다. 공통된 앞부분이 같은 구역을 나타내고 뒤쪽이 그 구역 안의 인터페이스를 구분한다고 이해하면 된다.

> **PPT 원문:** “detach each interface from its host or router, creating ‘islands’ of isolated networks”
> 
> “each isolated network is called a subnet”
> 
> “subnet mask: /24 (high-order 24 bits: subnet part of IP address)”

**풀이:** subnet을 세는 방법은 인터페이스를 호스트·라우터 본체에서 떼어냈다고 상상하는 것이다. 링크로 연결되어 남는 각각의 **섬**이 subnet이다. `/24`는 앞 24비트가 subnet 부분이라는 뜻이다.

- p.10–11의 그림: `223.1.1.0/24`, `223.1.2.0/24`, `223.1.3.0/24`의 **3개 subnet**.
- p.12의 질문: “where are the subnets?”, “what are the /24 subnet addresses?”
- p.12의 표시: `223.1.1/24`, `223.1.2/24`, `223.1.3/24`, `223.1.7/24`, `223.1.8/24`, `223.1.9/24`의 **6개 subnet**.

라우터 사이를 연결하는 링크도 이 섬 구분에 포함된다는 점을 그림에서 확인해야 한다.

### ▸ IP addressing: CIDR — p.13

> **PPT 원문:** “CIDR: Classless InterDomain Routing (pronounced ‘cider’)”
> 
> “subnet portion of address of arbitrary length”
> 
> “address format: a.b.c.d/x, where x is # bits in subnet portion of address”

**풀이:** subnet 부분이 항상 24비트일 필요는 없다. **CIDR**은 필요한 길이만큼 앞부분을 subnet으로 지정하고 `/x`로 그 길이를 표시한다.

> **PPT 예시:** `200.23.16.0/23`
> 
> `11001000 00010111 00010000 00000000`

앞 23비트가 subnet 부분이고, 나머지 9비트가 host 부분이다. 즉 세 번째 8비트 묶음의 마지막 비트부터 host 부분에 들어간다.

### ▸ Exercise — p.14

> **PPT 원문:** “Suppose all of the interfaces in each of these three subnets are required to have the prefix 223.1.17/24.”
> 
> “Subnet 1 is required to support up to 62 interfaces, Subnet 2 is to support up to 106 interfaces, and Subnet 3 is to support up to 15 interfaces.”
> 
> “Provide three network addresses (of the form a.b.c.d/x) that satisfy these constraints.”

**풀이:** 공통 주소 공간 `223.1.17/24`를 필요한 크기에 맞춰 세 구역으로 나누는 문제다. PPT 풀이는 가장 큰 Subnet 2부터 배정한다.

| PPT 풀이 순서                        | PPT에 적힌 비교식       | PPT 주소 범위                   | PPT 제시 답          |
| -------------------------------- | ----------------- | --------------------------- | ----------------- |
| Subnet 2: 106 interfaces         | $106 < 128 = 2^7$ | 223.1.17.0 ~ 223.1.17.127   | `223.1.17.0/25`   |
| Subnet 1: 62 interfaces          | $62 < 64 = 2^6$   | 223.1.17.128 ~ 223.1.17.191 | `223.1.17.128/26` |
| Subnet 3: 풀이 줄에는 “16 interfaces” | $15 < 16 = 2^4$   | 223.1.17.192 ~ 223.1.17.207 | `223.1.17.192/28` |

**풀이:** 주소 블록의 크기는 남겨 둔 비트 수의 2의 거듭제곱으로 정해진다. 7·6·4비트를 남겼으므로 prefix 길이는 각각 25·26·28이다. 풀이의 이진수 범위를 8비트로 맞춰 쓰면 `00000000~01111111`, `10000000~10111111`, `11000000~11001111`이다.

**원문 확인이 필요한 지점:** 문제는 Subnet 3에 **15 interfaces**를 요구하지만 풀이 줄에는 **“16 interfaces”**라고 적혀 있고, 답은 `/28`이다. 또한 이 풀이는 주소 블록의 총 개수와 실제 인터페이스에 배정 가능한 개수를 구분해 설명하지 않는다. 따라서 여기서는 **교수님 PPT의 제시 답**을 그대로 보존하며, `/28`이 15개 인터페이스 요구를 충족한다는 결론까지 검증된 것으로 취급하지 않는다. 이 부분은 강의의 주소 배정 가정 또는 오타 여부 확인이 필요하다.

### ▸ IP addresses: how to get one? — p.15

> **PPT 원문:** “How does a host get IP address within its network (host part of address)?”
> 
> “How does a network get IP address for itself (network part of address)”
> 
> “hard-coded by sysadmin in config file (e.g., /etc/rc.config in UNIX)”
> 
> “DHCP: Dynamic Host Configuration Protocol” / “‘plug-and-play’”

**풀이:** 주소를 나눌 수 있다는 것과 실제로 주소를 받아 쓰는 것은 별개의 문제다. PPT는 **호스트가 자기 주소를 받는 문제**와 **네트워크가 공통 주소 영역을 받는 문제**를 구분한다. 먼저 호스트의 주소는 관리자가 설정 파일에 직접 지정하거나 DHCP로 동적으로 받을 수 있다.

### ▸ DHCP: Dynamic Host Configuration Protocol — p.16

> **PPT 원문:** “host dynamically obtains IP address from network server when it ‘joins’ network”
> 
> “can renew its lease on address in use”
> 
> “allows reuse of addresses (only hold address while connected/on)”
> 
> “support for mobile users who join/leave network”

**풀이:** DHCP는 네트워크에 들어온 호스트에게 주소를 빌려준다. 사용 중인 주소의 **lease**를 갱신할 수 있고, 연결되어 사용하는 동안 주소를 점유하므로 주소를 재사용할 수 있다. 네트워크에 들어오고 나가는 이동 사용자에게도 적합하다.

> **PPT 원문:** “host broadcasts DHCP discover msg [optional]” → “DHCP server responds with DHCP offer msg [optional]” → “host requests IP address: DHCP request msg” → “DHCP server sends address: DHCP ack msg”

**풀이:** 주소를 찾고, 제안받고, 요청하고, 확인받는 흐름이다. PPT에서 **discover와 offer에는 optional**이 붙어 있다. 생략 조건은 p.18에서 이어진다.

### ▸ DHCP client-server scenario — p.17–18

> **PPT 원문:** “Typically, DHCP server will be co-located in router, serving all subnets to which router is attached”

**풀이:** p.17은 `223.1.2.5`의 DHCP server와 새로 도착한 클라이언트를 보여준다. PPT는 DHCP server가 보통 라우터와 함께 배치되어 연결된 subnet들에 서비스를 제공하는 경우를 설명한다.

|메시지|src IP, port — 원문|dest IP, port — 원문|yiaddr|transaction ID|lifetime|
|---|---|---|---|--:|---|
|DHCP discover|`0.0.0.0, 68`|`255.255.255.255, 67`|`0.0.0.0`|654|표기 없음|
|DHCP offer|`223.1.2.5, 67`|`255.255.255.255, 68`|`223.1.2.4`|654|3600 secs|
|DHCP request|`0.0.0.0, 68`|`255.255.255.255, 67`|`223.1.2.4`|655|3600 secs|
|DHCP ACK|`223.1.2.5, 67`|`255.255.255.255, 68`|`223.1.2.4`|655|3600 secs|

**풀이:** 이 표는 **PPT 그림의 값 그대로**다. 아직 주소를 받지 못한 클라이언트는 출발지 `0.0.0.0`으로 나타나고, broadcast 목적지는 `255.255.255.255`다. 서버 쪽 포트는 67, 클라이언트 쪽 포트는 68이다. `yiaddr`에는 클라이언트에게 제시·할당하는 주소가 나타나며, `transaction ID`는 대응되는 교환을 구분하고, `lifetime`은 사용 시간을 나타낸다.

> **PPT 원문:** “Broadcast: is there a DHCP server out there?”
> 
> “Broadcast: I’m a DHCP server! Here’s an IP address you can use”
> 
> “Broadcast: OK. I would like to use this IP address!”
> 
> “Broadcast: OK. You’ve got that IP address!”

**풀이:** “서버 있나요?” → “이 주소를 쓰세요” → “그 주소를 쓰겠습니다” → “사용이 확인되었습니다”의 대화다.

> **PPT 원문:** “The two steps above can be skipped ‘if a client remembers and wishes to reuse a previously allocated network address’ [RFC 2131]”

**풀이:** 클라이언트가 이전에 할당받은 주소를 기억하고 다시 사용하려는 경우, 앞의 discover·offer 두 단계를 생략할 수 있다고 설명한다.

### ▸ DHCP: more than IP addresses — p.19

> **PPT 원문:** “address of first-hop router for client”
> 
> “name and IP address of DNS sever”
> 
> “network mask (indicating network versus host portion of address)”

**풀이:** DHCP는 자기 IP 주소 외에도 **처음 거칠 라우터의 주소**, **DNS 서버의 이름·IP 주소**, **네트워크 부분과 호스트 부분을 나누는 mask**를 줄 수 있다. 따라서 주소 하나뿐 아니라 통신을 시작하는 데 필요한 설정들을 함께 얻는다.

### ▸ DHCP: example — p.20–21

> **PPT 원문:** “DHCP REQUEST message encapsulated in UDP, encapsulated in IP, encapsulated in Ethernet”
> 
> “Ethernet frame broadcast (dest: FFFFFFFFFFFF) on LAN, received at router running DHCP server”
> 
> “Ethernet demux’ed to IP demux’ed, UDP demux’ed to DHCP”

**풀이:** 노트북이 보내는 DHCP 요청은 **DHCP → UDP → IP → Ethernet** 순서로 포장된다. Ethernet 목적지 `FFFFFFFFFFFF`로 LAN에 broadcast하고, DHCP server가 실행되는 라우터가 받는다. 수신 측은 **Ethernet → IP → UDP → DHCP** 순서로 풀어 올린다. IP broadcast 주소와 Ethernet broadcast 주소는 서로 다른 계층의 주소다.

> **PPT 원문:** “DHCP server formulates DHCP ACK containing client’s IP address, IP address of first-hop router for client, name & IP address of DNS server”
> 
> “encapsulated DHCP server reply forwarded to client, demuxing up to DHCP at client”

**풀이:** 서버는 설정 정보를 담은 ACK를 만들어 되돌려 보낸다. 클라이언트가 이를 DHCP까지 풀어 올리면 자기 IP·DNS·첫 라우터 정보를 알게 된다. p.20–21은 앞에서 배운 계층별 encapsulation을 실제 설정 과정에 적용한 예다.

### ▸ IP addresses: how to get one? — p.22

> **PPT 원문:** “how does network get subnet part of IP address?”
> 
> “gets allocated portion of its provider ISP’s address space”
> 
> “ISP can then allocate out its address space in 8 blocks”

**풀이:** 이제 p.15의 두 번째 질문으로 돌아온다. 네트워크의 공통 주소 영역은 **ISP가 가진 주소 공간의 일부를 할당받아** 얻는다.

|PPT 항목|주소|
|---|---|
|ISP’s block|`200.23.16.0/20`|
|Organization 0|`200.23.16.0/23`|
|Organization 1|`200.23.18.0/23`|
|Organization 2|`200.23.20.0/23`|
|…|PPT도 중간 항목을 생략 부호로 표시|
|Organization 7|`200.23.30.0/23`|

`/20`에서 `/23`으로 3비트를 더 구분하면 8개 블록이 생긴다. 조직들의 주소가 ISP의 큰 주소 범위 안에 들어가는 **계층 구조**다.

### ▸ Hierarchical addressing: route aggregation — p.23

> **PPT 원문:** “hierarchical addressing allows efficient advertisement of routing information”
> 
> “Send me anything with addresses beginning 200.23.16.0/20”

**풀이:** Fly-By-Night-ISP는 조직별 `/23` 주소를 하나하나 외부에 나열하는 대신, 이를 포함하는 **`200.23.16.0/20` 전체를 자신에게 보내라고 알릴 수 있다**. 이것이 **route aggregation**이다. 그림의 다른 ISP인 ISPs-R-Us는 `199.31.0.0/16`을 광고한다.

### ▸ Hierarchical addressing: more specific routes — p.24–25

> **PPT 원문:** “Organization 1 moves from Fly-By-Night-ISP to ISPs-R-Us”
> 
> “ISPs-R-Us now advertises a more specific route to Organization 1”

**풀이:** Organization 1이 주소 `200.23.18.0/23`을 가진 채 ISP를 옮기면, 새 ISP는 자기 기존 범위 외에 **`200.23.18.0/23`도 자신에게 보내라**고 광고한다. 기존 ISP의 `/20`과 새 ISP의 `/23`이 모두 일치할 때는 앞서 배운 **longest prefix matching**으로 더 구체적인 `/23`이 선택된다. p.24–25는 이 이동과 더 구체적인 광고를 이어서 보여준다.

### ▸ IP addressing: last words ... — p.26

> **PPT 원문:** “ICANN: Internet Corporation for Assigned Names and Numbers”
> 
> “allocates IP addresses, through 5 regional registries (RRs) (who may then allocate to local registries)”
> 
> “manages DNS root zone, including delegation of individual TLD (.com, .edu , …) management”

**풀이:** ISP가 주소 블록을 얻는 상위 구조로 PPT는 **ICANN → 5개 regional registries → 필요에 따라 local registries**를 제시한다. ICANN의 DNS root zone 관리와 TLD 관리 위임도 함께 적혀 있다.

> **PPT 원문:** “ICANN allocated last chunk of IPv4 addresses to RRs in 2011”
> 
> “NAT (next) helps IPv4 address space exhaustion”
> 
> “IPv6 has 128-bit address space”

**풀이:** 32비트 IPv4 주소가 충분한가라는 질문에서, 주소 부족을 완화하는 NAT와 더 큰 주소 공간을 가진 IPv6로 넘어간다. 2011년 내용은 **PPT가 제시하는 역사적 설명**이다.

> **PPT 원문:** “Who the hell knew how much address space we needed?” — Vint Cerf

**풀이:** PPT는 IPv4 주소 길이를 32비트로 정했던 결정을 돌아보는 인용으로 이 부분을 마무리한다.

### ▸ Network layer: “data plane” roadmap — p.27

**풀이:** 현재 위치를 다시 표시하는 목차 슬라이드다. `IP: the Internet Protocol` 안에서 datagram format·addressing을 거쳐 **network address translation·IPv6**로 이어진다.

### ▸ NAT: network address translation — p.28–29

> **PPT 원문:** “NAT: all devices in local network share just one IPv4 address as far as outside world is concerned”
> 
> “all datagrams leaving local network have same source NAT IP address: 138.76.29.7, but different source port numbers”

**풀이:** 내부 기기들은 각자 주소가 있지만, 외부에서 보면 NAT의 IPv4 주소 하나를 공유한다. 그림의 내부에는 `10.0.0.1`, `.2`, `.3`, `.4`가 있고, 외부에 보이는 주소는 `138.76.29.7`이다. **같은 외부 IP를 쓰면서 서로 다른 source port로 통신을 구분**한다.

> **PPT 원문:** “private” IP address space “(10/8, 172.16/12, 192.168/16 prefixes)”

**풀이:** 내부 기기는 이런 사설 주소 공간의 32비트 주소를 쓴다. 그림은 로컬 네트워크를 `10.0.0/24`로 표시한다.

> **PPT 원문 — advantages:**
> 
> “just one IP address needed from provider ISP for all devices”
> 
> “can change addresses of host in local network without notifying outside world”
> 
> “can change ISP without changing addresses of devices in local network”
> 
> “security: devices inside local net not directly addressable, visible by outside world”

**풀이:** ISP에서 받을 주소를 줄이고, 내부 주소 변경과 ISP 변경을 서로 분리할 수 있다. 보안 관련 장점은 PPT 표현대로 **외부에서 내부 기기를 직접 주소 지정하거나 보지 못한다는 점**이다.

### ▸ NAT: network address translation — p.30–31

> **PPT 원문:** “outgoing datagrams: replace (source IP address, port #) of every outgoing datagram to (NAT IP address, new port #)”
> 
> “remember (in NAT translation table) every (source IP address, port #) to (NAT IP address, new port #) translation pair”
> 
> “incoming datagrams: replace (NAT IP address, new port #) in destination fields of every incoming datagram with corresponding (source IP address, port #) stored in NAT table”

**풀이:** 나갈 때 출발지 IP·port를 바꾸고 그 대응 관계를 기억한다. 응답이 들어오면 목적지 IP·port를 원래 내부 기기의 값으로 되돌린다. 우편을 대신 받아 전달하는 창구가 **외부 접수 번호와 내부 수신자**를 대응시켜 기억하는 모습이다.

|p.31 단계|Source|Destination|처리|
|---|---|---|---|
|1. 내부 호스트 송신|`10.0.0.1:3345`|`128.119.40.186:80`|내부 기기가 서버로 전송|
|2. NAT 통과 후|`138.76.29.7:5001`|`128.119.40.186:80`|출발지 변환·테이블 기록|
|3. 서버 응답 도착|`128.119.40.186:80`|`138.76.29.7:5001`|서버는 NAT 주소로 응답|
|4. 내부로 전달|`128.119.40.186:80`|`10.0.0.1:3345`|테이블을 찾아 목적지 복원|

PPT의 translation table: **WAN side `138.76.29.7, 5001` ↔ LAN side `10.0.0.1, 3345`**.

### ▸ NAT: network address translation — p.32

> **PPT 원문 — controversial:**
> 
> “routers ‘should’ only process up to layer 3”
> 
> “address ‘shortage’ should be solved by IPv6”
> 
> “violates end-to-end argument (port # manipulation by network-layer device)”
> 
> “NAT traversal: what if client wants to connect to server behind NAT?”

**풀이:** NAT는 네트워크 계층 장비가 port까지 바꾸므로 계층 역할과 end-to-end 관점의 논쟁이 있다. 주소 부족은 IPv6로 해결해야 한다는 주장도 있으며, 외부 클라이언트가 NAT 뒤의 서버에 접속하려 할 때 **NAT traversal** 문제가 생긴다.

> **PPT 원문:** “but NAT is here to stay” / “extensively used in home and institutional nets, 4G/5G cellular nets”

**풀이:** PPT는 이런 논쟁과 함께 가정·기관·4G/5G 네트워크에 NAT가 널리 사용된다는 점을 제시한다.

### ▸ IPv6: motivation — p.33

> **PPT 원문:** “initial motivation: 32-bit IPv4 address space would be completely allocated”
> 
> “speed processing/forwarding: 40-byte fixed length header”
> 
> “enable different network-layer treatment of ‘flows’”

**풀이:** 출발점은 IPv4 주소 공간의 소진이다. 추가 목표는 **40-byte 고정 길이 헤더로 처리·전달을 빠르게 하는 것**, 그리고 **flow별로 네트워크 계층에서 다른 처리를 가능하게 하는 것**이다.

### ▸ IPv6 datagram format — p.34

> **PPT 원문:** “priority: identify priority among datagrams in flow”
> 
> “flow label: identify datagrams in same ‘flow.’”
> 
> “128-bit IPv6 addresses”

|그림의 필드명|풀이|
|---|---|
|`ver`|IP 버전|
|`pri`|PPT가 설명하는 priority 항목|
|`flow label`|같은 flow에 속하는 datagram 식별|
|`payload len`|payload 길이|
|`next hdr`|다음 헤더를 나타내는 항목|
|`hop limit`|통과 가능한 홉 수를 제한하는 항목|
|`source address (128 bits)`|128비트 출발지 주소|
|`destination address (128 bits)`|128비트 목적지 주소|
|`payload (data)`|운반 데이터|

PPT 주소 예시: `2001:0db8:85a3:08d3:1319:8a2e:0370:7334`.

> **PPT 원문 — What’s missing (compared with IPv4):**
> 
> “no checksum (to speed processing at routers)”
> 
> “no fragmentation/reassembly”
> 
> “no options (available as upper-layer, next-header protocol at router)”

**풀이:** IPv4와 비교해 기본 헤더의 checksum과 fragmentation/reassembly 관련 항목이 빠져 있고, options는 기본 헤더 안에 두는 대신 next-header 방식으로 설명한다. 여기서 **“no fragmentation/reassembly”는 이 슬라이드의 헤더·라우터 처리 비교 문맥**으로 읽어야 한다. PPT에 없는 확장 헤더의 세부 동작까지 이 문장만으로 일반화하지 않는다.

### ▸ Transition from IPv4 to IPv6 — p.35

> **PPT 원문:** “not all routers can be upgraded simultaneously” / “no ‘flag days’”
> 
> “how will network operate with mixed IPv4 and IPv6 routers?”
> 
> “tunneling: IPv6 datagram carried as payload in IPv4 datagram among IPv4 routers (‘packet within a packet’)”
> 
> “tunneling used extensively in other contexts (4G/5G)”

**풀이:** 모든 라우터를 같은 날 한꺼번에 바꾸기 어려우므로 두 버전이 섞인 구간을 통과할 방법이 필요하다. **tunneling**은 IPv6 datagram 전체를 IPv4 datagram의 payload 안에 넣어 IPv4 구간을 통과시키는 방법이다. IPv6라는 내부 봉투를 IPv4라는 바깥 봉투로 감싸 운반한다고 이해하면 된다.

### ▸ Tunneling and encapsulation — p.36–37

> **PPT 원문:** “The usual: datagram as payload in link-layer frame”
> 
> “tunneling: IPv6 datagram as payload in a IPv4 datagram”

**풀이:** 보통 IPv6 datagram은 link-layer frame 안에 담겨 전달된다. p.36은 두 IPv6 라우터 사이에 Ethernet이 있는 경우와 IPv4 network가 있는 경우를 비교한다. p.37은 후자의 구간을 **IPv4 tunnel**로 표현하며, IPv6 datagram을 IPv4 datagram 안에 담는 계층 관계를 보여준다.

### ▸ Tunneling — p.38

> **PPT 원문:** “logical view”, “physical view”, “Note source and destination addresses!”

**풀이:** 논리적으로는 B와 E 사이가 IPv4 tunnel 하나로 보이지만, 물리적으로는 중간 IPv4 라우터 C·D를 지난다. **안쪽 주소와 바깥쪽 주소를 구분**하는 것이 그림의 핵심이다.

|구간|안쪽 IPv6 정보|바깥 IPv4 정보|
|---|---|---|
|A-to-B|`flow: X`, `src: A`, `dest: F`, data|없음|
|B에서 IPv4 tunnel로 진입|`Flow: X`, `Src: A`, `Dest: F`, data 유지|`src: B`, `dest: E`|
|IPv4 구간 B–C–D–E|IPv6 datagram이 payload로 실림|tunnel 입구 B와 출구 E를 주소로 사용|
|E-to-F|`flow: X`, `src: A`, `dest: F`, data|바깥 IPv4 포장을 벗긴 상태|

즉 **최종 통신은 A→F**, **IPv4 구간 운반은 B→E**다. B와 E의 주소를 최종 통신 당사자의 주소와 혼동하면 안 된다.

### ▸ IPv6: adoption — p.39

> **PPT 원문:** “Google: ~ 46% of clients access services via IPv6 (2023)”
> 
> “NIST: 1/3 of all US government domains are IPv6 capable”
> 
> “Long (long!) time for deployment, use”

**풀이:** 이는 **PPT에 실린 수치**이며 현재 통계로 갱신한 값이 아니다. Google 항목은 2023년 수치로 명시되어 있다. PPT의 강조점은 IPv6가 실제로 사용되고 있지만, 배포와 이용 확대에는 오랜 시간이 걸린다는 점이다.

## 3. 수식 및 핵심 메커니즘 해부

### 3-1. IP·TCP overhead — p.4

**PPT 수치·식:**
$20\ \text{bytes of TCP} + 20\ \text{bytes of IP} =40\ \text{bytes}$

PPT에는 여기에 “+ app layer overhead”가 이어진다. 각 20 bytes는 PPT 예시의 <mark style="background: #ABF7F7A6;">헤더 크기이며</mark>, 40 bytes는 두 헤더를 합친 부가 크기다. 이 계산은 실제 응용 데이터의 크기를 뜻하지 않는다.

### 3-2. Fragmentation — p.6

**PPT에 직접 적힌 식:**

$rm{offset}=1480/8$

- 1480: 첫 조각의 data field 크기, 단위 bytes.
- 8: <mark style="background: #ABF7F7A6;">offset 한 단위</mark>가 나타내는 <mark style="background: #ABF7F7A6;">데이터 크기</mark>, 단위 bytes.
- offset: 원본 데이터에서 조각이 시작하는 위치를 8 bytes 단위로 표현한 정수.

**PPT 숫자를 풀어 쓴 계산 — 별도의 원문 공식이 아님:**

$4000-20=3980\ \text{bytes of original data}$
$1500-20=1480\ \text{bytes of data per full fragment}$
$3980-1480-1480=1020\ \text{bytes of remaining data}$
$1020+20=1040\ \text{bytes in the last fragment}$
$\mathrm{offset}_1=0,\qquad \mathrm{offset}_2=\frac{1480}{8}=185,\qquad \mathrm{offset}_3=\frac{2960}{8}=370$

각 조각에도 헤더가 붙는다. offset은 **앞선 조각들의 헤더를 제외한 원본 데이터 위치**로 계산하므로 1500/8이 아니라 1480/8이다. 마지막 조각은 남은 데이터만 담으므로 1500 bytes보다 작다. MTU가 작아지면 한 조각에 담을 수 있는 데이터가 줄어들어 더 많은 조각이 필요할 수 있다.

### 3-3. 주소 표기와 CIDR — p.7·13

**PPT 주소 표현:**

$\[ 223.1.1.1 = 11011111\ 00000001\ 00000001\ 00000001 \]\[ \mathrm{a.b.c.d}/x \]$

- a, b, c, d: 각각 8비트 주소 묶음을 십진수로 나타낸 값.
- x: subnet 부분의 비트 수. 단위 bits.
- PPT의 `/23` 예시에서는 앞 23비트가 subnet 부분이다.

**설명용 계산:**

$\[ 32-23=9\ \text{host bits} \]$

prefix 길이가 길어지면 공통으로 고정된 앞부분이 늘고, 해당 블록에서 바꿀 수 있는 뒤쪽 비트는 줄어든다.

### 3-4. 서브넷 Exercise — p.14

**PPT 원형 비교식:**

$\[ 106 < 128 = 2^7 \]\[ 62 < 64 = 2^6 \]\[ 15 < 16 = 2^4 \]$

106·62·15는 문제의 요구 인터페이스 수이고, 128·64·16은 각 비트 수로 표현할 수 있는 **주소 값의 총 개수**다. 지수 7·6·4는 PPT가 남긴 host 비트 수다.

**설명용 prefix 계산:**

$\[ 32-7=25,\qquad 32-6=26,\qquad 32-4=28 \]$

총 주소 개수와 실제 할당 가능한 인터페이스 수의 차이를 PPT 풀이가 설명하지 않은 점, 그리고 Subnet 3의 표기 불일치는 앞의 주의사항을 따른다. 원문의 `/28`을 아무 설명 없이 다른 값으로 바꾸거나, 검증된 정답이라고 단정하지 않는다.

### 3-5. ISP 주소 블록 분할 — p.22

PPT는 `/20` 블록을 `/23` 블록 **8개**로 나눈다. 이를 풀어 쓴 계산은 다음과 같다.

$\[ 23-20=3\ \text{additional prefix bits},\qquad 2^3=8\ \text{blocks} \]$

추가한 3비트가 조직별 블록을 구분한다. 이 계층 구조 덕분에 밖에는 `/20` 하나로 묶어 광고할 수 있고, 예외적인 이동 조직에는 더 구체적인 `/23` 경로를 광고할 수 있다.

### 3-6. 단계별 동작 연결

| 메커니즘               | 순서                                                 | 핵심 구분                                 |
| ------------------ | -------------------------------------------------- | ------------------------------------- |
| DHCP               | discover → offer → request → ACK                   | 앞 두 단계는 PPT가 제시한 재사용 조건에서 생략 가능       |
| DHCP encapsulation | DHCP → UDP → IP → Ethernet, 수신 측에서는 역순             | 서로 다른 계층의 주소와 메시지 구분                  |
| NAT                | 출발지 IP·port 변환 → 대응 관계 저장 → 응답 수신 → 목적지 IP·port 복원 | 바뀌는 방향이 송신 시 source, 응답 시 destination |
| Tunneling          | B에서 IPv6를 IPv4에 담음 → IPv4 구간 운반 → E에서 꺼냄 → F로 전달   | 내부 A→F와 외부 B→E 구분                     |

## 4. 흐름 정리 및 다음 연결고리

이번에는 IP datagram의 형식에서 시작해 주소 구조·할당·집계, NAT의 주소·port 변환, IPv6와 tunneling까지 연결했다. 다음에는 라우터가 목적지 IP뿐 아니라 **여러 헤더 필드를 비교하고 다양한 동작을 수행하는 Generalized Forwarding, SDN**으로 확장한다.

---

📍 Chapter 4. Network Layer: Data Plane > 4. Generalized Forwarding, SDN (슬라이드 p.41–50)

## 1. 이 중간 주제의 큰 흐름 (Big Picture)

앞에서는 라우터가 **목적지 IP 주소**를 보고 출력 포트를 선택했다. 이 중간 주제는 그 판단을 패킷의 여러 헤더 필드로 확장하고, 일치한 패킷에 대해 전달·폐기·수정 등 여러 **action**을 수행하는 방법을 설명한다. 이를 나타내는 **flow table**을 통해 router, switch, firewall, NAT의 동작을 같은 방식으로 표현하고, 여러 장비의 테이블을 함께 설정해 네트워크 전체 동작을 만들 수 있다. 마지막에는 이러한 테이블을 **누가 계산하는가**라는 질문으로 Chapter 5의 control plane에 이어진다.

## 2. 소주제별 PPT 원문 인용 및 개념 풀이

### ▸ Generalized forwarding: match plus action — p.41

> **PPT 원문:** “Review: each router contains a forwarding table”
> 
> “destination-based forwarding: forward based on dest. IP address”
> 
> “‘match plus action’ abstraction: match bits in arriving packet, take action”
> 
> “many header fields can determine action”
> 
> “many action possible: drop/copy/modify/log packet”

**풀이:** 이전에 배운 destination-based forwarding은 **목적지 IP 주소와 일치하는 항목을 찾아 출력 포트로 보내는** 경우였다. generalized forwarding에서는 헤더의 **여러 필드**를 살펴 일치하는 규칙을 찾고, 규칙에 적힌 **action**을 수행한다. 예를 들어 목적지 주소만 확인할 수도 있고, 출발지 주소와 목적지 포트를 함께 확인할 수도 있다. 결과도 단순한 출력 포트 선택을 넘어 **drop, copy, modify, log**처럼 다양해진다. 그림의 forwarding table은 **flow table**이라고도 표시되어 있다.

### ▸ Flow table abstraction — p.42–43

> **PPT 원문:** “flow: defined by header field values (in link-, network-, transport-layer fields)”
> 
> “generalized forwarding: simple packet-handling rules”
> 
> “match: pattern values in packet header fields”
> 
> “actions: for matched packet: drop, forward, modify, matched packet or send matched packet to controller”
> 
> “priority: disambiguate overlapping patterns”
> 
> “counters: #bytes and #packets”

**풀이:** **flow**는 링크·네트워크·전송 계층 헤더의 필드 값으로 정의된 패킷들의 묶음이다. flow table의 한 규칙은 **어떤 값과 일치하는가(match)**, **일치하면 무엇을 하는가(action)**를 정한다. 여러 규칙에 동시에 일치하면 **priority**로 겹치는 패턴을 구분하고, **counters**는 해당 규칙과 관련된 바이트·패킷 수를 센다. PPT의 action 문장은 일부 어순이 매끄럽지 않지만, 뒤의 p.44에서는 전달·폐기·헤더 수정·컨트롤러 전송을 명확히 열거한다.

> **PPT p.43 원문:** “* : wildcard”
> 
> `src=10.1.2.3, dest=*.*.*.* send to controller`
> 
> `src=1.2.*.*, dest=*.*.*.* drop`
> 
> `src=*.*.*.*, dest=3.4.*.* forward(2)`

**풀이:** `*`는 **그 자리에 어떤 값이 와도 상관없다**는 뜻이다. 첫 규칙은 출발지가 `10.1.2.3`이면 목적지와 관계없이 컨트롤러로 보내고, 둘째는 출발지가 `1.2.*.*`에 맞으면 버리며, 셋째는 목적지가 `3.4.*.*`에 맞으면 포트 2로 보낸다. 여기서 `forward(2)`의 **2는 출력 포트 번호**다. 그림은 규칙의 **조건 → 동작**을 보여주기 위한 예시다.

### ▸ OpenFlow: flow table entries — p.44

> **PPT 원문:** “Match Action Stats”
> 
> “1. Forward packet to port(s)”
> 
> “2. Drop packet”
> 
> “3. Modify fields in header(s)”
> 
> “4. Encapsulate and forward to controller”
> 
> “Packet + byte counters”

**풀이:** OpenFlow의 표 항목은 **Match**, **Action**, **Stats**라는 세 묶음으로 읽으면 된다. 들어온 패킷의 헤더가 어떤 조건에 맞는지 확인하고, 일치하면 해당 동작을 수행하며, 패킷 수·바이트 수의 통계를 기록한다. **controller로 보낸다**는 action도 가능한데, controller의 구체적인 기능은 Chapter 5에서 이어진다.

> **PPT 표의 Match 필드명:** “Ingress Port”, “Src MAC”, “Dst MAC”, “Eth Type”, “VLAN ID”, “VLAN Pri”, “IP ToS”, “IP Proto”, “IP Src”, “IP Dst”, “TCP/UDP Src Port”, “TCP/UDP Dst Port”
> 
> **PPT의 계층 표시:** “Link layer”, “Network layer”, “Transport layer”

**풀이:** `Ingress Port`는 패킷이 들어온 포트이고, `Src/Dst MAC`은 링크 계층 주소, `IP Src/Dst`는 네트워크 계층 주소, `TCP/UDP Src/Dst Port`는 전송 계층 포트다. `Eth Type`, `VLAN ID`, `VLAN Pri`, `IP ToS`, `IP Proto`도 그림에 표시된 비교 대상 필드다. 핵심은 **한 계층의 목적지 주소만 보지 않고 <mark style="background: #ABF7F7A6;">여러 계층의 필드로 규칙을 만들 수 있</mark>다**는 것이다.

### ▸ OpenFlow: examples — p.45

> **PPT 원문:** “IP datagrams destined to IP address 51.6.0.8 should be forwarded to router output port 6”
> 
> “Block (do not forward) all datagrams destined to TCP port 22 (ssh port #)”
> 
> “Block (do not forward) all datagrams sent by host 128.119.1.1”

|PPT가 제시한 장치 예|Match에 쓰는 핵심 필드|Action|쉬운 풀이|
|---|---|---|---|
|Destination-based forwarding|`IP Dst = 51.6.0.8`|`port6`|이 IP로 가는 패킷을 출력 포트 6에 전달|
|Firewall: 목적지 포트 차단|`TCP d-port = 22`|`drop`|SSH 포트 22로 가는 패킷을 전달하지 않음|
|Firewall: 송신 호스트 차단|`IP Src = 128.119.1.1`|`drop`|이 출발지에서 보낸 패킷을 전달하지 않음|

**풀이:** 같은 **match+action** 형식으로 라우터의 목적지 기반 전달과 방화벽의 차단 규칙을 모두 나타낼 수 있다. 그림의 `*`들은 각 예시에서 **판단에 사용하지 않는 다른 필드들**이다.

### ▸ OpenFlow: examples — p.46

> **PPT 원문:** “Layer 2 destination-based forwarding: layer 2 frames with destination MAC address 22:A7:23:11:E1:02 should be forwarded to output port 3”

**풀이:** 이번에는 IP 목적지가 아닌 **목적지 MAC 주소**를 비교한다. MAC 주소가 `22:A7:23:11:E1:02`인 프레임에 일치하면 **포트 3으로 전달**한다. p.45의 IP 기반 예와 p.46의 MAC 기반 예는 **match 필드를 바꾸면 다른 계층의 전달 동작도 나타낼 수 있다**는 연결이다.

### ▸ OpenFlow abstraction — p.47

> **PPT 원문:** “match+action: abstraction unifies different kinds of devices”

|PPT의 장치|PPT 원문 Match|PPT 원문 Action|직관적인 풀이|
|---|---|---|---|
|Router|“longest destination IP prefix”|“forward out a link”|목적지 IP prefix를 보고 링크 선택|
|Switch|“destination MAC address”|“forward or flood”|목적지 MAC을 보고 전달하거나 flood|
|Firewall|“IP addresses and TCP/UDP port numbers”|“permit or deny”|주소·포트 조건으로 허용 또는 거부|
|NAT|“IP address and port”|“rewrite address and port”|주소·포트 값을 다시 씀|

**풀이:** 장비마다 살피는 필드와 동작은 다르지만 모두 **조건을 비교한 다음 해당 동작을 한다**는 공통 구조로 볼 수 있다. PPT는 이 공통 구조를 **OpenFlow abstraction**이라고 부른다. 여기서의 `flood`는 switch가 하나의 출력 포트만 고르는 대신 여러 포트 쪽으로 전달하는 동작을 가리킨다.

### ▸ OpenFlow example — p.48–49

> **PPT 원문:** “Orchestrated tables can create network-wide behavior, e.g.,: datagrams from hosts h5 and h6 should be sent to h3 or h4, via s1 and from there to s2”

**풀이:** 장비 하나의 규칙은 국소적으로 동작한다. 그런데 **여러 switch의 flow table을 함께 설정**하면, h5·h6에서 시작한 datagram이 **s1을 거쳐 s2로 간 뒤 h3 또는 h4에 도착**하도록 네트워크 전체의 경로를 만들 수 있다. 그림의 호스트 주소는 h5=`10.3.0.5`, h6=`10.3.0.6`, h3=`10.2.0.3`, h4=`10.2.0.4`이며 h1=`10.1.0.1`, h2=`10.1.0.2`도 함께 표시된다.

> **PPT p.49의 규칙 표현:**
> 
> `IP Src = 10.3.*.*`, `IP Dst = 10.2.*.*` → `forward(3)`
> 
> `ingress port = 2`, `IP Dst = 10.2.0.3` → `forward(3)`
> 
> `ingress port = 2`, `IP Dst = 10.2.0.4` → `forward(4)`
> 
> `ingress port = 1`, `IP Src = 10.3.*.*`, `IP Dst = 10.2.*.*` → `forward(4)`

**풀이:** 패킷이 **어느 포트로 들어왔는지**, **출발지·목적지 IP가 무엇인지**를 비교하고 각 장비의 지정 출력 포트로 보낸다. 특히 마지막 구간에서는 목적지가 h3인지 h4인지에 따라 출력 포트가 달라진다. 같은 `forward(3)`도 **그 규칙이 설치된 switch의 포트 3**이라는 뜻이므로, 서로 다른 switch의 포트 번호를 하나의 공통 번호로 읽지 않는다.

### ▸ Generalized forwarding: summary — p.50

> **PPT 원문:** “‘match plus action’ abstraction: match bits in arriving packet header(s) in any layers, take action”
> 
> “matching over many fields (link-, network-, transport-layer)”
> 
> “local actions: drop, forward, modify, or send matched packet to controller”
> 
> “‘program’ network-wide behaviors”

**풀이:** 개별 패킷의 여러 계층 헤더를 보고 **장비 안에서 할 일**을 정한다. 그런 규칙을 여러 장비에 배치하면 **전체 네트워크에서 패킷이 어떻게 처리될지도 설계**할 수 있다.

> **PPT 원문:** “simple form of ‘network programmability’”
> 
> “programmable, per-packet ‘processing’”
> 
> “historical roots: active networking”
> 
> “today: more generalized programming: P4 (see p4.org).”

**풀이:** PPT는 이를 **패킷별 처리를 프로그래밍하는 간단한 형태**로 정리한다. 역사적 연결점으로 active networking을, 더 일반화된 프로그래밍의 이름으로 P4를 언급한다. 이 슬라이드에는 둘의 상세 동작은 제시되어 있지 않다.

## 3. 수식 및 핵심 메커니즘 해부

**이 중간 주제에는 계산 수식이 없다.** 핵심은 다음 처리 순서다.

1. **Match:** 도착한 패킷의 ingress port와 링크·네트워크·전송 계층 헤더 필드를 flow table의 패턴과 비교한다. `*`는 해당 값을 조건으로 제한하지 않는다.
2. **Priority:** 패킷이 여러 패턴에 동시에 일치할 때 겹치는 규칙을 구분한다.
3. **Action:** 선택한 규칙에 따라 전달·폐기·헤더 수정·controller로의 전달 등을 수행한다.
4. **Stats:** 해당 규칙에 대한 패킷 수와 바이트 수를 센다.
5. **여러 장비의 연결:** 각 switch의 규칙을 함께 배치하면 p.48–49처럼 전체 경로가 만들어진다.

**p.43의 짧은 예:** `src=1.2.*.*`에 일치한 패킷은 목적지가 무엇이든 `drop` 규칙의 대상이다. `src=*.*.*.*, dest=3.4.*.*`에 일치하면 `forward(2)`의 대상이다. 두 조건에 동시에 맞는 상황에는 PPT p.42가 제시한 **priority**가 어떤 규칙을 적용할지 구분한다.

## 4. 흐름 정리 및 다음 연결고리

Chapter 4는 목적지 IP에 따른 forwarding에서 시작해 **여러 필드를 비교하고 다양한 동작을 수행하는 flow table**까지 확장했다. 다음 슬라이드 p.51은 “forwarding tables ... or flow tables ... computed?”라고 묻고, **“by the control plane (next chapter)”**이라고 답한다. 따라서 다음 중간 주제에서는 Chapter 5의 **introduction**을 따라 control plane이 어떻게 구성되는지 배운다.