# Afterline — 노션 위젯 개발 전달 문서 (단일본)

> **이 문서 하나만 읽으면 작업이 끝나도록 만든 문서다.** 디자인 토큰, 책등 계산 규칙, 책장 레이아웃, 데이터 소스, 서버 엔드포인트 코드, 바로 돌아가는 위젯 HTML 전문, QA 체크리스트까지 전부 포함한다. 외부 참조 없이 이 문서만으로 구현 가능하다.
>
> 내용은 **Afterline 웹앱의 실제 구현 코드에서 추출한 사실**이다. 추측·권고는 `제안`으로 표시했고, 재영이 이미 내린 결정은 §1에 정리했다.
>
> 추출 기준: `allie1231/afterline` (2026-12) — `app/globals.css`, `app/layout.tsx`, `lib/data/spineColor.ts`, `lib/data/spineStyle.ts`, `lib/data/spine-colors.ts`, `lib/data/categories.ts`, `components/SourceSpine.tsx`, `components/RoomShelf.tsx`, `lib/notion.ts`, `lib/data/repository.ts`

---

## 목차

1. [확정 결정 사항](#1-확정-결정-사항)
2. [한 장 요약](#2-한-장-요약)
3. [무드 & 절대 원칙](#3-무드--절대-원칙)
4. [컬러 시스템](#4-컬러-시스템)
5. [타이포그래피](#5-타이포그래피)
6. [책등(Spine) 사양](#6-책등spine-사양)
7. [책장(Shelf) 레이아웃](#7-책장shelf-레이아웃)
8. [데이터: 서버 엔드포인트 `/api/widget/shelf`](#8-데이터-서버-엔드포인트-apiwidgetshelf)
9. [위젯 전체 코드 (복붙용 단일 HTML)](#9-위젯-전체-코드-복붙용-단일-html)
10. [노션에 붙이는 법](#10-노션에-붙이는-법)
11. [QA 체크리스트](#11-qa-체크리스트)
12. [불변 / 가변 구분](#12-불변--가변-구분)
13. [부록 A — 노션 DB를 직접 읽는 경로](#부록-a--노션-db를-직접-읽는-경로)
14. [부록 B — 이미 있는 "오늘의 문장" 위젯](#부록-b--이미-있는-오늘의-문장-위젯)
15. [부록 C — 원본 파일 위치](#부록-c--원본-파일-위치)

---

## 1. 확정 결정 사항

위젯 작업 전에 정해져야 했던 것들. **아래가 확정안이며, 이 문서의 모든 코드는 이 기준으로 작성되어 있다.** 각 항목의 대안도 적어두었으니 나중에 바꿀 때 참고.

| # | 항목 | **확정** | 대안 (바꿀 경우) |
|---|---|---|---|
| 1 | 책등 크기 | **원본 px 그대로** (너비 28–72, 높이 220–440). 위젯 높이 480px 고정, 가로 1줄 + 가로 스크롤 | 0.65배 축소 + 여러 줄 래핑. 단 폰트는 축소 제외(9px 하한) |
| 2 | 데이터 소스 | **Afterline 서버의 `/api/widget/shelf`** (§8에 코드 전문). 색·크기·폰트를 서버가 계산해 내려주므로 위젯은 그리기만 한다 | 노션 DB 직접 읽기 (§부록 A). 토큰 노출·CORS 문제로 비권장 |
| 3 | 책장 그룹핑 | **`?shelf=` 파라미터로 전환**. 기본 `books`. `reading`(지금 읽는 중) / `done`(완독) / `want-to`(읽고 싶은) / `articles` / `others` / `all` | 분야별 묶음(그룹)은 응답의 `genre` 필드로 위젯이 직접 그룹핑 |
| 4 | 배경 | **`#fcfbfa` 불투명 고정.** 노션 다크모드와 분리 | 없음 — 투명 배경은 금지 |
| 5 | 클릭 동작 | 책등 클릭 → 새 탭으로 Afterline 출처 페이지 (`/sources/[id]`) | `target` 제거하고 같은 탭. 노션 iframe 안에서는 비권장 |
| 6 | 갱신 주기 | 서버 `no-store` + 위젯 로드 시 1회 fetch. 수동 새로고침 버튼 제공 | 5분 폴링(`setInterval`) — 노션에서는 불필요 |

---

## 2. 한 장 요약

| 항목 | 값 |
|---|---|
| 프로덕트 성격 | 개인 에디토리얼 아카이브 (저장앱/다이어리앱 아님) |
| 핵심 은유 | 분류 → 문(Door) → 방(Room) → 책장(Shelf) → 책등(Spine) |
| 기본 배경 | `#fcfbfa` (종이) — **다크모드 없음. 항상 라이트 고정** |
| 기본 잉크 | `#111111` |
| 포인트 | 원색 6종 (blue / green / yellow / red / orange / cyan) |
| 책등 방향 | `writing-mode: vertical-rl` 세로쓰기 |
| 책등 크기 | 너비 28–72px, 높이 220–440px — **책의 실제 페이지수·판형에서 계산** |
| 라벨 규칙 | 영문 대문자 + 넓은 자간이 주(主), 한글이 보조 |
| 금지 | 둥근 모서리, 블러 그림자, 카툰풍, 이모지, 파스텔 그라데이션 |

---

## 3. 무드 & 절대 원칙

**지향**
- Editorial / Swiss typography / Archive / Poster layout / Fragment grid
- 흑백 기반 + 강한 원색 포인트
- 세로 타이포그래피, 책등처럼 긴 직사각형 패널
- "개인 에디토리얼 아카이브에 들어온 느낌"

**금지 (이게 깨지면 Afterline이 아님)**
- 귀여운 다이어리 톤, 일반 노트앱 톤
- 카툰풍 문/책 일러스트
- 둥근 모서리(`border-radius`)는 **0**이 기본. 어떤 요소도 라운드 처리하지 않는다
- 블러 그림자(`box-shadow: 0 4px 12px rgba(...)`) 금지 → 그림자는 **오프셋만 있고 블러 0**인 "인쇄물 겹침" 방식만 사용
- 이모지, 파스텔 그라데이션, 네온/글래스모피즘

---

## 4. 컬러 시스템

`app/globals.css` 의 `:root` — **이 값이 최종 진실**이다.

```css
:root {
  --bg:     #111111;  /* 어두운 면, 거의 안 씀 */
  --paper:  #fcfbfa;  /* 전체 배경 = 종이 */
  --ink:    #111111;  /* 본문/테두리 */
  --white:  #ffffff;  /* 어두운 책등 위 글자 */
  --muted:  #736e66;  /* 메타 텍스트 */
  --line:   #d8d1c5;  /* 얇은 구분선, 책장 선반면 */

  --blue:   #2f5fbb;
  --green:  #3f8f66;
  --yellow: #f2d23c;
  --red:    #e94b2e;
  --orange: #f26938;
  --cyan:   #7fc7c6;
}
```

> ⚠️ 기획 문서(PROJECT_BRIEF.md)에는 `--paper: #f5f1e8`, `--muted: #8c867d` 로 적혀 있지만 **구현은 `#fcfbfa` / `#736e66`** 으로 바뀌었다. 위젯은 **구현값**을 따른다.

### 4.1 투명도 파생값 (코드에 하드코딩된 실제 값)

| 용도 | 밝은 바탕 위 | 어두운 바탕 위 |
|---|---|---|
| 본문 전경색 | `#111111` | `#ffffff` |
| 메타(보조) 전경색 | `rgba(17,17,17,0.55)` | `rgba(255,255,255,0.7)` |
| 패널 내부 구분선 | `rgba(17,17,17,0.18)` | `rgba(255,255,255,0.25)` |
| 책등 좌/우 테두리 | `rgba(0,0,0,0.08)` | 동일 |
| 책등 상단 테두리 | `rgba(0,0,0,0.05)` | 동일 |

### 4.2 분류별 액센트 (방/카테고리 색)

| 구분 | EN | KO | accent | 글자 대비 |
|---|---|---|---|---|
| book | BOOKS | 책 | `--blue` | dark(흰 글자) |
| article | ARTICLES | 아티클 | `--orange` | dark |
| lyrics | LYRICS | 가사 | `--yellow` | light(검은 글자) |
| movie | MOVIES | 영화 | `--red` | dark |
| conversation | TALK | 대화 | `--green` | dark |
| other | OTHERS | 기타 | `--cyan` | light |
| — | WANT TO | 읽고 싶은 책 | `--yellow` | light |
| — | DONE | 완독 | `--green` | dark |
| — | YEAR | 연도별 | `--red` | dark |

---

## 5. 타이포그래피

### 5.1 폰트 5종 (전부 Google Fonts — 위젯에서도 동일 로드 가능)

| 역할 | CSS 변수 | 폰트 | 로드 weight |
|---|---|---|---|
| 영문 제목/로고 | `--font-serif` | **Cormorant Garamond** (fallback: Georgia, serif) | 400·500·600·700 |
| UI 본문 | `--font-sans` | **Inter** | variable |
| 메타/숫자/라벨 | `--font-mono` | **IBM Plex Mono** | 400·500 |
| 한글 세리프 | `--font-kr-serif` | **Gowun Batang** (fallback: Batang) | 400·700 |
| 한글 산세 | `--font-kr-sans` | **Noto Sans KR** (fallback: Apple SD Gothic Neo) | 400·500·700·900 |

```html
<!-- 위젯용 1줄 로드 -->
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;600;700&family=Inter:wght@400;500;700&family=IBM+Plex+Mono:wght@400;500&family=Gowun+Batang:wght@400;700&family=Noto+Sans+KR:wght@400;500;700;900&display=swap" rel="stylesheet">
```

### 5.2 고정 타이포 규칙 (앱 전체에서 반복되는 패턴)

| 패턴 | 스펙 | 예시 |
|---|---|---|
| 메타 라벨 (기본) | mono / `11px` / `letter-spacing: 0.3em` / `#736e66` / 영문 대문자 | `AFTERLINE / LIBRARY CARD` |
| 메타 라벨 (값) | mono / `11px` / `letter-spacing: 0.25em` | `SHELF · 12 ITEMS` |
| 책등 상·하단 미세 라벨 | mono / `9px` / `letter-spacing: 0.1em` | `BK`, `07` |
| 섹션 제목 | serif / `clamp(40px,5vw,64px)` / `letter-spacing: -0.02em` / `line-height: 0.95` | `BOOKS` |
| 한글 보조 라벨 | sans / `13px` / `#736e66` | `책` |
| 설명문 | serif / `14px` / `line-height: 1.6` / `max-width: 24ch` | `Collected lines from printed pages.` |
| 영/한 병기 | `ENGLISH / <span style="letter-spacing:0">한글</span>` — **한글에는 자간을 주지 않는다** | `REFRESH / 새로고침` |
| 숫자 | 항상 2자리 zero-pad, 카운트는 3자리 | `07`, `012 LINES` |

---

## 6. 책등(Spine) 사양

가장 중요한 파트. **책등은 장식이 아니라 계산 결과다.** 색·너비·높이·폰트가 전부 책의 실제 데이터에서 나온다.

### 6.1 책등 구조 (`components/SourceSpine.tsx`)

```
┌──────────┐  ← 상단 테두리 rgba(0,0,0,0.05)
│    BK    │  ← 타입 약어: mono 9px, letter-spacing .1em, top:8px, 가운데, fgMuted
│          │
│  세      │
│  로      │  ← 제목: writing-mode: vertical-rl, 상하좌우 정중앙,
│  쓰      │     line-height 1.25, text-align:center,
│  기      │     max-height = (책등 높이 − 32px), overflow:hidden
│  제      │
│  목      │
│          │
│    07    │  ← 수집 문장 수: mono 9px, letter-spacing .1em, bottom:8px, fgMuted
└──────────┘  ← 좌/우 테두리 rgba(0,0,0,0.08)
     ▔▔        ← 선반: box-shadow: 0 6px 0 #d8d1c5, 0 7px 0 rgba(0,0,0,0.12)
```

- 타입 약어: `book→BK`, `article→ART`, `lyrics→LYR`, `movie→MOV`, `conversation→CNV`, `other→OTH`
- 하단 숫자 = 그 출처에서 수집한 문장 개수, 2자리 zero-pad
- **그림자는 블러 0**: `--line` 6px + `rgba(0,0,0,0.12)` 1px → 선반 두께처럼 보이게 하는 장치. 절대 블러 넣지 말 것.

### 6.2 책등 색상 결정 — 3단계 파이프라인

색은 아래 순서로 결정된다. **이 순서를 지켜야 웹앱과 색이 일치한다.**

**① 수동 지정 (최우선)**
노션 `책장` DB의 `책등 색상`(rich text) 값. hex(`#1a2847`) 또는 CSS 변수 문자열(`var(--blue)`)이 그대로 들어온다.
단, 아래 값들은 "종이 위에서 안 보이는 색"으로 간주해 **무시**하고 ③으로 넘어간다(소문자 비교):

```
"", "auto", "transparent", "none",
"var(--paper)", "var(--white)", "var(--bg)",
"#f5f1e8", "#ffffff", "#fff"
```

**② 표지 이미지에서 추출 (자동 캐싱)**
`책등 색상`이 비어 있고 `책 표지` 이미지가 있으면, 서버가 표지를 64×64로 리사이즈해 **dominant color**를 뽑아 hex로 만들고 그 값을 다시 노션 `책등 색상` 칸에 저장한다 (`sharp(...).stats().dominant`).
→ 즉 **시간이 지나면 대부분의 책은 ①에 값이 채워져 있다.** 위젯은 추출 로직을 다시 구현할 필요가 없다.

**③ ID 해시 폴백 (결정론적)**
그래도 색이 없으면 출처 id 문자열 해시로 6색 팔레트에서 고른다. 같은 책은 언제나 같은 색.

```js
const SPINE_PALETTE = ["var(--blue)","var(--red)","var(--green)","var(--yellow)","var(--orange)","var(--cyan)"];

function paletteIndexFromId(id) {
  let h = 0;
  for (let i = 0; i < id.length; i++) h = (h * 31 + id.charCodeAt(i)) | 0;
  return Math.abs(h) % SPINE_PALETTE.length;
}
```

> ⚠️ 해시의 입력은 **노션 page id 원문**이다. id를 가공하면 웹앱과 색이 어긋난다.

### 6.3 수동 선택용 팔레트 15색

`lib/data/spine-colors.ts` 의 추천 팔레트. 현재 앱에는 색 선택 UI가 없어 **코드상 미사용**이지만, 재영이 노션에서 손으로 색을 고를 때 쓰는 기준값이다.

| label | hex |
|---|---|
| AUTO | (자동 — §6.2 ②③로 처리) |
| Blue | `#2f5fbb` |
| Navy | `#1a2847` |
| Lilac | `#9a8cc4` |
| Cyan | `#7fc7c6` |
| Green | `#3f8f66` |
| Forest | `#3a5a3a` |
| Yellow | `#f2d23c` |
| Mustard | `#c89a2e` |
| Orange | `#f26938` |
| Terracotta | `#b35c3e` |
| Red | `#e94b2e` |
| Burgundy | `#7a1f1f` |
| Salmon | `#e8a08e` |
| Ink | `#111111` |

### 6.4 책등 위 글자색 판정

```js
const LIGHT_BGS = new Set(["var(--yellow)","var(--cyan)","var(--paper)","var(--white)","#e8a08e"]);

function hexLuminance(hex) {                 // #rrggbb 만 인식
  const m = /^#([0-9a-f]{2})([0-9a-f]{2})([0-9a-f]{2})$/i.exec(hex);
  if (!m) return null;
  const [r,g,b] = [1,2,3].map(i => parseInt(m[i],16)/255);
  return 0.2126*r + 0.7152*g + 0.0722*b;     // 선형 변환 없는 단순 가중합
}

function isLightSpineColor(color) {
  if (LIGHT_BGS.has(color)) return true;
  const lum = hexLuminance(color);
  return lum !== null ? lum > 0.55 : false;  // 판정 불가 → 어두운 색 취급
}
```

- `isLight === true` → 글자 `#111111`, 보조 `rgba(17,17,17,0.55)`
- `isLight === false` → 글자 `#ffffff`, 보조 `rgba(255,255,255,0.7)`

### 6.5 책등 **너비** — 총 페이지수에서 계산

```js
function widthFromPageCount(pages) {       // 단위: px
  if (pages <= 100) return 28;
  if (pages <= 150) return 32;
  if (pages <= 200) return 36;
  if (pages <= 280) return 40;
  if (pages <= 350) return 44;
  if (pages <= 450) return 48;
  if (pages <= 550) return 56;
  if (pages <= 700) return 64;
  return 72;
}
```

페이지수가 없으면 해시로 아래 단계값 중 하나 (`shift = 4`):
`WIDTH_STEPS = [36, 40, 44, 48, 52, 56, 64, 72]`

### 6.6 책등 **높이** — 책 높이(mm)에서 계산

```js
function heightFromBookSize(heightMm) {
  const px = Math.round((heightMm / 225) * 340);   // 신국판 225mm = 340px 기준
  return Math.max(220, Math.min(440, px));         // clamp 220–440
}
```

| 판형 | 높이(mm) | 환산 px |
|---|---|---|
| 문고판 | ~150 | 227 |
| 46판 | 188 | 284 |
| A5 | 210 | 317 |
| 신국판 | 225 | **340 (기준점)** |
| 크라운판 | 257 | 388 |
| A4 | 297 | 440 (clamp 상한) |

책 높이가 없으면 해시로 아래 단계값 중 하나 (`shift = 8`):
`HEIGHT_STEPS = [280, 300, 320, 340, 360, 380, 400]`

### 6.7 제목 폰트 프리셋 (해시로 선택)

제목에 한글(`/[가-힯ㄱ-ㅣ]/`)이 포함되면 KR 프리셋, 아니면 EN 프리셋에서 **id 해시로 하나 선택**(`shift = 0`). 같은 책은 항상 같은 프리셋.

**KR 프리셋 (8종)**

| # | family | size | weight | letter-spacing | transform |
|---|---|---|---|---|---|
| 0 | kr-serif | 18 | 700 | 0.02em | none |
| 1 | kr-serif | 14 | 400 | 0.04em | none |
| 2 | kr-serif | 22 | 700 | -0.01em | none |
| 3 | kr-sans | 13 | 700 | 0.06em | none |
| 4 | kr-sans | 16 | 500 | 0.02em | none |
| 5 | kr-sans | 11 | 900 | 0.1em | none |
| 6 | kr-sans | 20 | 900 | -0.02em | none |
| 7 | kr-serif | 26 | 700 | -0.02em | none |

**EN 프리셋 (10종)**

| # | family | size | weight | letter-spacing | transform |
|---|---|---|---|---|---|
| 0 | serif | 18 | 600 | -0.02em | none |
| 1 | serif | 14 | 400 | 0.02em | none |
| 2 | serif | 22 | 700 | -0.03em | none |
| 3 | sans | 13 | 700 | 0.08em | **uppercase** |
| 4 | sans | 16 | 500 | 0.01em | none |
| 5 | sans | 11 | 600 | 0.15em | **uppercase** |
| 6 | mono | 11 | 500 | 0.06em | **uppercase** |
| 7 | mono | 14 | 400 | 0.02em | none |
| 8 | serif | 26 | 700 | -0.04em | none |
| 9 | sans | 20 | 800 | -0.02em | none |

**해시 + 선택 함수 (그대로 복사해 쓸 것)**

```js
function hashCode(s) {
  let h = 0;
  for (let i = 0; i < s.length; i++) h = (h * 31 + s.charCodeAt(i)) | 0;
  return Math.abs(h);
}

// shift: 프리셋=0, 너비=4, 높이=8  ← 같은 해시에서 서로 다른 비트를 쓴다
function pick(arr, hash, shift) {
  return arr[((hash >>> shift) ^ (hash >>> (shift + 8))) % arr.length];
}
```

### 6.8 제목 폰트 크기 최종 보정

프리셋 크기를 그대로 쓰지 않고, 책등 안에 글자가 들어가도록 깎는다.

```js
const verticalBudget = height - 32;                        // 위아래 라벨 자리 제외
const maxByHeight = Math.floor(verticalBudget / (titleLen * 1.3));
const maxByWidth  = width - 6;
fontSize = Math.max(9, Math.min(preset.fontSize, maxByHeight, maxByWidth));
```

- `titleLen` = 제목 글자수(공백 포함)
- 최소 9px 하한. **긴 제목 + 얇은 책등이면 글자가 아주 작아진다. 이건 의도된 결과다.**

### 6.9 책등 인터랙션

웹앱 기준:
```
transition: transform 300ms ease-out
hover: translateY(-16px) scale(1.04) rotate(-1.5deg) + z-index 10
```

**위젯 확정값**: iframe 밖으로 못 나가므로 `translateY(-8px) scale(1.04) rotate(-1.5deg)` + 책장 위쪽 16px 여백 확보. 회전은 유지한다 (Afterline의 "삐딱한 디테일"). 터치 기기에는 호버가 없으므로 탭 시 바로 이동.

---

## 7. 책장(Shelf) 레이아웃

`components/RoomShelf.tsx` 의 실제 구조:

```html
<div class="shelf">                      <!-- border-top:2px / border-bottom:2px solid #111 -->
  <div class="spines">                   <!-- display:flex; align-items:flex-end;
                                              row-gap:20px; column-gap:0;
                                              padding: 24px 0 8px; -->
    <!-- 책등 × N -->
  </div>
</div>
<div class="caption">SHELF · 12 ITEMS</div>
```

핵심 규칙:
- **가로 간격 0** — 책등끼리 딱 붙여 꽂는다. 좌우 1px 테두리가 경계를 만든다.
- **`align-items: flex-end`** — 높이가 제각각인 책등의 **바닥선**을 맞춘다. 윗선이 들쭉날쭉한 게 정상이고, 그게 책장처럼 보이는 이유다.
- 줄바꿈 간격(row-gap) 20px — 책등 아래 그림자 6px이 윗줄에 닿지 않게 하는 수치. (위젯 확정안은 1줄 스크롤이라 실제로는 거의 안 쓰임)
- 책장 위아래 선: `2px solid #111` (내부 구분선 1px `#d8d1c5`보다 굵다)
- 캡션: `SHELF · NN ITEMS` — mono 11px / `0.25em` / `#736e66` / 상단 12px 여백
- 섹션 헤더 카운트는 `NN BOOKS` 형식, mono 11px `0.25em`, 오른쪽 정렬

웹앱에서 책등이 나오는 화면들(모두 같은 패턴): `/` (NOW READING), `/rooms/[type]`, `/rooms/year`, `/genre`, `/people/[name]`, `/collections`

---

## 8. 데이터: 서버 엔드포인트 `/api/widget/shelf`

> 이 엔드포인트는 **아직 Afterline에 없다.** 아래 코드를 `app/api/widget/shelf/route.ts` 로 추가하면 된다. 기존 `/api/widget/today` 와 동일한 컨벤션(읽기 전용, CORS 전체 허용, 캐시 없음)을 따른다.
> 서버가 색·밝기·크기·폰트를 전부 계산해 내려주므로 **위젯은 해시 로직을 구현할 필요가 없다.** (§6의 계산식은 검증·디버깅용 참고자료)

### 8.1 요청

```
GET /api/widget/shelf?shelf=books&limit=0
```

| 파라미터 | 값 | 기본값 | 설명 |
|---|---|---|---|
| `shelf` | `books` / `articles` / `others` / `want-to` / `done` / `reading` / `all` | `books` | 어떤 책장을 내려줄지 |
| `limit` | 정수 (0 = 전체) | `0` | 최근 N권만 |

### 8.2 응답

```jsonc
{
  "shelf": "books",
  "label": { "en": "BOOKS", "ko": "책" },
  "count": 42,
  "items": [
    {
      "id": "1a2b3c4d-....",          // 노션 page id 원문
      "title": "구의 증명",
      "creator": "최진영",
      "type": "book",                  // BK / ART / LYR / MOV / CNV / OTH
      "genre": "소설",                 // 위젯에서 그룹핑하고 싶을 때
      "lines": 7,                      // 책등 하단 숫자
      "href": "https://<afterline>/sources/1a2b3c4d-....",
      "spine": {
        "color": "#1a2847",            // CSS 변수는 서버가 hex로 치환해 내려준다
        "isLight": false,
        "width": 36,
        "height": 284,
        "fontFamily": "kr-serif",      // serif | sans | mono | kr-serif | kr-sans
        "fontSize": 18,
        "fontWeight": 700,
        "letterSpacing": "0.02em",
        "textTransform": "none"
      }
    }
  ]
}
```

오류 시: `{ "error": "..." }` + HTTP 500. 빈 책장: `items: []`, `count: 0`.

### 8.3 라우트 코드 전문 (`app/api/widget/shelf/route.ts`)

```ts
import { NextResponse } from "next/server";
import {
  getAllQuotes,
  getAllSources,
  getReadingPulse,
  getSourcesByRoomSlug,
} from "@/lib/data/repository";
import { isLightSpineColor, resolveSpineColor } from "@/lib/data/spineColor";
import { resolveSpineStyle } from "@/lib/data/spineStyle";
import type { RoomSlug, Source } from "@/lib/data/types";

export const dynamic = "force-dynamic";

const HEADERS = {
  "Content-Type": "application/json; charset=utf-8",
  "Access-Control-Allow-Origin": "*",
  "Cache-Control": "no-store, max-age=0",
};

function json(body: unknown, status = 200) {
  return new NextResponse(JSON.stringify(body), { status, headers: HEADERS });
}

// 책등 색은 "var(--blue)" 같은 CSS 변수 문자열로 올 수 있다. 위젯은 토큰을
// 모르므로 서버에서 hex로 치환해 내려준다.
const TOKEN_HEX: Record<string, string> = {
  "var(--blue)": "#2f5fbb",
  "var(--green)": "#3f8f66",
  "var(--yellow)": "#f2d23c",
  "var(--red)": "#e94b2e",
  "var(--orange)": "#f26938",
  "var(--cyan)": "#7fc7c6",
  "var(--ink)": "#111111",
  "var(--white)": "#ffffff",
  "var(--paper)": "#fcfbfa",
};

const LABELS: Record<string, { en: string; ko: string }> = {
  books: { en: "BOOKS", ko: "책" },
  articles: { en: "ARTICLES", ko: "아티클" },
  others: { en: "OTHERS", ko: "기타" },
  "want-to": { en: "WANT TO", ko: "읽고 싶은 책" },
  done: { en: "DONE", ko: "완독" },
  reading: { en: "NOW READING", ko: "지금 읽는 중" },
  all: { en: "ALL", ko: "전체" },
};

export async function GET(request: Request) {
  try {
    const { searchParams } = new URL(request.url);
    const shelf = searchParams.get("shelf") ?? "books";
    const limit = Number(searchParams.get("limit") ?? 0) || 0;

    if (!LABELS[shelf]) {
      return json({ error: `unknown shelf: ${shelf}` }, 400);
    }

    // 1) 이 책장에 꽂힐 출처 목록
    let sources: Source[];
    if (shelf === "reading") {
      sources = (await getReadingPulse()).map((r) => r.source);
    } else if (shelf === "all") {
      sources = await getAllSources();
    } else {
      sources = await getSourcesByRoomSlug(shelf as RoomSlug);
    }

    // 2) 출처별 문장 수 (한 번만 읽고 집계)
    const quotes = await getAllQuotes();
    const lineCount = new Map<string, number>();
    for (const q of quotes) {
      if (!q.source_id) continue;
      lineCount.set(q.source_id, (lineCount.get(q.source_id) ?? 0) + 1);
    }

    const origin = new URL(request.url).origin;
    const picked = limit > 0 ? sources.slice(0, limit) : sources;

    const items = picked.map((s) => {
      const raw = resolveSpineColor(s);           // ① 노션 값 → ③ 해시 폴백
      const color = TOKEN_HEX[raw] ?? raw;
      const style = resolveSpineStyle(s);         // 너비·높이·폰트 프리셋
      return {
        id: s.id,
        title: s.title,
        creator: s.creator ?? null,
        type: s.type,
        genre: s.genre ?? null,
        lines: lineCount.get(s.id) ?? 0,
        href: `${origin}/sources/${s.id}`,
        spine: {
          color,
          isLight: isLightSpineColor(raw),        // 판정은 원본 문자열 기준
          width: style.width,
          height: style.height,
          fontFamily: style.fontFamily,
          fontSize: style.fontSize,
          fontWeight: style.fontWeight,
          letterSpacing: style.letterSpacing,
          textTransform: style.textTransform,
        },
      };
    });

    return json({
      shelf,
      label: LABELS[shelf],
      count: items.length,
      items,
    });
  } catch (e) {
    return json({ error: e instanceof Error ? e.message : "unknown" }, 500);
  }
}
```

> 주의 2가지
> 1. `isLightSpineColor` 에는 **치환 전 원본 문자열**(`raw`)을 넘긴다. `LIGHT_BGS` 가 `var(--yellow)` 같은 토큰 문자열을 그대로 비교하기 때문이다.
> 2. 이 라우트는 **읽기 전용**이다. Afterline 규칙상 웹앱에서 데이터를 쓰거나 고치지 않는다 (쓰기는 노션에서만).

---

## 9. 위젯 전체 코드 (복붙용 단일 HTML)

`index.html` 하나로 끝난다. `API_BASE` 한 줄만 바꾸면 동작한다. 의존성 없음, 빌드 없음.

```html
<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Afterline — Shelf</title>
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;600;700&family=Inter:wght@400;500;700&family=IBM+Plex+Mono:wght@400;500&family=Gowun+Batang:wght@400;700&family=Noto+Sans+KR:wght@400;500;700;900&display=swap" rel="stylesheet">
<style>
  :root {
    --paper:#fcfbfa; --ink:#111111; --white:#ffffff;
    --muted:#736e66; --line:#d8d1c5;
  }
  * { box-sizing:border-box; border-radius:0; margin:0; padding:0; }
  html, body {
    background:var(--paper); color:var(--ink);
    font-family:Inter, ui-sans-serif, system-ui, sans-serif;
    -webkit-font-smoothing:antialiased;
  }
  body { padding:16px 16px 20px; }

  /* ── 헤더 ───────────────────────────────── */
  .head {
    display:flex; align-items:baseline; justify-content:space-between;
    gap:12px; margin-bottom:14px;
  }
  .head-left { display:flex; align-items:baseline; gap:10px; min-width:0; }
  .title {
    font-family:'Cormorant Garamond', Georgia, serif;
    font-size:28px; line-height:.95; letter-spacing:-.02em;
  }
  .title-ko { font-size:13px; color:var(--muted); }
  .meta {
    font-family:'IBM Plex Mono', ui-monospace, monospace;
    font-size:11px; letter-spacing:.25em; color:var(--muted);
    white-space:nowrap;
  }
  .meta button {
    font:inherit; letter-spacing:inherit; color:inherit;
    background:none; border:0; cursor:pointer; padding:4px 0;
  }
  .meta button:hover { color:var(--ink); }

  /* ── 책장 ───────────────────────────────── */
  .shelf { border-top:2px solid var(--ink); border-bottom:2px solid var(--ink); }
  .spines {
    display:flex; align-items:flex-end;      /* 바닥선 정렬 — 절대 바꾸지 말 것 */
    column-gap:0; row-gap:20px;              /* 가로 간격 0 — 딱 붙여 꽂는다 */
    padding:24px 0 8px;
    flex-wrap:nowrap; overflow-x:auto; overflow-y:hidden;
    scrollbar-width:thin;
  }
  .spines::-webkit-scrollbar { height:6px; }
  .spines::-webkit-scrollbar-thumb { background:var(--line); }
  .spines::-webkit-scrollbar-track { background:transparent; }

  .spine {
    position:relative; flex:0 0 auto; display:block;
    text-decoration:none;
    border-left:1px solid rgba(0,0,0,.08);
    border-right:1px solid rgba(0,0,0,.08);
    border-top:1px solid rgba(0,0,0,.05);
    box-shadow:0 6px 0 var(--line), 0 7px 0 rgba(0,0,0,.12); /* 블러 0 — 선반 */
    transition:transform .3s ease-out;
    will-change:transform;
  }
  @media (hover:hover) {
    .spine:hover { transform:translateY(-8px) scale(1.04) rotate(-1.5deg); z-index:10; }
  }
  .spine-tag, .spine-num {
    position:absolute; left:0; right:0; text-align:center;
    font-family:'IBM Plex Mono', ui-monospace, monospace;
    font-size:9px; letter-spacing:.1em;
  }
  .spine-tag { top:8px; }
  .spine-num { bottom:8px; }
  .spine-title {
    position:absolute; inset:0;
    display:flex; align-items:center; justify-content:center;
    writing-mode:vertical-rl;                /* 세로쓰기 */
  }
  .spine-title > span {
    line-height:1.25; text-align:center; overflow:hidden;
  }

  .caption {
    margin-top:12px;
    font-family:'IBM Plex Mono', ui-monospace, monospace;
    font-size:11px; letter-spacing:.25em; color:var(--muted);
  }
  .state {
    padding:48px 0; text-align:center;
    font-family:'IBM Plex Mono', ui-monospace, monospace;
    font-size:11px; letter-spacing:.3em; color:var(--muted);
  }
</style>
</head>
<body>
  <header class="head">
    <div class="head-left">
      <span class="title" id="title">SHELF</span>
      <span class="title-ko" id="title-ko"></span>
    </div>
    <div class="meta">
      <button type="button" id="refresh">REFRESH / <span style="letter-spacing:0">새로고침</span></button>
    </div>
  </header>

  <div class="shelf"><div class="spines" id="spines"></div></div>
  <div class="caption" id="caption"></div>

<script>
/* ── 설정: 여기 2줄만 수정 ───────────────────────────── */
const API_BASE = "https://afterline.example.com";   // ← Afterline 배포 주소
const SHELF    = new URLSearchParams(location.search).get("shelf") || "books";
/* ──────────────────────────────────────────────────── */

const FONTS = {
  serif:     "'Cormorant Garamond', Georgia, serif",
  sans:      "Inter, ui-sans-serif, system-ui, sans-serif",
  mono:      "'IBM Plex Mono', ui-monospace, monospace",
  "kr-serif":"'Gowun Batang', Batang, serif",
  "kr-sans": "'Noto Sans KR', 'Apple SD Gothic Neo', sans-serif",
};
const TYPE_LABEL = {
  book:"BK", article:"ART", lyrics:"LYR",
  movie:"MOV", conversation:"CNV", other:"OTH",
};

const $spines  = document.getElementById("spines");
const $caption = document.getElementById("caption");
const $title   = document.getElementById("title");
const $titleKo = document.getElementById("title-ko");

function pad2(n) { return String(n).padStart(2, "0"); }

function renderSpine(item) {
  const s   = item.spine;
  const fg  = s.isLight ? "#111111" : "#ffffff";
  const dim = s.isLight ? "rgba(17,17,17,0.55)" : "rgba(255,255,255,0.7)";

  const a = document.createElement("a");
  a.className = "spine";
  a.href = item.href;
  a.target = "_blank";
  a.rel = "noopener";
  a.setAttribute("aria-label", item.title + " — " + item.lines + " lines");
  a.style.width      = s.width + "px";
  a.style.height     = s.height + "px";
  a.style.background = s.color;
  a.style.color      = fg;

  const tag = document.createElement("span");
  tag.className = "spine-tag";
  tag.style.color = dim;
  tag.textContent = TYPE_LABEL[item.type] || "OTH";

  const wrap = document.createElement("span");
  wrap.className = "spine-title";
  const t = document.createElement("span");
  t.style.fontFamily    = FONTS[s.fontFamily] || FONTS.sans;
  t.style.fontSize      = s.fontSize + "px";
  t.style.fontWeight    = s.fontWeight;
  t.style.letterSpacing = s.letterSpacing;
  t.style.textTransform = s.textTransform;
  t.style.maxHeight     = (s.height - 32) + "px";
  t.textContent = item.title;                    // textContent — HTML 주입 방지
  wrap.appendChild(t);

  const num = document.createElement("span");
  num.className = "spine-num";
  num.style.color = dim;
  num.textContent = pad2(item.lines);

  a.append(tag, wrap, num);
  return a;
}

function showState(text) {
  $spines.replaceChildren();
  const d = document.createElement("div");
  d.className = "state";
  d.textContent = text;
  $spines.appendChild(d);
}

async function load() {
  showState("LOADING");
  $caption.textContent = "";
  try {
    const res = await fetch(
      API_BASE + "/api/widget/shelf?shelf=" + encodeURIComponent(SHELF),
      { cache: "no-store" }
    );
    if (!res.ok) throw new Error("HTTP " + res.status);
    const data = await res.json();
    if (data.error) throw new Error(data.error);

    $title.textContent   = (data.label && data.label.en) || "SHELF";
    $titleKo.textContent = (data.label && data.label.ko) || "";

    if (!data.items || data.items.length === 0) {
      showState("NO SOURCES YET");
      $caption.textContent = "SHELF · 00 ITEMS";
      return;
    }

    $spines.replaceChildren(...data.items.map(renderSpine));
    $caption.textContent = "SHELF · " + pad2(data.count) + " ITEMS";
  } catch (e) {
    showState("CONNECTION FAILED");
    $caption.textContent = "SHELF · —";
    console.error(e);
  }
}

document.getElementById("refresh").addEventListener("click", load);
load();
</script>
</body>
</html>
```

### 9.1 이 코드가 지키고 있는 것 (수정 시 깨지기 쉬운 지점)

| 지점 | 왜 그렇게 했나 |
|---|---|
| `align-items:flex-end` | 책등 **바닥선** 정렬. `center`/`stretch`로 바꾸면 책장이 아니라 막대그래프가 된다 |
| `column-gap:0` | 책등은 붙여 꽂는다. 간격을 주면 즉시 "태그 칩" 느낌이 난다 |
| `box-shadow` 블러 0 | 선반 두께 표현. 블러를 넣는 순간 머티리얼 카드가 된다 |
| `border-radius:0` 전역 | Afterline에 라운드는 없다 |
| `flex-wrap:nowrap + overflow-x` | 확정 결정 #1 (원본 px 유지 + 가로 스크롤) |
| `textContent` 사용 | 책 제목에 특수문자가 있어도 안전. `innerHTML` 금지 |
| 상태 문구 `LOADING` / `NO SOURCES YET` / `CONNECTION FAILED` | 스피너·일러스트 대신 mono 라벨. 앱 톤 유지 |

### 9.2 여러 줄 래핑으로 바꾸고 싶다면

```css
.spines { flex-wrap:wrap; overflow-x:visible; }
```
한 줄이면 된다. 이 경우 노션 임베드 높이를 책 권수에 맞춰 늘려야 한다.

### 9.3 0.65배 축소안(대안 B)으로 바꾸고 싶다면

`renderSpine` 안에서 **크기만** 곱한다. 폰트는 그대로 둔다(9px 하한 때문).

```js
const K = 0.65;
a.style.width  = Math.round(s.width  * K) + "px";
a.style.height = Math.round(s.height * K) + "px";
t.style.maxHeight = Math.round(s.height * K - 32) + "px";
```

> CSS `transform: scale()` 로 통째 축소하지 말 것 — 1px 테두리가 흐려져서 인쇄물 느낌이 깨진다. **값으로 축소**해야 한다.

---

## 10. 노션에 붙이는 법

1. 위 `index.html` 을 정적 호스팅에 올린다 (Vercel / Netlify / GitHub Pages 아무거나). Afterline과 같은 Vercel 프로젝트의 `public/widget/shelf.html` 에 두는 것도 가능 — 그러면 `API_BASE` 를 빈 문자열 `""` 로 두고 같은 도메인에서 호출하면 CORS도 신경 쓸 필요 없다.
2. 노션 페이지에서 `/embed` → URL 붙여넣기.
3. 임베드 블록 높이를 **480px** 근처로 조절한다 (확정 #1 기준: 책등 최대 440 + 여백).
4. 책장을 바꾸고 싶으면 URL 뒤에 파라미터를 붙인다.
   - `.../shelf.html?shelf=reading` → 지금 읽는 중
   - `.../shelf.html?shelf=done` → 완독
   - `.../shelf.html?shelf=want-to` → 읽고 싶은 책
5. 같은 페이지에 책장 여러 개를 쓰고 싶으면 임베드 블록을 여러 개 넣고 파라미터만 다르게 준다.

### 10.1 환경 제약과 대응

| 제약 | 대응 |
|---|---|
| 노션 다크모드 | `body` 에 `--paper` 배경을 깔아 분리. **투명 배경 금지** |
| iframe 고정 높이 | 480px 고정 + 가로 스크롤 (확정 #1) |
| 폰트 로딩 지연 | `display=swap` + fallback 체인 유지 |
| 호버 영역 잘림 | `translateY(-8px)` 로 축소 + 상단 여백 16px |
| 모바일 노션 앱 | 호버 없음 → 탭 시 바로 링크 이동. `@media (hover:hover)` 로 호버 규칙 격리됨 |
| 다른 도메인 호출 | 서버가 `Access-Control-Allow-Origin: *` 를 이미 보냄 |

---

## 11. QA 체크리스트

- [ ] 배경이 `#fcfbfa` 로 깔려 있고, 노션을 다크모드로 바꿔도 위젯은 그대로인가
- [ ] 책등이 **가로 간격 없이 딱 붙어** 있는가
- [ ] 책등 **바닥선이 한 줄로 맞고**, 윗선은 들쭉날쭉한가
- [ ] 책등 아래 `#d8d1c5` 6px 선반이 보이고, **블러 그림자가 없는가**
- [ ] 모든 모서리가 각져 있는가 (`border-radius: 0`)
- [ ] 제목이 세로쓰기(`vertical-rl`)이고, 위아래 라벨과 겹치지 않는가
- [ ] 노란색·민트색 책등 위 글자가 **검정**, 남색·빨강 위 글자가 **흰색**인가
- [ ] 같은 책을 새로고침해도 **색·너비·높이·폰트가 동일**한가 (해시 결정론)
- [ ] 두꺼운 책(600p)이 얇은 책(120p)보다 눈에 띄게 넓은가
- [ ] 문고판 책이 A4 책보다 확연히 낮은가
- [ ] 웹앱 `/rooms/books` 화면과 **같은 책이 같은 색·같은 크기**로 보이는가 (가장 중요한 검증)
- [ ] 모든 라벨이 영문 대문자 + 넓은 자간이고, 한글 보조 라벨에는 자간이 없는가
- [ ] 로딩·빈 책장·실패 상태가 mono 라벨로 나오는가 (스피너·일러스트 없이)
- [ ] 이모지·둥근 모서리·그라데이션이 하나도 없는가

---

## 12. 불변 / 가변 구분

**절대 바꾸지 말 것**
1. 컬러 토큰 값 12개 (§4)
2. 책등 색 결정 3단계 순서 (§6.2) — 노션 `책등 색상` 값이 최우선
3. 밝기 판정 기준 `luminance > 0.55` + `LIGHT_BGS` 5개 (§6.4)
4. `align-items: flex-end` + 가로 간격 0 (§7)
5. 블러 없는 오프셋 그림자 (§6.1)
6. 영문 주(主) / 한글 보조(補) 라벨 위계 (§5.2)
7. 해시 입력은 **노션 page id 원문** (§6.2 ③)

**조정 가능**
- 전체 스케일 배수 (§9.3) — 단 폰트 9px 하한 유지
- 호버 이동량 / 회전각 (§6.9)
- 책장 그룹핑 기준 (`?shelf=` 파라미터, §8.1)
- 한 줄 가로 스크롤 ↔ 여러 줄 래핑 (§9.2)
- 위젯 헤더에 넣을 정보 (제목/카운트/새로고침 버튼 구성)

---

## 부록 A — 노션 DB를 직접 읽는 경로

서버 엔드포인트를 안 쓰고 위젯이 노션 API를 직접 호출하는 경우. **비권장**(통합 토큰이 프론트에 노출되고, 노션 API는 브라우저 CORS를 허용하지 않아 프록시가 또 필요하다). 참고용으로만.

`책장` DB 속성 매핑:

| 노션 속성명 | 타입 | → 필드 | 쓰임 |
|---|---|---|---|
| `책 제목` | title | `title` | 책등 세로 제목 |
| `저자` | rich text | `creator` | 툴팁/보조 |
| `출판사` | rich text | `publisher` | — |
| `책 표지` | files | `cover_url` | 색 추출 폴백 |
| `분야` | select | `genre` | 책장 그룹핑 |
| **`책등 색상`** | **rich text** | **`spine_color`** | **책등 배경색** |
| `ISBN` | rich text | `isbn` | — |
| **`총 페이지수`** | **number** | **`page_count`** | **책등 너비** |
| **`책 높이`** | **number(mm)** | **`book_height_mm`** | **책등 높이** |
| `책 너비` | number(mm) | `book_width_mm` | (현재 미사용) |
| `다 읽은 책` | checkbox | `status: finished` | 책장 필터 |
| `읽고 있는 책` | checkbox | `status: reading` | 책장 필터 |
| `읽고 싶은 책` | checkbox | `status: to_read` | 책장 필터 |
| `보류중인 책` | checkbox | `status: archived` | 책장 필터 |
| `한줄요약` | rich text | `summary` | 수집노트 |
| `메모` | rich text | `personal_note` | 수집노트 |
| `평점` | select | `rating` (1–5) | 수집노트 |
| `읽기 시작한 날` | date | `started_at` | 수집노트 |
| `완독한 날` | date | `finished_at` | 수집노트 |

`수집한 문장` DB 속성:

| 노션 속성명 | 타입 | 쓰임 |
|---|---|---|
| `수집한 문장` | title | 문장 본문 |
| `책장` | relation | 출처 연결 → **책등 하단 숫자는 이 relation으로 센다** |
| `구분` | select | 책이 아닌 출처의 타입 |
| `출처` | rich text | 연결 없는 출처의 이름 (가상 출처가 됨) |
| `태그` | multi-select | 무드 태그 |
| `새김` | checkbox | 즐겨찾기 |
| `왜 수집했나요?` / `추가할 메모가 있나요?` | rich text | 메모 |

이 경로를 택하면 §6.2·6.5·6.6·6.7·6.8의 계산을 **위젯에서 직접** 구현해야 한다. 함수는 모두 위 문서에 그대로 붙여넣을 수 있는 형태로 적혀 있다.

---

## 부록 B — 이미 있는 "오늘의 문장" 위젯

책장 말고 문장 위젯은 **이미 구현되어 있다.** 책장 위젯과 톤을 맞출 때 참고하거나, 노션에 바로 붙여도 된다.

| 경로 | 내용 |
|---|---|
| `GET /api/widget/today` | 오늘의 문장 1개 JSON. `?random=1`(무작위), `?period=hour`(시간마다 교체) |
| `GET /api/today` | 위와 동일 스펙 |
| `/embed/today` | 문장 1개짜리 임베드 **페이지**. 노션 `/embed` 에 URL만 넣으면 끝 |

`/embed/today` 레이아웃(참고용):
- 상단: mono 11px `0.3em` `#736e66` — `AFTERLINE / BOOK`
- 중앙: sans `clamp(14px,2.4vw,20px)`, `line-height: 1.625`, `white-space: pre-line`
- 하단: `border-top:1px solid #d8d1c5` + mono 11px `0.25em` — `책 제목 — 저자`
- 문장이 없을 때: `AFTERLINE / NO LINE`
- 오늘의 문장 선택 규칙: `dayOfYear % quotes.length` (하루 동안 고정)

---

## 부록 C — 원본 파일 위치

| 내용 | 파일 |
|---|---|
| 컬러 토큰 · 폰트 변수 | `app/globals.css` |
| 폰트 로딩 | `app/layout.tsx` |
| 책등 색 결정 + 밝기 판정 | `lib/data/spineColor.ts` |
| 책등 크기 · 폰트 프리셋 | `lib/data/spineStyle.ts` |
| 수동 팔레트 15색 | `lib/data/spine-colors.ts` |
| 책등 마크업 | `components/SourceSpine.tsx` |
| 책장 마크업 | `components/RoomShelf.tsx` |
| 분류 액센트 | `lib/data/categories.ts` |
| 노션 속성 매핑 · 표지 색 추출 | `lib/notion.ts` |
| 데이터 조회 함수 | `lib/data/repository.ts` |
| 기존 임베드 위젯 선례 | `app/embed/today/page.tsx`, `app/api/widget/today/route.ts` |
| 프로젝트 규칙 / 기획 | `CLAUDE.md`, `PROJECT_BRIEF.md` |
