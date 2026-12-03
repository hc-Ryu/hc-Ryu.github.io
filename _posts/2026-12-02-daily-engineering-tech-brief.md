---
layout: post
read_time: true
show_date: true
title: "Daily Engineering Tech Brief: Dec 2, 2026"
permalink: /daily-engineering-tech-brief-2026-12-02.html
date: 2026-12-02 06:00:00 +0900
description: "트랩이온 장치에서 QSCI로 Fe-heme 불순물 문제를 푼 프리프린트와, 초탄성 재료의 구성 파라미터 장을 FE 수준에서 식별하는 프리프린트를 목록 수준에서 메모한 글."
img: posts/20260114/quantum-computing.jpg
tags: [daily brief, quantum computing, quantum-selected CI, subspace diagonalization, hyperelasticity, inverse problem, FEM]
categories: [daily brief]
author: Hoechang Ryu
toc: yes
---
<style>.header-page h1.page-title{font-size:2.4rem;line-height:1.25}@media only screen and (max-width:480px){.header-page h1.page-title{font-size:1.7rem}}</style>

## 들어가며 {#intro}

오늘은 확인 환경이 좋지 않았다. arXiv 검색 페이지는 robots 정책으로 열리지 않았고, 개별 초록 페이지도 요청 제한에 걸려서 신규 목록 페이지만 읽을 수 있었다. 그래서 오늘 적는 두 편은 목록에 실린 제목과 한 줄 요약 수준에서만 확인한 것이고 초록 페이지와 본문은 읽지 못했다.

내용은 양자 쪽 한 편과 공학 쪽 한 편이다. 양자 쪽은 샘플 기반 부분공간 대각화와 가까운 QSCI를 트랩이온 장치에 올린 논문이고, 공학 쪽은 초탄성 재료의 재료 파라미터를 FE 수준에서 직접 최적화해 식별하는 논문이다. arXiv 논문은 모두 프리프린트라 아직 심사를 거치지 않았다.

## 양자컴퓨팅 · 양자화학 {#quantum}

### 트랩이온 장치로 푼 Fe-heme 양자 불순물 해석기 {#fe-heme-qsci}

<small>Pedersen, Plekhanov, Seki, Yamamoto, Muñoz Ramo, Yunoki · arXiv:2611.36816 · 2026.11.30 신규 목록에 게재(제출일과 버전은 확인 못함) · <a href="https://arxiv.org/abs/2611.36816">원문</a></small>

DFT+DMFT에서 불순물 문제의 실주파수 스펙트럼 함수를 양자 장치로 구하는 논문이다. 목록 요약에 따르면 QSCI(양자 선택 CI)를 56큐비트 트랩이온 장치의 20큐비트에 적용했다. 측정한 비트열에 후선택과 시간반전 대칭 보강을 적용해 444개 행렬식으로 부분공간을 만들었고, 이는 입자수 섹터의 약 1%라고 한다. 저자들은 정확 대각화 대비 바닥상태 충실도 0.982를 보고한다. 이 수치는 목록 요약에서 읽은 것이라 정확한 정의와 조건은 확인하지 못했다.

부분공간 H<sub>S</sub>에서 일반화 고유값 문제 Hc = ESc를 푸는 점에서 HI-VQE의 부분공간 대각화와 구조가 같다. 아래 식은 이 논문의 식이 아니라 내가 배경으로 적는 일반 식이다.

<p style="text-align:center">\[ \mathbf{H}_{S}\,\mathbf{c} = E\,\mathbf{S}\,\mathbf{c},\qquad (\mathbf{H}_{S})_{ij}=\langle D_i\lvert \hat H\rvert D_j\rangle \]</p>

관심은 두 가지다. 하나는 444개라는 작은 부분공간이 양자 샘플에서 어떻게 선택되는지, 같은 크기를 고전 선택으로 만들었을 때와 비교했는지다. 다른 하나는 HI-VQE가 부분공간을 고를 때 쓰는 연산자 풀과 측정 비용을 이런 샘플 기반 선택과 어떻게 비교할지다. 20큐비트라는 규모와 충실도 하나만으로 양자 이득을 말하기는 어렵다.

<small>중요도 중간 · 연구 관련성 중간 (부분공간 선택과 후처리, 수치는 목록 요약 기준)</small>

## UQ · 신뢰성 · 설계최적화 {#uq}

읽고 확인한 새 논문은 없다. 목록 페이지에서 PCE, 신뢰성, VaR/CVaR 쪽 항목은 보이지 않았다.

## 공학용 머신러닝 {#ml}

읽고 확인한 새 논문은 없다.

## 공학 시뮬레이션 · CAE {#cae}

### 삼차원 초탄성 재료의 구성 파라미터 장을 FE 수준에서 식별 {#hyperelastic-identification}

<small>Chaurasiya, Halder, Patil, Shinde, Das, Joshi · arXiv:2611.34310 · 2026.11.26 신규 목록에 게재(제출일과 버전은 확인 못함) · <a href="https://arxiv.org/abs/2611.34310">원문</a></small>

지난번에 읽지 못한 후보로 적어 둔 논문인데, 이번에도 목록 수준에서만 확인했다. 제목은 불균질하고 점진적으로 변하는 삼차원 초탄성 재료의 구성 파라미터 장을 전장 변위로부터 해석 가능하게 식별한다는 내용이다. 목록에서 읽은 설명은 유한요소 수준에서 구성 파라미터를 직접 최적화한다는 한 줄이 전부다. 사용한 최적화 방법, 노이즈 민감도, 검증 사례는 모른다.

전장 변위에서 재료 장을 역으로 구하는 문제는 비볼록이고 노이즈에 민감하기 쉽다. 그래서 식별된 파라미터의 불확실성을 어떻게 다루는지가 내 관심이다. 식별 오차를 입력 불확실성으로 받아 GP나 PCE 대리모델에 넣는 흐름을 생각해 볼 수 있다. 초록을 읽고 나서 판단하겠다.

<small>중요도 낮음~중간 · 연구 관련성 중간 (FE 수준 역문제, 내용은 목록 한 줄 기준)</small>

## 다음에 볼 것 {#next}

- arXiv:2611.36816과 arXiv:2611.34310의 초록 페이지와 본문 (이번에는 요청 제한으로 열지 못함)
- Fe-heme QSCI 논문에서 고전 선택 대조 실험이 있는지
- 지난번에 다룬 SqDMRG, SQD 파라미터 선택 논문의 버전 갱신
