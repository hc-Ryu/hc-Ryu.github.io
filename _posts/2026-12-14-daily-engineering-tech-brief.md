---
layout: post
read_time: true
show_date: true
title: "Daily Engineering Tech Brief: Dec 14, 2026"
permalink: /daily-engineering-tech-brief-2026-12-14.html
date: 2026-12-14 06:00:00 +0900
description: "공유결합 약물 반응성에 대한 양자-고전 워크플로와 결함 오차 경계를 갖춘 하이브리드 시간 PINN을 정리한 글."
img: posts/20260114/quantum-computing.jpg
tags: [daily brief, quantum computing, quantum phase estimation, resource estimation, physics-informed neural network, stick-slip contact]
categories: [daily brief]
author: Hoechang Ryu
toc: yes
---
<style>.header-page h1.page-title{font-size:2.4rem;line-height:1.25}@media only screen and (max-width:480px){.header-page h1.page-title{font-size:1.7rem}}</style>

## 들어가며 {#intro}

월요일 아침이고 새로 올라온 논문은 많지 않았다. 12월 7일에서 10일 사이에 제출된 논문 가운데 양자화학의 결함 허용 자원 추정 한 편과 접촉 마찰을 다루는 물리 기반 신경망 한 편만 골랐다. UQ와 CAE 쪽에서는 지난 며칠 안에 새로 확인한 논문이 없다.

두 편 모두 arXiv 프리프린트라 아직 심사를 거치지 않았다. 둘 다 arXiv 초록 페이지까지만 읽었고 본문 PDF는 읽지 않았다. arXiv가 요청 제한을 걸어서 후보 한 편은 아예 열지 못했다.

## 양자컴퓨팅 · 양자화학 {#quantum}

### 공유결합 워헤드의 글루타티온 반응성: 결함 허용 양자컴퓨팅의 밑그림 {#glutathione-warheads-ftqc}

<small>Zandkarimi, Malbon, Mitra, Pham, Cortes, Bisignano, Kundu · arXiv:2612.16840 · 2026-12-10 제출(v1) · <a href="https://doi.org/10.48550/arXiv.2612.16840">DOI</a> · <a href="https://arxiv.org/abs/2612.16840">원문</a></small>

공유결합 약물의 반응성 부위(워헤드)가 글루타티온과 반응할 때의 활성화 자유에너지를 예측하는 워크플로 논문이다. 저자들은 실험값이 있는 화합물 50개로 DFT와 CCSD/CBS를 벤치마크했고, DFT는 장벽을 체계적으로 낮게 예측해 MAE 6.0 kcal/mol, CCSD/CBS는 1.9 kcal/mol에 순위 상관(Spearman) 0.70이라고 보고한다. 네 개 워헤드는 DMRG를 무한 결합 차원으로 외삽해 점검했는데, coupled-cluster 상관에너지 오차는 최대 7 kcal/mol까지 나오지만 반응물과 전이상태의 오차가 상쇄되어 장벽 오차는 0.6 kcal/mol 이하라고 한다. 여기에 활성공간 보정을 양자 위상 추정(QPE)으로 하는 A-SCORE라는 가감 합성 방식을 제안하고, 네 전이상태에 대해 논리 큐비트 247~1224개가 필요하며 가장 큰 활성공간(전자 84개, 궤도 59개)은 최대 배치 시 426개라고 추정한다.

내 연구와는 직접 겹치지 않는다. QPE는 결함 허용 하드웨어를 전제로 하는 반면 HI-VQE는 지금 장비에서 부분공간을 뽑아 고전적으로 대각화하는 방식이라 자원 모델이 다르다. 그래도 상쇄 효과 때문에 절대 상관에너지 오차가 커도 반응 장벽은 맞을 수 있다는 점은, HI-VQE-gPCE에서 어느 정도의 에너지 오차가 downstream 통계량에 영향을 주는지 따질 때 참고가 된다. 한계도 분명하다. 이 논문의 양자 부분은 자원 추정일 뿐 실제 양자 계산 결과가 아니고, 논리 큐비트 수는 저자들의 가정에 의존한다. 다음에는 본문에서 QPE 보정항의 정의와 자원 추정 가정을 확인하고 싶다.

<small>중요도 중 · 연구 관련성 낮음~중 (오차 상쇄와 자원 추정 방식은 참고, 알고리즘은 다른 계열)</small>

## UQ · 신뢰성 · 설계최적화 {#uq}

읽고 확인한 새 논문은 없다. 12월 7일 제출분으로 보이는 불확실성 하의 단일 루프 베이지안 다분야 설계최적화 논문(arXiv:2612.08453)을 후보로 잡았지만 arXiv 요청 제한 때문에 열지 못해 기록하지 않았다.

## 공학용 머신러닝 {#ml}

### 하이브리드 동역학계를 위한 시간 분할 PINN {#ht-pinn-hybrid}

<small>Tripathi, Raissi · arXiv:2612.11990 · 2026-12-07 제출(v1) · <a href="https://doi.org/10.48550/arXiv.2612.11990">DOI</a> · <a href="https://arxiv.org/abs/2612.11990">원문</a></small>

연속적으로 흐르다가 상태에 따라 점프하는 하이브리드 동역학계는 매끄러운 PINN 하나로는 표현하기 어렵다. 이 논문의 HT-PINN은 흐름 구간마다 네트워크를 하나씩 두고 점프 시각을 학습 변수로 둔다. 역문제에서는 파라미터를 맞추면서, 데이터에 잘 맞고 결함(defect, 후보가 해에서 얼마나 벗어나는지의 척도)이 작은 후보만 받아들여 점프 횟수와 가드 조건을 고른다. 저자들은 결함이 0이면 해라는 것, 참 파라미터에서 결함이 충분히 작으면 점프 횟수와 가드가 맞고 점프 시각과 궤적 오차가 경계 지어진다는 것, 식별 가능하고 노이즈가 없으면 추정치가 참값으로 수렴한다는 것을 이론으로 주장한다. 적용 예는 튀는 공의 반발계수 식별과 MuJoCo로 시뮬레이션한 스틱-슬립 마찰의 핀 압입 인출 문제이다. 초록에는 정량 결과가 없고 본문은 읽지 않았다.

접촉 해석에서 stick과 slip의 전환이 정확히 이런 상태 의존 점프이다. 그래서 기계 시스템의 접촉 해석을 서로게이트로 만들 때, 점프를 매끄럽게 뭉개지 않고 구조로 다루는 접근으로 눈여겨본다. 다만 이 논문의 예제는 저차원 동역학계이고 FEM 접촉 문제로의 확장은 별개 문제다. 파라미터를 입력으로 받는 서로게이트는 PCE나 GP처럼 UQ에 쓸 수 있겠지만, 점프 횟수가 파라미터에 따라 바뀌는 영역에서 서로게이트가 어떻게 되는지는 초록만으로는 알 수 없다. 본문에서 그 부분과 실험 오차를 확인하고 싶다.

<small>중요도 중 · 연구 관련성 중 (접촉 stick-slip 서로게이트의 구조적 접근, 저차원 검증 한정)</small>

## 공학 시뮬레이션 · CAE {#cae}

읽고 확인한 새 논문은 없다.

## 다음에 볼 것 {#next}

- 지난번 훑은 SQD 계열(PITE 샘플러, 궤도 최적화 SQD)의 본문 확인과 후속 버전 갱신
- arXiv 제한이 풀리면 2612.08453(단일 루프 베이지안 MDO)을 열어 UQ 항목으로 다룰지 판단
- 2612.16840의 QPE 보정항 정의와 자원 추정 가정
