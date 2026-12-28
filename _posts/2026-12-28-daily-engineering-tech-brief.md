---
layout: post
read_time: true
show_date: true
title: "Daily Engineering Tech Brief: Dec 28, 2026"
permalink: /daily-engineering-tech-brief-2026-12-28.html
date: 2026-12-28 06:00:00 +0900
description: "새로 확인된 논문이 거의 없던 날의 기록으로, 오차 추정기를 바탕으로 시험 공간을 적응적으로 세분하는 변분 물리 기반 신경망 논문 한 편을 정리한 글."
img: posts/20260114/quantum-computing.jpg
tags: [daily brief, physics-informed neural networks, variational PINN, adaptive mesh, error estimation]
categories: [daily brief]
author: Hoechang Ryu
toc: yes
---
<style>.header-page h1.page-title{font-size:2.4rem;line-height:1.25}@media only screen and (max-width:480px){.header-page h1.page-title{font-size:1.7rem}}</style>

## 들어가며 {#intro}

월요일 아침이다. 연말이라 새로 올라온 논문이 적고, 이번에 읽은 것은 초록 수준에서 확인한 공학용 머신러닝 논문 한 편뿐이다. 양자 분야에서는 표본 기반 양자 대각화 논문 몇 편이 검색에 걸렸지만 모두 이미 지난 기록에 있는 것이라 다시 다루지 않는다. arXiv 목록 페이지는 저장본으로만 열렸고 개별 초록 페이지도 요청 제한에 자주 걸려서, 12월 25일 이후 제출분은 제대로 보지 못했다. 이 논문은 심사 전 프리프린트이고 본문은 읽지 못했다.

## 양자컴퓨팅 · 양자화학 {#quantum}

읽고 확인한 새 논문은 없다. 검색에 걸린 표본 기반 양자 대각화 계열 논문들은 이미 기록해 둔 것이고, 새 버전 갱신도 확인하지 못했다.

## UQ · 신뢰성 · 설계최적화 {#uq}

읽고 확인한 새 논문은 없다. 위험 척도를 쓰는 강건 다목적 베이지안 최적화 논문 한 편이 검색에 보였지만 제목만 확인했고 초록을 읽지 못해 기록하지 않는다.

## 공학용 머신러닝 {#ml}

### h-적응 강건 변분 물리 기반 신경망 {#h-adaptive-rvpinn}

<small>Maciej Paszyński, Olha Titova, Marcin Łoś · arXiv:2612.26094 · 페이지에 표시된 날짜 2026-12-16(제출일인지는 확인하지 못함, v1로 보임) · <a href="https://arxiv.org/abs/2612.26094">원문</a></small>

강건 변분 PINN(RVPINN)은 신경망으로 해를 근사하고, 실제 오차가 잔차의 리츠 표현자(Riesz representative)의 시험 노름과 연결되도록 손실을 짠다. 이 논문은 시행 공간을 신경망 다양체로 고정한 채 페트로프-갈레르킨 방식으로 보고, 시험 공간만 적응적으로 세분한다. 리츠 표현자를 구하는 대칭 양정치 문제를 유한요소 격자 위에서 풀고, 그 격자를 h-적응으로 조밀하게 만든다는 것이다. L자형 영역 문제와 비선형 Allen-Cahn 방정식으로 시험했다고 한다. 초록은 전문이 아니라 미러 사이트의 요약으로 읽었다.

배경으로 적는 일반적인 관계는 다음과 같다. 최적 시험 노름을 쓰면 해의 오차가 잔차의 쌍대 노름과 같아지고, 그래서 잔차를 줄이는 것이 곧 오차를 줄이는 것이 된다(논문의 식이 아니라 내가 적는 배경이다).

<p style="text-align:center">\[ \lVert u - u_{\theta} \rVert_{U} = \lVert r(u_{\theta}) \rVert_{V'} \]</p>

시험 공간이 너무 거칠면 이 등식이 깨져 손실이 오차를 과소평가한다. 그래서 시험 격자를 세분하는 것이 의미가 있다. 다만 신경망 쪽 자유도는 그대로라서, 신경망 근사 자체의 한계는 이 방법이 해결하지 않는다.

내 연구와의 연결은 간접적이다. 서로게이트의 오차를 사후적으로 추정하고 그 추정기로 적응을 이끈다는 구조가 GP나 PCE 서로게이트에서 능동 학습으로 표본을 추가하는 것과 같은 사고방식이다. 구조 해석의 FEM 서로게이트에서 오차 지표를 어떻게 얻을지 참고할 만하다. 실제 비용이 격자 세분과 리츠 표현자 계산에서 얼마나 늘어나는지는 초록으로는 알 수 없어 본문을 봐야 한다.

<small>중요도 낮음 · 연구 관련성 낮음 (일반 PINN 방법론, 초록 요약 수준)</small>

## 공학 시뮬레이션 · CAE {#cae}

읽고 확인한 새 논문은 없다.

## 다음에 볼 것 {#next}

- 요청 제한 때문에 읽지 못한 arXiv 2612.25850(1차 요소를 쓰는 제3 매질 접촉의 증분 회전 정규화)과 2612.39133의 초록을 확인한다.
- 12월 25일 이후 제출분 목록을 저장본이 아닌 상태로 다시 확인한다.
- 지난번에 다룬 DQI 영감 다항식 필터 논문과 시간 의존 gPC 텐서 트레인 논문의 버전 갱신을 확인한다.
