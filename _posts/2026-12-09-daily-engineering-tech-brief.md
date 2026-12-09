---
layout: post
read_time: true
show_date: true
title: "Daily Engineering Tech Brief: Dec 9, 2026"
permalink: /daily-engineering-tech-brief-2026-12-09.html
date: 2026-12-09 06:00:00 +0900
description: "SQD 고유값 솔버 벤치마크, LLM 에이전트 ADAPT-VQE, 중첩 시뮬레이션 CVaR 추정, 연성 시스템의 잔차 GP 대리모델, 수반 민감도 균질화를 정리한 글."
img: posts/20260114/quantum-computing.jpg
tags: [daily brief, quantum computing, sample-based quantum diagonalization, ADAPT-VQE, CVaR, nested simulation, Gaussian process, active learning, multidisciplinary analysis, adjoint sensitivity, finite element, homogenisation]
categories: [daily brief]
author: Hoechang Ryu
toc: yes
---
<style>.header-page h1.page-title{font-size:2.4rem;line-height:1.25}@media only screen and (max-width:480px){.header-page h1.page-title{font-size:1.7rem}}</style>

## 들어가며 {#intro}

오늘은 계산 비용이 실제로 어디에서 드는지를 따지는 논문이 많았다. 양자 쪽에서는 표본 기반 대각화의 고전 고유값 풀이 시간을 솔버별로 비교한 벤치마크와, ADAPT-VQE의 측정 낭비를 줄이려고 실행 중에 언어모델 에이전트를 부르는 시도를 골랐다. UQ 쪽은 시뮬레이션으로만 얻는 조건부 기댓값의 CVaR를 더 빠른 수렴률로 추정하는 방법이다.

머신러닝에서는 연성 시스템의 잔차를 가우스 과정으로 배우는 대리모델을, CAE에서는 수반 해석 민감도가 유한차분보다 솔버 허용오차에 덜 흔들린다는 균질화 연구를 읽었다. 모두 arXiv 프리프린트라 심사 전이다. 연성 시스템 논문만 본문을 읽었고 나머지는 초록까지만 읽었다.

## 양자컴퓨팅 · 양자화학 {#quantum}

### SQD의 고유값 솔버 8종을 같은 부분공간에서 비교하기 {#sqd-eigensolver-benchmark}

<small>Golts, Shoshan, Levine 외 · arXiv:2612.10528 · 2026.12.07 제출(v1) · <a href="https://doi.org/10.48550/arXiv.2612.10528">DOI</a> · <a href="https://arxiv.org/abs/2612.10528">원문</a></small>

표본 기반 양자 대각화(SQD)와 선택적 배치상호작용(SCI) 계열은 고전 계산 시간의 대부분을 표본으로 고른 결정식 부분공간에서 해밀토니안을 대각화하는 데 쓴다. 배경으로 적으면 푸는 문제는 선택한 집합 S에 투영한 고유값 문제다. 논문 식이 아니라 일반적인 형태다.

<p style="text-align:center">\[ \sum_{J\in\mathcal{S}}\langle D_I\rvert\hat{H}\lvert D_J\rangle\,c_J=E\,c_I,\qquad I\in\mathcal{S} \]</p>

저자들은 공간 오비탈 16–40개인 분자계 12개에서 백엔드 8개를 비교했다. 부분공간은 양자회로에서 측정한 표본과, 차원을 직접 지정할 수 있도록 Hartree–Fock 기준에서 합성 확장한 것 두 가지로 만들었다. 저자들의 보고로는 부분공간을 고정해도 실행 시간이 100배에서 10,000배까지 벌어지고, 수렴한 바닥상태 에너지는 대부분의 백엔드와 부분공간에서 수치 잡음 수준으로 일치하며, 호스트 메모리 최대 사용량은 중앙값으로 약 3배 차이가 난다. 저자들이 새로 낸 GPU 솔버 torch-sci가 대부분의 경우 가장 빨랐다고 하는데, 자기 도구를 포함한 비교라는 점은 감안해야 한다. 하드웨어 조건과 일치하지 않은 예외가 무엇인지는 본문에서 확인해야 한다.

HI-VQE-gPCE에서는 gPCE 표본점마다, 반복마다 이 고유값 문제를 다시 푼다. 솔버 선택만으로 비용이 몇 자릿수 달라진다면 양자 측정 횟수보다 먼저 손볼 항목일 수 있다. 에너지가 대부분 일치한다는 말의 나머지 부분도 중요하다. 특정 표본점에서만 다른 해로 수렴하면 gPCE 회귀에서는 이상치가 되기 때문이다. 코드가 공개되어 있다고 하니 내가 쓰는 부분공간 크기에서 직접 재 보고 싶다.

<small>중요도 중간 · 연구 관련성 높음 (HI-VQE의 고전 후처리 비용, 초록 기준, 수치는 저자 보고)</small>

### LLM 에이전트가 다음 연산을 고르는 ADAPT-VQE {#agent-adapt-vqe}

<small>Chen, Sheng, Zeng, Gong, Li · arXiv:2612.07285 · 2026.12.04 제출(v1) · <a href="https://doi.org/10.48550/arXiv.2612.07285">DOI</a> · <a href="https://arxiv.org/abs/2612.07285">원문</a></small>

ADAPT-VQE는 회로를 키울 때마다 연산자 풀 전체의 기울기를 재고 진폭을 다시 최적화해서 측정이 많이 든다. 배경으로 적으면 선택 기준이 되는 기울기는 풀의 연산자 A<sub>k</sub>마다 아래와 같다. 논문 식이 아니라 표준 식이다.

<p style="text-align:center">\[ g_k=\left.\frac{\partial E}{\partial\theta_k}\right\rvert_{\theta_k=0}=\langle\psi\rvert\,[\hat{H},\hat{A}_k]\,\lvert\psi\rangle \]</p>

이 논문은 알고리즘 실행 중에 에이전트를 부른다. 에이전트는 현재 회로, 누적 측정값, 최근에 한 연산과 그 비용을 보고 여기 선별, 회로 확장, 진폭 완화, 수렴 판정 중 하나를 고른다. 저자들은 메탄, 포스핀, 하이포아염소산의 분자 구조 27개에 대한 무잡음 시뮬레이션에서, 풀 전체를 쓰고 연산자를 하나씩 더하는 ADAPT-VQE보다 에너지 평가 환산 횟수가 88.5–99.5% 적었다고 보고한다. 같은 기울기 문턱에서 매개변수 수는 6% 안에서 일치했고 FCI 대비 에너지 오차의 차이는 최대 0.166 mHa였다고 한다.

비교 대상이 측정을 가장 많이 쓰는 기본형이라 절감률은 크게 나올 수밖에 없다. 규칙 기반 선별이나 일괄 추가 방식과 비교해야 에이전트의 몫을 알 수 있고, 초록에는 샷 잡음이 있는 경우나 모델 호출 비용 이야기가 없다. 내 쪽에서는 같은 절감 아이디어를 연산자 풀 선별에 쓸 수 있는지가 관심사다. 다만 gPCE에서는 구조나 매개변수가 조금 바뀔 때 에이전트가 다른 연산 순서를 고르면 응답면에 불연속이 생길 수 있다. 같은 입력에서 선택이 재현되는지부터 확인해야 한다.

<small>중요도 중간 · 연구 관련성 중간 (연산자 풀 선별의 측정 비용, 무잡음 소분자, 초록 기준)</small>

## UQ · 신뢰성 · 설계최적화 {#uq}

### 안쪽 반복 횟수를 무작위로 뽑아 조건부 기댓값의 CVaR 추정하기 {#nested-simulation-cvar}

<small>Liang, Lin, Shen, Zhang · arXiv:2612.06986 · 2026.12.04 제출(v1) · <a href="https://doi.org/10.48550/arXiv.2612.06986">DOI</a> · <a href="https://arxiv.org/abs/2612.06986">원문</a></small>

손실이 L(X) = E[Y ∣ X]인데 이 값을 안쪽 시뮬레이션으로만 알 수 있을 때의 CVaR 문제다. 출발점은 CVaR의 변분 표현이다.

<p style="text-align:center">\[ \mathrm{CVaR}_{\alpha}(L)=\min_{t}\Big\{t+\frac{1}{1-\alpha}\,\mathbb{E}\big[(L(X)-t)^{+}\big]\Big\} \]</p>

보통의 중첩 추정량은 바깥 표본 오차와 안쪽 유한 반복의 편향을 맞바꾸느라, 총예산 Γ에 대해 평균제곱오차가 Γ<sup>-2/3</sup>으로만 준다. 저자들은 안쪽 반복 횟수를 무작위화해 힌지 항 (L − t)<sup>+</sup>의 비편향 추정량을 만들고, 여기에 중앙값 기반의 VaR 위치 잡기와 교차적합을 붙였다. 정칙 조건 아래에서 몬테카를로 표준 수렴률, 중심극한정리, 점근적으로 타당한 신뢰구간을 증명했다고 한다. 무작위화로 커지는 분산은 대조 변량 구현으로 줄인다. 초록에는 수치 배율이 없고, 정칙 조건이 임계값 근처의 분포를 얼마나 요구하는지는 본문을 봐야 한다.

샷 잡음이 있는 에너지를 gPCE로 전파해 꼬리 위험을 볼 때 구조가 비슷하다. 안쪽이 샷, 바깥이 불확실한 입력이다. 다만 부분공간 대각화 에너지는 표본에 대해 비선형이라 반복 평균이 곧 목표값이라고 볼 수 없어서, 이 논문의 틀을 그대로 옮길 수 있는지는 따져야 한다. 확률적 응답을 주는 해석 코드에 DD-GPCE를 붙여 CVaR를 구할 때는 회귀 대리모델의 편향과 이 비편향 추정량의 분산을 같은 예산에서 비교해 볼 만하다.

<small>중요도 중간 · 연구 관련성 높음 (CVaR 추정의 편향과 예산 배분, 초록 기준)</small>

## 공학용 머신러닝 {#ml}

### 연성 시스템의 잔차를 다중과제 GP로 배우기 {#residual-manifold-gp}

<small>Yuan, Renganathan · arXiv:2612.11162 · 2026.12.07 제출(v1) · <a href="https://doi.org/10.48550/arXiv.2612.11162">DOI</a> · <a href="https://arxiv.org/abs/2612.11162">원문</a></small>

다분야 연성 해석은 보통 분야별 해석기를 번갈아 돌려 고정점을 찾는다. 이 논문은 결합 변수 y를 독립 입력으로 풀어 놓고, 설계 x와 함께 분야별 잔차를 다중과제 가우스 과정으로 배운다.

<p style="text-align:center">\[ r_i(\mathbf{x},\mathbf{y})=y_i-f_i(\mathbf{x},\mathbf{y}_{-i}),\qquad i=1,\dots,m \]</p>

학습점에서는 연성 반복이 필요 없다. 새 점은 파괴 경계 추정에서 쓰는 등고선 엔트로피를 임계값 0에 적용해 고른다. μ<sub>i</sub>와 σ<sub>i</sub>는 i번째 잔차의 예측 평균과 표준편차, Φ는 표준정규 누적분포다.

<p style="text-align:center">\[ H_i=-\Phi(z_i)\log\Phi(z_i)-\big(1-\Phi(z_i)\big)\log\big(1-\Phi(z_i)\big),\qquad z_i=\mu_i/\sigma_i \]</p>

학습 후에는 예측 평균 잔차의 제곱합을 y에 대해 최소화해 평형점을 찾는다. 예제는 위성, 공력-구조, 가스터빈 세 가지다. 저자들은 설계변수 11개, 결합변수 4개인 터빈 문제에서 잔차 평가 400회 뒤 정규화 오차가 10<sup>-3</sup> 수준이었고, 시험점이 약 10개를 넘으면 OpenMDAO 반복 해석보다 평가 횟수가 적었다고 보고한다.

한계는 저자들도 적어 두었다. 주어진 예산 안에서는 직접 반복 해석의 정확도에 못 미치고, 정지 기준은 다루지 않았다. 새 점은 과제별로 따로 골라서 한 잔차의 불확실성 감소가 교점에 미치는 영향은 보지 않는다. 학습 범위 밖의 평형점은 외삽 오차를 갖는다. 예제는 모두 저차원이고 식으로 주어진 문제들이다. 내가 읽기에는 평형점을 예측 평균으로만 구해서 y의 불확실성이 따로 전파되지 않는 점도 아쉽다.

AK 계열 신뢰성 해석에 익숙한 도구를 연성 문제에 가져온 셈이라 바로 이해된다. 불확실 입력에 대한 파괴확률이나 CVaR를 연성 시스템에서 구할 때, 교점 근처의 오차를 목표로 하는 획득함수로 바꾸는 것이 자연스러운 확장이다. 접촉을 포함한 분할 해석처럼 잔차가 꺾이는 문제에서는 RBF 커널의 매끄러움 가정이 걸림돌이 될 것 같다.

<small>중요도 중간 · 연구 관련성 높음 (GP 능동학습과 연성 해석, 본문 확인, 수치는 저자 보고)</small>

## 공학 시뮬레이션 · CAE {#cae}

### 자기유변 탄성체 균질화의 완전연성 수반 민감도 {#mre-adjoint-homogenisation}

<small>Afshari, Sethi, Barber, Ponnusami · arXiv:2612.11261 · 2026.12.07 제출(v1) · CMAME 투고 중 · <a href="https://doi.org/10.48550/arXiv.2612.11261">DOI</a> · <a href="https://arxiv.org/abs/2612.11261">원문</a></small>

자기 입자를 섞은 탄성체의 주기 대표체적요소를 평면변형률 유한변형 유한요소로 풀고, 수렴한 평형 상태를 완전연성 수반식으로 미분해 기계, 자기, 교차 접선을 얻는다. 배경으로 적으면 잔차 R(u, p) = 0을 만족하는 해 u에 대해 응답 Q의 민감도는 아래처럼 쓴다. 논문 식이 아니라 일반적인 수반식이다.

<p style="text-align:center">\[ \frac{dQ}{dp}=\frac{\partial Q}{\partial p}-\boldsymbol{\lambda}^{\mathsf{T}}\frac{\partial\mathbf{R}}{\partial p},\qquad \Big(\frac{\partial\mathbf{R}}{\partial\mathbf{u}}\Big)^{\mathsf{T}}\boldsymbol{\lambda}=\Big(\frac{\partial Q}{\partial\mathbf{u}}\Big)^{\mathsf{T}} \]</p>

저자들은 정해석을 COMSOL과 비교해 균질화 응력 성분의 상대오차 중앙값이 2.2% 이하였다고 보고한다. 눈여겨본 것은 민감도 검증이다. 다단계 중심차분이 수반 결과와 맞으려면 비선형 솔버 허용오차를 더 조여야 했고, 수반 민감도는 시험한 허용오차 범위에서 안정적이었다고 한다. 다만 여기서 미분한 것은 하중에 대한 민감도이고 재료나 형상 매개변수가 아니다. 2차원 평면변형률이라는 제약도 있다.

비선형이나 접촉 해석에서 유한차분 민감도가 흔들릴 때 원인이 차분 간격이 아니라 솔버 허용오차일 수 있다는 점은 늘 확인해야 한다. Stein형 민감도처럼 응답의 기울기를 쓰는 추정에서는 이런 수반 기울기가 있으면 유리하고, 점수형은 응답값만 쓰는 대신 분산을 감수한다. 같은 해석 모델에서 두 방식을 허용오차별로 비교해 보면 어느 쪽이 수치 잡음에 강한지 볼 수 있을 것이다.

<small>중요도 중간 · 연구 관련성 중간 (비선형 FEM 민감도 검증, 초록 기준, 수치는 저자 보고)</small>

## 다음에 볼 것 {#next}

- SQD 솔버 벤치마크 본문에서 에너지가 일치하지 않은 백엔드와 부분공간, 솔버 선택 지침 확인
- Agent-ADAPT-VQE의 보조 데이터로 측정 비용 환산 방식과 구조별 연산 순서 확인
- 잔차 GP 논문이 공개했다는 코드를 열어 보고, 교점 불확실성을 반영한 획득함수를 붙일 수 있는지 검토
- 수반 균질화 논문의 심사 결과와 재료 매개변수 민감도로의 확장 여부
