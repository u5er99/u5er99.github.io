---
title: "이더리움 Validator 운영: PeerDAS 이후의 인프라 리스크"
date: 2026-05-29 00:00:00 +0900
categories: [web3]
tags: [Upside, Ethereum, Validator, PeerDAS]
excerpt: "최근 Validator에 관심을 두고 조사하던 중, 글로벌 최상위 규모의 이더리움 Validator 인프라를 수년간 운영해 온 Four Pillars 소속 Rejamong 리서처님의 인프라 관련 자료를 접했다."
---

<div class="upside-article" style="overflow-wrap:anywhere">
<p><img alt="user99 · Upside Academy 3기" height="131" src="/assets/img/ethereum-validator-peerdas/author.png" width="741"/></p>
<p>최근 Validator에 관심을 두고 조사하던 중, 글로벌 최상위 규모의 이더리움 Validator 인프라를 수년간 운영해 온 Four Pillars 소속 Rejamong 리서처님의 인프라 관련 자료를 접했다. 이번 글에서는 이 자료를 바탕으로, 단순한 소프트웨어 매뉴얼을 넘어 실무적인 관점에서의 Validator 인프라 운영과 아키텍처 설계 원칙을 정리해 보고자 한다.</p>
<p>이더리움 Validator 운영은 겉으로 드러나는 구조보다 훨씬 많은 판단을 요구한다. ETH를 예치하고 클라이언트를 실행하는 것은 시작점일 뿐이며, 실제 운영에서는 클라이언트 구성, 키 관리, 서명 경로, 네트워크 레이턴시, 장애 복구, 모니터링 체계까지 함께 고려해야 한다.</p>
<p>특히 운영 규모가 커질수록 개별 서버의 안정성보다 중요한 것은 장애가 발생했을 때 그 영향이 어디까지 전파되는지를 통제하는 일이다. 서버가 한 번 멈추는 것도 문제지만, 더 위험한 것은 특정 클라이언트에 운영 지분이 몰리는 것, 같은 키가 여러 환경에서 동시에 서명하는 것, 네트워크 지연으로 인해 블록 제안 기회를 놓치는 것이다.</p>
<p>PeerDAS 적용 이후에는 이 문제가 다른 방식으로 복잡해졌다. PeerDAS는 모든 노드가 전체 blob 데이터를 직접 보관하고 전파해야 하는 부담을 줄이기 위해 설계된 구조지만, 그렇다고 모든 운영자의 부담이 동일하게 줄어드는 것은 아니다. 기본적인 custody requirement는 연결된 validator 지분 규모에 따라 증가하며, 일정 규모 이상에서는 모든 data column을 custody하는 supernode가 요구될 수 있다. 다만 클라이언트 설정에 따라 stake 규모와 별개로 supernode 또는 semi-supernode처럼 더 많은 column을 custody·serving하는 운영도 가능하므로, 실제 네트워크 대역폭과 디스크 I/O 부담은 지분 규모와 노드 운영 모드를 함께 봐야 한다.</p>
<p>여기에 MaxEB로 인해 하나의 Validator key에 연결될 수 있는 자본 규모까지 커지면서, Validator 운영은 단순한 uptime 관리보다 장애 전파, 데이터 처리 책임, 손실 범위를 함께 설계하는 문제에 가까워지고 있다.</p>

<h2><strong>1. 운영의 관점</strong></h2>
<p>Validator 운영에서 중요한 것은 개별 서버가 살아 있는지 여부만이 아니다. 더 중요한 것은 장애가 발생했을 때 그 영향이 어디까지 전파되는가다.</p>
<p>실행 클라이언트 장애가 곧바로 서명 키의 위험으로 이어져서는 안 된다. 특정 노드의 장애가 전체 Validator의 missed duty로 확산되는 구조도 위험하다. 네트워크 지연이 반복된다면 단순 통신 문제가 아니라 보상 손실로 이어질 수 있고, 복구 과정에서 같은 키가 두 환경에서 동시에 살아나면 slashing risk가 발생할 수도 있다.</p>
<p>그래서 Validator 인프라는 서버 단위보다 failure domain 단위로 바라보는 편이 적절하다. EL 장애, CL 장애, VC 장애, signer 장애, 네트워크 장애가 각각 어디까지 영향을 미치는지 나누어 보고, 하나의 장애가 전체 자산 리스크로 확산되지 않도록 경계를 설계해야 한다.</p>
<p>이 관점에서 보면 Validator 운영의 질문은 “어떤 서버를 쓸 것인가”에서 끝나지 않는다. 더 중요한 질문은 “어떤 장애가 발생했을 때, 그 장애가 어디까지 번질 것인가”다. 이 질문에 답할 수 있을 때 인프라는 단순 실행 환경이 아니라 운영 시스템이 된다.</p>

<h2><strong>2. 모듈화 아키텍처</strong></h2>
<p><strong><img alt="Four Pillars의 이더리움 검증자 인프라 구성 예시" height="502" src="/assets/img/ethereum-validator-peerdas/diagram.png" width="735"/></strong></p>
<p>이더리움 Validator 인프라는 처음부터 여러 책임 영역으로 나뉘어 있다. Ethereum 공식 문서에서도 노드 구조를 실행 클라이언트, 합의 클라이언트, Validator 클라이언트의 조합으로 설명한다.</p>
<p>가장 기본이 되는 것은 실행 레이어, 합의 레이어, Validator 클라이언트다. 실행 레이어는 트랜잭션 실행과 스마트 컨트랙트 상태 변화를 처리한다. Geth, Nethermind, Besu, Erigon 같은 클라이언트가 여기에 해당한다. 합의 레이어는 지분증명 합의, 포크 선택, P2P 네트워크 통신을 담당한다. Lighthouse, Prysm, Teku, Nimbus, Lodestar 같은 클라이언트가 이 영역에 속한다.</p>
<p>여기에 Validator Client, 즉 VC가 붙는다. VC는 블록체인 상태 전체를 직접 처리하기보다는 특정 Validator key가 언제 attestation을 해야 하는지, 언제 block proposal을 해야 하는지를 관리한다.</p>
<p>소규모 운영에서는 EL, CL, VC를 한 서버에 올릴 수도 있다. 실제로 32 ETH를 운영하는 솔로 스테이커라면 이런 구성이 가장 현실적일 수 있다. 관리해야 할 요소가 적고 구조가 단순하기 때문이다.</p>
<p>하지만 운영 규모가 커질수록 단순성보다 장애 격리가 더 중요해진다. VC 서버에 개인키를 직접 두는 대신 remote signer를 두고, 블록 보상을 최적화하기 위해 MEV-Boost나 Commit-Boost를 붙이며, 고가용성이 필요해지면 DVT까지 검토하게 된다.</p>
<p>다만 모듈을 많이 붙이는 것이 곧 좋은 설계라는 뜻은 아니다. 모듈이 늘어날수록 장애를 격리하기 쉬워지지만, 동시에 네트워크 경로가 많아지고 모니터링해야 할 지표도 늘어난다. 장애 원인을 추적해야 할 계층이 많아진다는 뜻이기도 하다.</p>
<p>따라서 모듈화의 핵심은 역할 분리 자체가 아니라 장애 격리다. EL이나 CL에 문제가 생겼을 때 VC와 signer까지 함께 영향을 받지 않도록 분리하고, 필요할 경우 백업 endpoint로 전환할 수 있어야 한다. 기관 운영자에게 모듈화는 구조적 복잡성이 아니라, 장애가 한 계층에서 멈추도록 만드는 방어 설계다.</p>

<h2><strong>3. 규모와 리스크</strong></h2>
<p>운영 규모가 작을 때는 문제도 비교적 단순하다. 서버가 멈추지 않게 관리하고, 클라이언트를 제때 업데이트하고, 키를 안전하게 백업하는 것이 핵심이다. 이 경우 지나치게 복잡한 구조를 도입하면 오히려 운영 실수의 가능성이 커질 수 있다.</p>
<p>하지만 Validator 수가 늘어나면 리스크의 성격이 바뀐다. 한 대의 서버 장애가 단순한 불편함이 아니라 여러 Validator의 missed duty로 이어질 수 있다. 특정 클라이언트 버그가 전체 운영 지분에 영향을 줄 수도 있고, 자동화된 배포 과정에서 같은 키가 여러 서버에 올라가는 사고가 발생할 수도 있다.</p>
<p>EIP-7251은 최소 staking balance 32 ETH는 유지하면서 Validator의 최대 유효 잔고를 2,048 ETH까지 높이는 내용을 담고 있다. 중요한 점은 이 변화가 slashing 조건 자체를 바꾸는 것이 아니라, 하나의 Validator key에 더 큰 자본이 연결될 수 있게 만든다는 점이다.</p>
<p>과거에는 잠깐의 downtime이 비교적 작은 손실로 끝났다면, 이제는 동일한 운영 실수가 훨씬 큰 자산 리스크로 이어질 수 있다. 특히 대규모 운영자에게는 단일 클라이언트, 단일 signer, 단일 데이터센터에 의존하는 구조 자체가 리스크가 된다.</p>
<p>PeerDAS 역시 규모에 따른 차이를 더 크게 만든다. 운영 규모가 커질수록 단순히 Validator duty를 수행하는 것뿐 아니라, 데이터 가용성에 필요한 네트워크 처리량과 디스크 I/O까지 함께 고려해야 하기 때문이다.</p>
<p>결국 인프라 설계는 운영 자산의 규모에 맞춰 장애 허용 범위와 복구 방식을 다르게 잡는 일이다. 32 ETH 솔로 스테이커에게 적합한 단순한 구조가, 수천 개의 Validator를 운영하는 기관에게는 위험한 구조가 될 수 있다.</p>

<h2><strong>4. 클라이언트 다양성</strong></h2>
<p>이더리움에서 클라이언트 다양성은 자주 탈중앙화의 관점에서 이야기된다. 물론 그 의미도 중요하다. 하지만 운영자 입장에서 보면 조금 더 현실적인 이유가 있다. 클라이언트 다양성은 손실을 방어하기 위한 보험이다.</p>
<p>Ethereum 공식 문서와 ClientDiversity.org에서는 클라이언트 점유율에서 33%와 66% 구간을 중요한 위험 기준으로 설명한다. 특정 합의 클라이언트가 네트워크의 3분의 2 이상을 차지하고 있을 때 그 클라이언트에 합의 버그가 발생하면, 많은 Validator가 동시에 잘못된 체인에 서명할 수 있다. 이 경우 문제는 단순한 소프트웨어 장애가 아니라 상관관계가 높은 대규모 실패가 된다.</p>
<p>반대로 점유율이 낮은 클라이언트에서 문제가 발생하면 네트워크 전체 finality는 유지될 가능성이 높다. 해당 클라이언트를 쓰는 운영자는 손실을 볼 수 있지만, 그 손실은 대규모 slashing보다는 missed duty나 inactivity leak에 가까운 형태로 제한될 가능성이 크다.</p>
<p>이 차이 때문에 기관 운영자는 특정 클라이언트 하나에 모든 지분을 싣지 않는다. EL과 CL 모두에서 클라이언트 조합을 나누고, 업데이트도 한 번에 전체에 반영하지 않는다. 클라이언트 다양성은 단순히 여러 클라이언트를 설치하는 문제가 아니라, 운영 지분을 어떤 실패 단위로 나눌지 결정하는 문제다.</p>
<p>따라서 운영자는 네트워크 전체의 클라이언트 점유율과 내부 인프라의 배분 비율을 함께 봐야 한다. 업데이트 역시 전체 Validator에 한 번에 반영하기보다 일부 그룹에 먼저 적용해 이상 여부를 확인하는 편이 안전하다. 클라이언트 다양성의 목적은 결국 내 Validator들이 같은 방식으로 동시에 실패하지 않게 만드는 데 있다.</p>

<h2><strong>5. 키 관리</strong></h2>
<p>Validator 운영에서 가장 민감한 것은 개인키다. 서버가 멈추면 다시 켤 수 있지만, 키가 유출되거나 같은 키가 여러 곳에서 동시에 서명하면 문제가 훨씬 커진다.</p>
<p>소규모 운영에서는 VC 서버에 keystore 파일을 두는 방식이 간단하다. 하지만 운영 규모가 커지면 이 방식은 점점 부담이 된다. 서버 관리자 계정이 탈취될 수도 있고, 백업 이미지에 키가 포함될 수도 있으며, 자동 배포 과정에서 키가 다른 서버로 복사될 수도 있다.</p>
<p>이 문제를 줄이기 위해 remote signer를 둔다. VC는 개인키를 직접 갖고 있지 않고, 서명해야 할 메시지를 signer에게 보낸다. signer는 서명 정책과 slashing protection 정보를 확인한 뒤 서명값만 반환한다. 키를 저장하는 계층과 Validator duty를 수행하는 계층을 분리함으로써, 노드 운영 권한과 서명 권한을 나눌 수 있다.</p>
<p>Web3Signer 문서에서는 slashing protection database가 Validator별로 이미 서명한 block과 attestation을 기록하고, conflicting block 또는 attestation에 서명하는 것을 방지하는 장치로 설명된다. 즉, remote signer를 사용하는 경우에도 signer 자체뿐 아니라 slashing protection database의 운영과 백업이 핵심 운영 대상이 된다.</p>
<p>다만 키를 signer로 분리했다고 해서 운영 리스크가 사라지는 것은 아니다. 이더리움 Validator에서 특히 조심해야 할 것은 이중 서명이다. 일반적인 웹 서비스에서는 장애 대응을 위해 active-active 구성을 자주 사용하지만, Validator key에는 이 방식이 그대로 적용되지 않는다. 같은 키를 가진 VC 두 대가 동시에 살아 있으면 같은 duty에 대해 중복 서명이 발생할 수 있고, 이는 slashing으로 이어질 수 있다.</p>
<p>결국 키 관리의 목표는 키를 안전하게 보관하는 데서 끝나지 않는다. 실제 운영에서는 키 원본을 VC 서버 밖으로 분리하고, signer 계층에서 서명 정책과 slashing protection을 통제해야 한다. 장애 복구 과정에서도 빠른 재기동보다 이중 서명 방지가 우선이다. 몇 분의 missed duty는 감수할 수 있지만, 동일 키가 두 환경에서 동시에 서명하는 사고는 되돌릴 수 없기 때문이다.</p>

<h2><strong>6. DVT와 고가용성</strong></h2>
<p>Ethereum 공식 문서는 DVT를 threshold signature, key share, DKG, MPC 등을 활용해 하나의 Validator key를 여러 참여자가 분산 운영하는 방식으로 설명한다. 쉽게 말해 DVT는 단일 Validator key를 여러 노드 또는 여러 운영자에게 분산하고, 일정 기준 이상의 참여자가 동의했을 때만 서명이 완성되도록 하는 기술이다.</p>
<p>대규모 운영자에게 DVT가 매력적인 이유는 분명하다. 기존의 active-active 구조는 같은 키가 여러 곳에서 동시에 서명할 위험이 있다. 반면 DVT는 threshold signing 구조를 사용해 여러 노드가 함께 하나의 Validator처럼 동작하도록 만든다. 단일 노드나 단일 운영 환경에 문제가 생겨도, 나머지 참여자가 임계값을 충족하면 duty를 계속 수행할 수 있다.</p>
<p>MaxEB 이후에는 DVT의 필요성이 더 자주 이야기될 수밖에 없다. 하나의 Validator 단위에 더 많은 자본이 연결될 수 있기 때문에, 단일 장애의 경제적 영향이 커졌기 때문이다. 예전에는 잠깐의 downtime이 작은 손실로 끝났다면, 이제는 같은 장애라도 더 큰 자본 단위로 계산될 수 있다.</p>
<p>하지만 DVT를 만능 해결책으로 보면 곤란하다. DVT는 새로운 운영 계층을 추가한다. operator를 어떻게 나눌지, threshold를 어떻게 설정할지, DVT 미들웨어의 장애를 어떻게 감지할지, signer와 slashing protection을 어떻게 연결할지 모두 별도의 문제다.</p>
<p>따라서 DVT를 도입할 때는 단순히 노드 수를 늘리는 것보다 “같은 원인으로 동시에 실패하지 않는가”를 먼저 봐야 한다. operator가 같은 클라우드, 같은 리전, 같은 네트워크 사업자에 몰려 있다면 분산의 효과는 제한된다. threshold 설정 역시 숫자를 맞추는 문제가 아니라, 몇 개의 노드가 장애를 일으켜도 서명이 가능한지와 몇 개의 노드가 잘못 동작했을 때 위험해지는지를 함께 따지는 문제다. 고가용성은 노드 수에서 나오는 것이 아니라, 실패 원인을 분산하는 방식에서 나온다.</p>

<h2><strong>7. 네트워크 레이턴시</strong></h2>
<p>Validator 보상은 결국 시간과의 싸움이다. Attestation이 늦게 도착하면 보상이 줄고, block proposal이 늦으면 MEV 기회를 놓칠 수 있다.</p>
<p>이더리움 합의 레이어의 P2P 통신은 gossip 기반으로 작동한다. 여기서 모든 peer가 같은 가치를 갖는 것은 아니다. 데이터를 빠르고 안정적으로 전달하는 peer는 더 좋은 peer로 평가되고, 늦거나 중복된 메시지를 보내는 peer는 peer score가 낮아질 수 있다.</p>
<p>아시아 지역 운영자에게는 이 문제가 더 민감할 수 있다. 주요 relay와 많은 peer가 북미·유럽에 있다면, 물리적 거리와 해저 케이블 경로, ISP 품질이 전파 시간에 영향을 준다. 서버가 정상적으로 돌아가고 있어도 네트워크에서 메시지가 늦게 퍼지면 보상에는 차이가 생긴다.</p>
<p>특히 proposer로 선정되었을 때 레이턴시 문제는 더 커진다. MEV-Boost는 proposer-builder separation을 통해 Validator가 외부 builder와 relay를 거쳐 blockspace를 판매할 수 있게 하는 구조다. 이 구조에서는 서버가 꺼져 있었는지가 아니라, 정해진 시간 안에 relay와 충분히 빠르게 통신했는지가 block proposal 수익에 영향을 줄 수 있다.</p>
<p>PeerDAS 이후에는 네트워크의 중요성이 더 커진다. Validator duty뿐 아니라 blob data 처리와 서빙까지 운영 변수로 들어오면서, 네트워크는 단순한 연결 수단이 아니라 수익률과 비용 구조를 동시에 좌우하는 요소가 된다.</p>
<p>그래서 QUIC 활성화, UDP 포트 개방, relay와의 RTT 관리, 해외망 품질 확인은 부가적인 성능 튜닝이 아니라 수익률을 방어하기 위한 운영 요소가 된다. 운영자는 서버 uptime만 볼 것이 아니라 attestation inclusion delay, relay RTT, missed proposal을 함께 봐야 한다. 특히 아시아 기반 운영자라면 국내망 품질보다 글로벌 peer와 relay까지의 전파 시간이 실제 보상에 더 큰 영향을 줄 수 있다.</p>

<h2><strong>8. PeerDAS와 데이터 부담</strong></h2>
<p>EIP-7594의 PeerDAS는 노드가 전체 blob 데이터를 모두 다운로드하지 않고도 data availability를 확인할 수 있도록 하는 프로토콜이다. PeerDAS 적용 이후에는 모든 노드가 같은 방식으로 같은 부담을 지는 것이 아니라, 운영 규모와 연결된 지분에 따라 요구되는 역할이 달라진다.</p>
<p>PeerDAS의 핵심은 data availability를 더 확장 가능한 방식으로 처리하기 위해, 모든 node가 모든 데이터를 다운로드하는 구조에서 벗어난다는 점이다. 이 변화는 이더리움 전체의 확장성에는 필요하지만, 대규모 운영자에게는 새로운 운영 변수를 만든다. Validator duty 자체는 정상적으로 수행하더라도, blob data 처리와 서빙 과정에서 대역폭이나 디스크 I/O 병목이 발생하면 인프라 비용과 안정성에 직접적인 영향을 줄 수 있다.</p>
<p>특히 대규모 운영자는 L2 rollup data availability와 관련된 blob data를 더 많이 처리해야 할 수 있다. 이때 부담이 되는 것은 저장공간만이 아니다. 지속적인 네트워크 대역폭, SSD 쓰기 수명, 디스크 I/O, 클라우드 egress 비용이 모두 운영비와 안정성에 영향을 준다.</p>
<p>이 지점에서 인프라 선택도 달라진다. 베어메탈 서버는 예측 가능한 성능과 장기 비용 측면에서 장점이 있다. 반면 클라우드는 빠른 프로비저닝과 장애 복구에 유리하다. 그래서 대규모 운영자는 하나만 고르기보다, 코어 노드는 베어메탈에 두고 긴급 복구나 확장에는 클라우드를 활용하는 방식을 고민하게 된다.</p>
<p>PeerDAS 이후 대규모 운영자는 Validator duty만 정상적으로 수행하는 것으로 충분하지 않다. 연결 지분 규모가 커질수록 blob data 처리와 서빙 부담이 함께 커지고, 병목은 CPU보다 네트워크 대역폭, SSD 쓰기 수명, 디스크 I/O, 클라우드 egress 비용에서 먼저 나타날 수 있다. 따라서 운영자는 서버 스펙뿐 아니라 장기적인 데이터 처리 비용과 복구 전략까지 함께 계산해야 한다.</p>

<h2><strong>9. 관측 가능성</strong></h2>
<p>복잡한 인프라를 구성했다면 마지막 질문은 하나다. 이 시스템이 정상인지 어떻게 알 수 있는가.</p>
<p>서버 내부 메트릭만으로는 충분하지 않다. CPU와 메모리가 정상이고, 프로세스가 살아 있고, 로컬 CL이 동기화 중이라고 해서 실제 네트워크에서 나의 Validator가 정상적으로 평가되고 있다는 뜻은 아니다. 로컬 노드가 잘못된 fork를 따라가고 있을 수도 있고, attestation이 제때 포함되지 않고 있을 수도 있다.</p>
<p>그래서 내부 모니터링과 외부 온체인 데이터를 함께 봐야 한다. Prometheus와 Grafana는 내부 상태를 보는 데 필요하다. 하지만 Beaconcha.in이나 Rated Network 같은 외부 데이터는 네트워크가 나의 Validator를 어떻게 보고 있는지 확인하는 데 필요하다.</p>
<p>운영자가 봐야 하는 것은 단순히 서버가 살아 있는지가 아니다. Attestation이 제때 포함되는지, proposal을 놓치고 있지는 않은지, relay timeout이 늘어나고 있지는 않은지, signer 응답 시간이 길어지고 있지는 않은지, 특정 클라이언트 조합에서 오류가 반복되고 있지는 않은지를 봐야 한다.</p>
<p>PeerDAS 이후에는 관측 대상도 더 넓어진다. 기존에는 Validator duty 성공률과 클라이언트 상태를 중심으로 보았다면, 이제는 data throughput, network bottleneck, disk I/O, 외부에서 보이는 Validator performance까지 함께 봐야 한다. 내부 시스템이 정상이라고 말해도 외부 네트워크에서 나의 Validator가 어떻게 평가되는지는 다를 수 있기 때문이다.</p>
<p>관측 가능성의 핵심은 내부 시스템의 정상 판단과 외부 네트워크의 판단을 비교하는 데 있다. Prometheus에서 프로세스와 sync 상태가 정상으로 보여도, 외부 beacon explorer에서는 missed attestation이나 잘못된 fork 추종이 드러날 수 있다. 반대로 로컬 로그에는 큰 오류가 없어도 relay timeout이나 signer latency가 늘어나면서 proposal 수익이 줄어들 수 있다. 따라서 운영자는 내부 메트릭만이 아니라 외부 온체인 데이터를 함께 보면서, 내 서버가 정상이라고 말하는 상태와 네트워크가 나를 정상으로 인정하는 상태 사이의 차이를 감지해야 한다.</p>

<h2><strong>10. 손실 경로를 차단하는 시스템</strong></h2>
<p>이더리움 Validator 인프라에는 하나의 정답이 없다. 솔로 스테이커에게 적합한 구조와 기관 운영자에게 필요한 구조는 다르다. 32 ETH를 운용하는 사람이 굳이 복잡한 DVT와 하이브리드 인프라를 구성할 필요는 없다. 반대로 수천 개의 Validator를 운영하는 기관이 단일 클라이언트, 로컬 키스토어, 단일 데이터센터에 의존하는 것은 지나치게 위험하다.</p>
<p>PeerDAS 이후 운영자는 더 많은 변수를 동시에 봐야 한다. 클라이언트 선택은 소프트웨어 리스크가 되고, 키 관리는 자산 통제가 되며, 네트워크 레이턴시는 수익률 문제가 된다. 여기에 data availability와 관측 가능성까지 더해지면서, Validator 인프라는 점점 더 운영 설계의 영역으로 이동하고 있다.</p>
<p>좋은 Validator 인프라는 장애가 전혀 없는 시스템이 아니다. 그런 시스템은 현실적으로 존재하지 않는다. 좋은 인프라는 장애가 발생했을 때 그 영향이 전체 자산으로 번지지 않도록 막고, 문제가 생겼을 때 빠르게 감지하며, 복구 과정에서 새로운 slashing risk를 만들지 않는 시스템이다.</p>
<p>결국 Validator 운영의 핵심은 서버를 오래 켜두는 것이 아니다.</p>
<p><strong>핵심은 자본 손실이 발생할 수 있는 경로를 미리 끊어두는 것이다.</strong></p>


<hr/>

<p><strong>참고</strong></p>
<h3><strong>Ethereum / Protocol</strong></h3>
<p>[1] Ethereum Foundation, “Node Architecture,” Ethereum.org Documentation. <a href="https://ethereum.org/developers/docs/nodes-and-clients/node-architecture/?utm_source=chatgpt.com">https://ethereum.org/developers/docs/nodes-and-clients/node-architecture/</a></p>
<p>[2] Ethereum Foundation, “Client Diversity,” Ethereum.org Documentation. <a href="https://ethereum.org/developers/docs/nodes-and-clients/client-diversity/?utm_source=chatgpt.com">https://ethereum.org/developers/docs/nodes-and-clients/client-diversity/</a></p>
<p>[3] Ethereum Foundation, “Distributed Validator Technology,” Ethereum.org Staking Documentation.<a href="https://ethereum.org/staking/dvt/?utm_source=chatgpt.com">https://ethereum.org/staking/dvt/</a></p>
<p>[4] Ethereum Improvement Proposals, “EIP-7251: Increase the MAX_EFFECTIVE_BALANCE,” June 28, 2023.<a href="https://eips.ethereum.org/EIPS/eip-7251?utm_source=chatgpt.com">https://eips.ethereum.org/EIPS/eip-7251</a></p>
<p>[5] Ethereum Improvement Proposals, “EIP-7594: PeerDAS — Peer Data Availability Sampling,” January 12, 2024.<a href="https://eips.ethereum.org/EIPS/eip-7594?utm_source=chatgpt.com">https://eips.ethereum.org/EIPS/eip-7594</a></p>
<h3><strong>Infrastructure / Client Docs</strong></h3>
<p>[6] Consensys, “Slashing Protection,” Web3Signer Documentation. <a href="https://docs.web3signer.consensys.io/concepts/slashing-protection?utm_source=chatgpt.com">https://docs.web3signer.consensys.io/concepts/slashing-protection</a></p>
<p>[7] Flashbots, “MEV-Boost Introduction,” Flashbots Documentation. <a href="https://docs.flashbots.net/flashbots-mev-boost/introduction?utm_source=chatgpt.com">https://docs.flashbots.net/flashbots-mev-boost/introduction</a></p>
<p>[8] ClientDiversity.org, “Ethereum Client Diversity Dashboard.” <a href="https://clientdiversity.org/?utm_source=chatgpt.com">https://clientdiversity.org/</a></p>
<h3><strong>DVT</strong></h3>
<p>[9] Obol Labs, “Key Concepts,” Obol Documentation. <a href="https://docs.obol.org/learn/readme/key-concepts?utm_source=chatgpt.com">https://docs.obol.org/learn/readme/key-concepts</a></p>
<p>[10] SSV Network, “Introduction,” SSV Network Documentation. <a href="https://docs.ssv.network/learn/introduction?utm_source=chatgpt.com">https://docs.ssv.network/learn/introduction</a></p>
<h3><strong>Practitioner Research</strong></h3>
<p>[11] Four Pillars, “Ethereum Infrastructure Operations: A Practical Guide for Institutions and Individuals,” Four Pillars Research.<a href="https://research.4pillars.io/ko/research/ethereum-infrastructure-operations-a-practical-guide-for-institutions-and-individuals">https://research.4pillars.io/ko/research/ethereum-infrastructure-operations-a-practical-guide-for-institutions-and-individuals</a></p>
<p>[12] Four Pillars, “Ethereum’s Geographic Blind Spot,” Four Pillars Research. <a href="https://research.4pillars.io/ko/research/ethereums-geographic-blind-spot">https://research.4pillars.io/ko/research/ethereums-geographic-blind-spot</a></p>
<p>[13] Four Pillars, “DVT-lite: 이더리움 재단이 제시하는 기관 스테이킹 인프라 표준,” Four Pillars Research. <a href="https://research.4pillars.io/ko/research/dvt-lite-the-institutional-staking-infrastructure-standard">https://research.4pillars.io/ko/research/dvt-lite-the-institutional-staking-infrastructure-standard</a></p>
</div>

[UPSide Academy 원문](https://upside.center/news/article/UTHdRvXc)
