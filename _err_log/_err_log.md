# 에러 로그: Daily Engineering Tech Brief 중복/글씨 크기 문제

_Jekyll 빌드는 파일명이 `_`로 시작하므로 이 파일은 사이트에 공개되지 않습니다._

## 증상

1. 우측 "Daily Engineering Tech Brief" 4개 글 중 어느 것을 눌러도 Nov 30 글이 열림.
2. All Posts 목록의 날짜가 `30, 30, 28, 29, 30`처럼 섞여 보임.
3. All Posts 목록에서 28·29 글의 excerpt 글씨가 작게 보임.
4. All Posts 목록에 28일 글이 두 번 나옴 (무한 스크롤 중).
5. 글 페이지 안에서 28일(그리고 30일) 글의 우측 목차 글씨가 작게 보임 (8.8px, 다른 글은 11px).

## 원인 1: 같은 출력 파일명 (permalink 충돌)

- 네 글의 파일명 slug가 모두 `daily-engineering-tech-brief`로 같았습니다.
- `_config.yml`의 `permalink: ':title:output_ext'` 규칙은 파일명의 날짜를 뺀 slug를 씁니다.
- 그 결과 네 글 모두 `daily-engineering-tech-brief.html` 하나로 출력되었고, 마지막에 빌드된 11/30 글만 남았습니다.
- `all-posts.json`도 네 항목이 모두 같은 URL을 가리켰습니다.

**조치**: 각 글의 front matter에 고유한 `permalink`를 추가했습니다.
(`_posts/2026-11-27-…`, `11-28`, `11-29`, `11-30`의 `daily-engineering-tech-brief.md`)
예) `permalink: /daily-engineering-tech-brief-2026-11-27.html`

## 원인 2: excerpt를 HTML 중간에서 잘라 DOM이 깨짐

- 목록과 숨겨진 excerpt는 `post.content | markdownify | truncatewords: 100`으로 만들었습니다.
- `truncatewords`는 HTML 태그를 고려하지 않고 단어 수로 자르므로, 28일 글에서는 `<a href=…>` 태그 중간(`<a...`)에서 잘렸습니다.
- 브라우저는 깨진 태그를 해석하면서 `<small>` 같은 서식 요소를 열린 채로 두고, 요소 구조도 잘못 중첩했습니다.
  - 목록 DOM의 `.post-list` 자식 수가 3이 아니라 2가 되었습니다.
  - 무한 스크롤은 이 개수를 기준으로 다음 URL(index 2 = 28일 글)을 다시 가져와서 28이 중복되었습니다.
  - 열린 `<small>`이 뒤쪽 내용으로 번져서, 목록의 28·29 글씨가 작아졌고 28·30 글의 우측 목차도 8.8px이 되었습니다.
- 숨겨진 excerpt 블록(`_layouts/post.html`)은 페이지마다 하나씩 들어 있어서, 무한 스크롤이 가져오는 `.post`도 바로 이 블록입니다.

**조치**: excerpt를 `<style>` 블록을 제외하고 태그를 제거한 텍스트로 만든 뒤 자르도록 바꿨습니다.

```liquid
{{ post.content | markdownify | strip_newlines | split: '</style>' | last | strip_html | truncatewords: 100 }}
```

적용 파일: `_layouts/post.html`, `_pages/archive.html`, `_pages/tag.html`

## 잘못된 접근 (되돌림)

- 처음에는 28·29 글씨가 작은 이유를 excerpt의 `<small>` 크기 문제로 보고 `.post-excerpt small { font-size: inherit; }` CSS를 추가했습니다.
- 증상만 가리는 방법이었고 중복 항목과 목차 문제는 해결하지 못했습니다. 원인 2를 확인한 뒤 CSS 규칙은 제거했습니다 (`assets/css/main.css`는 원래 상태와 같음).

## 검증

- `jekyll build` 후 `_site`를 확인했습니다. `all-posts.json`은 `30, 29, 28, 27` 네 개의 고유 URL을 가리킵니다.
- 로컬 `_site`를 띄우고 Edge headless로 확인했습니다.
  - 목록: `Nov 30, 29, 28, 27`, 이어서 QT 글. 중복 없음.
  - 네 글의 우측 목차: 모두 11px.
- 실제 배포 사이트(GitHub Pages)에서는 아직 확인하지 않았습니다.

## 남은 사항

- 이전 URL `daily-engineering-tech-brief.html`은 더 이상 생성되지 않습니다. 이 주소로 연결된 곳이 있다면 404가 됩니다.
- excerpt가 이제 일반 텍스트이므로 목록에서 소제목이 평문으로 이어질 수 있습니다.
- 변경 사항은 커밋하지 않은 상태입니다.

## 2026-12-10 — 수식 안의 백슬래시 이스케이프가 제어문자로 바뀜

- 증상: `_posts/2026-12-09-daily-engineering-tech-brief.md` 61행 수식에서 `\tilde`, `\big`, `\rho`가 각각 탭(0x09), 백스페이스(0x08), 캐리지 리턴(0x0D)과 나머지 글자로 저장되어 MathJax가 `ilde`, `ig(`, `ho_k`처럼 깨진 수식을 보여 줌. `file` 명령이 "with CR, LF line terminators, with overstriking"으로 표시.
- 원인: 파일을 쓸 때 `\t`, `\b`, `\r`이 이스케이프 시퀀스로 해석되는 경로(따옴표 없는 heredoc이 아니라 이스케이프를 해석하는 문자열/도구)를 거침. 기존 규칙의 수식 문법 점검으로는 잡히지 않음.
- 조치: 해당 줄을 `\tilde{E}=\sum_{k}\mathrm{Tr}\big(\rho_k\hat{H}_k\big)`로 바이트 단위 치환(파이썬 `newline=''`로 열어 CR이 줄바꿈으로 바뀌지 않게 함). 글을 쓸 때는 `<<'EOF'`처럼 따옴표 친 heredoc을 쓰고, 저장 후 `grep -cP "[\x00-\x08\x0b-\x1f]" 파일`이 0인지 확인한다.
- 검증: 수정 후 제어문자 0개, `file` 출력에서 CR/overstriking 표시 사라짐. Jekyll 빌드는 실행하지 않음.
