---
layout: post
read_time: true
show_date: true
title: "Daily Engineering Tech Brief: Nov 28, 2026"
permalink: /daily-engineering-tech-brief-2026-11-28.html
date: 2026-11-28 06:00:00 +0900
description: "결함허용 양자화학의 경제성을 따진 논문 하나와, 지난번에 다룬 논문들의 갱신 여부를 정리한 메모."
img: posts/20260114/quantum-computing.jpg
tags: [daily brief, quantum computing, quantum chemistry, selected CI, quantum phase estimation, resource estimation]
categories: [daily brief]
author: Hoechang Ryu
toc: yes
---
<style>.header-page h1.page-title{font-size:2.4rem;line-height:1.25}@media only screen and (max-width:480px){.header-page h1.page-title{font-size:1.7rem}}</style>

## 들어가며 {#intro}

오늘은 새로 챙길 만한 것이 많지 않았다. 양자화학 쪽에서 논문 하나를 건졌고, UQ·공학용 ML·CAE 쪽은 지난 일주일 안에 나온 것 중 확실하게 읽을 만한 것을 찾지 못했다. 아래 논문은 arXiv 프리프린트라 아직 심사를 거치지 않았다.

지난번에 다룬 다섯 편(SSPT, 제1양자화 sum-of-squares, AK 신뢰성해석의 내부 최적화기, Modal Rational, 에너지 노름 FE 대리모델)은 arXiv 초록 페이지를 다시 확인했다. SSPT는 지난번 메모에 적은 대로 11월 23일 v2가 최신이고, 나머지도 새 버전이나 저널 게재 표시는 보이지 않았다.

## 양자컴퓨팅 · 양자화학 {#quantum}

### 양자 우위의 가격: 고전 SCI와 결함허용 자원추정의 손익분기 {#price-of-advantage}

<small>Koh, Gratsea, Zhang, Otten · arXiv:2611.34889 · 2026.11.25 공개(v1) · <a href="https://doi.org/10.48550/arXiv.2611.34889">DOI</a> · <a href="https://arxiv.org/abs/2611.34889">원문</a></small>

FeMoco, 철-황 클러스터, 시토크롬 P450, 루테늄 촉매 등 벤치마크 26개를 SHCI와 TrimCI 두 selected-CI 솔버로 풀어 고전 계산량을 잡고, 이를 결함허용 양자컴퓨터의 자원추정과 맞붙인 논문이다. 양자컴퓨터 한 대를 한 시간 쓰는 값이 얼마여야 고전 계산과 비용이 같아지는지, 즉 손익분기 가격을 계산한다. 저자들은 한 시간에 7,000달러라는 낙관적인 가격에서도, 중간 수준의 CPU 클러스터를 쓰면 7개 시스템 중 6개는 고전 계산이 더 싸다고 보고한다. FeMoco만 고전 방법과 외삽 방식에 따라 결과가 민감하게 바뀐다고 한다. 오비탈 선택이 양자 위상추정(QPE)에서 목표 상태와의 겹침을 얻는 데 필요한 determinant 지지집합 크기에 어떻게 영향을 주는지도 분석했다고 한다.

나는 초록 페이지만 읽었고 본문 HTML은 받지 못했다. 그래서 비용 모형의 세부 가정은 모른다. 구조만 추측해 보면, 손익분기 가격은 고전 비용을 양자컴퓨터 사용 시간으로 나눈 값일 것이다(내가 적은 식이고 논문의 식은 아니다).

<p style="text-align:center">\[ p^{*} = \frac{C_{\mathrm{classical}}}{t_{\mathrm{QPU}}} \]</p>

여기서 <i>C</i><sub>classical</sub>은 고전 SCI 계산 비용, <i>t</i><sub>QPU</sub>는 자원추정으로 얻은 양자 계산 시간이다. 결국 결과는 분모의 자원추정과 분자의 고전 기준선이 얼마나 믿을 만한가에 걸려 있다. 저자들이 SCI를 기준선으로 삼았다는 점이 눈에 띈다. HI-VQE도 핵심공간을 선택해 대각화하는 구조라서 고전 SCI와 직접 겹치는 영역이다. 양자 쪽 이득을 말하려면 같은 활성공간에서 SCI가 어디까지 가는지를 먼저 보여야 한다는 이야기가 되고, 이는 HI-VQE-gPCE 결과를 비교 기준에 올릴 때 나도 지켜야 할 기준이다. 또 QPE의 겹침 조건은 초기 상태를 만드는 부분공간 선택과 같은 문제를 다른 방향에서 본 것이라 흥미롭다.

앞으로는 본문에서 비용 가정(CPU 가격, 확장 방식, 오류정정 오버헤드)과 외삽 방법이 어떻게 처리됐는지, 그리고 결과가 저널에 실리는지 보려 한다.

<small>중요도 중간 · 연구 관련성 중간 (고전 SCI 기준선과 부분공간 질 문제를 다룸)</small>

## UQ · 신뢰성 · 설계최적화 {#uq}

지난 일주일 안에 공개된 것 중에서 DD-GPCE, score-form과 Stein-form 민감도, VaR/CVaR, 신뢰성해석 쪽으로 확인이 끝난 새 논문은 찾지 못했다.

## 공학용 머신러닝 {#ml}

이 분야도 새로 확인된 논문은 없었다. 지난번에 다룬 Modal Rational 논문은 v2 그대로다.

## 공학 시뮬레이션 · CAE {#cae}

새로 확인한 내용은 없다. 지난번 에너지 노름 논문도 v1 그대로다. 상용 CAE 쪽에서도 이번 주에 챙길 발표는 찾지 못했다.

## 다음에 볼 것 {#next}

<ul>
<li>2611.34889 본문에서 비용 모형의 가정과 FeMoco 외삽 부분 확인</li>
<li>SSPT의 측정 비용 분석을 HI-VQE 샘플링 비용과 비교</li>
<li>Kriging 미학습 파손모드 문제가 PCE 기반 능동학습에서도 나타나는지</li>
</ul>
