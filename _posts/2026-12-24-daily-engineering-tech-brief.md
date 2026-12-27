---
layout: post
read_time: true
show_date: true
title: "Daily Engineering Tech Brief: Dec 24, 2026"
permalink: /daily-engineering-tech-brief-2026-12-24.html
date: 2026-12-24 06:00:00 +0900
description: "표본 기반 양자 대각화(SQD)의 계산복잡도를 다룬 이론 논문 한 편을 정리한 글."
img: posts/20260114/quantum-computing.jpg
tags: [daily brief, sample-based quantum diagonalization, Krylov, computational complexity, quantum chemistry]
categories: [daily brief]
author: Hoechang Ryu
toc: yes
---
<style>.header-page h1.page-title{font-size:2.4rem;line-height:1.25}@media only screen and (max-width:480px){.header-page h1.page-title{font-size:1.7rem}}</style>

## 들어가며 {#intro}

크리스마스이브 아침이다. 오늘은 확실히 열어 읽은 논문이 한 편뿐이다. 표본 기반 양자 대각화가 이론적으로 어디까지 가능한지를 따진 계산복잡도 논문으로, HI-VQE 계열의 부분공간 대각화를 생각할 때 한 번 짚어 둘 만하다.

나머지 분야는 검색 목록에서 후보 제목 몇 개를 봤지만 arXiv 요청 제한 때문에 초록 페이지를 열지 못했다. 열어 확인하지 못한 것은 넣지 않았고, 기업 발표나 학술지 게재 같은 새 소식도 확인하지 못했다.

## 양자컴퓨팅 · 양자화학 {#quantum}

### 표본 기반 양자 대각화의 계산복잡도 {#sqd-complexity}

<small>Rajakumar, Lee, Molteni, Zhou, Robledo-Moreno, Sharma, Kirby, Deshpande · arXiv:2612.31330 · 2026-12-18 제출(v1) · <a href="https://doi.org/10.48550/arXiv.2612.31330">DOI</a> · <a href="https://arxiv.org/abs/2612.31330">원문</a></small>

표본 기반 양자 대각화(SQD)는 양자 컴퓨터에서 뽑은 전자배치 표본이 만드는 부분공간 안에서 해밀토니안을 고전적으로 대각화해 바닥상태 에너지를 추정한다. 이 논문은 그 방법의 크릴로프 변형(SKQD)을 이론적으로 분석한다. 초록에 따르면 저자들은 바닥상태 에너지를 역다항 정확도로 추정하는 일이 정수 소인수분해만큼 어려운 국소 해밀토니안을 구성하고, SKQD가 그 정확도에 다항 시간에 도달함을 보인다. 또 에너지가 낮다는 것을 인증하는 작은 배치 집합을 찾는 문제가 SKQD로 풀리며 FNP ∩ FBQP 클래스에서 완전하다고 한다. 마지막으로 SKQD가 역다항 정확도를 내는 동안 고전적 대응물인 절단 거듭제곱법은 상수 정확도에 그치는 매개변수 영역을 찾았다고 보고한다. 나는 초록 페이지만 읽었고 본문 65쪽은 읽지 못했다. 이 결과는 arXiv 프리프린트라 아직 심사를 거치지 않았다.

배경으로 적으면, SQD가 푸는 문제는 표본으로 모은 배치들이 펼치는 부분공간에 해밀토니안을 사영해 고유값을 구하는 것이다. 아래 식은 논문의 식이 아니라 내가 정리한 일반적인 형태다.

<p style="text-align:center">\[ E_{\mathrm{SQD}} = \min_{\mathbf{c}\neq 0} \frac{\mathbf{c}^{\dagger} P H P\, \mathbf{c}}{\mathbf{c}^{\dagger}\mathbf{c}}, \qquad P = \sum_{x \in \mathcal{S}} \lvert x \rangle\langle x \rvert \]</p>

여기서 <i>S</i>는 표본으로 얻은 배치 집합이다. 변분 원리 덕분에 이 값은 항상 바닥상태 에너지 이상이고, 문제는 <i>S</i>를 얼마나 작게 유지하면서 바닥상태의 중요한 성분을 담느냐다. 이 논문의 두 번째 결과가 바로 그 질문, 곧 작은 인증 집합을 찾는 일의 난이도를 다룬다.

내 연구와 닿는 곳은 HI-VQE-gPCE에서 연산자 풀로 배치를 고르고 부분공간을 대각화하는 부분이다. 다만 이 결과는 최악의 경우를 겨냥해 인위적으로 만든 해밀토니안에 대한 것이라, 분자 해밀토니안에서 SKQD가 실제로 효율적이라는 근거는 아니다. 고전 비교 대상도 절단 거듭제곱법 하나이므로 DMRG나 선택적 CI 같은 강한 고전 방법에 대한 우위를 말하지 않는다. 이 논문이 보여 주는 것은 SQD가 원리적으로 고전적으로 다루기 쉬운 문제만 푸는 것은 아닐 수 있다는 가능성 정도로 받아들인다. 본문에서 구성한 해밀토니안이 얼마나 인위적인지, 그리고 부분공간 크기와 측정 횟수가 어떻게 늘어나는지를 확인하고 싶다.

<small>중요도 중간 · 연구 관련성 중간 (부분공간 대각화의 이론적 근거, 초록 수준)</small>

## UQ · 신뢰성 · 설계최적화 {#uq}

읽고 확인한 새 논문은 없다.

## 공학용 머신러닝 {#ml}

읽고 확인한 새 논문은 없다.

## 공학 시뮬레이션 · CAE {#cae}

읽고 확인한 새 논문은 없다.

## 다음에 볼 것 {#next}

- SKQD 복잡도 논문 본문에서 구성한 해밀토니안의 성격, 부분공간 크기와 측정 횟수의 증가 방식
- 요청 제한으로 열지 못한 후보: 탄성체 마찰 압축 축소모형(arXiv:2612.32588), 초대형 부유 구조물 수탄성 축소모형(arXiv:2612.30977), 베이즈 최적화 제약 조건 논문(arXiv:2612.21232), 시스템 구조를 반영한 GNN 서로게이트(arXiv:2612.36302)
- 어제 다룬 크릴로프 양자 표본추출(arXiv:2612.28270)은 새 버전이나 게재 소식을 확인하지 못했다.
