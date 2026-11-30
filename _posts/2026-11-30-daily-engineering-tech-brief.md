---
layout: post
read_time: true
show_date: true
title: "Daily Engineering Tech Brief: Nov 30, 2026"
permalink: /daily-engineering-tech-brief-2026-11-30.html
date: 2026-11-30 06:00:00 +0900
description: "HI-VQE의 철-황 클러스터 결과와 v2 갱신, 스핀 적응 상태 준비, 여기 상태 계산, 그리고 GP 대리모델 기반 강건 최적화 논문을 메모한 글."
img: posts/20260114/quantum-computing.jpg
tags: [daily brief, quantum computing, HI-VQE, quantum chemistry, iron-sulfur cluster, excited states, Gaussian process, robust optimization]
categories: [daily brief]
author: Hoechang Ryu
toc: yes
---
<style>.header-page h1.page-title{font-size:2.4rem;line-height:1.25}@media only screen and (max-width:480px){.header-page h1.page-title{font-size:1.7rem}}</style>

## 들어가며 {#intro}

오늘은 오랜만에 HI-VQE가 직접 등장한다. 지난번에 "최신 HI-VQE 논문은 1월 것"이라고 적어 두었던 arXiv:2601.06935가 9월에 v2로 갱신됐고, 그 결과를 철-황 클러스터에 적용했다는 Qunova 쪽 소식이 11월 12일에 나왔다. 나머지는 양자화학 논문 두 편과 UQ 쪽 논문 한 편이다. 공학용 ML과 CAE 쪽은 이번에도 읽고 확인한 것이 없다.

arXiv 논문은 모두 프리프린트라 아직 심사를 거치지 않았다. 아래 논문들은 arXiv 초록 페이지까지만 읽었고 본문은 읽지 못했다.

## 양자컴퓨팅 · 양자화학 {#quantum}

### HI-VQE를 N<sub>2</sub>와 4Fe-4S 클러스터로 확장 (v2 갱신과 Qunova 발표) {#hivqe-fes}

<small>Yoo, Kim, Elala 외 12인(공저 13명) · arXiv:2601.06935 · 2026.01.11 공개, 09.12 v2 · 보도 2026.11.12 · <a href="https://doi.org/10.48550/arXiv.2601.06935">DOI</a> · <a href="https://arxiv.org/abs/2601.06935">원문</a> · <a href="https://thequantuminsider.com/2026/11/12/qunovas-hybrid-computing-method-matches-classical-benchmark-for-iron-sulfur-cluster/">보도</a></small>

지난번에 언급했던 HI-VQE 논문이 v2로 바뀌었다. 초록에 따르면 v2는 결과와 논의를 늘려서, 양자와 고전 컴퓨터가 정보를 주고받는 HI-VQE를 N<sub>2</sub> 분자와 철-황 클러스터에 적용하고 Heat-bath CI 기준값과 정확도, 확장성, 다참조 상관 측면에서 비교한다. 저자들은 정량적으로 잘 맞는다고 보고한다. 논문 본문은 접속이 제한돼 읽지 못했다.

같은 논문을 링크한 Quantum Insider 기사는 Qunova의 보도자료가 대부분이다. 회사는 4Fe-4S 입방체 클러스터에서 80 큐비트 규모로 화학적 정확도에 도달한 첫 양자 알고리즘이라고 주장한다. 외삽한 바닥상태 에너지는 −327.2482 ± 0.0007 Ha, DMRG 기준값은 −327.2471 Ha이니 차이는 약 1.1 mHa로 화학적 정확도 기준(1.6 mHa) 안이다(차이는 내가 계산했다). 실행 환경은 RIKEN의 IBM Quantum System Two와 후가쿠로, 샷 수나 회로 깊이는 기사에 없다. 두 번째 반복에서 후가쿠 2,518 노드-시간으로 −326.9821 Ha를 얻었고 기존 SQD 결과보다 비용이 약 300배 낮다는 주장도 있는데, 이것은 중간 계산에 대한 비교이지 최종 에너지가 아니다.

해밀토니안을 부분공간에 사영해 대각화하는 구조는 아래처럼 쓸 수 있다. 일반적인 형태이고 논문의 식은 아니다.

<p style="text-align:center">\[ \mathbf{H}_{\mathcal{S}} \mathbf{c} = E \mathbf{c}, \qquad \mathcal{S} = \{ \lvert x_1 \rangle, \dots, \lvert x_M \rangle \} \]</p>

여기서 <i>M</i>이 얼마나 커져야 하느냐가 핵심 비용이다. 기사에는 다음 단계로 5억~30억 개 상태를 언급하는데, 이것은 결과가 아니라 앞으로의 목표치다. 기준이 DMRG이지 실험이 아니라는 점, 그리고 "첫 번째"라는 표현이 회사의 주장이라는 점도 기억해 둬야 한다. 기사도 HI-VQE가 고전 방법을 일관되게 앞서는 계를 아직 찾는 중이라고 적고 있다.

HI-VQE-gPCE를 구상하는 입장에서 가장 궁금한 것은 부분공간 크기와 측정 비용이다. SSPT 같은 섭동 보정을 얹으면 같은 <i>M</i>에서 에너지가 얼마나 좋아질지도 궁금하다. 본문을 읽을 수 있게 되면 활성공간 크기, 샷 수, 부분공간 차원을 먼저 확인할 생각이다.

<small>중요도 높음 · 연구 관련성 높음 (HI-VQE 직접 관련, 수치는 회사 보고)</small>

### 스핀 적응 MPS로 QPE 초기상태 준비 비용 줄이기 {#spin-adapted}

<small>Sims-Goh, Hasselgren, Jnane · arXiv:2611.30014 · 2026.11.23 공개(v1) · <a href="https://doi.org/10.48550/arXiv.2611.30014">DOI</a> · <a href="https://arxiv.org/abs/2611.30014">원문</a></small>

결함허용 QPE에서 바닥상태와 겹침이 큰 초기상태를 준비하는 일은 큰 비용이다. DMRG의 MPS를 쓰는 방법이 유력한데, 기존 회로는 텐서를 조밀하게 다루거나 분자 해밀토니안의 대칭성을 다 쓰지 못한다. 저자들은 총스핀 대칭성(비가환)을 쓴 MPS의 축소 텐서가 가환 대칭 MPS가 된다는 점을 보이고, 기존 block-sparse 준비 프로토콜로 올린 뒤 사이트당 Clebsch–Gordan 회전 하나로 점유수 기저로 되돌린다. 철-황 클러스터 활성공간 모델의 단일항 바닥상태에서 Toffoli 수가 조밀 방식 대비 최대 135배, block-sparse 대비 4.9배, 보조 큐비트가 최대 3.7배 줄었다고 보고한다.

수치는 결함허용 하드웨어를 가정한 자원 추정이라 지금 하는 VQE 작업과 직접 연결되지는 않는다. 그래도 고전 DMRG나 CI 상태를 양자 워크플로에 어떻게 넣느냐는 HI-VQE와 같은 방향의 질문이라 눈여겨볼 만하다.

<small>중요도 중간 · 연구 관련성 낮음~중간</small>

### Double bracket flow로 여러 여기 상태를 한꺼번에 계산 {#double-bracket}

<small>Aghaei Saem, Sahebi, Holmes, Suzuki · arXiv:2611.34871 · 2026.11.25 공개(v1) · <a href="https://doi.org/10.48550/arXiv.2611.34871">DOI</a> · <a href="https://arxiv.org/abs/2611.34871">원문</a></small>

지난 호에서 가져오지 못했던 논문을 이번에 초록까지 읽었다. 같은 double bracket flow가 서로 다른 순수 초기상태를 각각 다른 여기 상태로 보내므로, 대상 상태에 대한 사전 정보도 낮은 에너지 고유상태를 먼저 준비하는 과정도 필요 없다. 저자들은 수렴의 필요조건과 지수 수렴의 충분조건을 세우고, 최적의 수렴을 주지만 스펙트럼 정보가 필요한 Chebyshev 스케줄과 스펙트럼 정보 없이도 수치 실험에서 비슷하게 동작하는 적응형 스케줄을 제시한다.

초록만 읽어서 어떤 계에서 얼마나 정확했는지, 회로 비용이 얼마인지는 모른다. 부분공간 대각화에서도 여기 상태는 같은 부분공간에서 고유값 여러 개를 구하면 되니, 그 방식과 어떻게 비교될지 궁금하다.

<small>중요도 낮음~중간 · 연구 관련성 낮음~중간</small>

## UQ · 신뢰성 · 설계최적화 {#uq}

### 단일 레벨 적응형 GP 대리모델로 강건 최적화 {#mono-level-gp}

<small>Schultz, Essou, Römer · arXiv:2611.22467 · 2026.11.17 공개(v1) · <a href="https://doi.org/10.48550/arXiv.2611.22467">DOI</a> · <a href="https://arxiv.org/abs/2611.22467">원문</a></small>

공개된 지 2주 가까이 된 논문인데 이번에 처음 봤다. 불확실성 하의 최적화는 보통 최적화 안에 불확실성 해석을 중첩해야 해서 비싸다. 이 논문은 GP 대리모델 하나를 만들고, 최적화와 불확실성 해석 양쪽을 위해 그 하나를 적응적으로 보강하는 단일 레벨 전략을 쓴다. 설계공간의 보강 위치는 GP의 인식론적 불확실성을 강건성 지표로 전파하는 샘플링 기반 지표가 정한다. 확장성은 pathwise 샘플링과 GP의 weight-space 표현으로 확보한다. 저자들은 해석적 벤치마크 몇 개에서 최신 이중 레벨 대리모델 방식보다 모델 평가 횟수가 적으면서 정확도는 비슷하고, 학습된 대리모델을 다른 강건성 지표 최적화에 재사용할 수 있으며, 제약과 설계변수 불확실성이 있는 구조 최적화에도 적용했다고 보고한다. 평가 횟수 같은 구체적인 숫자는 초록에 없다.

강건성 지표는 흔히 평균과 표준편차의 조합으로 쓴다. 아래는 일반적인 형태이고 논문의 식은 아니다.

<p style="text-align:center">\[ \min_{\mathbf{d}} \; \mu_{G}(\mathbf{d}) + \kappa \, \sigma_{G}(\mathbf{d}) \]</p>

여기서 대리모델 자체의 불확실성이 이 지표에 섞여 들어가는 것을 지표로 관리한다는 점이 흥미롭다. DD-GPCE 기반 설계최적화에서는 대리모델 오차를 이렇게 다루지 않으니, 비교해 볼 만하다. 다만 VaR나 CVaR 같은 꼬리 지표에서도 잘 되는지는 초록으로는 알 수 없고, 내가 아는 한 그것을 다룬다는 언급도 없다.

<small>중요도 중간 · 연구 관련성 중간~높음 (GP 대리모델 기반 설계최적화)</small>

DD-GPCE, score-form과 Stein-form 민감도, VaR/CVaR 민감도 쪽에서는 이번에도 새로 확인한 논문이 없다.

## 공학용 머신러닝 {#ml}

읽고 확인한 새 논문은 없다.

## 공학 시뮬레이션 · CAE {#cae}

읽고 확인한 새 논문은 없다. 초록 페이지가 열리지 않아 읽지 못한 후보(초탄성 재료의 구성 매개변수장 식별 논문)는 다음에 다시 보려 한다.

## 다음에 볼 것 {#next}

<ul>
<li>2601.06935 v2 본문에서 활성공간 크기, 샷 수, 부분공간 차원, 측정 비용 확인</li>
<li>4Fe-4S 결과의 독립 검증이나 후속 발표가 있는지</li>
<li>2611.22467 본문에서 평가 횟수와 꼬리 지표 적용 가능성 확인</li>
<li>읽지 못한 2611.34572(정보의 가치 분석)와 2611.34310(초탄성 매개변수장 식별)</li>
</ul>
