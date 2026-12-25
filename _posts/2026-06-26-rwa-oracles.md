---
title: "RWA 오라클의 한계와 해결 접근"
date: 2026-06-26 00:00:00 +0900
categories: [web3]
tags: [Upside, RWA, Oracle]
excerpt: "2025년 이후 RWA(Real-World Asset)는 국채·부동산·사모대출·원자재 등 블록체인 바깥에 존재하는 실물·금융 자산을 토큰으로 표상한 것으로, 블록체인 산업에서 가장 빠르게 성장한 분야의 하나로 자리 잡았다."
---

<div class="upside-article" style="overflow-wrap:anywhere">
<h2><strong>1. RWA의 구조적 모순과 오라클의 위치</strong></h2>
<h3 class="numbered"><strong>1.1 RWA의 근본적 모순</strong></h3>
<p>2025년 이후 RWA(Real-World Asset)는 국채·부동산·사모대출·원자재 등 블록체인 바깥에 존재하는 실물·금융 자산을 토큰으로 표상한 것으로, 블록체인 산업에서 가장 빠르게 성장한 분야의 하나로 자리 잡았다. BlackRock의 BUIDL, Franklin Templeton의 FOBXX, Apollo의 ACRED 등 기관급 토큰화 상품이 연이어 출시되면서, 토큰화는 실험적 단계를 넘어 실제 금융 인프라로 편입되기 시작했다. 그 배경에는 블록체인이 제공하는 실시간 결제·글로벌 접근성·프로그래머블 금융과, 전통 금융의 다단계 중개·느린 결제·높은 진입장벽 사이의 간극이 있다. 토큰화는 이 두 영역을 연결하려는 시도로 이해된다.</p>
<p>그러나 RWA는 구조적 모순을 내포한다. 비트코인이나 이더리움은 블록체인 내부 데이터만으로 작동하지만, RWA의 가치는 체인 바깥에서 결정된다. 토큰화된 국채의 가치는 실제 국채에서, 토큰화된 부동산의 가치는 현실의 부동산 시장에서 형성된다. 가치의 근원이 체인 외부에 있다는 점에서 RWA는 비트코인·이더리움 같은 암호자산과 구분된다. 블록체인은 외부 세계를 직접 관측할 수 없으므로, 그 정보를 온체인으로 전달하는 매개가 반드시 필요하다. 이 매개, 곧 가격·금리·준비금·신원 등 현실의 정보를 스마트 컨트랙트에 입력하는 통로가 오라클이다.</p>
<p>RWA의 가치는 실물 자산에서 출발해 수탁기관·데이터 제공업체 등 여러 오프체인 단계를 거쳐 오라클을 통해 온체인에 도달한다.</p>

<p><img alt="RWA 가치 전달 경로" height="110" src="/assets/img/rwa-oracles/diagram.png" width="805"/></p>
<p><em>그림 1. RWA 가치 전달 경로</em></p>

<p>많은 RWA 프로젝트가 탈중앙화를 표방하지만, 실제 가치 판단은 중앙화된 기관과 데이터 제공자가 수행한다. 온체인에서 탈중앙화된 단계는 가치 전달의 마지막 구간에 불과하며, 그 이전 단계는 전통 금융의 신뢰 구조 위에 놓여 있다. 따라서 RWA는 블록체인이 초기부터 마주한 근본 질문 - 현실 세계를 어떻게 신뢰할 것인가를 다시 제기한다.</p>
<p>시장 규모도 이를 뒷받침한다. 스테이블코인을 제외한 토큰화 RWA는 2025년 1월 약 $5.42B에서 2026년 3월 약 $19.32B로 15개월간 256.7% 성장했다(CoinGecko Research 기준이며, 집계 방식에 따라 RWA.xyz 등은 같은 지표를 더 높게 산정한다).</p>

<h3 class="numbered"><strong>1.2 오라클의 본질적 한계</strong></h3>
<p>오라클은 외부 데이터를 전달하는 미들웨어에 그치지 않고, RWA 프로토콜 전체의 신뢰 모델을 결정하는 핵심 컴포넌트다. 토큰의 발행·담보 평가·청산·이자 분배·환매 등 온체인 로직 대부분이 오라클이 공급한 데이터를 입력값으로 사용하므로, 오라클의 한계는 곧 RWA 생태계의 한계로 이어진다. 오라클이 안고 있는 한계는 다음 다섯 축으로 정리할 수 있으며, 이 분류는 이후 각 프로젝트의 공략 지점을 매핑하는 기준이 된다.</p>
<p><strong>신뢰성과 탈중앙화. </strong>오라클이 단일 노드나 소수 노드에 의존하면 운영자의 악의·과실·장애가 그대로 온체인으로 전파된다. 노드를 분산하더라도 참조하는 데이터 소스 자체가 중앙화되어 있으면 분산화 효과는 제한적이다. 진정한 탈중앙화는 노드 운영자의 분산, 데이터 소스의 분산, 집계 알고리즘의 검증 가능성이 함께 충족될 때 비로소 성립한다.</p>
<p><strong>데이터 출처 검증 가능성. </strong>HTTPS/TLS는 클라이언트와 서버 사이의 통신 보안만 보장할 뿐, 수신한 데이터의 출처를 제3자에게 증명하는 수단을 제공하지 않는다. 오라클 노드가 “이 가격은 Bloomberg API에서 받은 것”이라고 주장해도, 스마트 컨트랙트나 다른 노드가 이를 암호학적으로 검증할 방법이 부재하다. 결국 데이터 취득에 대한 신뢰는 운영자에게 위임된다.</p>
<p><strong>자산 커버리지. </strong>유동성이 높은 자산(BTC, ETH, 주요 주식, 미국 국채 등)은 다수의 거래소·시세 제공자로부터 데이터를 집계할 수 있어 가격 산정이 안정적이다. 반면 부동산·사모대출·비상장 지분·미술품 등 비유동성 자산은 가격 형성 메커니즘 자체가 빈약하다. 거래가 드물고 표준 시세가 없어 결국 단일 평가기관(off-chain attestor)의 평가에 의존하게 되며, 이는 노드 분산화와 무관하게 입력값 단계에서 신뢰가 집중되는 구조적 문제다.</p>
<p><strong>프라이버시. </strong>RWA는 규제 자산으로, 발행·유통 과정에서 KYC·AML·적격투자자 자격 검증이 필수다. 그러나 검증 결과를 공개 블록체인에 그대로 기록하면 개인정보 보호법(GDPR 등)에 저촉된다. 차입자의 신용도, 발행사의 준비자산 내역 또한 영업 비밀이거나 민감 정보다. 데이터를 평문으로 처리하는 기존 오라클은 “검증하되 노출하지 않는다”는 요구를 충족하지 못한다.</p>
<p><strong>업데이트 비용과 신선도. </strong>온체인 갱신은 가스비를 수반하므로 빈번한 갱신은 비용 부담이 크다. 반대로 갱신 주기가 길면 청산·환매·재담보 시점에 가격이 실제와 괴리되어 프로토콜 손실이 발생한다. RWA는 가격 변동이 느린 자산이 많아 빈번한 갱신이 비효율적이지만, 위기 상황에서는 실시간성이 요구되는 trade-off가 존재한다.</p>
<p>이 한계 축들은 독립적이지 않다. 위기 국면에서는 자산 커버리지(저유동성)·출처 검증·신선도의 한계가 동시에 노출되며 청산과 시스템 손실로 직결된다. 이하 분석하는 프로젝트들은 이러한 한계 축의 서로 다른 부분집합을 공략한다.</p>

<h2><strong>2. 오라클의 한계를 해결하려는 프로젝트들</strong></h2>
<p>크게 네 가지 접근이 있다. Chainlink는 분산화·표준화로, DIA는 오픈소스·맞춤형으로, ZK 기반 솔루션은 출처 무결성·프라이버시로, Rialo는 데이터 전달에서 사실 판단으로 접근한다.</p>

<h3 class="numbered"><strong>2.1 Chainlink - 분산화·표준화 접근</strong></h3>
<p>Chainlink의 핵심은 DON과 OCR이다. DON(Decentralized Oracle Network)은 다수의 독립 노드 운영자가 동일한 데이터 요청을 병렬 처리하고 결과를 오프체인에서 집계하는 구조이며, OCR(Off-Chain Reporting)은 노드들이 P2P로 관측값을 공유해 중앙값(median)을 산출하고 단 한 번의 서명 트랜잭션만 온체인에 제출하는 집계 엔진이다.</p>
<p>동작은 다음과 같다. 각 노드가 독립적으로 데이터 소스(거래소 API, 시세 제공자 등)를 조회하고, 노드들이 P2P 네트워크에서 관측값을 공유해 중앙값을 산출하며, 다수 노드가 결과에 서명하고 한 노드(transmitter)가 집계 결과와 다수 서명을 함께 온체인에 제출한다. 온체인 컨트랙트는 임계치 이상의 유효 서명을 검증한 뒤 가격을 갱신한다. 이 구조는 단일 노드의 악의·장애가 결과에 반영되지 않도록 하면서 온체인 가스비를 일회성으로 최소화한다. Chainlink는 RWA 오라클 인프라의 약 67%(집계 기관에 따라 63~70%로 인용)를 담당하며 사실상 산업 표준의 위치에 있다.</p>
<p>RWA 관련 핵심 모듈은 다음과 같다.</p>
<p>•    <strong>Price Feeds / Data Streams </strong>: Price Feeds는 푸시(deviation·heartbeat 충족 시 갱신), Data Streams는 풀(DON이 임계 서명한 리포트를 오프체인에 보관하고, 소비자가 필요 시 가져와 온체인 Verifier 컨트랙트로 서명을 검증) 방식으로 저지연·저가스를 달성한다.</p>
<p>•    <strong>Proof of Reserve (PoR)</strong> : 오프체인 커스터디언 잔고를 API·회계감사로 주기 검증해 온체인에 게시한다. 발행량이 준비자산을 초과하면 발행을 중단(circuit breaker)할 수 있다.</p>
<p>•    <strong>CCIP</strong> : 별도의 Risk Management Network로 독립 검증해 단일 네트워크 침해 시에도 자산을 보호한다. 2025년 5월 Solana(최초 비EVM, CCIP v1.6) 확장.</p>
<p>•    <strong>SmartData / NAVLink</strong> : 펀드 NAV·AUM을 발행사 보고와 외부 검증을 결합해 온체인으로 전달한다.</p>
<p>•    <strong>DECO / Functions</strong> : DECO는 zkTLS 기반 프라이버시 보존 오라클(2.3절), Functions는 Web2 API를 호출하는 서버리스 환경이다.</p>

<p><strong>RWA 적용 사례. </strong>기관급 토큰화 상품들은 오라클·크로스체인 인프라로 서로 다른 조합을 채택한다.</p>
<p>•    <strong>BlackRock BUIDL</strong> : Securitize를 통해 발행된 토큰화 머니마켓 펀드로, 미국 국채·현금성 자산을 백킹으로 한다. 크로스체인 이동은 Wormhole이 담당하며, 상시 오라클 피드는 2025년 Securitize가 RedStone으로 지정했다(즉 Chainlink가 아닌 RedStone·Wormhole 조합).</p>
<p>•    <strong>Ondo(OUSG·USDY) · Matrixdock(STBT)</strong> : 미국 단기국채 기반 상품. PoR로 준비자산 담보 상태를 실시간 검증하며, STBT는 Chainlink CCIP로 Ethereum·Arbitrum 간 이동을 지원한다.</p>
<p>•    <strong>SOLOWIN(RYT) · Mantra · Plume</strong> : RWA 전용 체인·플랫폼이 PoR·NAVLink를 통합해 규제 준수형 담보 검증을 수행한다. Plume는 RWAfi 카테고리를 표방하는 모듈러 EVM 체인이다.</p>

<p><strong>한계.</strong></p>
<p>•    <strong>법적 권원의 증명 불가.</strong> PoR은 자산의 ‘존재’만 증명할 뿐, 법적 권원(legal title)·환매 권리·발행사 도산 시 자산 격리(bankruptcy remoteness)는 증명하지 못한다. 이는 발행 SPV의 관할 법역과 신탁·증권 구조가 결정하는 문제로, 오라클의 영역 밖에 있다.</p>
<p>•    <strong>비유동성 자산의 단일 평가기관 의존.</strong> 거래가 드문 자산은 다수 소스 집계가 불가능하여 한두 평가법인의 값에 수렴하며, 노드 수준 분산화의 의미가 약해진다.</p>
<p>•    <strong>출처 검증의 외부 의존.</strong> 표준 Price Feeds는 노드 운영자의 정직성에 의존하며, 출처 검증은 DECO 같은 별도 모듈 없이는 보장되지 않는다.</p>

<h3 class="numbered"><strong>2.2 DIA - 오픈소스·맞춤형 접근</strong></h3>
<p>DIA(Decentralised Information Asset)는 Chainlink와 동일한 범주의 오라클이지만 두 가지 점에서 다른 노선을 택했다. 첫째, 데이터 소싱부터 집계 산식(VWAP·MEAN·MEDIAN 등)까지 사용자가 직접 정의할 수 있어 롱테일 자산이나 특수 목적 피드에 유리하다. 둘째, 원시 거래 데이터를 직접 수집·저장하고 가공 과정을 공개하는 오픈소스 노선을 취해 피드의 산식과 입력값을 추적할 수 있다. DIA 발표 기준 데이터 커버리지는 20,000개 이상 자산, 65개 이상 블록체인 생태계에 이른다.</p>
<p><strong>인프라: Lumina와 Lasernet. <br/></strong>DIA는 2025년 trustless 오라클 네트워크 Lumina를 출시했다. 핵심은 Ethereum L2 롤업 Lasernet으로, 데이터 수집·집계·게시 연산이 롤업 내에서 실행되어 결과가 Ethereum에 정착(settle)된다. 사기 증명(fraud proof)을 통해 사용자는 오라클이 어떤 데이터를 어떻게 처리했는지를 검증할 수 있다. Lumina는 퍼미션리스로 작동하며 2025년 Arbitrum·Optimism·Base·Sonic 등에 통합되었다.</p>
<p><strong>xReal : RWA 전용 오라클 스위트. <br/></strong>DIA의 RWA 대응 제품은 xReal로, 출시 시점 100개 이상에서 1,000개 이상의 RWA 가격 피드로 확장되었다. xReal Price Feeds는 주식·원자재·ETF·환율 등을 포괄하는 검증 가능한 가격 피드를, xReal Custom Solutions는 물리적 준비자산·인플레이션율·연방기금금리 등 표준 피드에 없는 데이터를 온체인으로 커스텀 빌딩한다. 2025년 DIA는 RWAfi 특화 L2 Plume에 통합되어 주식·ETF의 NAV·가격, 원자재·환율, 커스텀 RWA, PoR 오라클 등 광범위한 데이터 라이브러리를 공급한다.</p>
<p><strong>한계.</strong></p>
<p>•    <strong>맞춤형의 양면성.</strong> 피드마다 산식·소스가 달라 다른 프로토콜·피드와의 직접 비교·통합이 어렵고, “어디서나 동일한 값”이라는 표준화의 호환성 이점이 약하다.</p>
<p>•    <strong>낮은 점유율.</strong> BlackRock·Franklin Templeton 등 대형 발행사는 인프라 표준화를 중시하여 맞춤형보다 표준 제공자를 선호하는 경향이 있다.</p>
<p>•    <strong>롱테일의 본질적 한계.</strong> 소스 자체가 적은 자산은 집계 로직이 정교해도 입력 데이터의 한계를 넘지 못하며, 결국 단일 평가기관 평가에 수렴한다.</p>

<h3 class="numbered"><strong>2.3 ZK 기반 오라클 - 출처 무결성·프라이버시 접근</strong></h3>
<p>ZK 기반 오라클은 앞의 두 접근과 층위가 다르다. Chainlink·DIA가 “오라클 서비스 자체”라면, ZK 기반 솔루션, 특히 zkTLS는 “오라클이 가져온 데이터의 출처를 검증하는 암호학적 기술”이다. zkTLS는 HTTPS의 보안 계층 TLS에 영지식 증명(ZKP)을 결합한 하이브리드 프로토콜로, 클라이언트가 받은 데이터의 출처를 제3자에게 증명하지 못하는 TLS의 한계를 보완한다. 프록시 또는 MPC를 통해 “이 데이터는 변조 없이 특정 서버에서 유래했다”는 사실을 증명하되 민감 영역은 영지식으로 은닉하며, 대상 서버를 수정할 필요가 없어 제도권 기관의 협조 없이도 온체인 연동이 가능하다. Chainlink가 DECO를 통합한 사례에서 보이듯 ZK 기술은 기존 오라클과 결합되어 작동하며, 앞서 짚은 한계 가운데 출처 검증과 프라이버시를 직접 겨냥한다.</p>
<p><strong>동작 원리(프록시 모델). </strong>클라이언트가 대상 서버와 TLS 세션을 맺되 트래픽이 검증자(verifier) 역할의 프록시를 거치게 한다. 프록시는 암호화된 트래픽만 관측하며 평문에는 접근하지 못한다(중간자가 아니다). 세션 종료 후 클라이언트는 세션 키 일부를 공개해 검증자가 비민감 영역(요청 메타데이터 등)으로 통신 상대 서버를 확인하게 한다. 응답의 민감 영역에 대해서는 “‘balance’ 값이 10,000 이상이다”와 같은 명제를 평문 공개 없이 영지식으로 증명하며, 이 증명은 스마트 컨트랙트를 포함한 어떤 제3자도 검증할 수 있다.</p>
<p>대상 서버 수정이 불필요하다는 점이 RWA 맥락에서 특히 중요하다. RWA의 데이터 소스(은행·신탁회사·정부 등기소·펀드 운용사)는 협상력이 강한 거대 기관이라 자발적 온체인 친화 API 제공을 기대하기 어렵기 때문이다. 보안성을 높인 MPC 모델은 클라이언트와 검증자가 세션을 공동 수행해 단독 위조를 막지만 지연·복잡도가 증가하며, 현재 상용 zkTLS 다수는 프록시 모델을 채택하고 MPC 결합을 로드맵에 둔다.</p>
<p><strong>대표 프로젝트.</strong></p>
<p>•    <strong>Chainlink DECO</strong> : 코넬대 Ari Juels 팀이 제안(ACM CCS 2020, F. Zhang 외)한 프로토콜로, Chainlink Labs가 개발·통합했다(Juels는 Chainlink Labs 수석과학자). Teller Finance PoC에서 은행 소득을 영지식 검증해 정보 노출 없이 무담보 대출 한도를 결정함을 입증했고, 2024년 Platform Privacy Suite·DECO Sandbox로 확장되며 Compliance Oracle에 통합되었다.</p>
<p>•    <strong>Reclaim Protocol </strong>: 프록시 모델로 진입장벽을 낮춘 범용 zkTLS 인프라. 출시 초기 기준 40개 이상 검증 패턴·240개 이상 커뮤니티 패턴을 제공했으며, 공식 발표 기준 누적 검증은 300만 건 이상으로 집계된다.</p>

<p><strong>한계.</strong></p>
<p>•    <strong>데이터 소스의 정직성은 보장하지 못한다.</strong> zkTLS는 “서버 X가 응답 Y를 보냈다”를 trustless하게 증명할 뿐, “Y가 사실”임을 증명하지 못한다. 발행사가 가짜 NAV를 게시하면 그 가짜 NAV에 무결성 증명이 부여된다. 따라서 소스 신뢰는 별도로 확보해야 하며, 통상 규제 받는 기관을 소스로 삼아 보강한다.</p>
<p>•    <strong>증명 생성 비용·시간.</strong> ZK 증명은 일반 연산보다 수백~수천 배 느려 모바일 환경의 UX를 저해할 수 있다.</p>
<p>•    <strong>운영 성숙도·보안 가정.</strong> 프로덕션 RWA 채택은 제한적이며, 프록시 모델은 클라이언트프록시 담합 시 위조 위험이 남아 MPC 결합을 통한 보강이 요구된다.</p>

<h3 class="numbered"><strong>2.4 Rialo - 데이터에서 판단으로</strong></h3>
<p>Rialo는 앞의 세 접근과 달리 아직 초기·실증 단계의 구상이지만, 오라클의 역할 자체를 재정의한다는 점에서 별도로 다룬다. Rialo는 기존 오라클을 외부 데이터를 전달하는 ‘배달부’로 규정하고, 한계의 본질이 데이터 자체보다 현실 세계의 상태가 진짜인지 검증할 수 없다는 ‘진실 문제’에 있다고 본다. 그래서 원시 데이터 대신 현실 데이터(API·은행·ERP)에 직접 연결해 검증·계산한 ‘사실 판단 결과’ - 예컨대 “이 담보는 충분하다”와 같은 검증 가능한 결론 - 를 온체인에 전달하는 Determination Layer를 제안하며, 스마트 컨트랙트는 그 결론을 해석 없이 실행한다. 다만 그 판단 로직과 데이터 소스를 누가 정의·운영하느냐가 새로운 신뢰 지점이 되고, 데이터 전달이 아닌 상위 판단 계층을 표방하는 만큼 대규모 RWA 프로덕션 적용 실적은 아직 축적되는 단계다.</p>

<h3 class="numbered">2.5 접근별 비교</h3>
<p>아래 매트릭스는 각 접근을 앞서 정리한 한계 축에 매핑한 것이다(◎ 강함, ○ 보통, △ 약함·미성숙). Rialo 열은 데이터 전달이 아닌 ‘판단 계층’을 표방하는 설계 목표에 근거하며, 프로덕션 적용 실적은 아직 제한적이다.</p>
<div style="overflow-x:auto"><table>
<tbody>
<tr>
<th>
<p><strong>한계 축</strong></p>
</th>
<th>
<p><strong>Chainlink</strong></p>
</th>
<th>
<p><strong>DIA</strong></p>
</th>
<th>
<p><strong>ZK 기반</strong></p>
</th>
<th>
<p><strong>Rialo</strong></p>
</th>
</tr>
<tr>
<td>
<p><strong>신뢰성·탈중앙화</strong></p>
</td>
<td>
<p>◎</p>
</td>
<td>
<p>○</p>
</td>
<td>
<p>△</p>
</td>
<td>
<p>△</p>
</td>
</tr>
<tr>
<td>
<p><strong>출처 검증</strong></p>
</td>
<td>
<p>△</p>
</td>
<td>
<p>○</p>
</td>
<td>
<p>◎</p>
</td>
<td>
<p>◎</p>
</td>
</tr>
<tr>
<td>
<p><strong>자산 커버리지</strong></p>
</td>
<td>
<p>◎</p>
</td>
<td>
<p>◎</p>
</td>
<td>
<p>△</p>
</td>
<td>
<p>○</p>
</td>
</tr>
<tr>
<td>
<p><strong>프라이버시</strong></p>
</td>
<td>
<p>○</p>
</td>
<td>
<p>△</p>
</td>
<td>
<p>◎</p>
</td>
<td>
<p>○</p>
</td>
</tr>
<tr>
<td>
<p><strong>신선도·비용</strong></p>
</td>
<td>
<p>◎</p>
</td>
<td>
<p>○</p>
</td>
<td>
<p>△</p>
</td>
<td>
<p>△</p>
</td>
</tr>
<tr>
<td>
<p><strong>표준화·생태계</strong></p>
</td>
<td>
<p>◎</p>
</td>
<td>
<p>△</p>
</td>
<td>
<p>△</p>
</td>
<td>
<p>△</p>
</td>
</tr>
</tbody>
</table></div>
<p><em>접근별 한계 축 대응 매트릭스 - ZK 열은 DECO·Reclaim 등을 포괄</em></p>
<p>접근들은 상호 배타적이지 않다. Chainlink의 DECO 통합, DIA의 Lumina 롤업·사기 증명 결합에서 보이듯 실제 운영은 결합되는 방향으로 간다. Chainlink는 표준화 우위에 ZK를 더해 종합 플랫폼을 지향하고, DIA는 검증 가능성과 맞춤형을 결합하며, 독립 zkTLS 프로젝트는 인프라 컴포넌트로 다양한 오라클에 통합되고, Rialo는 그 위에서 ‘판단 계층’을 더하려 한다. 데이터를 가져오는 층위와 사실을 판단하는 층위가 함께 쌓이는 구조다.</p>

<h2><strong>3. 결론 - 기술이 좁힌 한계와 그 너머</strong></h2>
<p>모든 한계를 한꺼번에 해결하는 단일 솔루션은 없다. Chainlink는 분산화·표준화에 강하나 법적 권원·소스 정직성 문제가 남고, DIA는 맞춤형에 강하나 표준화·생태계가 약하며, ZK는 출처 검증·프라이버시에 강하나 소스 진실성·운영 성숙도에 한계가 있고, Rialo는 판단 계층이라는 방향성은 분명하나 그 판단을 누가 정의·운영하느냐라는 새로운 신뢰 지점과 실증 부족을 안고 있다. 그래서 실제 운영은 한 접근을 고르는 대신 서로를 결합하는 방향으로 수렴한다.</p>
<p>이들 프로젝트는 신뢰성·출처 검증·커버리지·프라이버시·신선도라는 기술 축에서 적지 않은 진전을 이루었다. 분산화된 오라클 네트워크, 영지식 기반 출처 검증, 사용자 정의 데이터 파이프라인, 판단 계층으로의 확장은 5년 전에는 없던 도구들이다.</p>
<p>그러나 기술적 진전이 RWA의 모든 문제를 해소하지는 못한다. PoR이 자산의 존재를 증명해도 발행사 도산 시 자산 격리는 보장하지 못하고, zkTLS가 출처를 증명해도 소스 기관이 거짓 보고하면 그 거짓이 무결성 증명과 함께 게시될 뿐이며, 비유동성 자산은 어떤 오라클을 써도 단일 평가기관 의존을 벗어나기 어렵다. 이 잔여 한계들은 오라클 설계의 정교함과 무관하게 입력값 단계 또는 자산 자체의 성격에서 비롯되며, 기술 계층이 구조적으로 닿지 못하는 영역이다.</p>
<p>요컨대 오라클 기술은 RWA가 안고 있는 신뢰 문제의 상당 부분을 좁혀왔으나, 그 한계선 너머에는 기술이 아닌 법·제도가 답해야 할 공백이 남는다. RWA 오라클의 다음 과제는 더 정교한 집계나 더 빠른 증명에 있다기보다, 기술이 좁혀놓은 신뢰와 그 너머의 제도적 신뢰를 어떻게 잇느냐에 있다.</p>

<h2><strong>출처</strong></h2>
<p><strong>시장 데이터</strong></p>
<p><!-- [if !supportLists]-->-       <!--[endif]-->CoinGecko Research, RWA Report 2026 - 토큰화 RWA $5.42B→$19.32B(256.7%), 국채·원자재 비중. 집계 방식별 차이는 RWA.xyz·Dune Analytics 참조. <a href="https://www.coingecko.com/research/publications/rwa-report-2026">https://www.coingecko.com/research/publications/rwareport2026</a></p>
<p><strong>오라클 인프라 - 기술·채택</strong></p>
<p><!-- [if !supportLists]-->-       <!--[endif]-->Chainlink - <a href="https://chain.link/education-hub/real-world-assets-rwas-explained">https://chain.link/educationhub/realworldassetsrwasexplained</a></p>
<p><!-- [if !supportLists]-->-       <!--[endif]-->Chainlink DECO (ZKKYC) - <a href="https://chain.link/article/zero-knowledge-proof-kyc">https://chain.link/article/zeroknowledgeproofkyc</a></p>
<p><!-- [if !supportLists]-->-       <!--[endif]-->Chainlink Data Streams 아키텍처 - <a href="https://docs.chain.link/data-streams/architecture">https://docs.chain.link/datastreams/architecture</a></p>
<p><!-- [if !supportLists]-->-       <!--[endif]-->Chainlink CCIP v1.6 (Solana, 최초 비EVM) - <a href="https://blog.chain.link/ccip-v1-6-is-now-live/">https://blog.chain.link/ccipv16isnowlive/</a></p>
</div>

[UPSide Academy 원문](https://upside.center/news/article/CjQOtRJM)
