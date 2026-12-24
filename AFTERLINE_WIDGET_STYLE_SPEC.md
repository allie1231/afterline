# Afterline — 노션 위젯용 디자인/책장 스펙 시트

> 이 문서는 **Afterline 웹앱의 실제 구현 코드에서 추출한 사실**이다. 추측·제안은 `가정` 또는 `제안`으로 따로 표시했다.
> 목적: 노션 임베드 위젯(iframe)에서 Afterline의 **책장(Shelf) + 책등(Spine)** 화면을 동일한 규칙으로 재현하는 것.
> 추출 기준 커밋: `allie1231/afterline` / 2026-12 기준 `app/globals.css`, `lib/data/spineColor.ts`, `lib/data/spineStyle.ts`, `components/SourceSpine.tsx`, `components/RoomShelf.tsx`, `lib/data/categories.ts`, `lib/notion.ts`

---

## 0. 한 장 요약

| 항목 | 값 |
|---|---|
| 프로덕트 성격 | 개인 에디토리얼 아카이브 (저장앱/다이어리앱 아님) |
| 핵심 은유 | 분류 → 문(Door) → 방(Room) → 책장(Shelf) → 책등(Spine) |
| 기본 배경 | `#fcfbfa` (종이) — **다크모드 없음. 항상 라이트 고정** |
| 기본 잉크 | `#111111` |
| 포인트 | 원색 6종 (blue / green / yellow / red / orange / cyan) |
| 책등 방향 | `writing-mode: vertical-rl` 세로쓰기 |
| 책등 크기 | 너비 28–72px, 높이 220–440px (책의 실제 페이지수·판형에서 계산) |
| 라벨 규칙 | 영문 대문자 + 넓은 자간이 주(主), 한글이 보조 |
| 금지 | 둥근 모서리, 그림자 블러, 카툰풍, 이모지, 파스텔 그라데이션 |

---

## 1. 무드 & 절대 원칙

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

## 2. 컬러 시스템 (실제 구현값)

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

> ⚠️ **주의**: 기획 문서(PROJECT_BRIEF.md)에는 `--paper: #f5f1e8`, `--muted: #8c867d` 로 적혀 있지만, **구현은 `#fcfbfa` / `#736e66`** 으로 바뀌었다. 위젯은 **구현값**을 따른다.

### 2.1 투명도 파생값 (하드코딩되어 있는 실제 값)

| 용도 | 밝은 바탕 위 | 어두운 바탕 위 |
|---|---|---|
| 본문 전경색 | `var(--ink)` | `var(--white)` |
| 메타(보조) 전경색 | `rgba(17,17,17,0.55)` | `rgba(255,255,255,0.7)` |
| 패널 내부 구분선 | `rgba(17,17,17,0.18)` | `rgba(255,255,255,0.25)` |
| 책등 좌/우 테두리 | `rgba(0,0,0,0.08)` | 동일 |
| 책등 상단 테두리 | `rgba(0,0,0,0.05)` | 동일 |

### 2.2 분류별 액센트 (방/카테고리 색)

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

## 3. 타이포그래피

### 3.1 폰트 5종 (전부 Google Fonts — 위젯에서도 동일하게 로드 가능)

| 역할 | CSS 변수 | 폰트 | 로드 weight |
|---|---|---|---|
| 영문 제목/로고 | `--font-serif` | **Cormorant Garamond** (fallback: Georgia, serif) | 400·500·600·700 |
| UI 본문 | `--font-sans` | **Inter** | variable |
| 메타/숫자/라벨 | `--font-mono` | **IBM Plex Mono** | 400·500 |
| 한글 세리프 | `--font-kr-serif` | **Gowun Batang** (fallback: Batang) | 400·700 |
| 한글 산세 | `--font-kr-sans` | **Noto Sans KR** (fallback: Apple SD Gothic Neo) | 400·500·700·900 |

```html
<!-- 위젯용 1줄 로드 (제안) -->
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;600;700&family=Inter:wght@400;500;700&family=IBM+Plex+Mono:wght@400;500&family=Gowun+Batang:wght@400;700&family=Noto+Sans+KR:wght@400;500;700;900&display=swap" rel="stylesheet">
```

### 3.2 고정 타이포 규칙 (앱 전체에서 반복되는 패턴)

| 패턴 | 스펙 | 예시 |
|---|---|---|
| 메타 라벨 (기본) | mono / `11px` / `letter-spacing: 0.3em` / `--muted` / 영문 대문자 | `AFTERLINE / LIBRARY CARD` |
| 메타 라벨 (값) | mono / `11px` / `letter-spacing: 0.25em` | `SHELF · 12 ITEMS` |
| 책등 상·하단 미세 라벨 | mono / `9px` / `tracking-widest` | `BK`, `07` |
| 섹션 제목 | serif / `clamp(40px,5vw,64px)` / `tracking-tight` / `line-height: 0.95` | `BOOKS` |
| 한글 보조 라벨 | sans / `13px` / `--muted` | `책` |
| 설명문 | serif / `14px` / `leading-relaxed` / `max-width: 24ch` | `Collected lines from printed pages.` |
| 영/한 병기 | `ENGLISH / <span tracking-normal>한글</span>` — **한글에는 자간을 주지 않는다** | `REFRESH / 새로고침` |
| 숫자 | 항상 2자리 zero-pad (`String(n).padStart(2,"0")`), 카운트는 3자리 | `07`, `012 LINES` |

---

## 4. 책등(Spine) — 가장 중요한 파트

### 4.1 책등의 구조 (`components/SourceSpine.tsx`)

```
┌──────────┐  ← 상단 테두리 rgba(0,0,0,0.05)
│    BK    │  ← 타입 약어: mono 9px, tracking-widest, top:8px, 가운데 정렬, fgMuted
│          │
│  세      │
│  로      │  ← 제목: writing-mode: vertical-rl, 상하좌우 정중앙,
│  쓰      │     leading-tight, text-align:center,
│  기      │     max-height = (책등 높이 − 32px), overflow:hidden
│  제      │
│  목      │
│          │
│    07    │  ← 수집 문장 수: mono 9px, tracking-widest, bottom:8px, fgMuted
└──────────┘  ← 좌/우 테두리 rgba(0,0,0,0.08)
     ▔▔        ← 선반: box-shadow: 0 6px 0 var(--line), 0 7px 0 rgba(0,0,0,0.12)
```

- 타입 약어: `book→BK`, `article→ART`, `lyrics→LYR`, `movie→MOV`, `conversation→CNV`, `other→OTH`
- 하단 숫자 = 그 출처에서 수집한 문장 개수, 2자리 zero-pad
- **그림자는 블러 0**: 책등 아래에 `--line` 6px, 그 아래 `rgba(0,0,0,0.12)` 1px → 선반 두께처럼 보이게 하는 장치. 절대 블러 넣지 말 것.

### 4.2 책등 색상 결정 — 3단계 파이프라인

색은 아래 순서로 결정된다. 위젯도 **같은 순서**를 지켜야 웹앱과 색이 일치한다.

**① 수동 지정 (최우선)**
노션 `책장` DB의 `책등 색상` (rich text) 값. hex(`#1a2847`) 또는 CSS 변수 문자열(`var(--blue)`) 그대로 들어온다.
단, 아래 값들은 "종이 위에서 안 보이는 색"으로 간주해 **무시**하고 ③으로 넘어간다(소문자 비교):
```
"", "auto", "transparent", "none",
"var(--paper)", "var(--white)", "var(--bg)",
"#f5f1e8", "#ffffff", "#fff"
```

**② 표지 이미지에서 추출 (자동 캐싱)**
`책등 색상`이 비어 있고 `책 표지` 이미지가 있으면, 서버가 표지를 64×64로 리사이즈해 **dominant color**를 뽑아 hex로 만들고, 그 값을 다시 노션 `책등 색상` 칸에 저장한다. (`sharp(...).stats().dominant`)
→ 즉 **시간이 지나면 대부분의 책은 ①에 값이 채워져 있다.** 위젯은 노션 값만 읽으면 되고, 추출 로직을 다시 구현할 필요 없다.

**③ ID 해시 폴백 (결정론적)**
그래도 색이 없으면, 출처 id 문자열 해시로 6색 팔레트에서 고른다. 같은 책은 언제나 같은 색.

```js
const SPINE_PALETTE = ["var(--blue)","var(--red)","var(--green)","var(--yellow)","var(--orange)","var(--cyan)"];

function paletteIndexFromId(id) {
  let h = 0;
  for (let i = 0; i < id.length; i++) h = (h * 31 + id.charCodeAt(i)) | 0;
  return Math.abs(h) % SPINE_PALETTE.length;
}
```

### 4.3 수동 선택용 팔레트 15색

`lib/data/spine-colors.ts` 에 정의된 추천 팔레트. (현재 앱에는 색 선택 UI가 없어 **코드상 미사용**이지만, 재영이 노션에서 손으로 색을 고를 때 쓰는 기준값이다. 위젯에 색 선택 기능을 넣는다면 이 15개를 쓸 것.)

| label | value |
|---|---|
| AUTO | (자동 — 위 ②③로 처리) |
| Blue | `var(--blue)` `#2f5fbb` |
| Navy | `#1a2847` |
| Lilac | `#9a8cc4` |
| Cyan | `var(--cyan)` `#7fc7c6` |
| Green | `var(--green)` `#3f8f66` |
| Forest | `#3a5a3a` |
| Yellow | `var(--yellow)` `#f2d23c` |
| Mustard | `#c89a2e` |
| Orange | `var(--orange)` `#f26938` |
| Terracotta | `#b35c3e` |
| Red | `var(--red)` `#e94b2e` |
| Burgundy | `#7a1f1f` |
| Salmon | `#e8a08e` |
| Ink | `var(--ink)` `#111111` |

### 4.4 책등 위 글자색 판정 (밝은 색/어두운 색)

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

판정 결과에 따라:
- `isLight === true` → 글자 `var(--ink)`, 보조 `rgba(17,17,17,0.55)`
- `isLight === false` → 글자 `var(--white)`, 보조 `rgba(255,255,255,0.7)`

### 4.5 책등 **너비** — 총 페이지수에서 계산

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

페이지수가 없으면 해시로 아래 단계값 중 하나를 고른다:
`WIDTH_STEPS = [36, 40, 44, 48, 52, 56, 64, 72]`

### 4.6 책등 **높이** — 책 높이(mm)에서 계산

```js
function heightFromBookSize(heightMm) {
  const px = Math.round((heightMm / 225) * 340);   // 신국판 225mm = 340px 기준
  return Math.max(220, Math.min(440, px));         // clamp 220–440
}
```

판형 레퍼런스(코드 주석에 명시된 기준):

| 판형 | 높이(mm) | 환산 px |
|---|---|---|
| 문고판 | ~150 | 227 (주석상 240) |
| 46판 | 188 | 284 (주석상 280) |
| A5 | 210 | 317 (주석상 310) |
| 신국판 | 225 | **340 (기준점)** |
| 크라운판 | 257 | 388 (주석상 380) |
| A4 | 297 | 440 (clamp 상한) |

책 높이가 없으면 해시로 아래 단계값 중 하나:
`HEIGHT_STEPS = [280, 300, 320, 340, 360, 380, 400]`

### 4.7 책등 제목 폰트 프리셋 (해시로 선택)

제목에 한글(`/[가-힯ㄱ-ㅣ]/`)이 포함되면 KR 프리셋, 아니면 EN 프리셋에서 **id 해시로 하나를 고른다.** 같은 책은 항상 같은 프리셋.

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

### 4.8 제목 폰트 크기 최종 보정

프리셋 크기를 그대로 쓰지 않고, 책등 안에 글자가 들어가도록 깎는다.

```js
const verticalBudget = height - 32;                        // 위아래 라벨 자리 제외
const maxByHeight = Math.floor(verticalBudget / (titleLen * 1.3));
const maxByWidth  = width - 6;
fontSize = Math.max(9, Math.min(preset.fontSize, maxByHeight, maxByWidth));
```

- `titleLen` = 제목 글자수(공백 포함)
- 최소 9px 하한. 즉 **긴 제목 + 얇은 책등이면 글자가 아주 작아진다.** 이건 의도된 결과다.

### 4.9 책등 인터랙션 (웹앱 기준)

```
transition: transform 300ms ease-out
hover: translateY(-16px) scale(1.04) rotate(-1.5deg) + z-index 10
```

> `가정`: 노션 위젯은 iframe 안이라 호버가 바깥으로 삐져나가지 못한다. **위젯에서는 `translateY(-8px)` 정도로 줄이고, 책장 컨테이너 위쪽에 16px 여백을 확보**하는 걸 권한다. 회전은 유지해도 좋다 (Afterline의 "삐딱한 디테일").

---

## 5. 책장(Shelf) 레이아웃

`components/RoomShelf.tsx` 의 실제 구조:

```html
<div class="shelf">                      <!-- border-top:2px / border-bottom:2px solid var(--ink) -->
  <div class="spines">                   <!-- display:flex; flex-wrap:wrap; align-items:flex-end;
                                              row-gap:20px; column-gap:0;
                                              padding: 24px 0 8px; -->
    <!-- SourceSpine × N -->
  </div>
</div>
<div class="shelf-caption">SHELF · 12 ITEMS</div>
```

핵심 규칙:
- **가로 간격 0** — 책등끼리 딱 붙여 꽂는다. 좌우 1px 테두리가 경계를 만든다.
- **`align-items: flex-end`** — 높이가 제각각인 책등의 **바닥선**을 맞춘다. 윗선은 들쭉날쭉한 게 정상이고, 그게 책장처럼 보이는 이유다.
- 줄바꿈 간격(row-gap) 20px — 아래 책등 그림자 6px이 윗줄에 닿지 않게 하는 수치.
- 책장 위아래 선: `2px solid var(--ink)` (내부 구분선 1px `--line`보다 굵다)
- 캡션: `SHELF · NN ITEMS` — mono 11px / `0.25em` / `--muted` / 상단 12px 여백
- 섹션 헤더(장르별/방별)에는 `NN BOOKS` 같은 카운트를 mono 11px `0.25em`로 오른쪽 정렬

웹앱에서 책등이 나타나는 화면들(모두 같은 `flex-wrap + items-end` 패턴):
`/` (NOW READING), `/rooms/[type]`, `/rooms/year`, `/genre`, `/people/[name]`, `/collections`

---

## 6. 노션 위젯으로 옮길 때 — 변환 가이드

### 6.1 환경 제약

| 제약 | 대응 |
|---|---|
| iframe 고정 크기, 노션이 높이를 수동 조절 | 책장 높이를 컨테이너에 맞춰 **스케일**하거나, 가로 스크롤 1줄 책장으로 |
| 노션 다크모드 | Afterline은 **라이트 고정**. `--paper` 배경을 위젯 전체에 깔아 노션 다크모드와 분리할 것 (투명 배경 금지) |
| 폰트 로딩 지연 | `display=swap` + `font-family` fallback 체인 유지 |
| 호버 영역 잘림 | 5.x / 4.9 참고. 컨테이너 상단 여백 확보 |
| 모바일 노션 앱 | 터치에는 호버가 없다 → 책등은 탭 시 바로 링크 이동 |

### 6.2 크기 스케일 — 결정 필요 (가정 A/B)

원본 책등은 높이 220–440px이다. 노션 위젯 임베드 높이는 보통 300–600px.

- **가정 A (권장) — 원본 크기 유지, 1줄 가로 스크롤**
  위젯 높이 480px 고정 / 책등 원본 px 그대로 / `flex-wrap: nowrap` + `overflow-x: auto`
  → 장점: 웹앱과 픽셀이 완전히 일치. 단점: 모바일에서 스크롤 필요.
- **가정 B — 0.65배 축소, 여러 줄**
  모든 px 값에 `× 0.65` (너비 18–47px, 높이 143–286px) / 폰트 하한은 9px 유지(그 이하는 안 읽힘)
  → 장점: 한 화면에 책이 많이 보임. 단점: 긴 한글 제목이 뭉갬. 폰트만 비율 적용 제외 권장.
- `제안`: CSS `transform: scale()` 로 통째 축소하지 말 것 — 1px 테두리가 흐려져서 인쇄물 느낌이 깨진다. 값으로 축소할 것.

### 6.3 데이터 소스 두 가지 옵션

**옵션 1 — 노션 DB를 위젯이 직접 읽기** (`책장` DB)

| 노션 속성명 | 타입 | → 필드 | 위젯 사용처 |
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
| `다 읽은 책` / `읽고 있는 책` / `읽고 싶은 책` / `보류중인 책` | checkbox | `status` | 책장 필터 |
| `한줄요약` / `메모` / `평점` / `읽기 시작한 날` / `완독한 날` | — | 수집노트 | 상세 |

문장 DB(`수집한 문장`)에서 책등 하단 숫자(=문장 수)를 센다. 연결 속성은 `책장`(relation), 그 외 `구분`(select), `출처`(rich text), `태그`(multi-select), `새김`(checkbox), `왜 수집했나요?`, `추가할 메모가 있나요?`.

- 책등 id = **노션 page id** 를 그대로 쓴다. 해시 폴백(색/너비/높이)이 웹앱과 일치하려면 **반드시 같은 id 문자열**이어야 한다.

**옵션 2 — Afterline API 재사용 (더 빠름)**
웹앱에 이미 위젯용 엔드포인트가 있다 (`Access-Control-Allow-Origin: *`, 캐시 없음):
- `GET /api/widget/today` — 오늘의 문장 1개 (`?random=1`, `?period=hour`)
- `GET /api/today` — 동일 스펙
- `/embed/today` — 문장 1개짜리 임베드 페이지 (이미 존재. 노션에 바로 붙일 수 있음)

→ `결정 필요`: **책장용 엔드포인트는 아직 없다.** `/api/widget/shelf` 를 새로 만들어 아래 JSON을 내려주는 게 가장 깔끔하다. (서버가 색/너비/높이를 이미 계산할 수 있으므로, 위젯은 그리기만 하면 됨)

```jsonc
// 제안하는 응답 계약
{
  "shelf": "books",
  "items": [
    {
      "id": "notion-page-uuid",       // 해시 폴백용 원본 id
      "title": "구의 증명",
      "creator": "최진영",
      "type": "book",                 // → BK / ART / LYR / MOV / CNV / OTH
      "lines": 7,                     // 책등 하단 숫자
      "spine": {                      // 서버가 계산해 내려주면 위젯은 그대로 적용
        "color": "#1a2847",
        "isLight": false,
        "width": 36,
        "height": 284,
        "fontFamily": "kr-serif",
        "fontSize": 18,
        "fontWeight": 700,
        "letterSpacing": "0.02em",
        "textTransform": "none"
      },
      "href": "https://<afterline>/sources/notion-page-uuid"
    }
  ]
}
```

### 6.4 그대로 쓸 수 있는 책등 1개 렌더 함수 (vanilla)

```js
const COLORS = {
  "var(--blue)":"#2f5fbb","var(--green)":"#3f8f66","var(--yellow)":"#f2d23c",
  "var(--red)":"#e94b2e","var(--orange)":"#f26938","var(--cyan)":"#7fc7c6",
  "var(--ink)":"#111111","var(--white)":"#ffffff","var(--paper)":"#fcfbfa"
};
const FONTS = {
  serif:"'Cormorant Garamond',Georgia,serif",
  sans:"Inter,ui-sans-serif,system-ui,sans-serif",
  mono:"'IBM Plex Mono',ui-monospace,monospace",
  "kr-serif":"'Gowun Batang',Batang,serif",
  "kr-sans":"'Noto Sans KR','Apple SD Gothic Neo',sans-serif"
};
const LABEL = {book:"BK",article:"ART",lyrics:"LYR",movie:"MOV",conversation:"CNV",other:"OTH"};

function renderSpine(item) {
  const s = item.spine;
  const bg = COLORS[s.color] ?? s.color;
  const fg = s.isLight ? "#111111" : "#ffffff";
  const fgMuted = s.isLight ? "rgba(17,17,17,0.55)" : "rgba(255,255,255,0.7)";

  const el = document.createElement("a");
  el.href = item.href;
  el.className = "spine";
  el.style.cssText = `
    position:relative; flex:0 0 auto;
    width:${s.width}px; height:${s.height}px;
    background:${bg}; color:${fg};
    border-left:1px solid rgba(0,0,0,.08);
    border-right:1px solid rgba(0,0,0,.08);
    border-top:1px solid rgba(0,0,0,.05);
    box-shadow:0 6px 0 #d8d1c5, 0 7px 0 rgba(0,0,0,.12);
    transition:transform .3s ease-out;
  `;
  el.innerHTML = `
    <span style="position:absolute;top:8px;left:0;right:0;text-align:center;
                 font-family:${FONTS.mono};font-size:9px;letter-spacing:.1em;color:${fgMuted}">
      ${LABEL[item.type] ?? "OTH"}
    </span>
    <span style="position:absolute;inset:0;display:flex;align-items:center;justify-content:center;
                 writing-mode:vertical-rl">
      <span style="font-family:${FONTS[s.fontFamily]};font-size:${s.fontSize}px;
                   font-weight:${s.fontWeight};letter-spacing:${s.letterSpacing};
                   text-transform:${s.textTransform};line-height:1.25;text-align:center;
                   max-height:${s.height - 32}px;overflow:hidden">${item.title}</span>
    </span>
    <span style="position:absolute;bottom:8px;left:0;right:0;text-align:center;
                 font-family:${FONTS.mono};font-size:9px;letter-spacing:.1em;color:${fgMuted}">
      ${String(item.lines).padStart(2,"0")}
    </span>`;
  return el;
}
```

책장 컨테이너 CSS:

```css
.shelf-wrap { background:#fcfbfa; padding:16px 12px 0; }      /* 노션 다크모드 차단 */
.shelf      { border-top:2px solid #111; border-bottom:2px solid #111; }
.spines     { display:flex; flex-wrap:wrap; align-items:flex-end;
              row-gap:20px; column-gap:0; padding:24px 0 8px; }
.spine:hover{ transform:translateY(-8px) scale(1.04) rotate(-1.5deg); z-index:10; }
.caption    { margin-top:12px; font-family:'IBM Plex Mono',monospace;
              font-size:11px; letter-spacing:.25em; color:#736e66; }
* { box-sizing:border-box; border-radius:0; }
```

---

## 7. QA 체크리스트 (위젯 완성 후 이걸로 검수)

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
- [ ] 모든 라벨이 영문 대문자 + 넓은 자간이고, 한글 보조 라벨에는 자간이 없는가
- [ ] 이모지·둥근 모서리·그라데이션이 하나도 없는가

---

## 8. 반드시 지켜야 할 것 / 바꿔도 되는 것

**절대 바꾸지 말 것**
1. 컬러 토큰 값 12개 (§2)
2. 책등 색 결정 3단계 순서 (§4.2) — 노션 `책등 색상` 값이 최우선
3. 밝기 판정 기준 `luminance > 0.55` + `LIGHT_BGS` 5개 (§4.4)
4. `align-items: flex-end` + 가로 간격 0 (§5)
5. 블러 없는 오프셋 그림자 (§4.1)
6. 영문 주(主) / 한글 보조(補) 라벨 위계 (§3.2)

**조정 가능**
- 전체 스케일 배수 (§6.2) — 단, 폰트 9px 하한은 유지
- 호버 이동량 / 회전각
- 책장 그룹핑 기준 (분야별 / 상태별 / 연도별)
- 한 줄 가로 스크롤 vs 여러 줄 래핑

---

## 9. 참고: 원본 파일 위치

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
| 기존 임베드 위젯 선례 | `app/embed/today/page.tsx`, `app/api/widget/today/route.ts` |
