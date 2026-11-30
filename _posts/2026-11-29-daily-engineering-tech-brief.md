---
layout: post
read_time: true
show_date: true
title: "Daily Engineering Tech Brief: Nov 29, 2026"
permalink: /daily-engineering-tech-brief-2026-11-29.html
date: 2026-11-29 06:00:00 +0900
description: "양자화학 쪽에서 Trotter 곱 공식의 T 게이트 비용을 줄인 논문과 양자화학 워크플로 계층 논문 두 편을 메모한 글."
img: posts/20260114/quantum-computing.jpg
tags: [daily brief, quantum computing, quantum chemistry, quantum phase estimation, Trotter, workflow, T gate]
categories: [daily brief]
author: Hoechang Ryu
toc: yes
---
<style>.header-page h1.page-title{font-size:2.4rem;line-height:1.25}@media only screen and (max-width:480px){.header-page h1.page-title{font-size:1.7rem}}</style>

## 들어가며 {#intro}

오늘도 챙길 만한 것은 양자화학 쪽 논문 두 편이 전부였다. 둘 다 arXiv 프리프린트라 아직 심사를 거치지 않았다. 둘 다 arXiv 초록 페이지만 읽었고 본문은 읽지 못했다. UQ·공학용 ML·CAE 쪽은 이번 주 안에 나온 것 중 확실하게 읽을 만한 것을 찾지 못했다.

지난번에 다룬 양자 우위의 가격 논문(2611.34889)은 11월 26일 quant-ph 목록에 그대로 올라 있었다. 새 버전 표시는 보지 못했다.

## 양자컴퓨팅 · 양자화학 {#quantum}

### LLM 에이전트로 Trotter 곱 공식의 T 게이트를 줄이다 {#agent-product-formulas}

<small>Mantilla Calderón, Gonthier, Zook, Nakaji, Patti, Aspuru-Guzik · arXiv:2611.33509 · 2026.11.24 공개(v1) · <a href="https://doi.org/10.48550/arXiv.2611.33509">DOI</a> · <a href="https://arxiv.org/abs/2611.33509">원문</a></small>

양자 위상추정(QPE)에 쓰는 곱 공식(product formula)을 LLM 코딩 에이전트 루프로 탐색해 T 게이트 비용을 줄이는 논문이다. 점수는 추정 T 게이트 비용 T95로 매기고, 대상은 HamLib 분자 해밀토니안 115개(4–16 큐비트)다. 저자들이 찾은 가장 좋은 프로토콜은 ELOTE(error-limited optimized Trotter evolution)라는 이름이 붙었다. 저자들은 학습에 쓴 해밀토니안에서 화학적 정밀도를 만족하면서 T95의 중앙값이 85.35%, 기하평균이 84.82% 줄었다고 보고한다. 더 큰 해밀토니안 76개(18–22 큐비트)에서도 모두 화학적 정밀도를 만족했고, 반응에너지 열 개에 대해서는 공유 프로토콜 δ-ELOTE가 ELOTE보다 T95를 58.90% 더 줄였다고 한다.

초록만 읽어서 곱 공식의 구체적인 형태나 오차 경계는 모른다. 일반적인 2차 Trotter–Suzuki 공식은 아래와 같이 쓴다. 이것은 내가 배경으로 적은 식이고 논문의 식은 아니다.

<p style="text-align:center">\[ S_2(t) = \prod_{j=1}^{L} e^{-i H_j t/2} \prod_{j=L}^{1} e^{-i H_j t/2} \]</p>

여기서 항의 순서와 시간 분할을 어떻게 잡느냐가 오차와 게이트 수를 가른다. 에이전트가 이 선택을 자동으로 찾는다는 얘기인 듯한데, 그 비용 추정이 T95라는 추정치 위에 서 있다는 점은 짚어 둬야 한다. 실제 하드웨어나 정확한 컴파일 결과가 아니고, 학습 집합과 평가 집합이 얼마나 다른지도 본문에서 봐야 한다.

내 연구와의 접점은 간접적이다. HI-VQE-gPCE는 QPE가 아니라 샘플링 기반이라 T 게이트가 직접 병목은 아니다. 다만 해밀토니안 항의 순서와 묶음을 비용 기준으로 자동 탐색한다는 발상은, 측정할 Pauli 항을 묶는 문제나 연산자 풀을 고르는 문제에 빌려 쓸 수 있을지 생각해 볼 만하다. 앞으로는 본문에서 탐색 공간과 일반화 실험이 어떻게 설계됐는지 보려 한다.

<small>중요도 중간 · 연구 관련성 낮음~중간 (QPE 비용 최적화, 측정·연산자 선택 아이디어와 간접 연결)</small>

### TyxonQ: 양자화학의 다중스케일 워크플로 계층 {#tyxonq}

<small>Li, Yin, Han, Pan, Zheng · arXiv:2611.33883 · 2026.11.25 공개(v1) · <a href="https://doi.org/10.48550/arXiv.2611.33883">DOI</a> · <a href="https://arxiv.org/abs/2611.33883">원문</a></small>

양자화학을 실제로 쓰려면 병목이 양자 솔버 자체보다 주변의 다중스케일 워크플로에 있다는 주장에서 출발한 소프트웨어 논문이다. QM/MM, 고전 전자구조 계산, 활성 오비탈이나 임베딩 조각에 붙는 양자 솔버를 하나로 잇는 워크플로 계층 TyxonQ를 제시한다. PySCF 호환 에너지·힘 스캐너, 솔버 어댑터, 시뮬레이터·하드웨어 백엔드, 고전 소비자(ASE, i-PI, OpenMM 등)를 연결하는 네 가지 인터페이스를 둔다고 한다. 저자들은 작은 워크플로에서 정확성, 전환 비용, 재현성, 산출물 이식성을 평가했고 실제로 실행한 경로와 소스 수준에서만 지원하는 경로를 구분했다고 보고한다.

알고리즘 논문이 아니라서 수식으로 정리할 부분은 없다. 대신 내가 HI-VQE-gPCE를 돌릴 때 부딪히는 문제, 곧 고전 전처리(활성공간 선택, 적분), 양자 샘플링, 고전 후처리를 어떻게 한 파이프라인에 묶고 재현 가능하게 만드느냐와 직접 닿는다. 다만 지금 내용으로는 실제 워크플로의 규모와 성능을 알 수 없고, 평가가 작은 예제에 한정된다는 한계가 있다. 코드 공개 여부와 지원하는 솔버 목록을 확인해 보려 한다.

<small>중요도 낮음~중간 · 연구 관련성 중간 (HI-VQE-gPCE 파이프라인의 재현성·통합 문제)</small>

## UQ · 신뢰성 · 설계최적화 {#uq}

이번 주 공개된 것 중에서 DD-GPCE, score-form과 Stein-form 민감도, VaR/CVaR, 신뢰성해석 쪽으로 확인이 끝난 새 논문은 찾지 못했다.

## 공학용 머신러닝 {#ml}

새로 확인한 논문은 없다.

## 공학 시뮬레이션 · CAE {#cae}

새로 확인한 내용은 없다.

## 다음에 볼 것 {#next}

<ul>
<li>2611.33509 본문에서 탐색 공간과 학습·평가 해밀토니안의 분리 방식 확인</li>
<li>2611.34889 본문에서 비용 모형의 가정과 FeMoco 외삽 부분 확인</li>
<li>TyxonQ의 코드 공개 여부와 지원 솔버 확인</li>
</ul>
