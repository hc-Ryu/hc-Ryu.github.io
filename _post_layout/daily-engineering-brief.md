---
layout: post
read_time: true
show_date: true
title: "Daily Engineering Tech Brief: Mon D, YYYY"
permalink: /daily-engineering-tech-brief-YYYY-MM-DD.html
date: YYYY-MM-DD 06:00:00 +0900
description: "한 문장으로 오늘 brief의 핵심 주제를 요약."
img: posts/20260114/quantum-computing.jpg
tags: [daily brief]
categories: [daily brief]
author: Hoechang Ryu
toc: yes
---
<style>.header-page h1.page-title{font-size:2.4rem;line-height:1.25}@media only screen and (max-width:480px){.header-page h1.page-title{font-size:1.7rem}}</style>

## 들어가며 {#intro}

오늘 살펴본 분야와 전체적인 분위기를 두세 문단으로 적는다.

arXiv 논문은 모두 프리프린트라 아직 심사를 거치지 않았다. 본문까지 읽었는지, 초록만 읽었는지 밝힌다.

## 양자컴퓨팅 · 양자화학 {#quantum}

### 논문 제목 (한국어) {#paper-id}

<small>저자 · arXiv:XXXX.XXXXX · 공개일(vN) · <a href="https://doi.org/10.48550/arXiv.XXXX.XXXXX">DOI</a> · <a href="https://arxiv.org/abs/XXXX.XXXXX">원문</a></small>

핵심 내용과 내 연구(DD-GPCE, HI-VQE-gPCE, 기계 시스템 해석)와의 관련성을 적는다.

## UQ · 신뢰성 · 설계최적화 {#uq}

### 논문 제목 (한국어) {#paper-id-2}

<small>저자 · arXiv:XXXX.XXXXX · 공개일(vN) · <a href="https://arxiv.org/abs/XXXX.XXXXX">원문</a></small>

핵심 내용을 적는다.

## 공학용 머신러닝 {#ml}

이번에 확인한 내용이 없다면 그렇게 적는다.

## 공학 시뮬레이션 · CAE {#cae}

이번에 확인한 내용이 없다면 그렇게 적는다.

## 다음에 볼 것 {#next}

- 다음에 확인할 논문이나 버전 갱신 항목

## Claude skills



---

## Claude skills

_이 아래는 글 본문이 아니라 작성 규칙이다. 글을 쓸 때는 위의 양식(layout)과 함께 이 절을 참고하고, 작성한 글에는 이 절을 복사하지 않는다. 이 폴더는 `_`로 시작하므로 사이트에 공개되지 않는다. 규칙은 `_err_log/_err_log.md`의 과거 오류에서 나온 것이므로 매번 에러 로그를 따로 읽지 않아도 된다._

### 1. 파일과 front matter

- 파일명: `_posts/YYYY-MM-DD-daily-engineering-tech-brief.md` (날짜는 Asia/Seoul 기준 오늘).
- 위 양식의 front matter 필드와 순서를 그대로 쓴다: layout, read_time, show_date, title, permalink, date, description, img, tags, categories, author, toc.
- `title`은 영어 `"Daily Engineering Tech Brief: Mon D, YYYY"`, `date`는 `YYYY-MM-DD 06:00:00 +0900`, `description`은 한국어 한 문장, `tags`는 영어이고 `daily brief`로 시작하며 내용에 맞게 고른다.
- **`permalink: /daily-engineering-tech-brief-YYYY-MM-DD.html`을 반드시 정확히 한 줄 넣는다.** `_config.yml`의 `permalink: ':title:output_ext'`는 파일명에서 날짜를 빼고 slug만 쓰기 때문에, permalink가 없으면 모든 글이 `daily-engineering-tech-brief.html` 하나로 출력되어 마지막 글만 남는다(모든 링크가 최신 글을 열고, 목록 날짜가 섞이고, `all-posts.json`이 한 URL로 모인다).
- 저장 전에 같은 permalink가 다른 글이나 같은 파일 안에 이미 있는지 grep으로 확인한다(다른 세션이 먼저 넣었을 수 있다). front matter에 같은 키가 두 번 들어가면 안 된다.
- `mathjax`는 설정하지 않는다(충돌하는 MathJax v2가 로드된다).
- front matter 바로 다음 줄에 양식의 `<style>` 제목 크기 한 줄을 그대로 둔다. 이 외 CSS, 표, 박스는 쓰지 않는다. 글씨 크기나 레이아웃 문제를 CSS로 가리지 않고 원인을 찾아 고친다.

### 2. 섹션 구조와 제목 id

- 양식의 섹션과 id를 그대로 쓴다: `## 들어가며 {#intro}`, `## 양자컴퓨팅 · 양자화학 {#quantum}`, `## UQ · 신뢰성 · 설계최적화 {#uq}`, `## 공학용 머신러닝 {#ml}`, `## 공학 시뮬레이션 · CAE {#cae}`, `## 다음에 볼 것 {#next}`.
- 항목 제목은 `### 한국어 제목 {#ascii-id}`처럼 영문 소문자와 하이픈으로 된 id를 붙인다. id는 한 글 안에서 겹치지 않게 한다.
- 내용이 없는 분야도 제목은 남기고 "읽고 확인한 새 논문은 없다."처럼 평문 한 문장만 쓴다.
- 마지막 목록은 양식의 `-` 목록이나 열고 닫음이 맞는 HTML `<ul><li>` 목록 중 하나를 쓴다.

### 3. 항목 형식

- 제목 다음에 `<small>저자 · arXiv:ID · 날짜 · <a href="https://doi.org/...">DOI</a> · <a href="https://arxiv.org/abs/...">원문</a></small>` 한 줄. 날짜는 공개일, v2 등 갱신일, 보도일, 온라인 게재일, 행사일을 구분해서 적는다.
- 이어서 2–4개 문단: 무엇인지, 수식·알고리즘과 한계, 내 연구와의 연결, 앞으로 볼 것.
- 항목 끝에 `<small>중요도 X · 연구 관련성 Y (짧은 이유)</small>`.
- 저자나 회사가 낸 수치는 "저자들은 ...라고 보고한다"처럼 본문에서 구분한다.

### 4. 말투

- 한국어, 연구자 본인의 개인 메모 같은 1인칭 평어체(~다 체).
- 쓰지 않는 것: "이번 호는...", 검증 수준에 대한 면책 문구, "확인된 사실/해석" 같은 라벨, 굵은 소제목형 라벨("무슨 일이 있었나" 등). 무엇을 읽었는지(초록만, 본문까지)는 문장 안에서 자연스럽게 밝힌다.
- arXiv 논문이 프리프린트라는 말은 한 번만 자연스럽게 넣는다.

### 5. HTML과 excerpt (목록 깨짐 방지)

- 목록과 숨겨진 excerpt는 본문 앞부분을 단어 수로 잘라 만든다. 그래서 **`들어가며` 섹션(본문 첫 약 100단어)은 HTML 태그, 수식, 마크다운 링크가 없는 평문**으로 쓴다.
- 모든 HTML 태그는 같은 항목 안에서 열고 닫는다(`<small>…</small>`, `<a …>…</a>`, `<ul><li>…</li></ul>`). 태그를 줄 중간에서 끊거나 열어 둔 채 두지 않는다. 닫히지 않은 태그는 목록과 우측 목차의 글씨를 작게 만들고 무한 스크롤에서 글이 중복되게 한다.

### 6. 수식

- 레이아웃이 markdownify를 두 번 돌리므로 수식은 빈 줄로 둘러싼 한 줄짜리 HTML 블록 안에만 쓴다: `<p style="text-align:center">\[ ... \]</p>`.
- `$...$`, `$$...$$`는 쓰지 않고, 본문에 `$` 문자도 남기지 않는다(금액은 "달러"로 쓴다).
- 수식 안에서는 `\lvert`, `\rvert`를 쓰고 `&`, `<`, `>`는 피한다. 본문 속 기호는 LaTeX 대신 HTML로 쓴다(`<i>P<sub>f</sub></i>`, λ<sub>i</sub>).
- 논문 식이 아니라 내가 배경으로 적는 일반적인 식이면 그렇게 밝힌다.

### 7. 저장 후 자체 점검

셸에서 다음을 확인하고 이상이 있으면 고친다.

1. `grep "^permalink" _posts/*-daily-engineering-tech-brief.md`: 값이 모두 다르고 오늘 것이 한 번만 있다.
2. front matter가 `---`로 열고 닫히며 중복 키가 없다.
3. `<small>`과 `</small>`, `<a `과 `</a>`의 개수가 같다.
4. 본문에 `$`가 없다.
5. `들어가며`에 `<`가 없다.

Jekyll 빌드나 `all-posts.json` 확인은 실제로 실행했을 때만 했다고 말한다. 같은 날짜 글이 이미 있으면 내용이 바뀐 경우가 아니면 덮어쓰지 않는다. git commit과 push는 하지 않는다.

### 8. 새 오류가 생기면

위 규칙으로 설명되지 않는 빌드·표시 문제가 생기면 CSS로 가리지 말고 원인을 고친다. `_err_log/_err_log.md`에는 기존 내용을 건드리지 않고 증상, 원인, 조치, 검증 여부를 덧붙인다.
