# DESIGN.md

sguys99.github.io의 디자인 명세. 구현은 이 문서를 따르고, 여기에 없는 디자인 결정은 시안을 제시해 선택받은 뒤 추가한다 (CLAUDE.md 규칙 1).

| 항목 | 내용 |
|---|---|
| 콘셉트 | Quiet Dossier: 차가운 무채색 바탕, 얇은 선, 포인트 색 1개, 기록표 같은 행 문법 |
| 기준 시안 | 홈 `docs/design-drafts/g4/base.html`, 케이스 스터디 `g4/case.html` + 3차 확정안 `331-c`·`332-a2`·`333-a`·`334-d`·`335-a` |
| 토큰 파일 | `src/styles/tokens.css` (이 문서의 3장과 값이 같아야 함) |
| 결정 기록 | 11장 Decision Log |
| 작업 번호 | 본문의 `tasks N.N`은 공개 전 구축 기록 `docs/tasks-archive.md`의 번호 |

시안과 이 문서가 다르면 이 문서가 우선한다. 이 문서가 비어 있거나 모호하면 구현 전에 사용자에게 묻는다.

## 목차

1. Brand & Tone
2. Principles
3. Tokens
4. Layout & Breakpoints
5. Components
6. Page Templates
7. Bilingual Typography
8. Dark Mode
9. Accessibility
10. Print
11. Decision Log

## 1. Brand & Tone

### 사이트 목적과 독자

처음 온 사람이 **30초 안에 어떤 사람인지** 파악하고, **3분 안에 근거(프로젝트·특허·저술)를 확인**하게 한다 (basic-plan 1.1).

| 독자 | 찾는 것 | 주로 보는 곳 |
|---|---|---|
| 채용 담당자·리크루터 | 직무 적합성, 리더십 범위, 최근 실적 | 사이드바, About, Experience, CV PDF |
| 컨설팅·강의·자문 의뢰자 | 분야별 수행 사례, 강의 이력, 연락 방법 | Selected Work, Teaching, Books & Advisory, Contact |
| 동료·커뮤니티 | 전체 실적, 저술, 개인 작업 | 전체 프로젝트 원장, IP & Publications, Personal Projects |

핵심 과제: **많은 실적을 minimal하게 보이게 하는 밀도 조절**, 그리고 영문·국문 모두에서 균형 잡힌 타이포그래피 (basic-plan 2.4).

### 콘셉트: Quiet Dossier

정리된 인사 기록철처럼, 장식 없이 사실이 행 단위로 정돈된 인상 (G1 A).

| 키워드 | 뜻 |
|---|---|
| Quiet | 차가운 무채색 바탕, 포인트 색은 현재 위치·상태에만 |
| Composed | 모든 목록이 같은 행 문법, 같은 간격 |
| Factual | 수식어 대신 기간·건수·역할·성과 |
| Engineered | Geist Mono 메타 정보, 번호 매긴 목록, 표 또는 회로도로 쓴 아키텍처 |
| Bilingual | 영문·국문이 같은 레이아웃, 같은 완성도 |

### 시각 언어 요약

| 요소 | 규칙 | 근거 |
|---|---|---|
| 색 | 무채색 + 포인트 1색(Slate Ink, `--accent`). `--accent-soft`는 같은 색의 옅은 바탕일 뿐 별도 색이 아니다 | 3.1.2 A |
| 선 | 1px 헤어라인과 여백으로 구분. 그림자로 띄우지 않는다 | G1 A, 3.2.1 A |
| 행 문법 | 왼쪽 열(기간·번호) \| 오른쪽 내용(제목 / 부제 / 메타) | 3.2.1 A, 3.2.6 A |
| 서체 | Geist(본문·제목) + Geist Mono(메타·숫자) + Pretendard(국문) | 3.1.1 A |
| 로고 | 경력 6곳만 공식 로고를 글자색 단색으로. 고객사는 텍스트만 | 3.2.7 C |
| 모노그램 | "KM" 타일 (파비콘·OG), 사진은 사이드바에만 | 3.3.4 D |
| 모션 | 세션의 첫 방문에만 재생하는 조용한 순서 등장, 모션 줄이기 설정이면 모두 끔 | 3.3.1 C, 11.5 |

### UI 문구 어조

콘텐츠(`src/content/`)와 UI 문구(`src/i18n/`)는 어조가 다르다. 둘 다 아래를 따른다.

| 구분 | 영문 | 국문 |
|---|---|---|
| 경력, 프로젝트 문장 | 동사로 시작, 결과 중심 1~2줄 (`Developed a Model Predictive Control (MPC) program that runs on ...`). 끝난 일은 과거형, 진행 중인 일(현재 역할과 진행 중 프로젝트)은 현재형 (`Lead the Physical AI humanoid product ...`) | 명사형 종결 (`... 프로그램 개발`, `... 서비스 총괄`). 한 문장이면 마침표 없음, 두 문장 이상이면 문장마다 마침표. 경력 요약(`experience` `summary`)은 6곳의 끝 모양을 맞춰 문장 수와 관계없이 마침표 |
| 한 줄 소개, 요약 | 주어 없는 구 (`Building industrial AI, from control rooms to humanoid robots.`) | 명사형 종결, 영문과 짝을 맞춰 마침표 (`제어실에서 휴머노이드 로봇까지, 산업 현장의 AI 구현.`) |
| 그림 설명, 결정 근거 | 케이스 스터디의 문제, 결정 표, 그림 아래 설명(`note`), 비교 결론(`verdict`). 결정 제목은 고른 것을 담은 명사구 (`Two complementary sources`, `Intent routing inside one agent's prompt`)이고, 버린 대안은 `, not`으로 붙이지 않고 이유 칸에 쓴다. 검토한 대안 자체가 정보인 제목만 `instead of`, `over`를 남긴다 (`Pseudo query instead of direct SQL`). 이유와 설명은 완결 문장, 트레이드오프는 비용을 적는 명사구도 된다 (`A custom parser and re-indexing whenever statutes change.`) | 명사형 종결. 한 문장이면 마침표 없음, 두 문장 이상이면 문장마다 마침표. `~함`, `~음`, `~한다.`로 끝내지 않고 사실을 담은 명사로 끝낸다 (`대응 불가`, `호출 증가`). `상태`, `방식`, `구조`는 다른 명사가 없을 때만. 결정 제목도 명사구이고 "A가 아닌 B"는 쓰지 않는다 (검토한 대안이 정보일 때만 "A 대신 B"). 트레이드오프는 영문처럼 명사구로 쓰고, `~필요`는 영문에 `must`, `needs`가 있을 때만 |
| 섹션 제목 | 명사구, Title Case (`Selected Work`, `All Projects`, `IP & Publications`) | 명사구 (`대표 프로젝트`, `전체 프로젝트`, `지식재산과 출판물`) |
| 궤적 단계, 역량 표 머리 | 명사구, Title Case. About 궤적 단계 이름(`h3`, `Control & Automation`)과 역량 표 머리(`dt`, `Serving & Infrastructure`). 같은 `h3`라도 케이스 스터디 소제목(`Key decisions`)과 Contact 머리(`Open to`)는 아래 라벨 행을 따른다 | 명사구. 라벨 안 병렬은 `/` (7장 "구두점·기호") |
| 버튼, 라벨 | 짧은 명사구나 동사구, sentence case (`Show all`, `Clear filters`, `Open to`, `At a glance`) | 짧은 명사구 (`모두 보기`, `필터 해제`, `의뢰 가능 분야`, `숫자로 보기`) |
| 상태 배지 | 1~2단어 (`Lead`, `In progress`, `Registered`, `Pending`) | 1~2단어 (`총괄`, `진행 중`, `등록`, `등록 진행 중`) |
| 안내와 빈 상태 문장 | 완결 문장 (`No projects match these filters.`) | 합니다체 (`조건에 맞는 프로젝트가 없습니다.`) |
| 보조 기술용 라벨 | 동작을 명시 (`Copy email address`, `Open menu`) | 동작을 명시 (`이메일 주소 복사`, `메뉴 열기`) |

- 영문이 원본이다. 국문은 직역하지 않고 위 형식에 맞춘다 (CLAUDE.md 규칙 2). 국문이 영문과 다른 곳은 영문에 맞추고, 국문이 더 구체적이면 지우기 전에 영문을 보완할지 확인한다.
- 용어 표기는 `docs/glossary.md`를 따른다. 직함 `AI Engineer`, `Director`, 분야명 `Physical AI`는 국문 화면에서도 영문 그대로 쓴다.
- 1인칭 구호, 감탄문, 과장 수식어(passionate, cutting-edge, 혁신적인 등)는 쓰지 않는다.
- em dash(`—`)와 나열용 중간점(`·`)은 쓰지 않는다. 나열은 쉼표나 "와/과", 덧붙는 값은 괄호로 쓴다 (7장 "구두점·기호", 11.18).
- 국문 종결 규칙의 예외: 표 칸과 다이어그램 라벨의 평가어, 상태어(`없음`, `강함`, `멈춤`)는 라벨 관례로 둔다. 따옴표 안 직접 인용과 고객 목소리 말풍선은 바꾸지 않는다.

### 피할 인상

| 피할 인상 | 이렇게 보이는 원인 |
|---|---|
| 테크 스타트업 랜딩 페이지 | 그라디언트 글로우, 큰 CTA 버튼, 화려한 히어로 |
| 대시보드·SaaS 템플릿 | 카드 안의 카드, 그림자 쌓기, 아이콘 남발 |
| 로고 월(로고 자랑) | 고객사 로고, 색 있는 회사 로고 |
| 과장된 자기소개 | 경력 연수 강조, "50+" 같은 근사치, 수식어 |
| 흩어진 포트폴리오 | 섹션마다 다른 목록 형식, 영문·국문 완성도 차이 |

## 2. Principles

1. **Content first**: 장식보다 문장과 위계. 장식은 정보를 전달할 때만 쓴다 (G1 A, basic-plan 6.4).
2. **One accent, line over shadow**: 무채색 바탕에 포인트 색 1개, 구분은 1px 선과 여백으로 한다 (G1 A, 3.1.2 A).
3. **One row grammar**: 홈의 모든 목록은 `기간·번호 | 내용` 한 가지 문법을 쓴다. 대표작, 경력, 강의, 수상이 같은 행 구조다 (3.2.1 A, 3.2.6 A).
4. **Progressive disclosure**: 첫 화면은 짧게, 긴 목록은 접힘·필터·서랍으로 연다. 상세는 케이스 스터디와 CV로 보낸다 (3.2.2 B, 3.2.5 B, 3.2.3 C).
5. **Facts only, counted from content**: 숫자는 콘텐츠에서 계산하고, 근사치·연수는 쓰지 않는다. 고객사는 승인된 2곳 외 익명이다 (3.2.8 A, G4 + G5 함께 정한 것, CLAUDE.md 규칙 3).
6. **Bilingual and light/dark parity**: 영문·국문, 라이트·다크 네 조합 모두 1급으로 설계한다. 언어·테마 전환은 같은 위치를 유지한다 (3.1.1 A, 3.1.2 A, 3.3.2 A2).
7. **Expressive once, then quiet**: 등장 모션(행 순서 등장, 궤적 그리기, 카운트업)은 세션의 첫 방문에만 재생한다. 같은 세션 안의 언어 전환·새로고침, 앵커 이동, `prefers-reduced-motion`에서는 건너뛰고 최종 상태를 보인다 (3.3.1 C, 11.5).

### Do

- 포인트 색(`--accent`)은 현재 탭 밑줄, 현재 궤적 단계, 상태 점, 링크·포커스, 복사 완료 상태에만 쓴다 (3.1.5, 3.3.2 A2).
- 목록 행은 왼쪽 열에 기간(경력·강의·수상) 또는 2자리 번호(대표작 01–06, 개인 프로젝트)를 둔다 (3.2.1 A, 3.2.4 B, 3.2.6 A).
- 날짜·번호·건수·배지는 Geist Mono로 쓴다 (3.1.1 A).
- 숫자 표 4칸(Projects, Patents, Software, Books)은 콘텐츠 건수에서 계산한다 (3.2.8 A).
- 전체 프로젝트·특허·프로그램·보고서는 기본 접힘으로 두고 "Show all / 모두 보기"로 연다 (3.2.2 B, 3.2.5 B).
- 경력 6곳의 회사 로고는 글자색 단색(`currentColor` SVG)으로 쓴다 (3.2.7 C).
- 케이스 스터디가 없는 대표작은 링크 없이 같은 행으로 표시한다 (G4 + G5 함께 정한 것).
- 진행 중 항목은 홈·CV 모두 "In progress / 진행 중"으로 통일한다 (G6 구현 시 처리할 것).
- 사이드바는 기록표(키/값)로 연락처를 바로 보여준다 (3.1.3 C).
- 360px에서도 잘리는 요소 없이 얇은 고정 바 + 메뉴 시트로 전환한다 (3.1.6 C).

### Don't

- 카드 안에 카드를 넣지 않는다 (이중 테두리 금지, G1 → 3.2.1 A에서 해소).
- 포인트 색을 두 번째 색과 섞지 않는다. 대표 행의 왼쪽 포인트 색 선도 쓰지 않는다 (3.1.2 A, 3.2.2 B 사용자 요청).
- 그림자·그라디언트로 카드를 띄우거나 배경을 칠하지 않는다. 예외는 3곳뿐이다: 궤적 마지막 구간의 페이드(사용자 승인), 넘침 마스크, 선택 상자 화살표 (G1 A, 11.5).
- 고객사 로고, 이니셜 배지를 쓰지 않는다. 로고는 경력 6곳만 (3.2.7 C).
- 경력 연수("16+ years")와 보고서 총량("50+")을 표기하지 않는다 (1.1.4, G4 + G5 함께 정한 것).
- 승인된 실명 2곳(Samsung Electronics, LOTTE Fine Chemical) 외 고객사 실명을 쓰지 않는다 (CLAUDE.md 규칙 3).
- 특허·프로그램 등록번호를 CV에 싣지 않고, `10-140515`는 사이트에서도 숨긴다 (basic-plan 5.4 ④, G6 함께 정한 것).
- 전화번호를 싣지 않는다. 이메일은 mailto 링크와 복사 버튼으로만 제공한다 (basic-plan 5.5).
- 사이드바에 섹션 목차를 두지 않는다. 섹션 이동은 상단 메뉴가 맡는다 (G1 A).
- 모션을 반복 재생하거나, 탭으로 이동한 섹션에 등장 효과를 다시 걸지 않는다 (3.3.1 C).

## 3. Tokens

`src/styles/tokens.css`의 원본. 값의 출처는 `g4/base.html`의 `:root`와 다크 블록이고, 3차 확정안에서 추가된 토큰(331-c 모션, 333-a CV)을 합쳤다. 시안 본문에 직접 쓰여 반복되던 값도 토큰으로 정리했다(정리 내역은 각 하위 섹션의 "정리 이력" 표).

| 표기 | 뜻 |
|---|---|
| (값만) | 확정 토큰. 이름과 값을 그대로 쓴다 |
| 미정 | 시안에 없음. 구현 시 시안 제시 |

토큰 수집 범위: base, case, 331-c, 332-a2, 332-a2-case, 333-a, 334-d, 335-a의 `:root`·다크 블록을 diff. base에 없는 토큰은 331-c(모션 12개 + `--row-tint`), 333-a(`--cv-*` 14개)뿐이다. 332-a2·335-a·334-d는 새 토큰이 없다(335-a·334-d는 이전 기준안 복사본이라 로고 토큰이 빠져 있을 뿐, 값 충돌은 없음).

### Color

라이트는 `:root`, 다크는 `@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) }`와 `:root[data-theme="dark"]` 두 곳에 **같은 값**을 둔다. 두 블록이 어긋나지 않게 구현 시 한 목록에서 생성하거나 나란히 둔다.

| 토큰 | 라이트 | 다크 | 용도 |
|---|---|---|---|
| `color-scheme` | `light` | `dark` | 폼 컨트롤·스크롤바 |
| `--bg` | `#f3f5f8` | `#0d1117` | 페이지 바탕, 사이드바 바탕 |
| `--surface` | `#ffffff` | `#151b23` | 카드, 메뉴 시트, 버튼·선택 상자 바탕 |
| `--line` | `#dfe3ea` | `#252d38` | 카드 테두리, 행 구분 헤어라인 |
| `--line-strong` | `#c5ccd6` | `#364150` | 목록 머리 선, 배지 테두리, 링크 밑줄, 궤적 선·점 |
| `--text` | `#141a22` | `#e6eaf0` | 본문, 제목 |
| `--text-2` | `#475260` | `#b1bac6` | 요약, 설명, 보조 본문 |
| `--text-3` | `#5f6a78` | `#8b95a3` | 메타(날짜·번호·라벨), 비활성 탭 |
| `--chip` | `#eef1f5` | `#1d2530` | 태그 바탕, 사진 자리 바탕 |
| `--accent` | `#2b5a8a` | `#8db3e2` | 포인트 색 1개: 현재 탭 밑줄, 직함, 현재 경력, 링크 hover |
| `--accent-soft` | `#e6edf6` | `#1a283b` | 선택된 토글·태그·필터 바탕, 상태 점 후광 |
| `--focus` | `var(--accent)` | (상속) | 포커스 링 |
| `--row-tint` | `var(--accent-soft)` | (상속) | 링크 있는 대표작 행 hover 바탕 (331-c) |
| `--header-bg` | `rgba(243, 245, 248, 0.9)` | `rgba(13, 17, 23, 0.9)` | 고정 상단 메뉴 바탕 (`--bg`의 90%) |
| `--scrim` | `rgba(22, 25, 29, 0.32)` | `rgba(0, 0, 0, 0.6)` | 메뉴 시트 `::backdrop` |
| `--photo-ring` | `var(--line)` | `var(--line-strong)` | 프로필 사진 테두리 |
| `--photo-filter` | `none` | `brightness(0.86)` | 다크에서 사진 흰 배경 낮춤 |
| `--logo-filter` | `brightness(0)` | `brightness(0) invert(1)` | 경력 로고 단색화 |
| `--logo-op` | `0.62` | `0.6` | 로고 기본 농도 |
| `--logo-op-cur` | `0.92` | `0.9` | 현재 소속·hover 로고 농도 |
| `--mask-solid` | `#000` | (같음) | 마스크 알파 전용. 보이는 색 아님 |

인쇄(333-a `@media print`): 화면 테마와 관계없이 라이트 팔레트로 고정하고 `--bg`만 `#ffffff`로 바꾼다 (`--surface`는 라이트 값이 이미 `#ffffff`).

**대비비 (WCAG 2.x, 직접 계산)** — 모두 4.5:1 이상. 경고 없음.

| 전경 | 테마 | on `--bg` | on `--surface` | on `--chip` | on `--accent-soft` |
|---|---|---|---|---|---|
| `--text` | 라이트 | 16.01 | 17.49 | 15.44 | 14.83 |
| `--text-2` | 라이트 | 7.27 | 7.94 | 7.01 | 6.74 |
| `--text-3` | 라이트 | 5.03 | 5.50 | 4.85 | 4.66 |
| `--accent` | 라이트 | 6.56 | 7.16 | 6.32 | 6.07 |
| `--text` | 다크 | 15.67 | 14.34 | 12.79 | 12.33 |
| `--text-2` | 다크 | 9.65 | 8.83 | 7.88 | 7.59 |
| `--text-3` | 다크 | 6.24 | 5.71 | 5.09 | 4.91 |
| `--accent` | 다크 | 8.72 | 7.98 | 7.12 | 6.86 |

- 여유가 가장 적은 쌍: 라이트 `--text-3` on `--accent-soft` 4.66. `--text-3`·`--accent-soft`를 바꿀 때 다시 계산한다.
- `--line` 1.29, `--line-strong` 1.62 (on surface)는 장식선이라 기준 대상 아님. 선만으로 정보를 전달하지 않는다(필터 선택 상태는 색+바탕+글자색 변화).
- 로고(근사): 라이트 0.62 농도 ≈ 6.2:1, 다크 0.6 ≈ 6.8:1 on surface.
- `--header-bg`는 90% 불투명이라 위 `--bg` 값과 사실상 같다.

**자산 고정색 (334-d)** — SVG 파비콘·OG PNG는 CSS 변수를 못 쓰므로 hex를 직접 쓴다. 값은 토큰과 같아야 한다.

| 자산 | 요소 | 값 | 대응 토큰 |
|---|---|---|---|
| favicon.svg 라이트 | 타일 / 글자 | `#141a22` / `#f3f5f8` | `--text` / `--bg` (라이트) |
| favicon.svg 다크 (`prefers-color-scheme`) | 타일 / 글자 | `#e6eaf0` / `#0d1117` | `--text` / `--bg` (다크) |
| apple-touch-icon | 바탕(타일) / 글자 | `#141a22` / `#f3f5f8` (다크 없음, 꽉 찬 타일) | `--text` / `--bg` (라이트) |
| OG 1200×630 (명함 A, 11.7) | 바탕 / 명함 / 명함 테두리 / 가는 선 / 이름·KM 타일 / 직함 / URL·GitHub·국문 페이지 영문 이름 | `#f3f5f8` / `#ffffff` / `#c5ccd6` / `#dfe3ea` / `#141a22` / `#2b5a8a` / `#5f6a78` | `--bg` / `--surface` / `--line-strong` / `--line` / `--text` / `--accent` / `--text-3` (라이트) |
| CV `@page` 쪽 하단 | 글자 | `#5f6a78` | `--text-3` 라이트 (`@page`에서 변수 미해석) |

### Typography

**패밀리**

| 토큰 | 값 | 용도 |
|---|---|---|
| `--font` | `"Geist", "Geist Fallback", "Pretendard Variable", system-ui, -apple-system, "Segoe UI", sans-serif` | 영문 본문·제목 |
| `--font-ko` | `"Pretendard Variable", "Pretendard", system-ui, -apple-system, "Apple SD Gothic Neo", sans-serif` | 국문 페이지 전체 (`:lang(ko)`) |
| `--font-display` | `var(--font)`, `html:lang(ko)`에서 `var(--font-ko)` | 이름, 한 줄 소개, 프로젝트 제목, 404 제목 |
| `--font-meta` | `"Geist Mono", "Pretendard Variable", ui-monospace, "SFMono-Regular", monospace` | 날짜, 번호, 건수, 배지, 섹션 라벨(영문), 푸터 |

시안 로드: Geist 400/500/600, Geist Mono 400/500 (Google Fonts), Pretendard Variable v1.3.9 dynamic subset (jsDelivr). Geist Mono에는 600이 없으므로 `--font-meta`에 600을 쓰지 않는다. 구현은 자체 호스팅(`public/fonts/`, 7장 웹폰트 로딩). `"Geist Fallback"`은 Geist 로드 전 크기를 맞춘 Arial (7장).

**크기 스케일** (1rem = 16px)

| 토큰 | rem | px | 주 용도 |
|---|---|---|---|
| `--fs-2xs` | 0.6875 | 11 | 배지, 영문 대문자 키 라벨(사이드바 키, `.lg-label`, `.rec dt`, `.sel-k`, `.out .k`), 숫자 표 보조줄 |
| `--fs-xs` | 0.75 | 12 | 메타(날짜·번호), 태그, 영문 섹션 제목(`.sec-head h2`), 토글 버튼, 푸터 |
| `--fs-sm` | 0.8125 | 13 | 보조 본문(요약·설명), 탭, 사이드바 값, 원장 행 |
| `--fs-md` | 0.9375 | 15 | 본문 기준(`body`), 경력 행 제목, 궤적 제목 |
| `--fs-lg` | 1.0625 | 17 | 대표작 제목, 서랍 유형명, Contact 이메일, 모바일 이름 |
| `--fs-xl` | 1.375 | 22 | 사이드바 이름, 서랍 건수, 케이스 제목, 모바일 한 줄 소개 (메뉴 시트 항목은 `--fs-lg`/`--fs-sm`, 5.3) |
| `--fs-2xl` | 1.875 | 30 | 한 줄 소개, 숫자 표, 404 제목 |

국문 크기 규칙: 영문 대문자 라벨은 국문에서 한 단계 올린다. `--fs-2xs` → `--fs-xs` (키·라벨·배지 보조), `--fs-xs` → `--fs-sm` (섹션 제목, eyebrow, 시트 라벨). 국문에는 `text-transform`·넓은 자간이 의미 없기 때문.

**굵기**

| 토큰 | 값 | 용도 |
|---|---|---|
| `--fw-regular` | 400 | 건수 숫자, 시트 하위 항목 등 기본 굵기를 명시해야 하는 곳 |
| `--fw-medium` | 500 | 탭, 버튼, 배지, 메타 강조 |
| `--fw-name` | 600 | 사이드바 이름 |
| `--fw-tagline` | 500 | 한 줄 소개, 404 제목 (영문) |
| `--fw-tagline-ko` | 600 | 같은 요소 국문 |
| `--fw-title` | 600 | 프로젝트·케이스 제목 |
| `--fw-strong` | 600 | 행 제목(h3/h4), `dt`, 국문 섹션 제목 |
| `--fw-eyebrow` | 500 | 영문 섹션 제목·eyebrow |

**행간**

| 토큰 | 값 | 용도 |
|---|---|---|
| `--lh-body` | 1.6 | 영문 본문 |
| `--lh-body-ko` | 1.75 | 국문 본문 |
| `--lh-tagline` | 1.22 | 한 줄 소개·404 제목 영문 |
| `--lh-tagline-ko` | 1.4 | 같은 요소 국문 |
| `--lh-title` | 1.35 | 대표작·궤적 제목(h3) |
| `--lh-row` | 1.45 | 행 제목(h3/h4), 원장 제목, 사이드바 값 |

토큰이 없는 행간(`1.25` 이름, `1.1` 숫자, `1` 건수, `1.5`·`1.55` 촘촘한 목록)은 해당 컴포넌트 값으로 둔다.

**자간**

| 토큰 | 값 | 용도 |
|---|---|---|
| `--ls-body` | -0.005em | 영문 본문 |
| `--ls-body-ko` | -0.01em | 국문 본문 |
| `--ls-name` | -0.02em | 이름, 숫자 표 숫자 |
| `--ls-tagline` | -0.03em | 한 줄 소개 영문 |
| `--ls-tagline-ko` | -0.035em | 한 줄 소개 국문 |
| `--ls-title` | -0.012em | 프로젝트·케이스 제목 영문 |
| `--ls-title-ko` | -0.02em | 같은 요소 국문 |
| `--ls-eyebrow` | 0.06em | 영문 대문자 섹션 제목·eyebrow(12px), 선택 상자 키·`.out .k`·표 머리(11px) |
| `--ls-eyebrow-ko` | 0 | 국문 섹션 제목 |
| `--ls-label` | 0.1em | 영문 대문자 키 라벨(11px: 사이드바 키, `.lg-label`, `.rec dt`), 메뉴 시트 제목·라벨과 케이스 소제목(12px) |
| `--ls-label-ko` | 0.02em | 국문 키 라벨, 토글 버튼 글자 |

**정리 이력: 시안 값 → 확정 값 (Typography)**

| 대상 | 시안 값 | 확정 값 | 이유 |
|---|---|---|---|
| `.sheet-head h2`, `.sheet-label` 자간 | 0.12em | `--ls-label` 0.1em | 대문자 라벨 자간을 두 단계로 정리 |
| `.out .k` 자간 | 0.08em | `--ls-eyebrow` 0.06em | 〃 |
| `.sel-mark` 자간 | 0.04em | (삭제: 대표 표시는 `.badge.f`로 통일, 11.5) | — |
| 대표작·궤적 h3 행간 | 1.35 | `--lh-title` 1.35 | 반복값 토큰화 |
| 행 h3/h4 행간 | 1.4 | `--lh-row` 1.45 | 1.4와 1.45를 하나로 |
| 원장 제목·사이드바 값 행간 | 1.45 | `--lh-row` 1.45 | 반복값 토큰화 |
| 직접 쓴 `font-weight: 500` / `400` | 500 / 400 | `--fw-medium` / `--fw-regular` | 반복값 토큰화 |

**구현 시 삭제 (base 안에서 앞 규칙을 뒤의 TYPE ROLES 규칙이 덮어 무효인 값)** → 화면에 적용되는 토큰 값만 남긴다.

| 대상 | 무효인 앞의 값 | 적용되는 토큰 |
|---|---|---|
| 영문 `body` 자간 | -0.003em | `--ls-body` -0.005em |
| 국문 `body` 자간 | -0.005em | `--ls-body-ko` -0.01em |
| `.name` 자간 | -0.015em | `--ls-name` -0.02em |
| `.tagline` 행간·자간 | 1.3 / -0.02em (국문 1.45 / -0.03em) | 1.22 / -0.03em (국문 1.4 / -0.035em) |
| `.sec-head h2` 굵기·자간 | 600 / 0.12em (국문 0.04em) | `--fw-eyebrow` 500 / `--ls-eyebrow` 0.06em (국문 `--fw-strong` / 0) |

### Spacing

| 토큰 | 값 | 용도 |
|---|---|---|
| `--sp-0` | 2px | 행 안 제목-부제 사이, 모바일 1열 행 간격, 기준선 맞춤 |
| `--sp-1` | 4px | 제목-부제 사이, 칩 간 세로 간격 |
| `--sp-1h` | 6px | 아이콘-글자 간격(`.copy`, `.chip-lnk`, `.btn`, `.status`), 태그 간격, 대표작 본문 간격 |
| `--sp-2` | 8px | 아이콘-글자, 작은 목록 간격 |
| `--sp-3` | 12px | 촘촘한 행 상하 패딩, 키-값 열 간격 |
| `--sp-4` | 16px | 기본 행 패딩, 열 간격, 모바일 좌우 여백 |
| `--sp-5` | 24px | 카드 사이, 섹션 머리 아래, 기간 열 간격 |
| `--sp-6` | 32px | 카드 안쪽 패딩, 데스크톱 탭 간격(332-a2) |
| `--sp-7` | 48px | 본문 좌우 패딩, 프로필 사이드바 하단 |
| `--sp-8` | 64px | 본문 열 하단 여백 (푸터 아래, 모든 폭) |

3px·5px(기준선 맞춤 `padding-top`, `.st` gap)은 정렬 보정값이라 토큰으로 만들지 않는다.

### Radius

| 토큰 | 값 | 용도 |
|---|---|---|
| `--radius` | 10px | 카드, 모바일 상단 프로필 사진(≤860px) |
| `--radius-sm` | 6px | 사이드바 사진(861px 이상), CV 다운로드 자리, 링크 행 hover 영역, CV 종이 |
| `--radius-xs` | 4px | 배지, 포커스 링 |
| `--radius-bar` | 2px | 탭 밑줄 막대(`2px 2px 0 0` 포함) |
| `--radius-pill` | 999px | 버튼, 토글, 선택 상자, 태그, 모든 점(상태 점·궤적 점·시트 메뉴 점) |

### Layout sizes

| 토큰 | 값 | 바뀌는 조건 | 용도 |
|---|---|---|---|
| `--sidebar` | 320px | 홈 ≤1100px: 280px | 사이드바 폭 |
| `--sidebar` (케이스 스터디) | 340px | ≤1100px: 280px (332-a2-case는 ≤1000, 11.8에서 넓힘) | 케이스 기록표 사이드바 |
| `--main` | 960px | — | 본문 최대 폭 (`.shell` 최대 = sidebar + main) |
| `--header-h` | 56px | ≤860px: 52px | 상단 메뉴·모바일 바 높이, `scroll-padding-top` 계산 |
| `--header-blur` | `saturate(1.2) blur(8px)` | — | 상단 메뉴 `backdrop-filter` |
| `--sb-photo-w` | 132px | ≥861px | 사이드바 사진 폭 (4:5) |
| `--sb-photo-w-sm` | 64px | ≤860px | 모바일 상단 프로필 사진 폭 |
| `--sb-key` | 64px | — | 사이드바 키 열 |
| `--sheet-w` | 340px | `min(var(--sheet-w), 88vw)` | 모바일 메뉴 시트 폭 |
| `--row-when` | 148px | ≤560px: 1열 | 경력·강의·수상 기간 열 |
| `--col-idx` | 48px | ≤560px: `--col-idx-sm` | 대표작 번호 열 |
| `--col-idx-sm` | 28px | — | 모바일 번호 열, Contact 번호 열 |
| `--col-year` | 56px | ≤560px: 1열 | 특허·출판 연도 열, 연도 묶음 머리 |
| `--col-year-wide` | 104px (시안 88px, 11.8) | ≤560px: 1열 | 전체 프로젝트 원장 연도 열 |
| `--measure` | 68ch | — | 설명·본문 읽기 폭 |
| `--measure-sm` | 64ch | — | 대표작·개인 프로젝트 요약 폭 |
| `--logo-h` | 22px | 로고별 `--s` 배율, ≤560px ×0.85 | 경력 로고 높이 |
| `--logo-w` | 124px | — | 로고 최대 폭 (기간 열 안) |
| `--logo-h-sm` | 14px | — | 프로젝트 메타 안 로고 |

**컨트롤·아이콘·장식**

| 토큰 | 값 | 용도 |
|---|---|---|
| `--ctl-h-sm` | 28px | 언어·테마 토글 버튼 |
| `--ctl-h` | 32px | 선택 상자, 복사 버튼, 웹사이트와 저장소 칩 링크 |
| `--ctl-h-lg` | 36px | 아이콘 버튼(테마·메뉴), 404 버튼 |
| `--icon-xs` | 12px | 외부 링크 아이콘 |
| `--icon-sm` | 14px | 복사·chev·버튼·칩 링크 아이콘 |
| `--icon` | 16px | 연락처·토글 아이콘 |
| `--icon-lg` | 18px | 대표작 화살표 |
| `--icon-stroke` | 1.5 | `--icon` 이상 아이콘 선 굵기 |
| `--icon-stroke-sm` | 1.6 | `--icon-sm` 이하 아이콘 선 굵기 |
| `--dot` | 6px | 상태 점, 시트 메뉴 현재 점 |
| `--dot-lg` | 9px | 경력 궤적 점 |
| `--halo` | 3px | 상태 점 후광 (`box-shadow: 0 0 0 var(--halo) var(--accent-soft)`) |
| `--halo-lg` | 4px | 궤적 현재 점 후광 |
| `--focus-w` | 2px | 포커스 링 두께, 탭 밑줄 두께 |
| `--focus-offset` | 2px | 포커스 링 간격 (안쪽 링은 `calc(-1 * var(--focus-offset))`) |
| `--underline-offset` | 3px | 링크 밑줄 간격 (`.mail` 포함) |

모든 컨트롤 높이는 WCAG 2.2 최소 터치 크기 24px을 넘는다.

**정리 이력: 시안 값 → 확정 값 (Spacing · Radius · Layout)**

| 대상 | 시안 값 | 확정 값 | 이유 |
|---|---|---|---|
| 행 안 `gap`·`margin` | 2px | `--sp-0` | 반복값 토큰화 |
| 아이콘-글자·태그 `gap` | 6px | `--sp-1h` | 반복값 토큰화 |
| 점 모서리 | `50%` | `--radius-pill` | 정사각형 점이라 결과 같음, 시트 점과 통일 |
| 탭 밑줄 모서리 | 2px | `--radius-bar` | 반복값 토큰화 |
| `.chip-lnk` 높이 | 30px | `--ctl-h` 32px | 컨트롤 높이 세 단계로 정리 |
| `.icon-btn` 크기 | 34px | `--ctl-h-lg` 36px | 〃 |
| `.chip-lnk` 아이콘 | 13px | `--icon-sm` 14px | 아이콘 크기 단계 정리 |
| `.mail` 밑줄 간격 | 4px | `--underline-offset` 3px | 링크 밑줄 통일 |
| 원장 연도 열 | `calc(var(--sp-8) + var(--sp-5))` | `--col-year-wide` 104px | 계산식 대신 이름으로. 띄운 en dash(7장)로 `2026 – Present`가 88px를 넘어 넓힘 (11.8) |

**구현 시 삭제**
- `.photo { width: 112px }`: ≥861px에서 `--sb-photo-w`, ≤860px에서 `--sb-photo-w-sm`이 덮어 무효.
- `case.html`의 `--sidebar` ≤1100px 280px: 그 뒤의 `:root { --sidebar: 340px }`에 덮여 무효. 케이스는 332-a2-case 기준(>1000px 340px, 861–1000px 280px)만 둔다.

`--s`(로고 배율), `--i`(순서 등장 순번), `--ink-w`·`--ink-x`(탭 밑줄 위치)는 요소별·JS가 넣는 값이라 토큰 파일에 두지 않는다. 한 줄 소개 최대 폭(30ch/24ch), 케이스 기록표 키 열(96px), Skills 키 열(180px), 개인 프로젝트 번호 열(40px), 케이스 본문 폭(60ch), 404 본문 폭(52ch)은 한 곳에서만 쓰여 컴포넌트 값으로 둔다.

**브레이크포인트** (CSS 변수로 미디어 쿼리를 못 쓰므로 표로만 고정. 구현 시 이 값만 사용)

| 이름 | 조건 | 바뀌는 것 |
|---|---|---|
| wide | `min-width: 1101px` | 기본 |
| narrow-desktop | `max-width: 1100px` | 홈 사이드바 280px, 본문 패딩 `--sp-6`, 궤적 2열 |
| tight-desktop | `max-width: 1000px` | 탭 간격 `--sp-6`→`--sp-4` (32→16px), 케이스 사이드바 340→280px (3.3.2) |
| mobile | `max-width: 860px` / `min-width: 861px` | 사이드바가 상단 프로필로, 모바일 바·메뉴 시트, `--header-h` 52px, Contact 1열 |
| small | `max-width: 560px` | 행이 1열로, 궤적 세로, 숫자 표 2열, 번호 열 `--col-idx-sm` |
| cv-screen | `max-width: 720px` | CV 화면 보기에서만 1열 (333-a) |

### Motion

331-c 토큰. 이 외의 시간·easing 값은 쓰지 않는다.

| 토큰 | 값 | 용도 |
|---|---|---|
| `--dur` | 180ms | hover 색, 밑줄, chev 회전, 버튼 테두리 (`ease`) |
| `--ease-out` | `cubic-bezier(0.2, 0.7, 0.2, 1)` | 등장, 궤적 그리기, 탭 밑줄, 시트, 시트 backdrop |
| `--m-rise` | 8px | 섹션 등장 이동 거리 |
| `--m-rise-row` | 6px | 행 등장 이동 거리 |
| `--m-reveal` | 480ms | 섹션 fade/rise, 섹션당 1회 (세션 첫 방문만) |
| `--m-row` | 420ms | 행 하나의 fade/rise |
| `--m-stagger` | 60ms | 행 사이 지연 |
| `--m-draw-seg` | 260ms | 경력 궤적 한 구간 그리기 |
| ~~`--m-count`~~ | — | 삭제 (5.17 삭제, 11.9) |
| `--m-nav` | 260ms | 탭 밑줄 이동 |
| `--m-theme` | 320ms | 테마 크로스페이드 (View Transitions) |
| `--m-lang` | 240ms | 언어 전환 크로스페이드 (cross-document `@view-transition`) |
| `--m-sheet` | 300ms | 메뉴 시트 슬라이드 |

**순서와 계산**

| 항목 | 규칙 |
|---|---|
| 첫 행 지연 | `--m-reveal / 3` = 160ms 뒤 시작 |
| 행 지연 | `--m-reveal / 3 + --i × --m-stagger`, `--i`는 0~7 (8행째부터 7로 고정 → 최대 8단계) |
| 섹션 하나의 최대 길이 | 160 + 7×60 + 420 = 1000ms |
| 대상 행 | `.work > li`, `.lg > .lg-row`, `.pidx > li`, `.ledger > li`, `.drawers > details`, `.figs > .fig`, `.skills > div`, `.ct > *` |
| 등장 조건 | 처음 화면 아래에 있는 섹션만 `m-wait` (JS). 첫 화면과 JS 없는 페이지는 바로 완성 상태. 관찰 `rootMargin: 0px 0px -8% 0px` |
| 앵커 이동 | 탭·앵커로 들어온 섹션은 등장 효과를 건너뛴다 (decision-log 3.3 구현 시 처리) |
| 궤적 그리기 | 세션 첫 방문 로드 시 1회, 구간 `i`마다 `i × --m-draw-seg` 지연, 점은 같은 시점에 `scale(0.4)→1`. ≤560px는 세로(`scaleY`) |
| 카운트업 | `--m-count` 동안 ease-out cubic (`1-(1-p)^3`, JS). 진행 중 숫자는 `aria-hidden`, 최종값을 읽게 함 |
| 테마·언어 전환 | 전환 중에는 개별 색 transition을 끈다(`m-notx`) |
| 세션 재생 | 등장 모션(섹션·행 순서 등장, 궤적 그리기, 카운트업)은 세션의 첫 방문에만 재생한다. 첫 재생 시 `sessionStorage`에 플래그(예: `motion-played`)를 쓰고, 플래그가 있으면 같은 세션의 언어 전환·새로고침·다른 페이지에서 `m-wait`·`m-draw`·카운트업 없이 최종 상태로 그린다. `sessionStorage` 접근이 실패하면(try/catch) 재생한다. 탭 밑줄·시트·테마 전환·hover 같은 조작 반응 모션은 대상 아님 (11.5) |
| 인쇄 | 등장 상태를 강제로 완성 (`opacity: 1; transform: none`) |
| `prefers-reduced-motion: reduce` | 모든 transition·animation 끔, View Transitions 미사용, 카운트업 없이 최종값. `scroll-behavior: smooth`는 `no-preference`에서만 |

**정리 이력: 시안 값 → 확정 값 (Motion)** — 모션 값은 3.3.1 결정(331-c)이 우선한다. 332-a2는 메뉴 구성 결정이다.

| 대상 | 시안 값 | 확정 값 | 이유 |
|---|---|---|---|
| 탭 밑줄 | base: 탭별 `scaleX`, `--dur ease` / 332-a2: 미끄러지는 `.ink`, `--dur ease` | 미끄러지는 막대, `--m-nav` `--ease-out` | 331-c 채택 |
| 메뉴 시트 | base: `translateX(24px)` + fade, `--dur ease-out` | `translateX(100%)`, `--m-sheet` `--ease-out` | 331-c 채택 |
| 시트 backdrop | 키워드 `ease-out` | `--m-sheet` `--ease-out` | easing을 토큰 하나로 통일 |

시안 전용 `.m-replay` 버튼은 구현하지 않는다.

### Z-index

시안에서 쓰는 층은 상단 메뉴 하나뿐이다. 메뉴 시트는 `<dialog>`의 top layer라 z-index가 필요 없다.

| 토큰 | 값 | 용도 |
|---|---|---|
| `--z-header` | 10 | `.topbar` |
| `--z-skip` | 20 | 본문 바로가기 링크(포커스 시 상단 메뉴 위에 표시, 9장 접근성) |

`.m-replay`의 60은 시안 전용이라 제외.

### Print (CV)

333-a 전용 토큰. 화면 토큰과 섞지 않도록 `--cv-` 접두어.

| 토큰 | 값 | 용도 |
|---|---|---|
| `--cv-paper-w` | 210mm | A4 폭 (화면 미리보기) |
| `--cv-margin` | 15mm 16mm 16mm | `@page` 여백 (`@page`에서 변수 미해석이라 같은 값을 직접 한 번 더 씀) |
| `--cv-pad` | 15mm 16mm | 화면 미리보기 종이 패딩 |
| `--cv-base` | 13px (인쇄 8.4pt) | 기준 글자 크기 |
| `--cv-fs-name` / `--cv-fs-title` / `--cv-fs-meta` / `--cv-fs-label` | 2.1em / 1.08em / 0.84em / 0.76em | 이름 / 직함 / 메타 / 섹션 라벨 |
| `--cv-lh` / `--cv-lh-ko` | 1.5 / 1.62 | 행간 영문 / 국문 |
| `--cv-gutter` | 24mm | 섹션 라벨 열 |
| `--cv-date` | 28mm (인쇄 24mm) | 행 안 기간 열. 화면 13px에서 `2000, 2003 – 2006`이 한 줄에 들어가는 폭 (11.8) |
| `--cv-key` | 31mm | Skills 키 열 |
| `--cv-gap` | 5mm | 열 간격 |

쪽 하단 글자 7pt Geist Mono, 색 `#5f6a78`(= `--text-3` 라이트). 333-a 본문의 mm 단위 직접 값(2.6mm, 2.4mm 등)은 CV 컴포넌트 명세(10장)에서 다룬다.

### Naming rules

| 접두어 | 범주 | 예 |
|---|---|---|
| (없음) `--bg`, `--surface`, `--line*`, `--text*`, `--accent*`, `--chip`, `--focus`, `--scrim`, `--header-bg`, `--row-tint` | 색 (역할 이름, 색 이름 금지) | `--text-2` |
| `--font-` / `--fs-` / `--fw-` / `--lh-` / `--ls-` | 패밀리 / 크기 / 굵기 / 행간 / 자간 | `--fs-sm`, `--ls-title` |
| `-ko` 접미 | 국문 변형. 영문 토큰과 짝으로 둔다 | `--lh-body-ko` |
| `--sp-` | 간격 (숫자 단계, 사이 값은 `0`·`1h`) | `--sp-4`, `--sp-1h` |
| `--radius` | 모서리 (`-sm`, `-xs`, `-bar`, `-pill`) | `--radius-sm` |
| `--sb-`, `--sheet-`, `--row-`, `--col-`, `--logo-`, `--header-`, `--measure`, `--sidebar`, `--main` | 레이아웃 크기 (영역 이름) | `--col-idx` |
| `--ctl-`, `--icon`, `--dot`, `--halo`, `--focus-`, `--underline-` | 컨트롤·아이콘·장식 크기 | `--ctl-h` |
| `--dur`, `--ease-`, `--m-` | 모션 (기본 hover 시간 / easing / 모션 레이어) | `--m-stagger` |
| `--photo-`, `--logo-` (filter·op) | 이미지 처리 | `--logo-op-cur` |
| `--z-` | 쌓임 순서 | `--z-header` |
| `--cv-` | 인쇄 CV 전용 | `--cv-gutter` |

크기 단계는 `2xs < xs < sm < (기본) < md < lg < xl < 2xl` 순서를 따른다.

**새 토큰 추가 절차**
1. 같은 값이 컴포넌트 2곳 이상에 쓰이거나 테마·언어에 따라 바뀌면 토큰으로 만든다. 한 곳에만 쓰이는 값은 컴포넌트 명세에 둔다.
2. 이 장의 표에 이름·값(라이트/다크)·용도를 먼저 적고, 디자인 값 자체가 새로 생기면 시안을 제시해 선택받는다(규칙 1). 색이면 대비비를 다시 계산한다.
3. 그 뒤 `tokens.css`에 같은 이름·값으로 추가한다. 다크 값은 두 다크 블록에 모두 넣는다.

## 4. Layout & Breakpoints

출처: `g4/base.html`(홈 골격), `g4/332-a2.html`(상단 메뉴), `g4/332-a2-case.html`(케이스 스터디 골격, `case.html` 위에 얹은 변경), `g4/331-c.html`(등장 효과와 앵커), `g4/335-a.html`(404·푸터). 크기 값은 모두 3장 토큰 이름으로 적는다.

### 페이지 골격 (홈)

```html
<a class="skip" href="#main">…</a>          <!-- 본문 바로가기 (9장) -->
<div class="shell">
  <header class="topbar"><div class="bar">…</div></header>  <!-- 오른쪽 열 위 -->
  <aside class="sidebar">…</aside>          <!-- 왼쪽 열: 프로필 -->
  <main id="main">                           <!-- 오른쪽 열 -->
    <section class="card" id="about">…</section> … <section class="card" id="contact">…</section>
  </main>
  <footer class="foot-a">…</footer>          <!-- 오른쪽 열, main 아래 -->
</div>
<dialog class="sheet">…</dialog>             <!-- 모바일 메뉴 시트, top layer -->
```

- **DOM 순서는 내비게이션 먼저**(상단 메뉴 → 사이드바 → 본문, 11.7 사용자 결정). 보이는 배치는 그리드 자리 지정으로 시안과 같게 둔다. 시안의 `.col` 감싸개는 쓰지 않는다.

| 요소 | 규칙 |
|---|---|
| `.shell` | `display: grid; grid-template-columns: var(--sidebar) minmax(0, 1fr); grid-template-rows: calc(var(--header-h) + 1px) 1fr; min-height: 100vh; max-width: calc(var(--sidebar) + var(--main)); margin: 0 auto` |
| 중앙 정렬 | 넓은 화면에서 사이드바와 본문이 한 덩어리로 가운데 온다. 양옆 빈 곳은 `body`의 `--bg`. 최대 폭 = 320 + 960 = 1280px |
| `aside.sidebar` | `position: sticky; top: 0; height: 100vh; overflow-y: auto; border-right: 1px solid var(--line); padding: var(--sp-7) var(--sp-6); display: flex; flex-direction: column; gap: var(--sp-5)`. 홈 상단 패딩은 `--sb-home-top` (11.19). 바탕은 `--bg` (카드가 아님). 내부 → 5장 |
| 자리 지정 | `.sidebar`: `grid-column: 1; grid-row: 1 / -1`. `.topbar`: `grid-column: 2; grid-row: 1 / -1; align-self: start` (모든 행에 걸쳐야 sticky가 페이지 끝까지 유지된다. 첫 행이 바 높이 + 아래 선 1px을 비워 둔다). `main`: `grid-column: 2; grid-row: 2`. 오른쪽 열 요소는 `min-width: 0` (긴 내용이 그리드 열을 넓히지 않게) |
| `.topbar` | 오른쪽 열에 있다. 사이드바 위로 걸치지 않는다. `position: sticky; top: 0; z-index: var(--z-header); background: var(--header-bg); backdrop-filter: var(--header-blur); border-bottom: 1px solid var(--line)` |
| `.topbar .bar` | `max-width: var(--main); height: var(--header-h); padding: 0 var(--sp-7)`. 좌우 패딩은 항상 `main`의 좌우 패딩과 같게 둔다(탭 왼쪽 끝 = 카드 왼쪽 끝). 탭·토글 내부 → 5장 |
| `main` | `max-width: var(--main); width: 100%; padding: var(--sp-6) var(--sp-7) var(--sp-6)` (하단 `--sp-6`은 마지막 카드 → 푸터 간격) |
| 푸터 | `main` 바로 뒤(오른쪽 열, `main` 다음 행, contentinfo 랜드마크). 폭·좌우 패딩은 `main`과 같게, 아래 여백 `--sp-8`(본문 열 하단 여백). 별도 열·전폭 띠가 아니다 → 5.5 |

### 세로 리듬

| 대상 | >1100px | ≤1100px | ≤860px |
|---|---|---|---|
| `main` 패딩 (상 / 좌우 / 하) | `--sp-6` / `--sp-7` / `--sp-6` | `--sp-6` / `--sp-6` / `--sp-6` | `--sp-4` / `--sp-4` / `--sp-6` |
| 본문 열 하단 여백 (푸터 아래, 푸터 `padding-bottom`) | `--sp-8` | `--sp-8` | `--sp-8` |
| `.topbar .bar` 좌우 패딩 | `--sp-7` | `--sp-6` | `--sp-4` |
| 카드 안쪽 패딩 (`.card`) | `--sp-6` | `--sp-6` | `--sp-5` (상하) / `--sp-4` (좌우) |
| 카드 사이 (`.card` `margin-bottom`) | `--sp-5` | `--sp-5` | `--sp-4` |
| 섹션 머리 아래 (`.sec-head` `margin-bottom`) | `--sp-5` | `--sp-5` | `--sp-5` |
| 카드 안 큰 블록 사이 (궤적·Skills·원장 등 `margin-top`) | `--sp-6` | `--sp-6` | `--sp-6` |
| 마지막 카드 → 푸터 | `--sp-6` 한 번만: 마지막 카드 `margin-bottom: 0`, 푸터 `margin-top: 0`, 간격은 `main` 하단 패딩 | 같음 | 같음 |
| 사이드바 블록 사이 (`gap`) | `--sp-5` | `--sp-5` | 모바일 프로필 → 아래 표 |

- 리듬은 "카드 사이 < 카드 안쪽 패딩 < 본문 좌우 여백" 순서를 지킨다(24 < 32 < 48, 모바일 16 = 16 < 20).
- 본문 열 하단 여백은 모든 폭에서 `--sp-8`(64px), 마지막 카드 → 푸터는 `--sp-6`(32px) 한 번만 둔다. 두 여백을 겹쳐 더하지 않는다 (11.5. 시안은 ≤1100px에서 하단이 `--sp-6`으로 줄고 카드 간격 24 + 푸터 32 = 56px로 더해졌음).

### 카드형 섹션 컨테이너

| 규칙 | 값 |
|---|---|
| 마크업 | 홈 섹션 하나 = `<section class="card" id="…" aria-labelledby="h-…">` 하나. 첫 자식은 `.sec-head`(h2 + 선택 meta) → 5장 |
| 겉모양 | `background: var(--surface); border: 1px solid var(--line); border-radius: var(--radius)`. 그림자 없음 |
| 패딩·간격 | 위 "세로 리듬" 표 |
| 앵커 | `html`의 `scroll-padding-top`이 처리 (아래 "앵커 스크롤 오프셋") |
| 중첩 | 카드 안에 카드를 두지 않는다. 카드 안 구분은 헤어라인(`--line`, 강한 구분은 `--line-strong`)과 행 패딩으로만 한다 |
| 폭 | 카드는 `main` 폭을 꽉 채운다. 읽기 폭 제한은 카드가 아니라 안쪽 문단에 `--measure`/`--measure-sm`으로 건다 |
| 등장 효과 대상 | `main > section.card` (331-c, 3장 Motion) |

### 앵커 스크롤 오프셋

| 대상 | 값 | 출처 |
|---|---|---|
| `html` | `scroll-padding-top: calc(var(--header-h) + var(--sp-5))`. 홈 카드, IP 서랍 `.dr`, 케이스 문서 절 `.d-sec` 등 모든 앵커 대상에 한 번에 적용 | 11.5 (시안은 요소별 `scroll-margin-top`) |
| `html` | `scroll-behavior: smooth`는 `prefers-reduced-motion: no-preference`에서만 | base |

- 오프셋은 `--header-h`를 따라 자동으로 바뀐다: 데스크톱 56 + 24 = 80px, ≤860px 52 + 24 = 76px. 상단 메뉴가 모바일에서도 sticky이므로 같은 식을 쓴다.
- 시안은 요소별 `scroll-margin-top`(`.card`, `.dr`, `.d-sec`)을 쓰지만, 구현은 `html { scroll-padding-top }` 하나로 둔다. 결과 위치는 시안과 같고, 새 앵커 요소에 값을 붙이지 않아도 된다. 요소별 `scroll-margin-top`은 쓰지 않는다.
- 앵커·탭으로 들어온 섹션은 등장 효과(`m-wait`)를 건너뛴다 (decision-log 3.3 "구현 시 처리할 것"). 이동 직후 카드가 비어 보이지 않게 하기 위함 → 3장 Motion.

### 브레이크포인트

미디어 쿼리 값은 이 표의 값만 쓴다(3장 "브레이크포인트"와 같은 이름). 수집 범위: base, case, 332-a2, 332-a2-case, 331-c, 335-a의 모든 `@media`.

| 폭 | 범위 | 바뀌는 것 | 파일 |
|---|---|---|---|
| `min-width: 1101px` (wide) | 기본 | 기본 골격. `--sidebar` 320px (케이스 340px) | — |
| `max-width: 1100px` (narrow-desktop) | 861–1100 | 홈 `--sidebar` 280px · `main` 패딩 `--sp-6` 사방 · `.bar` 좌우 `--sp-6` · 궤적 4열→2열(→5장) · 케이스 `.doc` 패딩 `--sp-7`→`--sp-6` | base, case |
| `max-width: 1000px` (tight-desktop) | 861–1000 | 탭 간격 `--sp-6`→`--sp-3` (tasks 5.5.1, 바 패딩은 그대로) · 케이스 `--sidebar` 340→280px (탭 6개 + 토글이 들어가게) | 332-a2, 332-a2-case |
| `min-width: 861px` | 데스크톱 전체 | 사이드바 기록표형(사진 `--sb-photo-w`, 키-값 행, CV 자리) → 5장 · 케이스: 메뉴 시트 숨김, 사이드바 `top: 0` | base, case, 332-a2-case |
| `max-width: 860px` (mobile) | ≤860 | 2열 그리드 해제(아래 "모바일 골격") · `--header-h` 52px · 탭·토글 숨김, 이름 + 메뉴·언어 버튼 · 메뉴 시트 사용 · 카드 패딩·간격 축소 · 한 줄 소개 `--fs-xl` · Contact 2단→1열 · 케이스: 기록표 축약, 문서 끝 이전·다음 표시 | base, case, 332-a2-case |
| `max-width: 720px` (cv-screen) | ≤720 | CV 화면 보기만 1열 → 10장 | 333-a |
| `max-width: 560px` (small) | ≤560 | 행 그리드가 1열로(경력·강의·수상 기간 열, 특허·출판 연도 열, 원장, Skills, 서랍) · 대표작·개인 프로젝트 번호 열 `--col-idx-sm`, 화살표 숨김 · 궤적 세로 · 숫자 표 2열 · 로고 ×0.85 · 필터·선택 상자 전폭 · 케이스: `.d-sec` 번호 열 해제, 표가 쌓인 기록으로 · 404 바로가기 열 140→56px · 푸터 세로 쌓기 | base, case, 331-c, 335-a |

**기능 쿼리 (폭과 무관, 다른 장 담당)**

| 쿼리 | 용도 | 참조 |
|---|---|---|
| `prefers-color-scheme: dark` | 다크 토큰 | 3장 Color |
| `prefers-reduced-motion: reduce` / `no-preference` | 모션 끔 / smooth 스크롤·등장 효과 | 3장 Motion |
| `hover: hover` | 대표작 행 `--row-tint` hover (331-c) | 5장 |
| `print` | 등장 상태 강제 완성, CV | 10장 |

**구현 시 삭제**: base·332-a2의 `≤860px` `.tabs { overflow-x; mask-image; padding-right }` 규칙. 같은 구간에서 `.topbar nav`가 `display: none`이라 적용될 곳이 없다.

### 모바일 골격 (≤860px)

| 요소 | 규칙 |
|---|---|
| `.shell` | `display: flex; flex-direction: column` (그리드 해제, 중앙 정렬 폭 제한은 의미 없어짐) |
| `.topbar` | DOM 순서대로 사이드바 **위**에 온다(`align-self: stretch`로 전폭). sticky 유지. 내용: `.bar-id`(이름 / 현재 섹션) + 언어 버튼 + 메뉴 버튼 → 5장 |
| `aside.sidebar` | `position: static; height: auto; border-right: 0; border-bottom: 1px solid var(--line); padding: var(--sp-4) var(--sp-4) var(--sp-4)`. `display: grid; grid-template-columns: var(--sb-photo-w-sm) minmax(0, 1fr); gap: var(--sp-2) var(--sp-4)`. 연락처는 `grid-column: 1 / -1`로 아래 한 줄 → 5장 |
| `main` | 위 "세로 리듬" 표 |
| 메뉴 시트 | `<dialog>` 오른쪽에서 열림, 폭 `min(var(--sheet-w), 88vw)`, 높이 `100dvh` → 5장 |

### 와이어프레임

데스크톱 (≥1101px, 홈)

```
        |<------------------ max 1280 (sidebar 320 + main 960), 가운데 ------------------>|
        +---------------------+-----------------------------------------------------------+
        | aside.sidebar       | .topbar  sticky, h 56  [About Work Exp Personal Pub Cont] [EN|KO][◐]
        | sticky, 100vh       +-----------------------------------------------------------+
        | pad 48 / 32         |  main  pad 32 / 48 / 32                                   |
        |                     |  +-----------------------------------------------------+  |
        | [photo 132]         |  | .card #about        pad 32                           |  |
        | Name                |  |  SEC-HEAD                                            |  |
        | AI Engineer         |  |  …                                                   |  |
        | ─────────────────── |  +-----------------------------------------------------+  |
        | KEY  value          |            ↕ 24                                          |
        | KEY  value          |  +-----------------------------------------------------+  |
        | KEY  value          |  | .card #work                                          |  |
        | CV   Download PDF ↓ |  +-----------------------------------------------------+  |
        |                     |   …                                                       |
        |                     |  ─────────────────────────────────────── (↕ 32)          |
        |                     |  footer.foot-a  © · updated · source        top ↑         |
        |                     |   ↕ 64 (본문 열 하단 여백)                                |
        +---------------------+-----------------------------------------------------------+
```

모바일 (≤860px, 360px 기준)

```
+------------------------------------+
| .topbar sticky, h 52               |
| Name / Work            [KO] [≡]    |
+------------------------------------+
| aside.sidebar (static) pad 16      |
| [64] Name                          |
|      AI Engineer                   |
| ✉ mail   GitHub   LinkedIn        |
+------------------------------------+
| main pad 16 / 16 / 32              |
| +--------------------------------+ |
| | .card  pad 20 / 16             | |
| | SEC-HEAD                       | |
| | …                              | |
| +--------------------------------+ |
|            ↕ 16                    |
| +--------------------------------+ |
| | .card                          | |
| +--------------------------------+ |
| ────────────────────────────────── |
| footer (≤560px 세로 쌓기)          |
|            ↕ 64                    |
+------------------------------------+
```

### 360px 가로 스크롤 방지

| 규칙 | 적용 |
|---|---|
| 그리드 가변 열은 항상 `minmax(0, 1fr)` | `.shell`, 모든 행 그리드. `1fr` 단독 금지 |
| 그리드·플렉스 자식 중 글이 긴 것은 `min-width: 0` | 오른쪽 열 요소(`.topbar`, `main`), `.body`, `.bar-id`, `.topbar nav`, `.proj-meta .org`, `.fig`, `.pidx .acts` |
| 고정 폭 열은 ≤560px에서 해제하거나 줄인다 | `--row-when`, `--col-year`, `--col-year-wide`, Skills 180px → 1열 / `--col-idx` → `--col-idx-sm` / 404 바로가기 140 → 56px |
| 한 줄로 두는 긴 글은 말줄임 | `.contact .lbl`, `.bar-cur`, `.pn-t`, 사이드바 `.h`: `overflow: hidden; text-overflow: ellipsis; white-space: nowrap` |
| 국문 줄바꿈 | `html:lang(ko) body { word-break: keep-all; overflow-wrap: anywhere }` (keep-all이 긴 어절로 넘치지 않게 anywhere를 같이 둔다) |
| 가로 스크롤을 허용하는 곳은 요소 안에서만 | 탭 목록(`.tabs`)은 자기 안에서만 넘칠 수 있다(데스크톱 `overflow: visible`은 861–1000px 간격 축소로 보장). 페이지 전체에 넘치면 안 된다 |
| 뷰포트 폭 단위 | `100vw` 쓰지 않는다(스크롤바 폭만큼 넘침). 시트만 `88vw`를 `min()` 안에서 쓴다 |
| 절대 배치 숨김 요소 | `.sr-only`가 위치 기준 없이 절대 배치되어 넘칠 수 있음 → 9장 `.sr-only` 위치 버그에서 해결 (tasks 5.1 전역 스타일) |
| 검사 | 구현 후 360px에서 `document.documentElement.scrollWidth <= innerWidth`를 홈·케이스·404, 영문·국문, 메뉴 시트 열림/닫힘으로 확인 |

시안에서 확인이 필요한 곳: 케이스 아키텍처 표의 `.flow`(`white-space: nowrap`)는 ≤560px에서 표가 쌓인 기록으로 바뀐 뒤에도 nowrap이 남는다. 흐름 문구가 길면 360px에서 넘칠 수 있으므로 구현 시 실제 콘텐츠로 확인한다.

### 케이스 스터디 페이지 골격

골격(`.shell` 그리드, 중앙 정렬, sticky 사이드바, 오른쪽 열 상단 메뉴, 내비게이션 먼저인 DOM 순서)은 홈과 같다. 다른 점만 적는다.

| 항목 | 홈 | 케이스 스터디 (332-a2-case) |
|---|---|---|
| `--sidebar` | 320 / ≤1100: 280 | 340 / ≤1100: 280 (탭 6개 + 토글이 들어가게, 11.8) |
| 사이드바 내용 | 프로필 기록 | 프로젝트 기록표: `.who`(작은 사진 + 이름) → 경로(`← Selected Work` / `← 대표 프로젝트` + `01 / 05`) + 제목 h1 → `.rec`(키-값) → `.toc`(번호 목차) → `.side-foot`(이전·다음, `margin-top: auto`로 바닥에 붙음). 내부 → 5장 |
| 사이드바 패딩 (상/좌우/하) | `--sb-home-top` `--sp-6` `--sp-7` | `--sp-6` `--sp-6` `--sp-5` |
| 상단 메뉴 | 홈 섹션 탭 | 같은 탭 6개, Work 표시, 링크는 홈 섹션으로. 언어·테마 토글은 상단 메뉴에만 (사이드바에 없음) |
| `main` 내용 | 섹션별 카드 여러 개 | `article.card.doc` **하나**. 안에 요약(`.lede`) + 번호 붙은 절(`.d-sec`)들 |
| 카드 패딩 | `--sp-6` | `.doc` `--sp-7` / ≤1100: `--sp-6` / ≤860: `--sp-5` `--sp-4` |
| 절 구분 | 카드 사이 간격 | `.d-sec`: `padding: var(--sp-6) 0; border-top: 1px solid var(--line)`, `grid-template-columns: var(--col-idx) minmax(0, 1fr)` (≤560 1열) |
| 앵커 | `.card` | `.d-sec` (오프셋은 `html` 공통) |
| ≥861px 메뉴 시트 | 숨김(메뉴 버튼 없음) | `display: none` 명시 |

**케이스 모바일 (≤860px)**: 사이드바가 `display: block`이 되고 `.who`·`.toc`·`.side-foot`을 숨긴다. 경로·제목·기록표만 남고 자식 사이 `margin-top: var(--sp-4)`. 목차는 메뉴 시트로(맨 위 `← Work` + 절 목록), 이전·다음은 문서 끝 `.pn-end`로 옮긴다.

### 404 골격 (335-a)

| 항목 | 규칙 |
|---|---|
| 골격 | 홈과 같은 `.shell`. 사이드바 유지 |
| 상단 메뉴 | 탭(`nav`) 숨김, 토글만 오른쪽(`margin-left: auto`). 모바일은 홈과 같은 바 |
| `main` | 카드 하나(`article.card.nf`). 다른 섹션 없음. 푸터는 `main` 바로 뒤 |
| 카드 내용 | 코드 · 제목 · 설명(`max-width: 52ch`) · 버튼 · 섹션 바로가기 목록 → 5장 |
| 언어 | 경로(`/ko/`)로 판별 (decision-log 3.3) |
| 제목 단계 | 시안은 사이드바 이름이 h1, 404 제목이 h2. 구현은 404 제목을 h1, 사이드바 이름을 `p`로 낮춘다 → 6.5, 9장 제목 구조 |

시안의 `html[data-view="404"]`로 섹션을 숨기는 방식은 시안 전용이다. 구현은 404 페이지가 처음부터 카드 하나만 렌더한다.

### 확인할 점

- `aside.sidebar`·`.shell`·메뉴 시트 모두 `100dvh`(앞에 `100vh` 폴백). 11.7

## 5. Components

컴포넌트마다 **구조**(HTML 골격) / **토큰** / **상태** / **반응형** / **접근성** / **모션** / **콘텐츠 출처** 순서로 적는다. 값은 3장 토큰 이름으로만 쓰고, 토큰이 없는 값은 "컴포넌트 값"으로 표시한다. 출처 시안: 홈 `g4/base.html` + 3차 확정안(`331-c`, `332-a2`, `332-a2-case`, `335-a`). 클래스 이름은 시안 그대로이며 구현에서 바꿔도 된다(역할 대응만 유지).
5.1~5.12는 틀·내비게이션·기본 요소, 이후 번호는 콘텐츠 컴포넌트다.

공통 규칙

| 항목 | 규칙 |
|---|---|
| 포커스 | 전역 `:focus-visible { outline: var(--focus-w) solid var(--focus); outline-offset: var(--focus-offset); border-radius: var(--radius-xs) }`. 예외는 각 컴포넌트에 적는다 |
| hover 전환 | 색·테두리·밑줄은 `var(--dur) ease`. 다른 시간·easing 금지 |
| 테마·언어 전환 중 | 루트에 `m-notx`를 붙여 개별 transition을 끈다 (3장 Motion) |
| `prefers-reduced-motion: reduce` | 모든 transition·animation 끔. 아래 "모션" 줄은 `no-preference`일 때만 |
| 아이콘 | 모두 `aria-hidden="true"`. 의미는 옆 글자나 `aria-label`이 전달 (5.12) |
| UI 문구 | `src/i18n/`(메뉴·버튼·aria-label). 이력 내용은 `src/content/` |

### 5.1 Sidebar (프로필 기록표, 3.1.3 C)

**구조**

```html
<aside class="sidebar" aria-label="Profile">
  <img class="photo" src="/images/profile.jpg" alt="" width="132" height="165">
  <div>
    <h1 class="name">Kwang Myung Yu</h1>                    <!-- 404는 <p class="name"> (nameTag="p", 6.5) -->
    <p class="headline">AI Engineer</p>
  </div>
  <ul class="contact" id="side-contact">                    <!-- id: Contact 섹션(#contact)과 충돌 방지 -->
    <li class="em"><span class="k" aria-hidden="true">Email</span><a class="v" href="mailto:…">{icon mail}<span class="lbl">sguys99@naver.com</span></a></li>
    <li><span class="k" aria-hidden="true">GitHub</span><a class="v" href="…">{icon gh}<span class="lbl">GitHub</span><span class="h">github.com/sguys99</span></a></li>
    <li><span class="k" aria-hidden="true">LinkedIn</span><a class="v" href="…">{icon in}<span class="lbl">LinkedIn</span><span class="h">in/kmyu99</span></a></li>
    <li class="cv"><span class="k" aria-hidden="true">CV</span><a class="v" href="/cv/kwang-myung-yu-cv.pdf" download aria-label="Download PDF (CV)">Download PDF {icon download sm}</a></li>   <!-- ≤860 숨김, 메뉴 시트(5.3)가 대신 -->
  </ul>
</aside>
```

**토큰 (≥861px)**

| 요소 | 속성 → 토큰 |
|---|---|
| `aside.sidebar` | `position: sticky; top: 0; height: 100vh; overflow-y: auto`, 폭 `--sidebar`, 홈 패딩 `--sb-home-top` `--sp-6` `--sp-7`, 세로 간격 `--sp-5`, 오른쪽 선 1px `--line`, 바탕 `--bg` |
| `.photo` | 폭 `--sb-photo-w`, `aspect-ratio: 4/5; object-fit: cover`, 모서리 `--radius-sm`, 테두리 1px `--photo-ring`, 바탕 `--chip`, `filter: var(--photo-filter)` |
| `.name` | `--font-display`, `--fs-xl`, `--fw-name`, `--ls-name`, 행간 1.25(컴포넌트 값) |
| `.headline` | `--accent`, `--fw-medium`, `--fs-md`, 위 여백 `--sp-1` |
| 기록표 `ul` | 위 선 1px `--line-strong`, 행 `grid: var(--sb-key) 1fr`, 열 간격 `--sp-3`, 행 패딩 `--sp-3` 0, 행 아래 선 1px `--line`, `align-items: baseline` |
| `.k` | `--fs-2xs`, `--fw-strong`, `--ls-label`, 대문자, `--text-3`. 국문 `--fs-xs` + `--ls-label-ko` |
| `.v` | `--fs-sm`, `--text`, `--lh-row`. GitHub·LinkedIn은 `.h`(주소 축약)만 보이고 넘치면 말줄임 |
| 기록표 링크 | 밑줄 `--line-strong`, `text-underline-offset: var(--underline-offset)` |
| CV 행 `li.cv` | 기록표의 마지막 행(B안, 11.8 사용자 결정). 키 `CV`, 값 링크 "Download PDF / PDF 다운로드" + 다운로드 아이콘 `sm`(`inline-flex`, 간격 `--sp-1`). 모양은 다른 기록표 링크와 같음(밑줄 `--line-strong`, hover `--accent`) |
| 행 구성 | Email · GitHub · LinkedIn · CV. 현재 소속(Now) 행과 `.role`은 두지 않는다(11.8 사용자 결정). 현재 소속은 홈 Experience(현재 표시)와 JSON-LD `worksFor`에 남는다 |

**상태**

| 상태 | 처리 |
|---|---|
| 링크 hover | 글자·밑줄 `--accent` |
| focus-visible | 전역 링 |
| CV 링크 | 현재 언어 PDF(6.1)로 `href` + `download`. 키가 `aria-hidden`이라 링크 이름은 `aria-label` "Download PDF (CV) / PDF 다운로드 (CV)" (보이는 글자를 앞에, WCAG 2.5.3, 11.8 2026-11-12). 모양은 기록표 행(B안, 시안 `docs/design-drafts/g5/cv-button/`, 11.8 사용자 결정) |

**반응형**

| 폭 | 동작 |
|---|---|
| ≤1100 | `--sidebar` 280px |
| ≤860 | 고정 해제(`position: static; height: auto`), 상단 프로필로 전환: 모바일 바(5.3) 아래, 아래 선 1px `--line`, 패딩 `--sp-4`, `grid: var(--sb-photo-w-sm) 1fr`, 간격 `--sp-2` `--sp-4`. 사진 `--sb-photo-w-sm`·모서리 `--radius`. 이름 `--fs-lg`, 직함 `--fs-sm`. 기록표 대신 아이콘 + 글자 한 줄(`flex-wrap`, 간격 `--sp-2` `--sp-4`, 위 선 `--line`, 패딩 위 `--sp-3`), 글자 `--fs-sm` `--text-2`, hover `--accent`. 키·CV 행 숨김(CV는 메뉴 시트 5.3에 있음). 소속 줄(`.role`) 없음(11.8 사용자 결정) |
| ≤560 | 이메일 라벨 `max-width: 100%` (긴 주소 줄바꿈 대비) |

**접근성**
- 이름 `h1`은 홈의 유일한 h1. 404는 `nameTag="p"`로 `p`(6.5 제목 단계, `Shell.astro`가 넘김). 사이드바는 `aside` + `aria-label`(국문 "프로필").
- **시안 버그**: ≥861에서 GitHub·LinkedIn 링크의 이름이 사라진다(`.lbl`은 `display: none`, `.h`·`.k`는 `aria-hidden`). 구현 시 `.h`의 `aria-hidden`을 빼거나 링크에 `aria-label="GitHub: github.com/sguys99"`를 준다.
- 사진은 바로 옆에 이름 h1이 있어 시안대로 `alt=""`(장식)로 둔다. [구현 기본값] 사진이 단독으로 쓰이는 곳(OG 등)은 해당 없음.
- 외부 링크는 시안대로 같은 탭에서 열고 `rel="noopener"`.

**모션**: hover 색만 (`--dur`). 등장 효과 없음 (첫 화면).
**콘텐츠 출처**: 이름·직함·연락처 = `src/content/profile`. 키 라벨(Email/CV)·CV 문구 = `src/i18n`. GitHub·LinkedIn 축약 주소는 URL에서 계산.

### 5.2 Top navigation (332-a2, 케이스 변형 332-a2-case)

**구조 (홈)**

```html
<header class="topbar">
  <div class="bar">
    <a class="bar-id" href="#about">…</a>                    <!-- 5.3, ≤860에서만 -->
    <nav aria-label="Sections">
      <ul class="tabs" data-nav>
        <li><a href="#about" data-for="about">About</a></li>
        <li><a href="#work" data-for="work">Work</a></li>
        <li><a href="#experience" data-for="experience teaching awards">Experience</a></li>
        <li><a href="#personal" data-for="personal">Personal</a></li>
        <li><a href="#ip" data-for="ip">Publications</a></li>
        <li><a href="#contact" data-for="contact">Contact</a></li>
      </ul>
      <span class="ink" aria-hidden="true"></span>
    </nav>
    <div class="controls">{5.4 언어 전환}{5.4 테마 전환}</div>
    {5.3 lang-btn, menu-btn}                                    <!-- ≤860에서만 -->
  </div>
</header>
```

**탭 문구**

| 탭 | 영문 | 국문 | 앵커 | 현재 표시되는 섹션(`data-for`) |
|---|---|---|---|---|
| 1 | About | 소개 | `#about` | about |
| 2 | Work | 대표 프로젝트 | `#work` | work (전체 프로젝트 원장 포함) |
| 3 | Experience | 경력 | `#experience` | experience, teaching, awards |
| 4 | Personal | 개인 프로젝트 | `#personal` | personal |
| 5 | Publications | 지식재산과 출판물 | `#ip` | ip |
| 6 | Contact | 연락처 | `#contact` | contact |

**토큰**

| 요소 | 속성 → 토큰 |
|---|---|
| `.topbar` | `position: sticky; top: 0; z-index: var(--z-header)`, 바탕 `--header-bg`, `backdrop-filter: var(--header-blur)`, 아래 선 1px `--line` |
| `.bar` | 높이 `--header-h`, 최대 폭 `--main`, 좌우 패딩 `--sp-7`, 간격 `--sp-4`, `align-items: center` |
| `nav` | `flex: 1; min-width: 0; align-self: stretch; position: relative` |
| `.tabs` | 간격 `--sp-6`, `overflow: visible` |
| `.tabs a` | `--fs-sm`, `--fw-medium`, `--text-3`, 밑줄 없음, 높이는 바 전체(`align-self: stretch`) |
| `.ink` (현재 막대) | 하나뿐인 막대. `position: absolute; bottom: -1px`(바 아래 선 위에 겹침), 높이 `--focus-w`, 색 `--accent`, 모서리 `var(--radius-bar) var(--radius-bar) 0 0`, 위치·폭은 JS가 `--ink-x`·`--ink-w`로 넣음 |
| hover 선 (`a::before`) | 탭 아래 1px `--line-strong`, `opacity` 0→1 |

**상태**

| 상태 | 처리 |
|---|---|
| 기본 | `--text-3` |
| hover | 글자 `--text`, 아래 1px `--line-strong` 선 (현재 탭에는 안 그림) |
| current | `aria-current="true"`, 글자 `--text`, `.ink`가 그 탭 아래로 이동. 아닌 탭은 속성을 지운다 |
| focus-visible | 링을 안쪽으로: `outline-offset: -6px`(컴포넌트 값, 바 높이 안에 링이 들어가게) |

**현재 섹션 판정 (scroll-spy, 332-a2)**

| 규칙 | 값 |
|---|---|
| 판정선 | 상단 메뉴 아래 + 화면 높이 25%. 위쪽 끝이 판정선을 지난 마지막 섹션이 현재 |
| 페이지 끝 | 끝까지 스크롤하면 마지막 섹션(Contact) |
| 탭 클릭 후 | 클릭한 섹션을 고정(hold). `wheel`·`touchstart`·`keydown`이 오면 해제 (짧은 Awards가 덮어쓰이지 않게) |
| 갱신 | `scroll`(rAF로 묶음), `resize`, `load` |
| 막대 재측정 | `ResizeObserver`(탭 목록), 글꼴 로드 후, 언어별 문구 길이 차이 |
| 앵커 이동 | 오프셋은 `html { scroll-padding-top }` (4장 앵커 스크롤 오프셋). 앵커로 들어온 섹션은 등장 효과를 건너뜀 (3장 Motion) |

**반응형**

| 폭 | 동작 |
|---|---|
| ≤1100 | 바 좌우 패딩 `--sp-6` |
| ≤1000 (861~1000) | 탭 간격 `--sp-6` → `--sp-3` (6탭 + 전환 버튼이 한 줄에 들어가게, 3.3.2). 바 좌우 패딩은 `--sp-6` 유지(탭·컨트롤 끝이 카드 끝과 맞음). 시안 값 `--sp-4`는 861px 영문에서 탭 목록이 nav를 11px 넘쳤다 (tasks 5.5.1) |
| ≤860 | `nav`·`.controls` 숨김 → 5.3 모바일 바. `--header-h` 52px, 바 패딩 `--sp-4`, 간격 `--sp-3`, 상단 메뉴가 사이드바 위 (DOM 순서 그대로, 4장 모바일 골격) |

- 구현 시 삭제: base의 ≤860 `.tabs` 가로 스크롤·`mask-image`(그 폭에서 `nav`가 숨겨져 무효)와 탭별 `::after scaleX` 밑줄(`.ink`로 대체).

**접근성**
- `nav`에 `aria-label`("Sections" / "섹션"). 케이스 시안은 JS로 넣지만(`data-ui-label`) 구현은 빌드 시 정적으로 넣는다.
- JS 없음: 탭은 앵커로 동작하고 `.ink`는 폭 0(현재 표시 없음). 허용.
- 본문 바로가기 링크: 시안에 없음. 9장 "본문 바로가기" [구현 기본값]을 따른다: `<body>` 첫 요소, 포커스 시 `z-index: var(--z-skip)`로 상단 메뉴 위 왼쪽 위에 보이고, 바탕 `--surface`·테두리 `--line`·모서리 `--radius-xs`.
- "상단 메뉴 위쪽의 정체 모를 흔적"(decision-log 3.3): `332-a2-desktop-light-en.png` 상단 About~Experience 위에 흐린 사각형이 보인다. 반투명 바(`--header-bg` 90%) 뒤로 비친 본문으로 추정. 구현 후 브라우저에서 확인.

**모션 (331-c)**: `.ink` 이동 `transform`·`width` `var(--m-nav) var(--ease-out)`. 첫 배치는 transition 없이(`ready` 클래스를 2프레임 뒤에 붙임). hover 선·글자색 `--dur`. 모션 줄이기: 막대가 즉시 이동.

**케이스 스터디 변형 (332-a2-case)**

| 항목 | 홈과 다른 점 |
|---|---|
| 표시 | 데스크톱에도 상단 메뉴를 보인다 (3.2.3 C에서는 숨김이었음) |
| 탭 링크 | 홈 섹션으로 이동: 영문 `/#about`…, 국문 `/ko/#about`… |
| current | 항상 Work에 `aria-current="true"` 고정, `.ink`는 Work 아래 정지 (scroll-spy 없음, 재측정만) |
| 전환 버튼 | 언어·테마를 상단 메뉴 `.controls`로 (기록표 하단 `.side-foot`에서 뺌) |
| 사이드바 | 케이스 기록표 `--sidebar` 340px, ≤1100에서 280px (3장 Layout, 11.8) |
| 모바일 바 | `.bar-id`는 홈 `#work`로, `.bar-cur`는 현재 케이스 섹션 이름 |
| 메뉴 시트 | 그룹 없음. 첫 행 "← Selected Work / ← 대표 프로젝트"(홈 `#work`) + 케이스 섹션 목록 |

### 5.3 Mobile bar + menu sheet (3.1.6 C + 332-a2, ≤860)

**구조**

```html
<!-- .topbar .bar 안 (5.2와 같은 header) -->
<a class="bar-id" href="#about"><span class="bar-name">Kwang Myung Yu</span><span class="bar-cur">Experience</span></a>
<a class="icon-btn lang-btn" href="/ko/" lang="ko" hreflang="ko" aria-label="KO, 한국어로 보기">KO</a>
<button class="icon-btn menu-btn" aria-haspopup="dialog" aria-expanded="false" aria-controls="sheet" aria-label="Open menu">{icon menu}</button>

<dialog class="sheet" id="sheet" aria-labelledby="sheet-title">
  <div class="sheet-in">
    <div class="sheet-head"><h2 id="sheet-title">Menu</h2><button class="icon-btn" aria-label="Close menu">{icon close}</button></div>
    <nav aria-label="Sections"><ul class="sheet-nav grouped" data-nav>
      <li><a href="#about" data-for="about">About</a></li> …
      <li><a href="#experience" data-for="experience teaching awards">Experience</a>
        <ul class="sheet-sub"><li><a href="#experience">Experience</a></li><li><a href="#teaching">Teaching, Books & Advisory</a></li><li><a href="#awards">Awards</a></li></ul></li>
      …
    </ul></nav>
    <ul class="contact">{mail, GitHub, LinkedIn, CV: 아이콘 + 글자}</ul>   <!-- CV = "Download CV (PDF)", 현재 언어 PDF, download -->
    <div class="sheet-prefs">
      <div><span class="sheet-label">Language</span>{5.4 언어 전환}</div>
      <div><span class="sheet-label">Theme</span>{5.4 테마 전환}</div>
    </div>
  </div>
</dialog>
```

**토큰**

| 요소 | 속성 → 토큰 |
|---|---|
| `.bar-id` | `flex: 1; min-width: 0; white-space: nowrap`, 간격 `--sp-2`, 밑줄 없음 |
| `.bar-name` | `--fs-md`, `--fw-strong`, 자간 -0.01em(컴포넌트 값) |
| `.bar-cur` | `--fs-sm`, `--text-3`, 말줄임. 앞에 `/` 구분자(`--line-strong`, 오른쪽 `--sp-2`) |
| `.lang-btn` | `.icon-btn`(5.6)에 폭 auto, 좌우 패딩 `--sp-3`, `--font-meta` `--fs-xs` `--fw-medium` `--ls-label-ko`. 이름 `aria-label`은 보이는 글자를 앞에 "KO, 한국어로 보기" / "EN, View in English" (WCAG 2.5.3, 11.8 2026-11-12) |
| `.sheet` | 오른쪽 붙임(`margin-left: auto`), 폭 `min(var(--sheet-w), 88vw)`, 높이 `100dvh`, 바탕 `--surface`, 왼쪽 선 1px `--line`, `::backdrop` `--scrim` |
| `.sheet-in` | 세로 flex, 간격 `--sp-6`, 패딩 `--sp-3` `--sp-5` `--sp-6` |
| `.sheet-head` | 높이 `--header-h`, 양 끝 정렬 |
| `.sheet-head h2`, `.sheet-label` | `--fs-xs`, `--fw-strong`, `--ls-label`, 대문자, `--text-3`. 국문 `--fs-sm` + `--ls-label-ko` |
| `.sheet-nav` | 위 선 1px `--line`, 그룹 행마다 아래 선 1px `--line` |
| 그룹 행 `> li > a` | `--fs-lg`, `--fw-medium`, `--text-2`, 패딩 `--sp-3` 0, 오른쪽 끝에 현재 점 `--dot` |
| `.sheet-sub` | 왼쪽 선 1px `--line`, 패딩 0 0 `--sp-3` `--sp-4`, 위 여백 `calc(-1 * var(--sp-2))` |
| 하위 행 `a` | `--fs-sm`, `--fw-regular`, 자간 0, `--text-3`, 패딩 `--sp-1` 0, 오른쪽 끝에 현재 점 `--dot` (그룹 행 점과 같은 세로 줄) |
| `.contact` (시트) | 아이콘 + 글자, 세로 간격 `--sp-3`. 마지막 줄 CV: 다운로드 아이콘 + "Download CV (PDF) / CV 다운로드 (PDF)", 현재 언어 PDF(6.1) `download` (11.8 사용자 결정. ≤860에서 사이드바 CV 행을 숨기므로 모바일의 CV 자리). 공통 영역이라 404·케이스 스터디 시트에도 같이 나온다(연락처와 같은 사이트 공통 항목) |
| `.sheet-prefs` | `margin-top: auto`(바닥 고정), 위 선 1px `--line`, 패딩 위 `--sp-4`, 행 간격 `--sp-3`, 행은 라벨 ↔ 컨트롤 양 끝 정렬 |

- base의 평면 목록은 시트 항목에 `--fs-xl`을 썼다. 확정안 332-a2는 그룹 목록이라 그룹 행 `--fs-lg`, 하위 행 `--fs-sm`을 쓴다 (3장 Typography `--fs-xl` 주석과 같음).

**상태**

| 대상 | 상태 | 처리 |
|---|---|---|
| 그룹 행 | current | `aria-current="true"`, 글자 `--text`, 오른쪽 점 `--accent` (`--radius-pill`) |
| 그룹 행 (하위 있음) | current | 글자만 `--text`, 점은 하위 행이 대신하므로 투명 |
| 하위 행 | current | 글자 `--accent` + 오른쪽 점 `--accent` (색만으로 구분하지 않게, 11.8 2026-11-12) |
| `.bar-cur` | — | 현재 섹션 이름(탭 이름이 아니라 섹션 이름: "Teaching, Books & Advisory" 등) |
| `menu-btn` | open | `aria-expanded="true"`, 닫히면 `false` (`close` 이벤트) |
| 시트 행 | hover / focus-visible | hover 색 규칙 없음(시안). 포커스는 전역 링 |

**동작**
- 열기: `menu-btn` → `sheet.showModal()`. 배경은 inert, 포커스는 시트 안, Esc로 닫힘 (네이티브 `<dialog>`).
- 닫기: 닫기 버튼, backdrop 클릭(`e.target === sheet`), 시트 안 섹션 링크 클릭.
- [구현 기본값] 시트가 열린 채 861px 이상으로 넓어지면 닫는다 (`matchMedia` 변경 시 `close()`). 시안에 처리 없음.

**반응형**: 861px 이상에서는 `.bar-id`, `.lang-btn`, `.menu-btn`, 시트 모두 숨김. 360px에서 바 = 이름 + 현재 섹션(말줄임) + 언어 + 메뉴, 가로 스크롤 없음.

**접근성**: 메뉴 버튼·닫기 버튼 `aria-label` ("Open menu / 메뉴 열기", "Close menu / 메뉴 닫기"). 시트 `aria-labelledby` = 제목. 시트 안 `nav`에도 `aria-label`. 언어 버튼은 다른 언어 이름을 읽게 하고 `lang`을 그 언어로 둔다.

**모션 (331-c)**: 시트 `translateX(100%)→0` `var(--m-sheet) var(--ease-out)`, backdrop fade `var(--m-sheet) var(--ease-out)` (base의 `translateX(24px)`+fade, 키워드 `ease-out`은 쓰지 않음). 모션 줄이기: 즉시 표시.

### 5.4 Language switch & Theme toggle

**언어 전환 (세그먼트, `.seg`)**

```html
<div class="seg" role="group" aria-label="Language">
  <a href="/" lang="en" hreflang="en" aria-current="true">EN</a>
  <a href="/ko/" lang="ko" hreflang="ko">KO</a>
</div>
```

- 시안은 같은 페이지를 다시 그리는 `<button aria-pressed>`다. 실제 사이트는 `/`와 `/ko/`가 별개 페이지라 **링크**로 바꾼다. 현재 언어 표시는 `aria-current="true"`, 이동 대상은 같은 경로의 상대 언어 페이지(케이스 스터디는 같은 slug, 404는 언어 홈).
- 같은 `.seg` 모양을 개인 프로젝트 상태 필터(`aria-pressed` 버튼)도 쓴다. 필터 동작은 해당 콘텐츠 컴포넌트 명세를 따른다.

| 요소 | 속성 → 토큰 |
|---|---|
| `.seg` | `inline-flex`, 테두리 1px `--line`, 모서리 `--radius-pill`, 안쪽 여백 2px(컴포넌트 값), 바탕 `--surface` |
| 항목 | `--fs-xs`, `--fw-medium`, `--ls-label-ko`, `--text-3`, 언어 링크(`[hreflang]`)는 `--font-meta`(EN·KO 같은 서체, 모바일 `.lang-btn`과 같음, 11.8 2026-11-12), 패딩 `--sp-1` 10px(컴포넌트 값), 최소 높이 `--ctl-h-sm`, 모서리 `--radius-pill` |
| 선택됨 (`aria-current` / `aria-pressed="true"`) | 바탕 `--accent-soft`, 글자 `--accent`, 안쪽 테두리 1px `--accent`(`box-shadow: inset 0 0 0 1px`, 색만으로 구분하지 않게, 11.8 2026-11-12) |

**테마 전환**

```html
<button type="button" class="icon-btn" id="theme" aria-label="Toggle dark mode">
  <svg class="i-moon" …/><svg class="i-sun" …/>
</button>
```

| 항목 | 규칙 |
|---|---|
| 기본값 | 시스템 설정(`prefers-color-scheme`). 수동 전환은 기억 (G1 결정). `localStorage`에 `light`/`dark` 저장, `<head>` 인라인 스크립트로 첫 페인트 전에 `data-theme` 적용(시안은 같은 방식을 URL 인자로 대신함) |
| 아이콘 | 라이트에서 달(→ 다크로), 다크에서 해. 시안 CSS는 `data-theme`이 있을 때만 하나를 숨겨, 속성이 없으면 둘 다 보인다. 구현은 `data-theme`을 항상 넣거나 `prefers-color-scheme`에도 같은 숨김 규칙을 둔다 |
| 이름 | `aria-label` "Toggle dark mode / 다크 모드 전환" (고정). `aria-pressed`를 다크일 때 `true`로 두어 현재 상태를 읽게 한다 (시안에 없음, 8장) |
| 모양 | `.icon-btn` (5.6) |

**접근성**: 세그먼트 `role="group"` + `aria-label`("Language / 언어"). 각 언어 항목에 `lang`(EN은 `en`, KO는 `ko`) — 화면 읽기 프로그램이 올바른 발음으로 읽게. 키보드는 Tab으로 각 항목.
**모션 (331-c)**: 테마 = View Transitions 크로스페이드 `--m-theme`(`data-vt="theme"`), 언어 = 문서 간 `@view-transition { navigation: auto }` `--m-lang`(`global.css`, `no-preference` 안). 크로스페이드는 **언어가 바뀌는 이동에만**: `Base.astro` 머리 인라인 스크립트가 `pagereveal`에서 이전 주소(`navigation.activation.from`)와 현재 주소의 언어(`/ko/` 시작 여부)가 같으면 `skipTransition()` — 홈 → 케이스 같은 같은 언어 이동은 즉시. 뒤로 가기로 언어가 바뀌어도 크로스페이드. 지원하지 않는 브라우저(Navigation API 없음 포함)와 모션 줄이기에서는 즉시 바뀜. 세그먼트 바탕·글자·안쪽 테두리 `--dur`.
**콘텐츠 출처**: 라벨·aria-label = `src/i18n`.

### 5.5 Footer (335-a 콜로폰 한 줄)

**구조**

```html
<footer class="foot">
  <p>© <span class="num">2026</span> Kwang Myung Yu</p>
  <ul>
    <li>Last updated <time datetime="2026-11-10" class="num">Nov 10, 2026</time></li>
    <li><a href="https://github.com/sguys99/sguys99.github.io" rel="noopener">Site source</a></li>
    <li><a href="#main">Back to top ↑</a></li>
  </ul>
</footer>
```

| 요소 | 속성 → 토큰 |
|---|---|
| `footer` | `--font-meta`, `--fs-xs`, `--text-3`. `flex-wrap`, 양 끝 정렬, `align-items: baseline`, 간격 `--sp-2` `--sp-5`, 위 여백 없음(간격은 `main` 하단 패딩 `--sp-6`), 패딩 `--sp-4` `--sp-1` `--sp-8`(아래 = 본문 열 하단 여백), 좌우는 `main`과 같게, 위 헤어라인 1px `--line` |
| `ul` | `flex-wrap`, 간격 `--sp-2` `--sp-5`, 목록 기호 없음 |
| 링크 | `--text-2`, 밑줄 `--line-strong`, `--underline-offset`. hover 글자·밑줄 `--accent` |

| 항목 | 규칙 |
|---|---|
| 연도 | 최종 수정일의 연도 |
| 최종 수정일 | 빌드 시 `git log -1 --format=%cs -- src/content`. git이나 이력이 없으면 빌드 날짜(UTC)로 대신하고 빌드는 실패하지 않는다. 영문 `Nov 10, 2026`, 국문 `2026.11.10`, `<time datetime>`. 시안의 "sample date / 예시 날짜" 배지는 시안 전용이라 넣지 않음 |
| 국문 | "최종 수정", "사이트 소스", "맨 위로" (용어집 등록 → tasks 5.7) |
| 위치 | `main` 바로 뒤 (홈·404·케이스 스터디 공통, 6.3). 화면에서는 마지막 카드 아래에 이어져 보인다 |

**반응형**: ≤560에서 세로 1열(`flex-direction: column`).
**접근성**: 시안은 `footer`가 `<main>` 안에 있어 contentinfo 랜드마크가 되지 않는다. 구현은 `<main>` 바로 뒤(본문 열 안)로 옮긴다 (11.5). "Back to top"은 `#main`으로 이동하므로 `<main id="main" tabindex="-1">`로 포커스도 옮긴다. `↑`는 장식이라 `aria-hidden` span으로.
**모션**: hover 색만.
**콘텐츠 출처**: 이름 = `profile`, 저장소 주소·문구 = `src/i18n`/사이트 설정, 날짜 = 빌드.

### 5.6 Buttons & links

**링크**

| 종류 | 클래스 (시안) | 토큰 | hover |
|---|---|---|---|
| 본문 외부 링크 | `.ext` | 글자 상속, 밑줄 `--line-strong`, `--underline-offset`, 뒤에 외부 아이콘 `--icon-xs`(왼쪽 `--sp-1`, `vertical-align: -1px`, `--icon-stroke-sm`) | 글자·밑줄 `--accent` |
| 메타 링크 (DOI 등) | `.it .mt a` | `--accent`, `--font-meta`, 밑줄 투명, `overflow-wrap: anywhere` | 밑줄 `currentColor` |
| 사이드바 기록 링크 | 5.1 | `--text`, 밑줄 `--line-strong` | `--accent` |
| 머리 링크 (GitHub 주소) | `.pp-head-link` | `--font-meta`, `--fs-xs`, `--text-3`, 밑줄 `--line-strong` | `--accent` |
| 이메일 강조 | `.mail` | `--fs-lg`, `--fw-medium`, `--accent`, 밑줄 `--line-strong`, `--underline-offset`(시안 4px → 3px 확정) | 밑줄 `--accent` |
| 아이콘 + 글자 링크 | `.links a`, 모바일 `.contact a` | 아이콘 `--icon`, 간격 `--sp-2`, `--fs-sm`, `--text-2`, 밑줄 없음 | `--accent` |
| 글자 버튼 | `.linkish` (Clear filters) | `<button>`, `--fs-sm`, `--accent`, 밑줄, `--underline-offset` | — |
| 푸터 링크 | 5.5 | | |

- 외부 링크는 모두 `rel="noopener"`, 같은 탭 (시안에 `target` 없음).

**버튼·칩**

| 종류 | 클래스 | 크기 | 토큰 | hover | 사용처 |
|---|---|---|---|---|---|
| 아이콘 버튼 | `.icon-btn` | `--ctl-h-lg` 정사각 (시안 34px → 36px 확정) | 테두리 1px `--line`, `--radius-pill`, 바탕 `--surface`, 아이콘 `--icon` `--icon-stroke`, `--text-2` | 아이콘 `--accent`, 테두리 `--line-strong` | 테마, 메뉴, 시트 닫기, 모바일 언어 |
| 칩 링크 | `.chip-lnk` | 최소 높이 `--ctl-h` (시안 30px → 32px) | 패딩 0 `--sp-3`, 테두리 1px `--line`, `--radius-pill`, `--font-meta` `--fs-xs` `--text-2`, 아이콘 `--icon-sm`(시안 13px → 14px) `--icon-stroke-sm`, 간격 `--sp-1h` | 글자·테두리 `--accent` | 개인 프로젝트 웹사이트와 저장소 |
| 펼침 버튼 | `.toggle-all` | 패딩 6px 14px(컴포넌트 값) | `--fs-sm` `--fw-medium` `--text-2`, 바탕 없음, 테두리 1px `--line`, `--radius-pill`, 위 여백 `--sp-4` | 글자 `--accent`, 테두리 `--line-strong` | 전체 프로젝트·개인 프로젝트 "모두 보기" (5.9) |
| 복사 버튼 | `.copy` | 5.8 | | | Contact |
| 404 버튼 (보조) | `.btn` | 최소 높이 `--ctl-h-lg` | 패딩 0 `--sp-4`, 테두리 1px `--line`, `--radius-pill`, `--fs-sm` `--fw-medium` `--text-2`, 아이콘 `--icon-sm`, 간격 `--sp-1h` | 글자 `--accent`, 테두리 `--line-strong` | 404 "한국어 홈 / English home" |
| 404 버튼 (주) | `.btn.pri` | 같음 | 바탕 `--accent-soft`, 테두리 투명, 글자 `--accent`, 뒤에 화살표 아이콘 | (같은 규칙) | 404 "Go to home / 홈으로" |

**상태 공통**

| 상태 | 처리 |
|---|---|
| focus-visible | 전역 링 (`--focus-w`, `--focus-offset`, `--radius-xs`) |
| active | 시안에 별도 스타일 없음. 추가하지 않는다 |
| disabled | 쓰는 곳 없음 (사이드바 CV 자리는 6.12에서 활성). 버튼은 비활성 상태 대신 숨김(`hidden`) |

- `.toggle-all` 패딩 6px 14px는 `--ctl-h`와 높이가 맞지 않는다. [구현 기본값] 구현 시 `min-height: var(--ctl-h); padding: 0 var(--sp-4)`로 맞추면 컨트롤 높이 단계에 들어간다. 시각 차이가 2px 안팎이라 확인만 받는다.

**반응형**: ≤560에서 칩 링크는 행 아래 가로로 줄바꿈 배치(해당 콘텐츠 컴포넌트). 버튼 크기는 바뀌지 않는다.
**접근성**: 아이콘 버튼은 `aria-label` 필수. 칩 링크는 같은 문구("Repository")가 여러 번 나오므로 `<span class="sr-only">: {프로젝트 이름}</span>`을 붙인다. 404 보조 버튼에 그 언어의 `lang`. 모든 컨트롤 24px 이상.
**모션**: 색·테두리 `--dur`. `.btn`·`.chip-lnk` 화살표 이동 없음.

### 5.7 Tags & badges

| 종류 | 클래스 | 문구 (영/국) | 토큰 | 사용처 |
|---|---|---|---|---|
| 도메인 태그 | `.tag` | 콘텐츠 값 (예: Manufacturing) | `--fs-xs`, 패딩 `--sp-0` `--sp-2`, `--radius-pill`, 바탕 `--chip`, `--text-2`, 행간 1.6 | 대표작 태그 첫 칸 |
| 역량 태그 | `.tag.k` | 콘텐츠 값 (예: LLM Agents) | 바탕 `--accent-soft`, 글자 `--accent` | 대표작 태그 둘째 칸부터 |
| 태그 목록 | `.tags` | — | `<ul>`, `flex-wrap`, 간격 `--sp-1h` | |
| 총괄 배지 | `.badge` | Lead / 총괄 | `--font-meta`, `--fs-2xs`, `--fw-medium`, 패딩 0 `--sp-1h`, 테두리 1px `--line-strong`, `--radius-xs`, `--text-2` | 전체 프로젝트 원장 제목 뒤 |
| 대표 배지 | `.badge.f` | Selected / 대표 | 테두리·글자 `--accent` | 원장의 대표작 행, IP 보고서 대표 건 (대표 표시는 이 한 모양, 11.5) |
| 진행 배지 | `.badge.live` | In progress / 진행 중 | 테두리·글자 `--accent`. 배지 자체 여백 없음: 간격은 앞 요소가 가진다(성과 제목 `.hd` `gap: --sp-1 --sp-2`, 기록표 기간 `.num` `margin-right: --sp-2`), 줄이 바뀌면 배지가 왼쪽 끝에 맞음 (11.8 2026-11-12) | 케이스 스터디 Outcome 제목 (진행 중 건) |
| 진행 상태 (점) | `.status` | In progress / 진행 중 | `--fs-xs` `--fw-medium` `--accent`, 앞 점 `--dot` `--accent` + 후광 `0 0 0 var(--halo) var(--accent-soft)`, 간격 `--sp-1h` | 대표작 메타 (현재·예정 건) |
| 상태 점 | `.st` | 아래 표 | 앞 점 `--dot`, 테두리 1px `--text-3`, 간격 5px(정렬 보정값) | 개인 프로젝트, 특허·SW |

**상태 점 (`.st`)**

| 변형 | 점 | 글자 | 의미 |
|---|---|---|---|
| `.st.reg` | 채움 `--accent` | `--text-2` | Active / 운영 중, Registered / 등록 |
| `.st` | 빈 원 (실선 `--text-3`) | `--text-3` | Filed / 출원, In progress / 진행 중(개인), Archived / 보관 |
| `.st.pen` | 빈 원 (점선) | `--text-3` | Filing in progress / 출원 진행 중, Pending / 등록 진행 중 |

- 국문 배지·라벨은 3장 규칙대로 한 단계 크게(`--fs-2xs` → `--fs-xs`) 하고 대문자·자간을 끈다.
- "Selected / 대표"는 `.badge.f` 한 모양으로 통일한다. 시안 IP 보고서의 글자 표시 `.sel-mark`는 쓰지 않는다 (11.5).
- 분야와 역량의 국문 이름(`ui.ts` `TAG_KO`)은 라벨 안 병렬을 `/`로 붙여 쓴다 (`제어/최적화`, `LLM 에이전트/RAG`, 11.18). 영문은 `&` 그대로. 같은 이름이 태그, 원장 태그 줄(5.19), 필터 선택 상자(5.10)에 함께 쓰인다.
- CV의 "Planned" 배지는 "In progress / 진행 중"으로 맞춘다 (decision-log 3.3).

**상태**: 태그·배지는 상호작용 없음(hover·focus 없음).
**반응형**: 태그 목록은 줄바꿈. 배지는 제목 줄 끝에 붙어 함께 줄바꿈.
**접근성**: 상태는 점 색만이 아니라 항상 글자로 표시 (색만으로 정보 전달 금지). 점은 `::before` 장식. 태그 목록은 `<ul>`.
**모션**: 없음.
**콘텐츠 출처**: 도메인·역량·Lead·featured·status = `src/content/projects`·`personal`·`patents`. 배지 문구 = `src/i18n` (용어집: Lead → 총괄).

### 5.8 Copy button (이메일 복사)

```html
<div class="mail-row">
  <a class="mail" href="mailto:sguys99@naver.com">sguys99@naver.com</a>
  <button type="button" class="copy" aria-label="Copy email address: sguys99@naver.com">
    <svg class="i-copy" aria-hidden="true">…</svg><svg class="i-ok" aria-hidden="true">…</svg><span class="copy-l">Copy</span>
  </button>
</div>
<span class="sr-only" aria-live="polite" id="copy-status"></span>
```

| 요소 | 속성 → 토큰 |
|---|---|
| `.copy` | 최소 높이 `--ctl-h`, 패딩 `--sp-1` `--sp-3`, 테두리 1px `--line`, `--radius-pill`, 바탕 `--surface`, `--fs-xs` `--fw-medium` `--text-2`, 아이콘 `--icon-sm` `--icon-stroke-sm`, 간격 `--sp-1h` |
| `.mail-row` | `flex-wrap`, 간격 `--sp-2` `--sp-3` |

| 상태 | 처리 |
|---|---|
| 기본 | 복사 아이콘 + "Copy / 복사" |
| hover | 글자 `--accent`, 테두리 `--line-strong` |
| focus-visible | 전역 링 |
| 복사됨 (`data-state="ok"`) | 체크 아이콘 + "Copied / 복사됨", 글자·테두리 `--accent`. 라이브 영역에 "Email address copied / 이메일 주소를 복사했습니다". 1800ms(컴포넌트 값, 모션이 아닌 표시 시간) 뒤 기본으로 |
| 연속 클릭 | 타이머를 다시 시작 |

- 복사: `navigator.clipboard.writeText`, 실패하거나 없으면 임시 `textarea` + `execCommand('copy')` 후 버튼으로 포커스 복귀.
- JS 없음: 버튼을 숨기고 `mailto` 링크만 남긴다. [구현 기본값] 시안은 JS 없을 때도 버튼이 보임.
- 접근성: `aria-label`에 보이는 글자 "Copy"가 포함(이름-라벨 일치). 결과는 라이브 영역으로 알림. `.sr-only`는 위치 기준 요소를 갖게 고친다 (9장 `.sr-only` 위치 버그).
- 모션: 색·테두리 `--dur`. 아이콘 교체는 즉시.
- 콘텐츠 출처: 이메일 = `profile`, 문구 = `src/i18n`.

### 5.9 Disclosure (접힘 공통 동작)

시안에는 접힘이 두 종류 있다. 목적에 따라 구분해 쓴다.

| 종류 | 마크업 | 쓰는 곳 | 고른 이유 |
|---|---|---|---|
| A. 서랍 | 네이티브 `<details><summary>` | IP & Publications 유형별 서랍 | 전체가 접히고 펼쳐지는 단순 구조. JS 없이 동작, Enter/Space, 펼침 상태 낭독이 기본 제공 |
| B. 일부 보기 | `<button class="toggle-all" aria-expanded aria-controls>` + 목록 행 `hidden` | 전체 프로젝트 원장, 개인 프로젝트 | 앞의 N행은 늘 보이고 나머지만 접힘 + 필터와 연동. `<details>`로는 일부 노출이 안 됨 |

**A. 서랍 (`details`)**

| 항목 | 규칙 |
|---|---|
| summary | `list-style: none`, `::-webkit-details-marker { display: none }`, `cursor: pointer`, `--text-2` |
| chev 아이콘 | `--icon-sm`, `--icon-stroke-sm`, 기본 `--text-3`, 열림 시 `rotate(180deg)` |
| hover | summary 글자 `--text`, chev `--accent` |
| open | chev `--accent` + 회전 |
| focus-visible | 링을 안쪽으로 `outline-offset: calc(-1 * var(--focus-offset))` |
| 앵커 | 오프셋은 `html { scroll-padding-top }` (4장) |
| JS 없음 | 그대로 동작 (모두 닫힌 상태로 시작) |

**B. 일부 보기 (버튼)**

| 항목 | 규칙 |
|---|---|
| 문구 | 닫힘 "Show all (N) / 모두 보기 (N)", 열림 "Show less / 접기" |
| 상태 | `aria-expanded` true/false, `aria-controls` = 목록 id. 숨긴 행은 `hidden` 속성 |
| 모양 | `.toggle-all` (5.6) |
| 버튼 숨김 | 보일 행이 N 이하이면 `hidden` |
| 필터와 함께 | 필터를 바꾸면 접힘으로 되돌린다(개인 프로젝트). 결과 건수는 `role="status"` 줄로 알림 |
| 포커스 | 버튼은 다시 그리지 않아 포커스 유지. 필터 변경 후에는 바꾼 컨트롤로 포커스 복귀 |
| JS 없음 | 모든 행을 보이고 버튼은 숨김 |

**반응형**: 두 종류 모두 폭과 관계없이 같은 동작. 서랍 summary 배치(≤560 2줄 격자)는 콘텐츠 명세.
**모션 (331-c)**: chev 회전 `--dur ease`. 펼침 높이 애니메이션 없음 (331-c에 없음). 섹션 첫 등장 시 서랍 행은 순서 등장 대상(`.drawers > details`).

### 5.10 Select (필터 선택 상자)

```html
<label class="sel">
  <span class="sel-k">Domain</span>
  <select id="pl-d"><option value="">All (24)</option><option value="manufacturing">Manufacturing (9)</option>…</select>
</label>
<button type="button" class="linkish" hidden>Clear filters</button>
```

| 요소 | 속성 → 토큰 |
|---|---|
| `.sel` | `inline-flex`, 테두리 1px `--line`, `--radius-pill`, 바탕 `--surface` |
| `.sel-k` (키) | 왼쪽 패딩 `--sp-3`, `--font-meta` `--fs-2xs` `--ls-eyebrow` 대문자 `--text-3`, `pointer-events: none`. 국문 `--font-ko` `--fs-xs` 자간 0 |
| `select` | `appearance: none`, `--fs-sm` `--text`, 바탕 없음, 테두리 없음, 최소 높이 `--ctl-h`, 패딩 5px `calc(var(--sp-3) + 14px)` 5px `--sp-2`, 최대 폭 220px(컴포넌트 값), 말줄임 |
| 화살표 | 배경 그라디언트 두 개로 그린 5px 꺾쇠, 색 `--text-3` (컴포넌트 값). [구현 기본값] chev 아이콘(5.12)과 모양이 다르지만 `select` 안이라 시안대로 둔다 |
| `option` | 글자 `--text`, 바탕 `--surface` (다크에서 OS 목록 색 맞춤, `color-scheme` 함께) |

| 상태 | 처리 |
|---|---|
| hover | 테두리 `--line-strong` |
| focus | `.sel:focus-within` 테두리 `--accent` + 링 `--focus-w` `--focus` `--focus-offset`. `select` 자체 링은 끔 |
| 값 선택됨 (`.on`) | 테두리 `--accent`, 바탕 `--accent-soft`, 글자 `--accent` |
| 옵션 disabled | 다른 필터와 조합해 0건이면 `disabled` (건수는 옵션 글자에 `(n)`) |
| 해제 버튼 | 필터가 하나라도 걸리면 보임(`.linkish`), 누르면 모두 해제 후 첫 선택 상자로 포커스 |

**반응형**: ≤560에서 도구 영역 1열 격자, `.sel` 폭 100%, `select`는 `flex: 1; max-width: none`.
**접근성**: `label`이 감싸 키 글자가 이름이 된다. 네이티브 `select`라 키보드·낭독 기본 제공. 결과 건수는 `role="status"`. JS 없음: 선택 상자 영역 `hidden`, 모든 행 표시.
**모션**: 테두리 `--dur`.
**콘텐츠 출처**: 옵션 = 프로젝트 콘텐츠의 domain·capability 값에서 계산, 라벨 = `src/i18n`.

### 5.11 Logos (경력 회사 로고, 3.2.7 C)

경력 6곳에만 공식 로고를 글자색 단색으로 쓴다. 고객사 로고는 쓰지 않는다. 출처: `docs/design-drafts/g3/327-logos/SOURCES.txt` (구현 파일은 `g4/logos/`와 같음).

| 키 | 파일 (시안) | 배율 `--s` | 형식 |
|---|---|---|---|
| genon | `genon.png` | 0.9 | PNG (래스터) → CSS `mask-image` + `currentColor` |
| pwc | `pwc.svg` | 1.5 | SVG |
| makinarocks | `makinarocks.svg` | 0.78 | SVG |
| semco | `semco-mono.svg` | 1.05 | SVG (흰 글자를 휘도 마스크로 뚫음) |
| kepco | `kepco-mono.svg` | 0.95 | SVG (흰 선을 휘도 마스크로 뚫음) |
| posco-enc | `posco-enc.svg` | 1.45 | SVG |

`--s`는 로고마다 그림 여백이 달라 눈으로 맞춘 배율이다. 토큰 파일이 아니라 로고 데이터에 둔다.

**색 처리 (구현 규칙)**
- 시안은 `<img>` + `filter: var(--logo-filter)`라 다크에서 글자색과 정확히 같지 않다. 구현은 **SVG를 `currentColor`로 정리**한다 (decision-log 3.2): 채움을 모두 `fill="currentColor"`로, 흰 knockout(semco·kepco)은 마스크나 `fill-rule`로 투명하게 유지. 모양은 바꾸지 않는다.
- 색은 `color: var(--text)`, 농도는 `opacity: var(--logo-op)` / 현재 소속 `var(--logo-op-cur)`. `--logo-filter`는 SVG를 인라인으로 못 넣는 로고의 대안 경로용으로 3장에 유지한다 (8장 다크 전용 조정).
- genon은 PNG라 `currentColor`가 안 된다. 지금 있는 PNG를 CSS `mask-image`(`mask-size: contain; mask-repeat: no-repeat; mask-position: left center`)로 쓰고 `background-color: currentColor`로 글자색에 맞춘다. 요소는 `<span role="img">`(장식 위치는 `aria-hidden`)이고 크기·농도 규칙은 다른 로고와 같다 (11.5). 나머지 5곳은 `currentColor` SVG.
- 인라인 SVG로 넣을 때 파일마다 `id`(마스크 등)가 겹치지 않게 접두어를 붙인다.

| 위치 | 높이 | 최대 폭 | 농도 | 대체 텍스트 |
|---|---|---|---|---|
| 경력 행 기간 아래 (`.lg-row .logo`) | `calc(var(--logo-h) * var(--s))`, 위 여백 `--sp-3` | `--logo-w` | 기본 `--logo-op`, 현재 소속(`.cur`)·행 hover `--logo-op-cur` | 장식: `alt=""` / `aria-hidden` (행 제목 h3에 회사 이름) |
| 대표작 메타 (`.proj-meta .logo`) | `calc(var(--logo-h-sm) * var(--s))` | `--logo-w` | 항상 `--logo-op-cur` | 회사 이름 (글자 대신 로고가 이름 역할). SVG면 `role="img"` + `aria-label` |

공통: `object-fit: contain; object-position: left center` 상당(왼쪽 정렬), `display: block`(메타 안에서는 `inline-block`, 간격 `--sp-2`).

**반응형**: ≤560 경력 행에서 기간 칸이 가로 flex(양 끝 정렬, 간격 `--sp-3`, 아래 `--sp-2`)가 되고 로고가 기간 **앞**(`order: -1`), 높이 ×0.85, 위 여백 0.
**접근성**: 로고 농도 근사 대비 라이트 6.2:1, 다크 6.8:1 (3장). 이름 정보는 항상 글자로도 있다(경력 행).
**모션**: 농도 `opacity var(--dur) ease`.
**콘텐츠 출처**: 회사 → 로고 키 대응은 `src/content/experience`(또는 로고 데이터 파일). 로고 파일은 `public/` 또는 컴포넌트 import. SOURCES.txt의 "Not approved for the real site" 문구는 G4 결정(6곳 승인)보다 앞선 것이라 구현 시 갱신한다.

### 5.12 Icons

**세트**: 외부 아이콘 세트·의존성 없음. 시안에 직접 쓴 인라인 SVG(`viewBox="0 0 24 24"`, 선형, `fill: none; stroke: currentColor`). 모양은 Tabler/Lucide 계열과 비슷하지만 path를 직접 쓴 것이다. [구현 기본값] 구현은 한 파일(예: `Icon.astro`, 이름 → path)로 모은다.

| 규칙 | 값 |
|---|---|
| 크기 | `--icon-xs` 12 / `--icon-sm` 14 / `--icon` 16 / `--icon-lg` 18 |
| 선 굵기 | `--icon` 이상 `--icon-stroke` (1.5), `--icon-sm` 이하 `--icon-stroke-sm` (1.6) |
| 색 | `currentColor` (부모 글자색 따라 hover 시 같이 바뀜) |
| 선 끝 | 시안은 기본값(`butt`). 바꾸지 않는다 |
| 접근성 | 항상 `aria-hidden="true"`, `focusable="false"`. 아이콘만 있는 버튼은 `aria-label` |
| `flex: none` | 글자와 나란할 때 줄어들지 않게 |

| 이름 | path 요약 | 크기 | 사용처 |
|---|---|---|---|
| mail | 봉투 (`rect` + V선) | `--icon` | 사이드바(모바일)·시트 연락처 |
| gh | GitHub 고양이 윤곽 | `--icon` / `--icon-sm` | 연락처, Contact 링크 / 저장소 칩 링크 |
| in | LinkedIn 사각 + in | `--icon` | 연락처, Contact 링크 |
| arrow | → (`M5 12h14M13 6l6 6-6 6`) | `--icon-lg` / `--icon-sm` / `--icon-xs` | 대표작 행 끝 / 404 주 버튼 / 케이스 "다음" |
| back | ← | `--icon-sm` / `--icon-xs` | 케이스 이동 경로 / 케이스 "이전" |
| ext | ↗ (`M7 17 17 7M9 7h8v8`) | `--icon-xs` / `--icon-sm` | 본문 외부 링크 / 데모 칩 링크 |
| chev | ∨ (`m6 9 6 6 6-6`) | `--icon-sm` | 서랍 (5.9) |
| copy | 겹친 사각형 | `--icon-sm` | 복사 버튼 |
| ok | ✓ (`m5 12 5 5L20 7`) | `--icon-sm` | 복사됨 |
| moon / sun | 달 / 해 | `--icon` | 테마 전환 |
| menu | 가로줄 2개 (`M4 8h16M4 16h16`) | `--icon` | 모바일 메뉴 버튼 |
| close | × | `--icon` | 시트 닫기 |

- 시안 값과 다른 확정: `.chip-lnk` 아이콘 13px → `--icon-sm` 14px (3장 정리 이력).
- 케이스 이동 경로·이전/다음의 배치는 케이스 스터디 명세(후반부)가 정한다. 여기서는 아이콘 크기만.

### 5.13 Section head

홈 카드마다 맨 위에 두는 줄. 왼쪽은 섹션 제목(eyebrow 모양의 h2), 오른쪽은 건수나 보조 링크.

```html
<div class="sec-head">
  <h2 id="h-work">Selected Work</h2>
  <span class="meta num">6 / 20 projects</span>   <!-- 또는 링크(5.20), 없을 수 있음 -->
</div>
```

| 요소 | 토큰 / 값 |
|---|---|
| `.sec-head` | `display: flex; align-items: baseline; justify-content: space-between; gap: --sp-4; margin-bottom: --sp-5` |
| `h2` 영문 | `--font-meta`, `--fs-xs`, `--fw-eyebrow`, `--ls-eyebrow`, `text-transform: uppercase`, `--text-3` |
| `h2` 국문 | `--font-ko`, `--fs-sm`, `--fw-strong`, `--ls-eyebrow-ko`, 대문자 변환 없음 |
| `.meta` | `--font-meta`, `--fs-xs`, `--text-3`, `tabular-nums` |

| 섹션 | 오른쪽 내용 (콘텐츠에서 계산) | 영문 / 국문 |
|---|---|---|
| About, Awards, Contact | 없음 | — |
| Selected Work | `featured` 건수 / `projects` 전체 건수 | `6 / 20 projects` / `6 / 20 건` |
| Experience | `experience` 항목 수 | `6 organizations` / `6 곳` |
| Teaching, Books & Advisory | `teaching.kind`별 건수 (book, teaching, advisory 순), 쉼표로 이음 | `Books 2, Teaching 6, Advisory 2` / `저서 2, 강의 6, 자문 2` |
| Personal Projects | GitHub 프로필 링크 (5.20) | `github.com/sguys99` |
| IP & Publications | 특허+프로그램+논문+보고서 합계 | `N records` / `총 N건` |

- 반응형: ≤560px에서 `#ip`는 세로 쌓기(`flex-direction: column; align-items: flex-start; gap: --sp-0`), `#teaching`은 `flex-wrap: wrap; row-gap: --sp-1`. [구현 기본값] 두 규칙을 `.sec-head` 공통 규칙(≤560px `flex-wrap: wrap`)으로 합친다. 이유: 국문 건수 문구가 길어지는 섹션이 더 생길 수 있음.
- 접근성: `h2`에 id를 두고 카드의 `aria-labelledby`가 가리킨다. 섹션 제목 단계는 h2, 카드 안 소제목은 h3, 그 아래는 h4.
- 모션: 없음 (카드 등장에 포함, 5.14).
- 문구: 섹션 이름·단위(`organizations`, `records` 등)는 `src/i18n/` (tasks 5.7). 숫자만 콘텐츠에서 계산.

### 5.14 Card (section container)

홈 섹션 8개와 404, 케이스 스터디 본문이 쓰는 공통 상자. 카드 안에 카드를 두지 않는다(3.2.1 결정). 안쪽 구분은 헤어라인으로만 한다.

```html
<section class="card" id="work" aria-labelledby="h-work">
  <div class="sec-head">…</div>
  …
</section>
```

| 속성 | 값 |
|---|---|
| 바탕 / 테두리 / 모서리 | `--surface` / `1px solid --line` / `--radius` |
| 안쪽 여백 | `--sp-6` (≤860px: `--sp-5 --sp-4`) |
| 카드 사이 | `margin-bottom: --sp-5` (≤860px: `--sp-4`) |
| 앵커 위치 | `html { scroll-padding-top }` (4장 앵커 스크롤 오프셋) |
| 안쪽 구분선 | 목록 머리 `--line-strong`, 행 사이 `--line` |

**섹션 순서와 앵커** (3.3 결정, 11.9에서 변경): `#about` → `#experience` → `#teaching` → `#awards` → `#work` → `#personal` → `#ip` → `#contact`. 상단 메뉴 탭과의 대응은 5.2 참조.

**모션 (331-c)**

| 상태 | 규칙 |
|---|---|
| 첫 화면에 걸린 카드, JS 없음 | 완성 상태 그대로. 숨기지 않는다 |
| 첫 화면 아래 카드 | 세션 첫 방문일 때만 JS가 `m-wait` 부여 → `opacity: 0; transform: translateY(--m-rise)` |
| 화면에 들어옴 (`IntersectionObserver`, `rootMargin: 0px 0px -8% 0px`) | `m-in` 추가 → `--m-reveal` `--ease-out`로 fade/rise, 관찰 해제(1회) |
| 안쪽 행 | 각 컴포넌트의 "대상 행"이 `--m-row`로 순서 등장. 지연 `calc(--m-reveal / 3 + --i × --m-stagger)`, `--i`는 `:nth-child`로 0~7 (8번째부터 7) |
| 앵커·탭 이동으로 들어온 카드 | 등장 효과 없이 바로 완성 상태 (decision-log 3.3). [구현 기본값] 이동 대상 카드와 그 위의 `m-wait` 카드를 함께 `m-wait` 해제한다. 이유: 부드러운 스크롤이 지나가는 카드가 이동 직후 비어 보이는 문제가 같은 원인 |
| 인쇄 | `opacity: 1; transform: none` 강제 |
| 같은 세션의 재방문 (언어 전환·새로고침) | `m-wait`를 붙이지 않는다. 행도 바로 완성 상태 (3장 Motion "세션 재생") |
| `prefers-reduced-motion: reduce` | `m-wait`를 붙이지 않는다 |

대상 행 선택자(331-c): `.work > li`, `.lg > .lg-row`, `.pidx > li`, `.ledger > li`, `.drawers > details`, `.figs > .fig`, `.skills > div`, `.ct > *`. 구현에서 클래스 이름이 바뀌면 이 목록도 같이 바꾼다.

### 5.15 Hero / About intro

About 카드의 앞부분. 큰 한 줄 소개, About 문단, 그 아래 경력 궤적(5.16), 학력(11.9), 역량 표가 이어진다. 이름·직함은 사이드바(5.1)에 있고 About 카드는 반복하지 않는다.

```html
<section class="card" id="about" aria-labelledby="h-about">
  <div class="sec-head"><h2 id="h-about">About</h2></div>
  <p class="tagline">Building industrial AI, from control rooms to humanoid robots.</p>
  <p class="about">…</p>
  <ol class="traj">…</ol>      <!-- 5.16 -->
  <section class="edu">…</section>  <!-- 11.9 -->
  <dl class="skills">…</dl>
</section>
```

| 요소 | 토큰 / 값 | 콘텐츠 |
|---|---|---|
| `.tagline` | `--font-display`, `--fs-2xl` (≤860px `--fs-xl`), `--fw-tagline`/`-ko`, `--lh-tagline`/`-ko`, `--ls-tagline`/`-ko`, `max-width: 30ch` (국문 24ch), `text-wrap: balance`, `margin: 0 0 --sp-4` | `profile.taglines[0]` |
| `.about` | `--text-2`, 본문 크기, `max-width: --measure` | `profile.about` |
| `.edu li` | 연도 \| **학교** 학위 (세부전공) \| `GPA n / n` (11.9). 세부전공은 학위 뒤 괄호 (`M.S. in Electrical Engineering (Control & network optimization)`, 11.18) | `education` (`school`, `degree`, `focus`, `gpa`) |
| `.skills` | `margin-top: --sp-6` (숫자 표 바로 뒤면 `--sp-5`), 위 `--line` | `profile.skills[].label`, `.summary` |
| `.skills > div` | `grid: 180px minmax(0,1fr)`, `gap: --sp-4`, `padding: --sp-3 0`, 아래 `--line` (마지막 행 없음) | — |
| `.skills dt` / `dd` | `--fs-sm` `--fw-strong` / `--fs-sm` `--text-2` | — |

- 반응형: ≤560px에서 `.skills > div`는 1열, `gap: --sp-0`.
- 접근성: 한 줄 소개는 `p` (페이지 h1은 사이드바 이름). 영문 페이지에 국문이 섞이지 않는다.
- 모션: 한 줄 소개·문단은 첫 화면이라 등장 효과 없음. `.skills > div`는 대상 행이지만 About이 첫 화면에 있으면 실제로 재생되지 않는다.
- 남은 일: 한 줄 소개와 About 첫 문장의 단어 중복 → 1.2.11.

### 5.16 Career trajectory

4단계 가로 타임라인(G1 기준안 유지, 3.1.5). 점 + 선, 현재 단계(마지막)만 채운 점과 포인트 색.

```html
<ol class="traj">
  <li><span class="yrs num">2008 – 2015</span><h3>Control & Automation</h3><p>…</p></li>
  … (4개, 마지막이 현재)
</ol>
```

| 요소 | 값 |
|---|---|
| `.traj` | `grid-template-columns: repeat(4, minmax(0,1fr))`, `gap: --sp-4`, `margin-top: --sp-6` |
| `li` | `position: relative; padding-top: --sp-5` |
| 선 `li::before` | `top: 4px` (점 중심), `left: 0; right: calc(-1 * --sp-4)` (다음 칸까지 이어짐), `height: 1px`, `--line-strong` |
| 마지막 구간 | `right: 0`, `linear-gradient(to right, --accent, transparent)` — **사용자 승인된 그라디언트 예외** (2장 Don't의 그라디언트 예외 3곳 중 하나. 나머지는 넘침 마스크, 선택 상자 화살표). 현재 단계가 계속된다는 뜻 |
| 점 `li::after` | `--dot-lg` 정사각, `--radius-pill`, 바탕 `--surface`, `1px solid --line-strong` |
| 현재 점 | 바탕·테두리 `--accent`, `box-shadow: 0 0 0 --halo-lg --accent-soft` |
| `.yrs` | `--font-meta`, `--fs-xs`, `--text-3` |
| `h3` | `--fs-md`, `--fw-strong`, `--lh-title`, `margin: --sp-0 0 --sp-1`. 현재 단계는 `--accent` |
| `p` | `--fs-sm`, `--text-2`, 행간 1.55 |

| 폭 | 배치 |
|---|---|
| ≥1101px | 4열 |
| ≤1100px | 2열, `row-gap: --sp-5`. 2번째 칸 선은 `right: 0` (줄 끝에서 끊김) |
| ≤560px | 1열 세로. `margin-left: --sp-1`, `li { padding: 0 0 --sp-4 --sp-5 }`. 선은 세로(`left: 4px; top: 4px; bottom: 0; width: 1px`), 마지막 칸 선(그라디언트)은 숨김 |

- 상태: 현재 단계는 위치(마지막 항목)로 정한다. 콘텐츠에 현재 표시 필드는 없다(`trajectory`는 정확히 4개, `.length(4)`).
- 접근성: 순서 있는 목록 `ol`. 선·점은 의사 요소라 읽히지 않는다. 현재 단계를 색만으로 표시하므로 [구현 기본값] 마지막 `li`에 `aria-current="step"`을 둔다. 이유: 색 외의 수단으로 현재를 알림.
- 모션 (331-c): 세션의 첫 방문 로드 시 1회 선 그리기 (같은 세션 재방문은 그려진 상태, 3장 Motion "세션 재생"). 구간 `i`(0~3)마다 `animation-delay: i × --m-draw-seg`, 선은 `scaleX(0)→1` (`transform-origin: left`), 점은 같은 시점에 `scale(0.4)`·투명 → 1. ≤560px는 `scaleY` (`transform-origin: top`). 글자는 숨기지 않는다. `--i`는 `:nth-child`로 주므로 JS가 따로 넣을 필요 없음. 시안은 다시 그리기를 막으려고 4000ms 뒤 `m-draw` 클래스를 지운다 → [구현 기본값] 마지막 점의 `animationend`에서 지운다. 이유: 시안 밖 시간값을 두지 않음.
- 콘텐츠: `profile.trajectory[]` → `years`(`.yrs`), `label`(`h3`), `description`(`p`).

### 5.17 Stats table

> **삭제됨 (2026-11-13, 11.9).** 아래 명세는 기록용. 구현과 `--m-count` 토큰은 제거됨.

궤적 아래 4칸 숫자 표 (3.2.8 A). 모든 숫자는 빌드 시 콘텐츠에서 센다. 손으로 쓰지 않는다. 연수(경력 년수)는 싣지 않는다.

```html
<dl class="figs" aria-label="At a glance">
  <div class="fig">
    <dt>Projects</dt>
    <dd class="n"><span aria-hidden="true">20</span><span class="sr-only">20</span></dd>
    <dd class="s">6 featured</dd>
  </div> … (4칸)
</dl>
```

| 칸 | 큰 숫자 | 보조줄 영문 / 국문 | 출처 |
|---|---|---|---|
| Projects / 프로젝트 | `projects` 전체 | `6 featured` / `대표 6건` | `projects.featured` |
| Patents / 특허 | `patents` 전체 | `7 registered, 8 filed` / `등록 7, 출원 8` | `patents.status` (`filed`는 전체 − `registered`) |
| Software / 프로그램 등록 | `software` 전체 | `8 registered, 2 pending` / `등록 8, 등록 진행 중 2` | `software.status` |
| Books / 저서 | `teaching` 중 `kind: book` | 없음 | `teaching.kind` |

(예시 숫자는 현재 콘텐츠 기준이며 빌드마다 다시 센다.)

| 요소 | 값 |
|---|---|
| `.figs` | `grid: repeat(4, minmax(0,1fr))`, `margin-top: --sp-6`, 위 `--line` |
| `.fig` | 세로 flex, `padding: --sp-4 --sp-4 0`, 왼쪽 `--line` (첫 칸은 선·왼쪽 여백 없음). 시각 순서: 숫자(`order: 1`) → 이름(2) → 보조줄(3) |
| `.n` | `--font-display`, `--fs-2xl` (≤560px `--fs-xl`), `--fw-medium`, `--text`, 행간 1.1, `--ls-name`, `tabular-nums` |
| `dt` | `--fs-sm`, `--fw-medium`, `--text-2` |
| `.s` | `--font-meta` `--fs-2xs` `--text-3`, `margin-top: --sp-0` (국문 `--font-ko` `--fs-xs`) |

- 반응형: ≤560px 2열. 홀수 칸 왼쪽 선 없음, 3·4번째 칸은 위 `--line` + `margin-top: --sp-4`.
- 접근성: `dl`의 `dt`가 이름, 첫 `dd`가 값. DOM 순서는 이름 → 값이고 화면 순서만 `order`로 바꾼다. **카운트업 중에는 움직이는 숫자를 `aria-hidden`으로 두고 최종값을 읽게 한다** (decision-log 3.3): 보이는 숫자 `span`은 늘 `aria-hidden="true"`, 최종값은 `.sr-only` `span`. JS가 없으면 보이는 숫자도 최종값으로 렌더된다.
- 모션 (331-c): 세션의 첫 방문에서 처음 화면에 보일 때 1회(같은 세션 재방문은 최종값), `--m-count` 동안 0 → 최종값, ease-out cubic `1-(1-p)^3`, 정수 반올림. `.figs > .fig`는 대상 행이라 카드가 아래에 있으면 순서 등장과 겹친다. `prefers-reduced-motion: reduce`면 카운트업 없이 최종값.
- 문구: 칸 이름, `featured`·`registered`·`filed`·`pending` 단어는 `src/i18n/`.

### 5.18 Selected work list

대표작 번호 목록 (3.2.1 A). 01–06 한 열, 가는 선 구분, 안쪽 상자 없음.

```html
<ol class="work">
  <li class="proj">
    <span class="idx num" aria-hidden="true">01</span>
    <div class="body">
      <p class="proj-meta"><span class="org">[logo]<span>, Samsung Electronics</span></span>
        <span class="num">Feb 2025 – Aug 2025</span> [<span class="status">In progress</span>]</p>
      <h3><a href="/work/samsung-scm-agent/">…</a></h3>   <!-- 케이스 없으면 링크 없이 텍스트 -->
      <p class="sum">…</p>
      <p class="out"><span class="k">Outcome</span>…</p>   <!-- 완료 건만 -->
      <ul class="tags">…</ul>
    </div>
    <span class="go" aria-hidden="true">[arrow]</span>       <!-- 케이스 있는 건만 -->
  </li>
</ol>
```

| 요소 | 값 |
|---|---|
| `.proj` | `grid: --col-idx minmax(0,1fr) 24px`, `gap: 0 --sp-4`, `padding: --sp-5 0`, 위 `--line`. 첫 행: 선 없음, `padding-top: --sp-1`. 마지막 행 `padding-bottom: 0` |
| `.idx` | `--font-meta`, `--fs-sm`, `--text-3`, `padding-top: --sp-0` |
| `.body` | `grid; gap: --sp-1h; min-width: 0` |
| `.proj-meta` | flex wrap, `gap: --sp-1 --sp-3`, `--fs-xs`, `--text-3`. `.org`는 `--text-2` `--fw-medium`, 인라인 flex `gap: --sp-2`. 소속(로고 또는 글자)과 고객 사이는 쉼표: 고객 `span` 앞에 `, `를 두고 `gap`만큼 왼쪽으로 당겨 쉼표가 소속 바로 뒤에 붙게 한다 (11.18) |
| 상태 `.status` | "In progress" + `--dot` 점(`--accent`, 후광 `--halo`). 5.7 참조 |
| `h3` | `--font-display`, `--fs-lg`, `--fw-title`, `--lh-title`, `--ls-title`/`-ko` |
| `.sum` | `--fs-sm`, `--text-2`, `max-width: --measure-sm` |
| `.out` | `--fs-sm`, `--text`, `--measure-sm`. `.k`: `--font-meta` `--fs-2xs` 대문자 `--ls-eyebrow` `--text-3`, `margin-right: --sp-2` (국문 `--font-ko` `--fs-xs`, 자간 0) |
| `.tags` | `margin-top: --sp-1`. Domain 태그 1개 + Capability 태그(포인트 바탕) → 5.7 |
| `.go` | 화살표 `--icon-lg`, `--text-3`, `padding-top: --sp-1` |

| 상태 | 표현 (케이스 스터디가 있는 행만) |
|---|---|
| 기본 | 위 표 |
| hover (`(hover: hover)`) | 행 바탕 `--row-tint` + 좌우 `box-shadow: ±--sp-3 0 0 --row-tint`로 바탕을 행 밖으로 넓힘, `h3`·`.idx`·`.go` `--accent`, `.go` `translateX(3px)`. 전환 `--dur` |
| focus | 링크는 `h3 a::after`가 행 전체를 덮는다(`position: absolute; inset: 0 calc(-1 * --sp-2)`, `--radius-sm`). 포커스 링은 `::after`에 `--focus-w solid --focus` |
| 케이스 없음 | 링크·화살표·hover 없음. 제목은 텍스트 (현재 그린소재 재고 조합 최적화 1건) |

- 콘텐츠: `projects` 중 `featured: true`, `order` 오름차순.

| 화면 요소 | 필드 |
|---|---|
| 번호 | 정렬 순번 (01부터) |
| 소속 | `org` — 경력 6곳이면 로고(alt = 회사 이름, 5.11), 아니면 텍스트 |
| 고객 | `client.public ? client.name : client.label` (실명은 승인된 2곳만, 스키마가 막음) |
| 기간 | `period` (`start – end`, `status: present`면 "Present") |
| 진행 중 | `period.status`가 `present` 또는 `planned`면 `.status` "In progress / 진행 중"을 붙이고 성과 줄은 뺀다 |
| 제목 / 요약 | `title` / `summary` |
| 성과 첫 줄 | 완료 건의 `caseStudy.outcome[0]`. `caseStudy`가 없으면 줄 없음 |
| 태그 | `domain`, `capability[]` (국문 표기는 `src/i18n/`, tasks 5.7) |
| 링크 | `caseStudy`가 있으면 `/work/<slug>/` (국문 `/ko/work/<slug>/`) |

- 반응형: ≤560px `grid: --col-idx-sm minmax(0,1fr)`, `.idx` `--fs-xs` `padding-top: 3px`, `.go` 숨김.
- 접근성: 번호는 `aria-hidden` (`ol`이 순서를 전달). 행 전체가 클릭 영역이지만 링크는 제목 하나뿐(탭 정지 1회). 로고는 `img alt`로 회사 이름을 읽는다.
- 모션: 대상 행 `.work > li`.

### 5.19 Project ledger + filters

대표작 아래, 같은 Selected Work 카드 안에 이어지는 전체 프로젝트 원장 (3.2.2 B). 한 줄 원장 + Domain·Capability 선택 상자 2개 + "모두 보기" 접힘.

```html
<div class="pl">
  <div class="pl-head">
    <h3 class="pl-title" id="pl-title">All Projects <span class="num">20</span></h3>
    <div class="pl-tools" hidden>   <!-- JS가 hidden 해제 -->
      <label class="sel">…Domain…<select id="pl-d"></select></label>      <!-- 5.10 -->
      <label class="sel">…Capability…<select id="pl-c"></select></label>
      <button type="button" class="linkish" hidden>Clear filters</button>
    </div>
  </div>
  <p class="pl-status" role="status"></p>
  <ol class="ledger" aria-labelledby="pl-title">
    <li class="pl-row">
      <span class="pl-y num">2024–2025</span>
      <div><p class="pl-t">… <span class="badge">Lead</span> <span class="badge f">Selected</span></p>
           <p class="pl-who">PwC Consulting, LOTTE Fine Chemical</p></div>
      <p class="pl-cap"><b>Petrochemical & Steel<span class="sr-only">, </span></b><span>Forecasting,</span> <span>…</span></p>
    </li>
  </ol>
  <p class="pl-none" hidden>No projects match these filters.</p>
  <button type="button" class="toggle-all" aria-controls="…" aria-expanded="false" hidden>Show all (20)</button>
</div>
```

| 요소 | 값 |
|---|---|
| `.pl` | `margin-top: --sp-6; padding-top: --sp-5`, 위 `--line-strong` |
| `.pl-head` | flex wrap, `space-between`, `gap: --sp-3 --sp-4`, `margin-bottom: --sp-3` |
| `.pl-title` | `--fs-md` `--fw-strong`. 건수 `.num`: `--font-meta` `--fs-xs` `--fw-regular` `--text-3`, `margin-left: --sp-1` |
| `.pl-tools` | flex wrap, `gap: --sp-2 --sp-3` |
| `.pl-status` | `--font-meta` `--fs-xs` `--text-3`, `margin: 0 0 --sp-2`, 비면 숨김 |
| `.ledger` | 위 `--line` |
| `.pl-row` | `grid: --col-year-wide minmax(0,1fr) auto`, `gap: --sp-1 --sp-4`, `padding: --sp-3 0`, 아래 `--line` |
| `.pl-y` | `--font-meta` `--fs-xs` `--text-3`, `padding-top: --sp-0`, 줄바꿈 없음 |
| `.pl-t` | `--fs-sm` `--fw-medium` `--lh-row`. 배지는 5.7 (`.badge.f`는 테두리·글자 `--accent`. IP 보고서 대표 건도 같은 배지) |
| `.pl-who` | `--fs-xs` `--text-3`, `margin-top: --sp-0` |
| `.pl-cap` | 오른쪽 정렬, `--font-meta` `--fs-2xs` `--text-3`, `padding-top: 3px`. `b`(Domain)는 블록, `--fw-medium` `--text-2` (국문 `--font-ko` `--fs-xs`). Capability는 태그마다 `span`(`white-space: nowrap`)으로 묶고 쉼표는 앞 태그 안에 둔다 (11.18) |
| `.pl-none` | `--fs-sm` `--text-2`, `margin-top: --sp-3` |
| `.linkish` (필터 해제) | 글자 버튼 `--fs-sm` `--accent`, 밑줄 `--underline-offset` → 5.6 |
| `.toggle-all` | → 5.6. `margin-top: --sp-4` |

**동작과 상태**

| 상태 | 규칙 |
|---|---|
| JS 없음 | 전체 행을 그대로 보인다. 선택 상자·필터 해제·상태 줄·모두 보기 버튼은 숨김. 빌드 HTML에 모든 행이 들어 있어야 한다 |
| JS 기본 | 처음 6행만 보이고 나머지는 `hidden`. 모두 보기 버튼에 전체 건수 `Show all (20)` |
| 펼침 | 모두 보이고 버튼은 `Show less / 접기`, `aria-expanded="true"` |
| 필터 선택 | 하나라도 고르면 접힘을 무시하고 맞는 행을 모두 보인다. 모두 보기 버튼 숨김, 필터 해제 버튼 표시, 고른 선택 상자는 `.on` (5.10) |
| 선택 항목 | 첫 항목 `All domains (N)` / `All capabilities (N)`. 각 항목 뒤 건수는 **다른 선택 상자의 현재 값과 겹친 건수**. 0건 항목은 `disabled` |
| 상태 줄 | `Showing n of 20 projects` / `전체 20건 중 n건 표시` (`role="status"`로 읽힘) |
| 빈 결과 | `.pl-none` "No projects match these filters. / 조건에 맞는 프로젝트가 없습니다." 0건 항목을 막으므로 실제로는 거의 생기지 않지만 남겨 둔다 |
| 필터 해제 | 두 값을 비우고 Domain 선택 상자로 포커스 |
| 포커스 | 필터를 바꿔도 포커스는 그 선택 상자에 남는다. 시안은 목록을 다시 그려 포커스를 되돌리지만, 구현은 행의 `hidden`만 바꾸고 선택 상자는 다시 만들지 않는다 |

- 정렬: `period.start` 내림차순, 같으면 slug 오름차순.
- 콘텐츠

| 화면 요소 | 필드 |
|---|---|
| 연도 | `period.start` 연도 – `end` 연도 (같으면 한 번, `present`면 "Present") |
| 제목 | `title` |
| 배지 | `lead: true` → Lead/총괄, `featured: true` → Selected/대표 |
| 소속, 고객 | `org`와 고객(`client.name` 또는 `client.label`)을 쉼표로 이음 (`PwC Consulting, Samsung Electronics`) |
| Domain / Capability | `domain` / `capability[]` (선택지 목록은 `content.config.ts`의 `DOMAINS`·`CAPABILITIES` 순서) |

- 반응형: ≤560px `.pl-tools`는 1열 grid로 폭 전체, `.sel` 폭 100%. `.pl-row`는 1열 `gap: --sp-0`, `.pl-cap` 왼쪽 정렬, 줄바꿈 허용, `padding-top: --sp-1`. Domain은 인라인이고 뒤에 쉼표. 줄은 태그 사이에서만 바뀐다 (360px 영문에서 `Control` / `& Optimization`으로 갈라져 `&`가 줄 머리에 오던 결함, 11.18).
- 분야 뒤 쉼표: `b` 끝에 쉼표를 글자로 둔다. 데스크톱(`b`가 블록)에서는 숨겨 복사 텍스트와 스크린 리더에만 남기고(지금은 복사하면 `RoboticsPhysical AI`로 붙음), ≤560px에서는 같은 쉼표를 보여 지금의 `b::after` `' · '`를 대신한다. 쉼표가 두 번 읽히지 않게 `::after`로 따로 넣지 않는다 (11.18).
- 접근성: 선택 상자는 `label`로 감싼 네이티브 `select`. 원장 행은 링크가 아니다(시안 그대로. 대표작은 위 목록에서 링크). 접힌 행은 `hidden`이라 읽히지 않는다.
- 모션: 대상 행 `.ledger > li`. 필터·펼침에는 모션 없음.

### 5.20 Personal projects index

개인 프로젝트 번호 목록 (3.2.4 B). 고정폭 번호 + 상태 필터 + 오른쪽 웹사이트와 저장소 버튼.

```html
<section class="card" id="personal" aria-labelledby="h-personal">
  <div class="sec-head"><h2 …>Personal Projects</h2>
    <a class="pp-head-link" href="https://github.com/sguys99" rel="noopener">github.com/sguys99</a></div>
  <div class="filters seg" role="group" aria-label="Personal Projects">   <!-- JS 있을 때만 -->
    <button type="button" aria-pressed="true">All <span class="num">12</span></button> …
  </div>
  <ol class="pidx">
    <li><span class="n num" aria-hidden="true">01</span>
      <div><div class="ttl"><h3>AI Wiki</h3><span class="st reg">Active</span></div>
        <p class="sum">…</p><p class="stk">Python, Claude Code, …</p></div>
      <div class="acts"><a class="chip-lnk" href="…">[ext] Website<span class="sr-only">: AI Wiki</span></a>
        <a class="chip-lnk" href="…">[gh] Repository<span class="sr-only">: AI Wiki</span></a></div>
    </li>
  </ol>
  <button type="button" class="toggle-all" aria-controls="…" aria-expanded="false">Show all (12)</button>
</section>
```

| 요소 | 값 |
|---|---|
| `.pp-head-link` | `--font-meta` `--fs-xs` `--text-3`, 밑줄 `--line-strong` `--underline-offset`. hover 글자·밑줄 `--accent` |
| 필터 | 세그먼트 토글 → 5.4와 같은 `.seg` 모양, `margin-bottom: --sp-4`, 버튼 사이 `gap: --sp-2`. 선택은 `aria-pressed="true"` (바탕 `--accent-soft`, 글자 `--accent`, 안쪽 테두리 1px `--accent`) |
| `.pidx` | 위 `--line-strong` |
| `li` | `grid: 40px minmax(0,1fr) auto`, `gap: --sp-4`, `padding: --sp-4 0`, 아래 `--line` |
| `.n` | `--font-meta` `--fs-xs` `--text-3`, `padding-top: 3px` |
| `.ttl` | flex wrap baseline, `gap: --sp-1 --sp-3` |
| `h3` | `--fs-md` `--fw-strong` `--lh-row` |
| 상태 `.st` | `--font-meta` `--fs-xs` `--text-3`, 앞에 `--dot` 빈 점(`1px solid --text-3`). `active`는 점을 `--accent`로 채우고 글자 `--text-2` |
| `.sum` | `--fs-sm` `--text-2`, `--measure-sm`, `margin-top: --sp-1` |
| `.stk` | `--font-meta` `--fs-xs` `--text-3`, `margin-top: --sp-2`. 이름마다 `span`(`nowrap`), 쉼표로 연결하고 쉼표는 앞 이름에 붙인다. 케이스 스택 줄, CV 스택 줄과 같은 기호 (지금의 `NBSP/ `를 바꿈, 11.18) |
| `.acts` | 세로 flex, `gap: --sp-2`, 폭 맞춤(`align-items: stretch`), `min-width: 112px` |
| `.chip-lnk` | `--ctl-h`, `padding: 0 --sp-3`, `1px solid --line`, `--radius-pill`, `--font-meta` `--fs-xs` `--text-2`, 아이콘 `--icon-sm` `--icon-stroke-sm`, `gap: --sp-1h`. hover 글자·테두리 `--accent` (전환 `--dur`) |

**동작과 상태**

| 상태 | 규칙 |
|---|---|
| 정렬 | 콘텐츠의 `order` 오름차순. 상태 필터를 적용해도 이 순서를 유지 |
| 필터 | `All` + 건수가 1 이상인 상태만 버튼으로. 버튼 글자에 건수 |
| 필터 변경 | 접힘을 다시 닫고(처음 5행), 번호는 걸러진 목록 기준으로 01부터 다시 매긴다. 포커스는 누른 버튼에 남는다. 필터 바로 뒤 `.sr-only` `role="status"`에 결과 수(`ui.ts` `showing`, 5.19와 같은 문구). 로드 때는 비워 두어 알리지 않는다 (9장 상태 알림) |
| 접힘 | 처음 5행. 넘치면 `Show all (n)` / `Show less`, `aria-expanded` |
| JS 없음 | 필터·모두 보기 버튼 숨김, 전체 행 표시 |
| 링크 | 웹사이트 우선. URL이 있는 버튼만 표시 |

| 상태 값 | 영문 / 국문 (시안) |
|---|---|
| `active` | Active / 운영 중 |
| `in-progress` | In progress / 진행 중 (시안 "개발 중"을 사이트 전체 "진행 중"으로 통일, 11.8) |
| `archived` | Archived / 보관 |

- 콘텐츠: `personal` 컬렉션 → `name`(언어별 h3), `order`. `summary`(`.sum`), `stack[]`(`.stk`), `status`는 값이 있을 때 표시한다. `site`와 `repo` 중 하나 이상이 필요하다. 머리 링크는 `profile.contact.github`.
- 반응형: ≤560px `grid: --col-idx-sm minmax(0,1fr)`, `gap: --sp-1 --sp-3`. `.acts`는 2열째 아래로 내려와 가로 배치(`flex-wrap`), `min-width: 0`, `margin-top: --sp-2`.
- 접근성: 버튼에 보이는 글자는 짧게 두고 `.sr-only`로 프로젝트 이름을 붙여 링크 이름을 구분한다 (`Repository: AI Wiki`). 필터는 `role="group"` + `aria-label`. 번호는 `aria-hidden`. 외부 링크는 `rel="noopener"`.
- 모션: 대상 행 `.pidx > li`.

### 5.21 Index drawer

특허·프로그램·논문·보고서 색인 서랍 (3.2.5 B). 유형별 한 줄(건수·내역·연도 범위), 열면 연도별 목록. 섹션 이름 IP & Publications / 지식재산과 출판물, 앵커 `#ip`.

```html
<div class="drawers">
  <details class="dr" id="ip-pat">
    <summary>
      <span class="dn">Patents</span><span class="dc">15</span>
      <span class="db">7 registered, 8 filed</span><span class="dy">YYYY–YYYY</span>[chev]
    </summary>
    <div class="dbody">
      <ol class="yg">
        <li><h3 class="yh">2025</h3>
          <ol class="ip-list">
            <li class="it"><div>
              <span class="tt">English title</span>
              <span class="og" lang="ko">국문 원제</span>        <!-- 영문 페이지만 -->
              <p class="au">…<b>K. M. Yu</b>…</p>                 <!-- 논문만 -->
              <p class="mt"><span class="st reg">Registered</span><span>venue</span><a href="https://doi.org/…">DOI …</a></p>
            </div></li>
          </ol></li>
      </ol>
    </div>
  </details> … (pat, sw, paper, report)
</div>
```

| 요소 | 값 |
|---|---|
| `.drawers` | 위 `--line-strong` |
| `.dr` | 아래 `--line` (앵커 오프셋은 4장 `scroll-padding-top`) |
| `summary` | `grid: minmax(0,1.4fr) 64px minmax(0,2fr) 96px 20px`, `align-items: baseline`, `gap: --sp-4`, `padding: --sp-4 0`, `--text-2`. 기본 표식 제거(`list-style: none`, `::-webkit-details-marker`) |
| `.dn` 유형 | `--fs-lg` `--fw-strong` `--text`, 자간 -0.01em |
| `.dc` 건수 | `--font-meta` `--fs-xl` `--fw-medium` `--text`, 오른쪽 정렬, 행간 1 |
| `.db` 내역 | `--fs-sm` `--text-2` |
| `.dy` 연도 범위 | `--font-meta` `--fs-xs` `--text-3`, 오른쪽 정렬 |
| `.chev` | `--icon-sm`, `--icon-stroke-sm`, `--text-3`, `align-self: center` |
| `.dbody` | `padding: 0 0 --sp-5` |
| `.yg > li` | `grid: --col-year minmax(0,1fr)`, `gap: --sp-4`, 위 `--line` |
| `.yh` | `--font-meta` `--fs-xs` `--fw-medium` `--text-3`, `padding-top: calc(--sp-3 + --sp-0)` (국문에서도 `--font-meta` 유지, 7장) |
| `.it` | `padding: --sp-3 0`, 위 `--line` (연도 묶음의 첫 항목은 선 없음) |
| `.tt` | 블록, `--fs-sm` `--fw-medium` 행간 1.5 `--text` |
| `.og` | 블록, `margin-top: --sp-0`, `--font-ko` `--fs-xs` 행간 1.55 `--text-3`, `word-break: keep-all` |
| `.au` | `--fs-xs` `--text-2`, `margin-top: --sp-1`. 본인 이름 `b`는 `--fw-strong` `--text` |
| `.mt` | flex wrap, `gap: --sp-1 --sp-3`, `--fs-xs` `--text-3`, `margin-top: --sp-1`. DOI 링크 `--accent` `--font-meta`, 밑줄은 hover 때만(`--underline-offset`), `overflow-wrap: anywhere` |
| 상태 `.st` | `--dot` 점 + 글자. `registered` 채운 점 `--accent`·글자 `--text-2` / `filed` 빈 점 / `filing`·`pending` 점선 빈 점 |
| 대표 보고서 표시 | 제목 뒤 `.badge.f` "Selected / 대표" (5.7). 시안의 `.sel-mark`는 쓰지 않는다 |

| 상태 | 표현 |
|---|---|
| 닫힘 (기본) | 한 줄만 |
| hover | `summary` 글자 `--text`, chev `--accent` (`--dur`) |
| 열림 | chev `--accent` + `rotate(180deg)` (`--dur`), `summary` `padding-bottom: --sp-2` |
| focus | `summary`에 포커스 링, `outline-offset: calc(-1 * --focus-offset)` (안쪽) |
| 언어 전환 | 별도 페이지라 열린 상태는 유지하지 않는다 (시안은 같은 페이지 다시 그리기라 유지했음) |

**유형별 내용과 콘텐츠**

| 유형 | 컬렉션 | 내역 (`.db`) | 정렬 · 연도 | 항목 메타 |
|---|---|---|---|---|
| Patents / 특허 | `patents` | `N registered, N filed` / `등록 N, 출원 N` (`filed` = `filed` 전체, `ui.ts` `regFiled`) | `date` 내림차순, 연도 = `date` 앞 4자리 | 상태: `registered` → Registered/등록, `filed`이고 `number` 있음 → Filed/출원, `number` 없음 → Filing in progress/출원 진행 중. **`number`는 표시하지 않는다** |
| Software / 프로그램 등록 | `software` | `N registered, N pending` / `등록 N, 등록 진행 중 N` (`regPending`) | `date` 내림차순. `date` 없는 `pending`은 맨 위, 연도 칸에 "Pending / 등록 진행 중" | 상태 `registered` / `pending`. `number` 표시 안 함 |
| Papers / 논문 | `publications` `type: paper` | `with DOI / DOI 연결` | `year` 내림차순 | `authors`(본인 이름 굵게), `venue`, `doi` → `https://doi.org/<doi>` 링크 |
| Reports / 연구보고서 | `publications` `type: report` | `N selected / 대표 N` (`featured` 건수) | `year` 내림차순 | `publisher?`, `featured`면 `.badge.f` Selected/대표 |

- 공통: 제목 `title.en`(영문 페이지) + 원제 `title.ko`(`.og`, `lang="ko"`, 영문 페이지에서 두 값이 다를 때만). 국문 페이지는 `title.ko`만.
- 보고서 총량("50+")은 쓰지 않는다. 콘텐츠 건수(현재 19건) 그대로.
- 반응형: ≤560px `summary`는 `grid-template-columns: minmax(0,1fr) auto 20px`, 영역 `"n c v" "b y ."`, `row-gap: --sp-0`, `.db` `--fs-xs`, `.dy` 줄바꿈 없음. `.yg > li` 1열 `gap: 0`, `.yh` `padding-top: --sp-3`, 묶음 첫 항목 `padding-top: --sp-1`. `.it` 1열.
- 접근성: 네이티브 `details`/`summary` (JS 없이 열고 닫힘, Enter/Space, 펼침 상태 전달). 유형 서랍마다 `id` (`#ip-pat` 등)로 직접 이동 가능. chev `aria-hidden`.
- 모션: 대상 행 `.drawers > details`. 열고 닫기에는 높이 애니메이션 없음 (chev 회전만).
- 남은 일: `publications.url`(논문)은 시안에서 쓰지 않는다. DOI가 없고 `url`만 있는 논문이 생기면 표시 방법 미정(구현 시 시안 제시).

### 5.22 Period ledger row

경력·강의·수상·학력이 함께 쓰는 "기간 | 항목" 행 (3.2.6 A). 세 섹션이 같은 문법.

```html
<!-- Experience: 그룹 없이 바로 -->
<ol class="lg">
  <li class="lg-row cur">
    <span class="lg-when mono"><span class="when-cell"><span>Jul 2026 – Present</span><img class="logo" alt=""></span></span>
    <div><h3>GenON, R&D Group</h3><p class="lg-sub">Director / AI Product Engineer</p><p class="lg-desc">…</p></div>
  </li>
</ol>
<!-- Teaching, Awards: 그룹 머리 + 행 -->
<div class="lg-group">
  <h3 class="lg-label"><span>Books</span><span class="mono">2</span></h3>
  <ol class="lg"><li class="lg-row"><span class="lg-when mono">2023, 2024</span>
    <div><h4><a class="ext" href="…">Title[ext]</a></h4><p class="lg-sub">Org</p><ul class="dl-list">…</ul></div></li></ol>
</div>
```

| 요소 | 값 |
|---|---|
| `.lg-row` | `grid: --row-when minmax(0,1fr)`, `gap: --sp-5`, `padding: --sp-4 0`, 위 `--line` (첫 행 선 없음, 첫 행 `padding-top: 0` — 그룹 머리 아래 첫 행도 같음, 11.7) |
| 그룹 안 행 | `padding: --sp-3 0` |
| `.lg-when` | `--font-meta` `--fs-xs` `--text-3` `tabular-nums`, `padding-top: 3px` |
| `h3` / `h4` | `--fs-md` `--fw-strong` `--lh-row`. 그룹 안 `h4`는 `--fs-sm` 행간 1.5 |
| `.lg-sub` | `--fs-sm` `--text-2`, `margin-top: --sp-0`. 경력은 `--accent` `--fw-medium` (직함). 그룹 안은 `--fs-xs` `--text-3` |
| `.lg-desc` | `--fs-sm` `--text-2`, `--measure`, `margin-top: --sp-2` |
| `.dl-list` | 강의 세부. `--fs-sm` `--text-2`, `--measure`, `padding-left: --sp-4`, 항목 간 `--sp-0`, 표식 `--text-3` |
| `.ext` (제목 링크) | 밑줄 `--line-strong` `--underline-offset`, 외부 아이콘 `--icon-xs` (`margin-left: --sp-1`). hover 글자·밑줄 `--accent` → 5.6 |
| `.lg-group + .lg-group` | `margin-top: --sp-6` |
| `.lg-label` | flex baseline `space-between`, `padding-bottom: --sp-2`, `margin-bottom: --sp-1`, 아래 `--line-strong`, `--fs-2xs` `--fw-strong` `--ls-label` 대문자 `--text-3` (국문 `--fs-xs` `--ls-label-ko`). 건수 `.mono`는 `--fw-regular` |

**로고 위치** (3.2.7 C, 경력 6곳만): 기간 글자 아래, 기간 열 안. `margin-top: --sp-3`, 높이 `calc(--logo-h * --s)`, 최대 폭 `--logo-w`, 왼쪽 정렬. 단색·농도·`--s` 배율은 5.11. 현재 소속과 hover 행은 `--logo-op-cur`. 로고는 장식(`alt=""`) — 회사 이름은 `h3`가 읽힌다.

| 상태 | 표현 |
|---|---|
| 현재 (`.cur`) | `period.status: present`인 경력. 기간 글자 `--accent`, 로고 `--logo-op-cur` |
| hover | 로고만 `--logo-op-cur` (`--dur`). 행 자체는 링크가 아니다 |

| 섹션 | 그룹 | 행 정렬 | 기간 열 | 제목 | 부제 | 본문 |
|---|---|---|---|---|---|---|
| Experience | 없음 (`h3`) | 콘텐츠 순서 (최신 먼저) | `experience.period` + 로고 | `org` | `role` | `summary` |
| Teaching, Books & Advisory | `teaching.kind`: book → teaching → advisory | `years`의 마지막 연도 내림차순, 같으면 첫 연도 | `years` (자유 표기 그대로) | `title` (`url` 있으면 `.ext` 링크) | `org` | `details[]` → `.dl-list` |
| Awards | `awards` | `years` 같은 규칙 | `years` | `title` | `org` | — |

- 그룹 머리 건수는 그룹 항목 수. 그룹 이름(Books/Teaching/Advisory/Awards/Education)은 `src/i18n/`.
- 반응형: ≤560px 1열(`gap: --sp-0`), `.lg-when` `padding-top: 0`. 로고가 있는 칸(`.when-cell`)은 가로 flex `space-between`, `gap: --sp-3`, `margin-bottom: --sp-2`, 로고가 왼쪽(`order: -1`)·`margin-top: 0`·높이 ×0.85, 기간은 오른쪽.
- 접근성: 행은 `ol > li`. 외부 링크 아이콘 `aria-hidden`, `rel="noopener"`.
- 모션: 대상 행 `.lg > .lg-row`. 그룹이 여러 개면 그룹마다 `--i`가 0부터 다시 시작한다 (`:nth-child` 기준).
- 남은 일: 용어집 [확인 필요] 영문 기관명이 Teaching에 그대로 노출됨 → 1.2.11.

### 5.23 Contact

2단 Contact (3.2.8 A): 왼쪽 의뢰 가능 분야 번호 목록 | 오른쪽 이메일·복사·링크.

```html
<section class="card" id="contact" aria-labelledby="h-contact">
  <div class="sec-head"><h2 id="h-contact">Contact</h2></div>
  <div class="ct">
    <div><h3 class="eyebrow">Open to</h3><ul class="avail"><li>…</li></ul></div>
    <div><h3 class="eyebrow">Reach me</h3>
      <div class="reach">
        <div class="mail-row"><a class="mail" href="mailto:…">sguys99@naver.com</a><button class="copy">…</button></div>
        <ul class="links"><li><a href="…">[gh] GitHub</a></li><li><a href="…">[in] LinkedIn</a></li></ul>
      </div></div>
  </div>
  <span class="sr-only" aria-live="polite"></span>   <!-- 복사 알림, 5.8 -->
</section>
```

| 요소 | 값 |
|---|---|
| `.ct` | `grid: minmax(0,1.35fr) minmax(0,1fr)`, `gap: --sp-7` |
| `.eyebrow` | `margin: 0 0 --sp-3`, `--font-meta` `--fs-xs` `--fw-medium` `--ls-eyebrow` 대문자 `--text-3` (국문 `--font-ko` `--fs-sm` `--fw-strong` `--ls-eyebrow-ko`) |
| `.avail` | 위 `--line`, CSS counter |
| `.avail li` | `grid: --col-idx-sm minmax(0,1fr)`, `gap: --sp-2`, `padding: --sp-3 0`, 아래 `--line`, `--fs-sm` `--text`. 번호 `::before` `decimal-leading-zero`, `--font-meta` `--fs-xs` `--text-3`, `padding-top: --sp-0` |
| `.reach` | 위 `--line`, `padding-top: --sp-4`, grid `gap: --sp-4` |
| `.mail-row` | flex wrap, `gap: --sp-2 --sp-3` |
| `.mail` | `--fs-lg` `--fw-medium` `--accent`, 밑줄 `--line-strong` `--underline-offset`, `overflow-wrap: anywhere`. hover 밑줄 `--accent` |
| 복사 버튼 | → 5.8 |
| `.links` | 세로, `gap: --sp-2`. 링크 `--fs-sm` `--text-2`, 아이콘 `--icon` `--icon-stroke`, `gap: --sp-2`. hover `--accent` |

- 콘텐츠: `profile.availability[]`(3~5개) → `.avail`, `profile.contact.email` / `.github` / `.linkedin`. 전화번호는 두지 않는다.
- 반응형: ≤860px 1열, `gap: --sp-6`.
- 접근성: 의뢰 분야는 `ul`이지만 번호는 CSS counter라 장식. 이메일은 `mailto:` 링크로 글자 그대로 노출(복사 실패에 대비). 복사 버튼 이름에 주소를 포함 (5.8).
- 모션: 대상 행 `.ct > *` (두 열이 차례로).
- 기준안 버그: 사이드바 연락처 목록 id `contact`가 이 섹션 id와 충돌 → 사이드바 쪽을 `side-contact`로 바꾼다 (decision-log 3.3, 5.1).

### 5.24 Case study (323-c 케이스 파일)

기준: `g4/case.html` + `g4/332-a2-case.html`(상단 메뉴 표시, 사이드바 폭). 사이드바가 프로젝트 기록표로 바뀌고, 본문은 번호 붙은 문서 한 장. 상단 메뉴는 홈과 같고 Work 탭이 현재로 고정 (5.2).

**페이지 골격**

```html
<aside class="sidebar" aria-label="Project facts">
  <div class="who"><a href="/#about"><img alt=""> Kwang Myung Yu <span>AI Engineer</span></a></div>
  <div><p class="crumb"><a href="/#work">[back] Selected Work</a><span class="pos">01 / 05</span></p>
       <h1 class="cs-title">…</h1></div>
  <dl class="rec">…</dl>
  <nav class="toc" aria-label="On this page"><ol>…</ol></nav>
  <div class="side-foot"><nav class="pn" aria-label="Case studies">…</nav></div>
</aside>
<header class="topbar">…</header>   <!-- 5.2 -->
<main><article class="card doc">
  <p class="lede">…</p>
  <section class="d-sec" id="context" aria-labelledby="h-context">…</section> …
</article>
<div class="pn-end">…</div>   <!-- ≤860px 이전·다음 -->
</main>
<footer>…</footer>   <!-- 5.5, main 바로 뒤 -->
```

| 폭 | 사이드바 | 본문 |
|---|---|---|
| >1100px | `--sidebar` 340px, sticky `top: 0`, `padding: --sp-6 --sp-6 --sp-5`, `gap: --sp-5` | `.doc` `padding: --sp-7` (≤1100px `--sp-6`) |
| 861–1100px | 280px (탭 6개 + 토글이 들어가도록, 3.3.2. 1000→1100은 11.8) | 같음 |
| ≤860px | 상단 블록(`display: block`, `padding: --sp-5 --sp-4 --sp-4`, 자식 간 `--sp-4`). `.who`·`.toc`·`.side-foot` 숨김 → 이동 경로·제목·기록표만 | `.doc` `padding: --sp-5 --sp-4`. 끝에 `.pn-end`. 섹션 이동은 메뉴 시트(5.3)의 "← Selected Work / ← 대표 프로젝트" + 목차 |

#### 5.24.1 기록표 사이드바

| 요소 | 값 |
|---|---|
| `.who` 링크 | 인라인 flex `gap: --sp-2`, `--fs-sm` `--fw-strong`, 직함 `span`은 `--text-3` `--fw-regular`. hover `--accent`. 사진 28px 원(`--radius-pill`, `--photo-ring`, `--photo-filter`, `object-position: top`) |
| `.crumb` | flex wrap, `gap: --sp-1 --sp-3`, `margin-bottom: --sp-3`, `--fs-sm`. 링크 `--text-2` `--fw-medium`, 아이콘 `--icon-sm` `gap: --sp-1h`, hover `--accent`. `.pos` `--font-meta` `--fs-xs` `--text-3` |
| `.cs-title` (h1) | `--font-display` `--fs-xl` `--fw-title` `--ls-title`, 행간 1.28, `text-wrap: balance` (국문 `--ls-title-ko`, 행간 1.4) |
| `.rec` | 위 `--line-strong` |
| `.rec > div` | `grid: 96px minmax(0,1fr)`, `gap: --sp-3`, baseline, `padding: --sp-2 0`, 아래 `--line` |
| `dt` | `--fs-2xs` `--fw-strong` `--ls-label` 대문자 `--text-3` (국문 `--fs-xs` `--ls-label-ko`) |
| `dd` | `--fs-sm` `--lh-row`. 스택은 `--font-meta` `--fs-xs` `--text-2` 행간 1.7 |
| 861–1100px 스택 행 | 스택 행만 키 위·값 아래 (`grid: minmax(0,1fr)`, `gap: --sp-1`). 다른 행은 키 열 96px 그대로 (11.8 2026-11-12) |
| `.side-foot` | `margin-top: auto` (사이드바 바닥), `padding-top: --sp-4`, 위 `--line`, grid `gap: --sp-3` |

| 기록 행 | 필드 | 조건 |
|---|---|---|
| Client / 고객 | `client.name` 또는 `client.label` | `client` 있을 때 |
| Organization / 소속 | `org` | `org` 있을 때 |
| Period / 기간 | `period` (+ `planned`면 배지) | 항상 |
| Role / 역할 | `lead: true`면 "Lead / 총괄" | `lead`일 때만. `role` 필드는 쓰지 않는다 (3.2 결정) |
| Stack / 기술 스택 | `stack[]`을 쉼표로. 이름마다 `span`, 쉼표는 앞 이름의 `span` 안 (7장 줄바꿈, 11.18) | 항상 |

- `.pos`: 케이스 목록 안 순번 / 전체 (두 자리).
- 접근성: 사이드바 `aria-label` "Project facts / 프로젝트 정보". 프로필 사진 `alt=""` (이름이 옆 글자).

#### 5.24.2 번호 목차

| 요소 | 값 |
|---|---|
| `ol` | `list-style: none`, CSS counter |
| `a` | flex `gap: --sp-3`, `padding: 3px 0`, `--fs-sm` `--text-3`. hover `--text` |
| 번호 `a::before` | `decimal-leading-zero`, `--font-meta` `--fs-xs`, `padding-top: 1px`. 색은 아래 버그 참조 |
| 현재 (`aria-current="true"`) | 글자 `--text` `--fw-medium`, 번호 `--accent` |

- 현재 표시: 화면 위 20%~아래 70%를 뺀 띠(`rootMargin: -20% 0px -70% 0px`)에 들어온 `.d-sec`에 `aria-current`를 맞춘다 (6.3. 홈의 25% 판정선과 다름). 상단 메뉴 탭은 Work 고정이고 목차만 움직인다.
- **시안 버그**: 비현재 번호 색이 `--line-strong`(라이트 1.62:1)이라 4.5:1 미달 → `--text-3`으로 바꾼다 (번호가 글자로 읽힐 수 있으므로).

#### 5.24.3 본문 섹션

| 요소 | 값 |
|---|---|
| `.lede` | `--fs-lg` `--text`, 행간 1.55, `max-width: 60ch`, `margin-bottom: --sp-6`. 내용 `summary` |
| `.d-sec` | `grid: --col-idx minmax(0,1fr)`, `gap: 0 --sp-3`, `padding: --sp-6 0`, 위 `--line` (앵커 오프셋은 4장 `scroll-padding-top`) |
| `.no` | 두 자리 번호, `--font-meta` `--fs-sm` `--accent`, 행간 1.75, `aria-hidden` |
| `h2` | `--fs-lg` `--fw-title` `--ls-title`/`-ko`, 행간 1.4, `margin-bottom: --sp-3` |
| `h3` (Key decisions) | `margin: --sp-5 0 --sp-2`, `--fs-xs` `--fw-strong` `--ls-label` 대문자 `--text-3` (국문 `--fs-sm` `--ls-label-ko`) |
| `.bl` 목록 | grid `gap: --sp-2`. `li` `padding-left: --sp-4` `--text-2` `--measure`. 표식 `::before` 가로선 7×1px `--text-3`, `top: 0.8em` |
| 성과 `.oc` | `li` `--text` `--fw-medium`. 표식 `--dot` 정사각 `--accent`, 모서리 1px, `top: 0.6em` |
| 진행 중 배지 | 성과 제목 옆 `.badge.live`(테두리·글자 `--accent`, 간격은 `.hd` `gap: --sp-1 --sp-2`) "In progress / 진행 중" → 5.7 |
| 관람 단계 `.steps` (11.13) | 평면도 아래 도입 문장(`--text-2` `--measure`, 위 `--sp-4`) + 번호 목록 2열(`gap: --sp-4 --sp-5`, 열 폭 ≤560px면 1열). 번호 원 20px `--accent` 바탕·`--surface` 글자 `--font-meta` `--fs-2xs`, 단계 이름 h3 `--fs-md` `--fw-strong` `--text`(대문자 라벨 아님), 설명 `--fs-sm` `--text-2`, 기능 꼬리표 `--font-meta` `--fs-xs` `--text-3`. 번호는 평면도 정차 지점(`marks`) 번호와 같다 |

| 순서 | id | 제목 영문 / 국문 | 필드 | 조건 |
|---|---|---|---|---|
| 01 | `context` | Context / 배경 | `caseStudy.context[]` + `caseStudy.screens` 실서비스 화면(목록 아래, 5.24.17) | 항상. 화면은 있을 때만 (11.16) |
| 02 | `problem` | Problem / 문제 | `caseStudy.problem[]` | 항상 |
| 03 | `role` | My role / 역할 | `caseStudy.role[]` | 항상 |
| 04 | `approach` | Approach / 접근 | `caseStudy.approach[]` + (`diagrams/<slug>.yaml`의 `approach` 그림, `selection` 선별 단위 격자, `matrix` 분류 매트릭스, `caseStudy.domains` 도메인 표, `results` 실험 결과 차트) + `decisions[]` 표 + `caseStudy.compare` 비교 | 그림·표·차트·결정 표·비교는 각각 있을 때만 (5.24.4, 5.24.14, 5.24.15, 5.24.11, 5.24.6, 5.24.7) |
| 05 | `prompt` | System prompt / 시스템 프롬프트 | `diagrams/<slug>.yaml`의 `prompt`(회로도) + `repomap`(저장소 지도, 그림 아래 `--sp-5`, 5.24.13) | 둘 중 하나가 있을 때만 (11.16) |
| 06 | `stack` | From command to torque / 명령에서 토크까지 | `diagrams/<slug>.yaml`의 `stack`(계층 계단) | 있을 때만 (5.24.9, 11.15) |
| 07 | `journey` | Visitor journey / 관람 동선 | `diagrams/<slug>.yaml`의 `journey`(평면 개념도) + `caseStudy.journey`(도입 문장, 단계 목록) | 그림이 있을 때만 (11.13) |
| 08 | `arch` | Architecture / 아키텍처 | `diagrams/<slug>.yaml`의 `arch`(회로도), 없으면 `caseStudy.architecture`(표). 그 아래 `caseStudy.archNote`(한 줄)와 `caseStudy.hardware`(표준 구성, 5.24.12) | 둘 중 하나가 있을 때만. 없으면 번호가 당겨진다 |
| 09 | `flow` | Service flow / 서비스 흐름 | `diagrams/<slug>.yaml`의 `flow`(회로도) | 있을 때만 (11.10) |
| 10 | `safety` | Safety / 안전 체계 | `diagrams/<slug>.yaml`의 `safety` 그림 + `caseStudy.safety[]` 목록(그림 아래, 위 `--sp-5`) | 둘 중 하나가 있을 때만 (11.13) |
| 11 | `loop` | Learning loop / 학습 루프 | `diagrams/<slug>.yaml`의 `episode`(에피소드 해부 + 루프) + `caseStudy.loop[]` 목록(그림 아래) | 그림이 있을 때만 (5.24.10, 11.15) |
| 12 | `roadmap` | Roadmap / 로드맵 | `diagrams/<slug>.yaml`의 `gantt`(로드맵 Gantt) | 있을 때만 (5.24.16, 11.17) |
| 13 | `outcome` | Outcome / 성과 | `caseStudy.outcome[]` + `caseStudy.roadmap` 역할 분담 | 항상. `period.status`가 `present`/`planned`면 진행 중 배지. 역할 분담은 있을 때만 (5.24.8) |

결정 표(`.tbl`): 열 Decision / Why / Trade-off (결정 / 이유 / 트레이드오프) ← `decisions[].title` / `.rationale` / `.tradeoff`. 시안은 "Decision"·"Why"를 코드에 직접 썼다 → `src/i18n/`로. 칸 문구의 형식(결정 제목은 고른 것을 담은 명사구, 국문 종결과 마침표)은 1장 어조 표의 "그림 설명, 결정 근거" 행 (11.18).

#### 5.24.4 아키텍처: 회로도 (diagrams) 또는 표 (layers / flows)

케이스마다 `src/content/diagrams/<slug>.yaml`이 있으면 회로도를, 없으면 아래 표를 쓴다 (3.2.3 C의 "그림 대신 표"를 11.10에서 바꿈). 현재 회로도는 SCM, 고객 상담 어시스턴트, 원자재 가격 예측, 그린소재 재고 조합 최적화, 도슨트 휴머노이드, GenP 휴머노이드 제품, 법령 검색 Agentic RAG 7건, 나머지는 표.

**회로도** (`src/components/Diagram.astro`, g9 시안 A)

| 요소 | 값 |
|---|---|
| 파일 | `legend[]`(종류·라벨, 기본 범례) + 자리별 다이어그램: `problem`(Problem 목록 위), `approach`(Approach 목록 아래, 결정 표 앞), `arch`(Architecture 섹션), `flow`(Service flow 섹션), `journey`(Visitor journey 섹션), `safety`(Safety 섹션) (11.13). 각 다이어그램은 `width`·`height`(SVG 단위), `zones[]`, `nodes[]`, `edges[]`, 선택으로 자기 `legend`(기본 범례를 대신함). 좌표는 4px 격자, 스키마가 id 중복과 연결·말풍선 대상 id를 검사 (11.11). 같은 파일의 `results`는 그림이 아닌 실험 결과 차트(5.24.6, 11.12), `stack`·`episode`는 전용 그림(5.24.9, 5.24.10, 11.15). 선택으로 `divider`: 그림을 가로지르는 포인트 색 점선(`y`) + 가림 바탕 위 라벨(`x` 가운데, 8px `--font-meta` `--accent`). 그림마다 1개, 예: 맞춤 경계 (11.15) |
| 노드 종류 `kind` | `sllm` 바탕 `--accent-soft` + 선 `--accent` (포인트 색은 여기에만) / `llm` 바탕 `--surface` + 선 `--text-2` 1.2 / `logic` 바탕 `--chip` + 선 `--line-strong` 0.8 / `plain` 바탕 `--surface` + 선 `--line-strong` / `input` 같은 바탕 + 점선 `4 3`. sLLM이 없는 케이스는 `focus`(바탕 `--accent-soft` + 선 `--accent`, 그림의 초점 1곳)와 `new`(바탕 `--surface` + 선 `--accent` 1.2, 버전별로 추가된 것)를 쓴다 (11.11). LLM이 아닌 자동화 단계는 `step`(`llm`과 같은 모양), 예/아니오 판정은 `decision`(마름모, 바탕 `--surface` + 선 `--text-2` 1.2, 이름은 `\n`으로 2줄) (11.14). 경로가 거치지 않는 계층이나 연동하지 않는 시스템은 `ghost`(바탕 없음 + 점선 `2 3` `--line-strong`, 이름 `--text-3`) (11.13). 모서리 6 |
| 글자 | 이름 12px `--fw-strong` `--text` (`\n`으로 줄바꿈, 14px 간격), 부제 9px `--font-meta` `--text-3`. 서체는 페이지 상속(국문 Pretendard). 크기는 diagram-design 기준 |
| 영역 `zones` | 바탕 `--bg`, 모서리 8, 이름 12px `--fw-strong` `--text-2` 왼쪽 위. 다른 영역 안의 영역은 바탕 `--surface` + 선 `--line-strong`. `center: true`면 위에서 내려오는 연결선 위에 이름을 가운데 두고 바탕색으로 가린다 |
| 연결선 `edges` | `d`에 직각 경로(모서리 반지름 8), 선 `--text-3` 1.2, 화살촉 같은 색. `style: back`은 점선(돌아가는 길), `both`는 양쪽 화살촉, `acc`는 포인트 색 경로(선 `--accent` 1.6, 화살촉·라벨도 `--accent`. 그림마다 1개, 예: 안전 채널) (11.13), `dash`는 점선 한 방향(옵션·원격 연결), `remote`는 점선 양방향 (11.15). 라벨 `anchor`는 `start`·`middle`·`end`. 선끼리 경로를 공유하지 않고, 한 변에서 여러 선이 나가면 연결 지점을 12px 이상 띄운다 (diagram-design 규칙 3·4). 라벨 8px `--font-meta` `--text-3` 자간 0.06em, 선과 6~10px 띄우고(`anchor: start`는 세로선 옆) 항상 가림 바탕을 깐다: 바깥 영역 안이면 `--bg`, 그 밖은 `--surface` |
| 범례 | 그림 아래 가는 선(`--line`) + 종류별 견본 16×12. 고충 번호·정차 지점은 `mark`(포인트 색 원), 여정 접점은 `dot-own`·`dot-out`, `acc` 연결선은 `acc-line`(포인트 색 짧은 선), 점선 연결선은 `dash-line`, `divider`는 `acc-dash`(포인트 색 짧은 점선) (11.15) |
| 영역 메모 `zones[].note` | 영역 이름 줄 오른쪽 끝에 짧은 글(지표 등), 12px `--font-meta` `--text-2`. `accent: true`는 `--accent` `--fw-strong` (11.11) |
| 고객 여정 (11.11) | `stages`: 위쪽 단계 띠(`--chip` 갈매기형, 12px `--fw-medium` `--text-2`). `curve`: 접점을 잇는 경로(`--text-2` 1.4, 연결선이 아닌 경로라 직각 규칙의 예외). `dots`: 접점 r5, `own` 채움 `--text`·이름 아래 / `out` 빈 원·이름 위. `callouts`: 고충 말풍선(바탕 `--surface` + 선 `--line-strong`, 글 12px `--text-2` 두 줄) + 왼쪽 위 번호 원 r8 `--accent`(숫자 9px `--surface`) + 점선 지시선(`2 2`)이 `px`·`py`까지 |
| 평면도·안전 (11.13) | `zones[].dash`: 평면 위에 표시한 구역(바탕 없음 + 점선 `4 3` `--line-strong`). `marks`: 정차 지점 번호(높이 24 `--accent`, 한 글자면 원, "1–2"처럼 길면 알약형, 숫자 9px `--surface`) + 이름·부제를 `lx`·`ly`에(`anchor` start·middle·end). 연결선은 mark id를 끝점으로 쓸 수 있다. `route`: 걷는 구간을 굵은 선(`--text-2` 4, 둥근 끝)으로, 연결선 아래. `rings`: 한 점 둘레의 거리 원(점선 `--text-3` 1.2, `accent: true`는 바탕 `--accent-soft` + 실선 `--accent`), 원 위쪽에 라벨 12px `--fw-strong`(가림 바탕 `--bg`), 가운데 점 r9 `--text` + 이름 9px. `texts`: 그림 안 짧은 설명 9px `--font-meta` `--text-3` |
| 행 이름·척추 (11.16) | `texts[].style: name`은 그림 안 행 이름(12px `--fw-strong` `--text`, 노드 이름과 같음), 기본 `note`는 9px mono 설명. `bullet: true`는 글자 12px 왼쪽에 점 r3 `--text-3`. 연결선 `style: line`은 화살촉 없는 선(행 이름이 매달리는 척추)이고 화면 낭독기의 "연결" 목록에서 뺀다 |
| 폭 | 본문 열 100%, SVG `min-width: 640px`. 열이 640px보다 좁으면(861–1100px, ≤860px) 그림 안에서 가로 스크롤, 그 아래 `dgScroll` 안내(`--fs-xs` `--text-3`, 컨테이너 쿼리). 페이지 가로 스크롤은 없음 |
| 그리는 순서 | 단계 띠 → 영역 → 거리 원·설명 → 걷는 구간 → 연결선·경로 → 연결선 위 라벨 → 말풍선 → 노드 → 정차 지점 → 접점 → 범례 |

- 접근성: SVG는 `aria-hidden`. 스크롤 상자는 `role="region"` + `aria-label`(섹션 제목) + `tabindex="0"`(키보드 스크롤, 포커스 테두리). 같은 내용을 `.sr-only`로: "Components / 구성 요소" 목록(노드와 접점을 가장 안쪽 영역별로, `logic`·`plain` 외의 종류는 범례 라벨을 괄호로) + "Connections / 연결" 목록(`dgThen`, `dgBack`, `dgWith`, 연결선이 있을 때만. `dgWith` 국문은 `{a}, {b} 연동`: "와/과"는 `{a}` 끝 글자의 받침에 따라 달라 자동으로 붙이지 않는다, 11.18) + 경로(`dgPath`, 접점 순서. 정차 지점이 있으면 "번호 이름" 순서) + "Pain points / 고충" 번호 목록(인용과 대상 접점) + 거리 원(`dgRings`, 가운데 이름과 원 라벨) + `texts` 문장. 이름이 같은 노드는 연결 문장에 영역 이름을 붙인다.
- 섹션 안에 그림 제목(figcaption)은 두지 않는다. 섹션 제목이 이름이다.
- 고객 내부 명칭(시스템·플랫폼·제품명)과 인프라 사양은 일반 명칭으로 바꿔 그린다 (CLAUDE.md 규칙 3, tasks.md 1.5.2 공개 범위).

**표** (회로도가 없는 케이스)

계층 한 줄 = 행.

```html
<table class="tbl ledger">
  <thead><tr><th scope="col">Layer</th><th scope="col">Components</th><th scope="col">Flows</th></tr></thead>
  <tbody><tr>
    <td><span class="n">01</span> Data</td>
    <td data-l="Components"><ul><li>…</li></ul></td>
    <td data-l="Flows"><span class="flow-col"><span class="flow">→ 02 Agent <em>(query)</em></span>
                                              <span class="flow back">↩ 01 Data</span></span></td>
  </tr></tbody>
</table>
```

| 요소 | 값 |
|---|---|
| `.tbl` | 폭 100%, `border-collapse: collapse`, `--fs-sm` |
| `th` | 왼쪽 정렬, `--fw-medium` `--fs-2xs` `--ls-eyebrow` 대문자 `--text-3`, `padding: 0 --sp-3 --sp-2 0`, 아래 `--line-strong` (국문 `--fs-xs` 자간 0) |
| `td` | 위 정렬, `padding: --sp-3 --sp-3 --sp-3 0`, 아래 `--line`(마지막 행 없음), `--text-2` 행간 1.5. 첫 열 `--text` `--fw-medium`, 아키텍처 표에서는 `width: 1%; white-space: nowrap` |
| `.n` 계층 번호 | `--font-meta` `--fs-xs` `--accent` `--fw-regular` |
| `td ul` | 표식 없음, grid `gap: --sp-0` |
| `.flow` | `--font-meta` `--fs-xs` `--text-2`, 줄바꿈 없음. 앞으로 가는 흐름 `→ NN 계층명`, 뒤로 돌아가는 흐름(대상 순번 < 현재) `↩`·`--text-3`. 흐름 라벨 `em`은 기울임 없이 `--text-3`, 괄호로 감싼다 (`→ 02 Agent (query)`, 11.18) |
| 결정 표의 3열 `.to` | `--text-3` |

- 콘텐츠: `caseStudy.architecture.layers[]`(`id`, `label`, `nodes[]`) → 행 순서·번호·구성 요소. `flows[]`(`from`, `to`, `label?`) → `from` 계층 행의 흐름 칸. 스키마가 `from`/`to`가 있는 `id`인지 검사한다.
- 반응형: ≤560px 표를 쌓인 기록으로 (`table`·`tr`·`td` `display: block`). `thead`는 시각적으로 숨김(`.sr-only`와 같은 규칙), `tr` `padding: --sp-3 0` + 아래 `--line`, `td` `padding: 0 0 --sp-1`. 라벨은 `td[data-l]::before`(`--fs-2xs` `--ls-eyebrow` 대문자 `--text-3`, `margin-top: --sp-1`; 국문 `--fs-xs` 자간 0). 첫 열 `nowrap` 해제.
- 접근성: 진짜 `table` + `th scope="col"`. 쌓인 모양에서도 `thead`는 남아 있어 읽힌다. 화살표 글자(→ ↩)는 [구현 기본값] `aria-hidden` + `.sr-only` "to / back to"로 바꾼다. 이유: 화면 낭독기가 기호를 다르게 읽음.
- 클래스 이름: 시안의 `.ledger`(아키텍처 표)는 홈 전체 프로젝트 원장(`.ledger`, 5.19)과 이름이 겹치고 `.n`·`.stk`·`.sum`도 여러 컴포넌트가 다르게 쓴다. 구현은 Astro 컴포넌트 범위 스타일로 분리한다.

#### 5.24.5 이전·다음

| 요소 | 값 |
|---|---|
| `.pn` | grid `gap: --sp-1`, `nav aria-label="Case studies / 케이스 스터디 목록"` |
| `.pn-a` | `grid: auto minmax(0,1fr)`, `gap: --sp-2`, baseline, `padding: 3px 0`, `--fs-sm` `--text-2`. hover `--accent` |
| `.pn-k` | 인라인 flex `gap: --sp-1`, `--font-meta` `--fs-xs` `--text-3`, `min-width: 64px`. 아이콘 `--icon-xs` `--icon-stroke-sm`: Previous 앞에 ←, Next 뒤에 → |
| `.pn-t` | 제목 한 줄 말줄임 (`ellipsis`) |
| 끝 항목 | 첫 케이스는 Previous, 마지막은 Next를 그리지 않는다 (순환 없음) |
| ≤860px `.pn-end` | 본문 아래, `margin-top: --sp-2`. 링크마다 `padding: --sp-3 0` + 위 `--line`, 1열 `gap: --sp-1`: 라벨 `.pn-k`를 제목 위에 `--fs-2xs` 대문자 `--ls-label`(국문 `--fs-xs` `--ls-label-ko`, 대문자 없음), `min-width` 없음. 제목 `.pn-t` `--fs-md` `--fw-medium` `--text`, 줄바꿈 허용, 링크 hover 때 `--accent` (11.8 2026-11-12) |

- 순서: `featured: true`이고 `caseStudy`가 있는 프로젝트, `order` 오름차순 (현재 6건). 링크 `rel="prev"`/`"next"`.
- 접근성: 링크 이름 = "Previous" + 제목 전체(말줄임은 시각만).

**케이스 스터디 모션**: 331-c 시안은 홈만 다룬다. 케이스 페이지는 등장·순서 효과 없이 hover 전환(`--dur`)과 상단 메뉴·메뉴 시트 모션(5.2, 5.3)만 둔다 [구현 기본값]. 이유: 한 장짜리 문서라 앵커 이동이 많고, 시안에 기준이 없음.

**미정·확인**
- 기간 옆 "Planned / 예정" 배지: 홈과 CV는 `planned`를 "In progress / 진행 중"으로 표시한다. 케이스 기록표도 같은 문구로 맞춘다 (11.5).
- 시안의 UI 문구 `domain`(분야)은 정의만 있고 기록표에 쓰이지 않는다 → 기록표에 Domain을 넣지 않는다(시안 그대로).

#### 5.24.6 실험 결과 차트 (results)

Approach 목록 아래(그림 `approach`가 있으면 그 아래), 결정 표 앞. 소제목 h3 "Experiment results / 실험 결과"(`resTitle`, 결정 표 제목과 같은 모양). `src/components/ResultsChart.astro`, g10 시안 B (11.12). 현재 원자재 가격 예측 1건.

| 요소 | 값 |
|---|---|
| 파일 | `diagrams/<slug>.yaml`의 `results`: `max`(축 끝 %), `ticks[]`, `target`·`benchmark`(`value` + `label`), `ruleNote`, `settings[]`(`short` 열 머리, `name` 화면 낭독기용), `rows[]`(`label`, `mape`, `rule` 또는 `set[]`, `best`), `note`. 스키마가 규칙 행에는 `set`이 없고 모델 행의 `set` 길이가 `settings`와 같은지, `mape` ≤ `max`, `best` 1개 이하인지 검사 |
| 배치 (SVG 720 단위) | 이름 0–180, 막대 188–428(0–`max`%), 설정 열 476부터 44 간격. 행 32, 규칙 행과 모델 행 사이 8 더 띄우고 가는 선(`--line`) |
| 막대 | 높이 12, 모서리 2. 규칙 기반 바탕 `--chip` + 선 `--line-strong` 0.8 / 모델 바탕 `--surface` + 선 `--text-3` / `best` 바탕 `--accent-soft` + 선 `--accent` 1.2 (포인트 색은 여기에만). 끝에 값 9px `--font-meta` `--text-3`(`best`는 `--accent` `--fw-strong`) |
| 기준선 | 목표 점선(`4 3`), 벤치마크 점선(`1 3` 둥근 끝), 둘 다 `--text-3`, 막대 뒤. 위에 라벨 8px `--font-meta` 자간 0.06em |
| 설정 행렬 | 원 r4: 쓴 설정 채움 `--text-2`, 안 쓴 설정 빈 원 `--line-strong`, `best` 행은 `--accent`. 규칙 행은 원 대신 `ruleNote` |
| 글자 | 이름 12px `--text`(규칙 행 `--text-2`, `best` `--fw-strong`), 열 머리·눈금 9px `--font-meta` `--text-3` |
| 아래 | 눈금 축(`--line-strong`), 주석 `note` `--fs-xs` `--text-3` `max-width: --measure` |
| 폭 | 회로도와 같이 `min-width: 640px`, 좁은 열에서 그림 안 가로 스크롤 + `dgScroll` 안내 |

- 접근성: SVG는 `aria-hidden`, 스크롤 상자는 `role="region"` + `aria-label`(소제목) + `tabindex="0"`. 같은 수치를 `.sr-only` 안의 진짜 표로(`caption` 소제목, 열: Configuration / 구성, MAPE, 설정 이름. 칸은 `resUsed`·`resUnused`, 규칙 행은 `ruleNote`). 표는 내용보다 좁아지지 않으므로 `.sr-only`는 감싸는 `div`에 둔다.

#### 5.24.7 선택지 비교 (compare)

Approach의 결정 표 아래 소제목(h3, 제목은 콘텐츠 `compare.title`). `src/components/Comparison.astro`, g13 시안 C (11.13). 현재 도슨트 휴머노이드(기종 선정), 법령 검색(두 지식원, 이미지 없음, 11.16) 2건.

| 요소 | 값 |
|---|---|
| 콘텐츠 | `caseStudy.compare`: `title`, `options[2]`(`name` 글자 또는 언어별, `image`·`alt` 선택), `pick`(고른 쪽 0/1, 선택), `rows[]`(`label`, `values[2]`), `verdict`, `credit`(이미지가 있으면 필수). 스키마가 이미지·`alt`를 두 옵션 모두 있거나 모두 없게 검사. 이미지는 `src/assets/`에 두고 콘텐츠 파일 기준 상대 경로(`image()`), `<Picture>` AVIF/WebP 180·360w |
| 이미지 줄 | 표 열과 맞춘 grid `22% 39% 39%`(첫 칸 비움), `align-items: end`, 이미지 `max-width: 180px` + 선 `--line` + `--radius-sm`(흰 바탕 제품 사진이 다크 모드에서 떠 보이지 않게). 아래 출처 `--fs-xs` `--text-3` |
| 표 | 5.24.4 `.tbl`과 같은 값. 첫 열(항목) 22%, 행 머리 `th scope="row"` `--text` `--fw-medium`. 머리는 제품명이라 대문자로 바꾸지 않음(`--fw-medium`). 고른 열: 머리 `--text` + 아래 선 `--accent`, 칸 `--text`(다른 열 `--text-2`), 머리 옆 배지 "Selected / 선정"(`cmpPick`, 테두리·글자 `--accent`, `--fs-2xs` 대문자, 국문 `--fs-xs`) |
| 결론 | `verdict` `--fs-sm` `--text-2` `--measure`, 위 `--sp-3` |
| 좁은 열 (≤560px 컨테이너) | 이미지 2열, 표는 쌓인 기록(5.24.4 표와 같은 규칙). 값마다 `data-l`로 제품명을 붙이고, 고른 쪽은 괄호로 `cmpPick`을 덧붙인다 (`AgiBot X2 Ultra (Selected)` / `AgiBot X2 Ultra (선정)`, 11.18) |

- 접근성: 이미지 `alt`는 콘텐츠에서(언어별). 표 머리 첫 칸은 `.sr-only` "Criterion / 항목"(`cmpCriterion`).
- 제품 사진은 제조사 이미지라 `credit`으로 출처를 표기한다 (11.13).
- 이미지가 없으면 이미지 줄과 출처를 그리지 않고 표가 소제목 바로 아래에서 시작한다(`.tbl.solo`, 위 여백 0). `pick`이 없으면 어느 열도 강조하지 않는다. 둘 다 함께 쓰는 선택지(지식원 비교)에 쓴다 (11.16).

#### 5.24.8 단계별 역할 분담 (roadmap)

Outcome 목록 아래 소제목(h3, 제목은 콘텐츠 `roadmap.title`). `src/components/RoleShift.astro`, g13 시안 B (11.13). 현재 도슨트 휴머노이드 1건.

| 요소 | 값 |
|---|---|
| 콘텐츠 | `caseStudy.roadmap`: `title`, `tasks[]`(2–6개, `\n`으로 열 머리 2줄), `stages[]`(2–4개, `label` + `robot`: 앞에서부터 로봇이 맡는 업무 수), `note`. 스키마가 `robot` ≤ 업무 수인지 검사 |
| 배치 (SVG 720 단위) | 단계 이름 0–144(12px `--fw-strong` `--text-2`), 업무 칸 152부터 8 간격으로 720까지 같은 폭. 열 머리 12px `--text-2` 가운데. 단계 행 56 간격, 칸 높이 28 모서리 4 |
| 칸 | 로봇: 바탕 `--accent-soft` + 선 `--accent`, 글자 "Robot / 로봇" `--accent` `--fw-strong`. 직원: 바탕 `--chip`, 글자 "Staff / 직원" `--text-3` (`rsRobot`·`rsStaff`) |
| 인계선 | 로봇이 직원에게 넘기는 칸 사이에 세로선 `--text` 1.6 (모두 직원이거나 모두 로봇이면 없음) |
| 아래 | `note` `--fs-sm` `--text-2` `--measure`, 위 `--sp-3` |
| 폭 | 회로도와 같이 `min-width: 640px`, 좁은 열에서 그림 안 가로 스크롤 + `dgScroll` 안내 |

- 접근성: SVG는 `aria-hidden`, 스크롤 상자는 `role="region"` + `aria-label`(소제목) + `tabindex="0"`. 같은 내용을 `.sr-only` 안의 진짜 표로(`caption` 소제목, 열 Task / 업무(`rsTask`)와 단계, 칸 로봇·직원). 표는 감싸는 `div`에 `.sr-only`를 둔다(5.24.6과 같은 이유).

#### 5.24.9 명령에서 토크까지 (stack)

Approach 다음 섹션 "From command to torque / 명령에서 토크까지"(`cs_stack`). `src/components/LayerStack.astro`, g14 시안 A (11.15). 현재 GenP 1건.

| 요소 | 값 |
|---|---|
| 콘텐츠 | `diagrams/<slug>.yaml`의 `stack`: `command`(맨 위 명령), `descent`(오른쪽 위 한 줄), `layers[2–5]`(`name`, `does`, `where`, `out` 표본 라벨, `sample` `coords`·`chunk`·`joints`·`torque`, `value` 좌표·식 글자, `focus`), `note`(그림 아래) |
| 배치 (SVG 720 단위) | 명령 상자 0–40(점선, `input`과 같은 모양). 계층 행 높이 80, 104 간격, 상자 폭 280을 행마다 24씩 오른쪽으로(계단). 표본 칸 360–720, 바탕 `--bg`, 왼쪽 위 라벨 8px `--font-meta`. 상자와 표본 칸 사이 점선(`2 3`) |
| 상자 | 바탕 `--surface` + 선 `--line-strong`. `focus` 1곳은 `--accent-soft` + `--accent`(표본 라벨도 `--accent`). 안 글자: `L1`(9px mono) + 이름 12px `--fw-strong`, 하는 일 12px `--text-2`, 위치 9px mono `--text-3` |
| 표본 | `coords` 3축 + 점 + 값 16px mono. `chunk` 16×29 칸(6×3, 간격 1) `--accent` 농도 변화. `joints` 29개 눈금(`--text-2` 2px). `torque` 식 12px mono. 모두 예시 모양이며 실측값이 아님(`note`에 "예시") |
| 폭 | 회로도와 같이 `min-width: 640px`, 좁은 열에서 그림 안 가로 스크롤 + `dgScroll` |

- 접근성: SVG는 `aria-hidden`, 스크롤 상자 `role="region"` + `aria-label`(섹션 제목). `.sr-only` 순서 목록: 명령, 계층마다 "이름: 하는 일 (위치). 출력: 값", 그리고 `descent`.

#### 5.24.10 에피소드 해부와 학습 루프 (episode)

Outcome 앞 섹션 "Learning loop / 학습 루프"(`cs_loop`). `src/components/EpisodeLoop.astro`, g14 시안 C (11.15). 현재 GenP 1건.

| 요소 | 값 |
|---|---|
| 콘텐츠 | `diagrams/<slug>.yaml`의 `episode`: `segments[2–5]`(구간 이름), `tracks[5]`(`name`, `key` 한 글자: 언어·영상·상태·행동·결과), `instruction`, `result`, `steps[4]`(`name`, `sub`, `focus`), `back`(되돌림 라벨), `metrics`, `note`. 아래 글은 `caseStudy.loop[]` 목록(위 `--sp-5`) |
| 배치 (SVG 720 단위) | 트랙 이름 0–104, 시간축 120–680, 구간 이름 위, 구간 경계 점선. 트랙 36 간격: 언어 막대(지시문), 영상 프레임 14칸(`--chip`), 상태 곡선(`--text-2`), 행동 35칸(`--accent` 농도), 결과 선 + 알약(`--accent-soft` + `--accent`). 232에 가는 선, 252부터 4단계 상자(폭 140, 48 간격, 화살표) |
| 되돌림 | 마지막 상자 아래에서 첫 상자 아래로 포인트 색 경로(1.6, 모서리 8) + 가운데 라벨 8px mono `--accent` 가림 바탕. 포인트 색은 이 경로, `focus` 단계, 행동 칸, 결과 알약 |
| 아래 | `note`, `metrics` 각 `--fs-sm` `--text-2` |
| 폭 | `min-width: 640px`, 좁은 열에서 그림 안 가로 스크롤 + `dgScroll` |

- 접근성: SVG `aria-hidden`. `.sr-only`: 지시문과 구간 순서·결과, 트랙 이름, 4단계 순서 목록, 되돌림 라벨.

#### 5.24.11 도메인 표 (domains)

Approach 그림 아래 소제목(h3, 제목은 `domains.title`). `src/components/DomainTable.astro`, g14 시안 B (11.15). 현재 GenP 1건.

| 요소 | 값 |
|---|---|
| 콘텐츠 | `caseStudy.domains`: `title`, `heads`(`domain`·`basic`·`tech`·`measure` 열 머리), `items[2–4]`(`name`, `focus`, `status`(`kind` `done`·`draft`·`todo` + `label`), `basic`, `option`, `tech`, `measure`), `note` |
| 표 | 5.24.4 `.tbl`과 같은 값, 첫 열 22%. 행 머리(`th scope="row"`) 안에 이름(`--text` `--fw-medium`) · 성격(`--fs-xs` `--text-3`) · 상태 배지를 쌓는다(그리드는 칸 안 `span`에 둬서 행 선이 어긋나지 않게). 기본 팩 칸 아래 "+ 옵션 팩"(`--fs-xs` `--text-3`) |
| 상태 배지 | `--fs-2xs`(국문 `--fs-xs`), 테두리 `--line-strong`. `done` 테두리·글자 `--accent`, `todo` 점선 + `--text-3` |
| 아래 | `note` `--fs-xs` `--text-3` |
| 좁은 열 (≤560px 컨테이너) | 쌓인 기록(5.24.4 표와 같은 규칙), 값마다 `data-l`로 열 머리 |

#### 5.24.12 표준 구성 (hardware)

Architecture 그림 아래 소제목(h3, 제목은 `hardware.title`). 그 위에 `caseStudy.archNote` 한 줄(`.fig-note`, `--fs-sm` `--text-2`, 위 `--sp-3`). `src/components/StandardSet.astro`, g14 시안 C + 시안 A의 사양 띠 (11.15). 현재 GenP 1건.

| 요소 | 값 |
|---|---|
| 콘텐츠 | `caseStudy.hardware`: `title`, `image`(`src/assets/`, 콘텐츠 기준 상대 경로), `alt`, `robot`·`server`·`external`(`name`, `sub`, `items[]` 이름·값), `links`(`robotServer` 두 줄, `serverExternal`), `specsTitle`, `specs[]`(라벨·값), `credit` |
| 그림 (SVG 720 × 216) | 제품 사진 0–216(흰 바탕 + `--line` 테두리, `getImage` 400w WebP), 서버 선화 296–448(`--surface` + 슬롯 4칸), 외부 상자 556–712(점선). 연결선 y 108: 로봇↔서버 실선 양방향 + 위·아래 라벨, 서버↔외부 점선 양방향 + 라벨. 라벨 8px mono `--text-3`. 외부 상자 글자 `LLM, STT, TTS` (쉼표, 11.18). `min-width: 640px` + 가로 스크롤 |
| 목록 | 3열 grid `30% 34% 24%`(`space-between`): 이름 `--fs-sm` `--fw-strong`, 부제 mono `--fs-xs` `--text-3`, 항목 행마다 위 `--line`, 이름 `--text-2` / 값 mono `--fs-xs` `--text-3` 오른쪽 정렬 |
| 로봇 사양 | 소제목(h4) 아래 굵은 선(`--line-strong`) + 3열 grid(`gap: --sp-3 --sp-4`): 라벨 `--fs-2xs` 대문자 `--text-3`(국문 `--fs-xs`), 값 `--fs-sm` `--text-2` |
| 좁은 열 (≤560px 컨테이너) | 목록·사양 1열 |

- 접근성: SVG `aria-hidden`, 스크롤 상자 `role="region"` + `aria-label`(소제목). `.sr-only` 문장: 영문 `{alt}. {robot} and {server}: {robotServer}. {server} and {external}: {serverExternal}.`, 국문 `{alt}. {robot}, {server} 연결: {robotServer}. {server}, {external} 연결: {serverExternal}.` (`robotServer`는 쉼표로 이음. 예: `Wi-Fi 6, ROS 2 + ZMQ`). 지금의 em dash 4개를 바꿈 (11.18). 목록과 사양은 진짜 `dl`.
- 제품 사진은 제조사 이미지라 `credit`으로 출처를 표기한다 (11.13과 같음).

#### 5.24.13 저장소 지도 (repomap)

System prompt 섹션에서 프롬프트 그림 아래(위 `--sp-5`). `src/components/RepoMap.astro`, g15 시안 ②-A (11.16). 현재 법령 검색 1건.

| 요소 | 값 |
|---|---|
| 콘텐츠 | `diagrams/<slug>.yaml`의 `repomap`: `repo`(트리 영역 이름), `tree[]`(`depth` 0–2, `name`, `focus` 1개), `treeNote[]`(최대 2줄), `open`(트리→파일 화살표 라벨), `file`(파일 영역 이름), `path`, `lines[]`(최대 14줄, `kind` plain·muted·head), `notes[]`(`from`·`to` 줄 번호, `title`, `body`, 최대 4), `commit`(`label`, `text`, `note`). 스키마가 `focus` 1개와 줄 범위를 검사 |
| 배치 (SVG 720) | 트리 영역 0–216, 파일 영역 236–552(카드 248–540), 설명 572부터, 아래 커밋 띠(높이 40, 위 16). 트리 행 24 간격(1단 폴더 앞 +8), 들여쓰기 24, 꺾은 연결선 `--line-strong` 1. 카드 줄 20 간격 |
| 글자 | 트리 이름·경로·파일 줄은 `--font-meta` 12px: 기본 `--text-2`, `muted` `--text-3`, `head` `--text` `--fw-strong`, 경로와 `focus` 이름 `--accent` `--fw-strong`. 설명 이름 12px `--fw-strong` `--text`, 쓰임 12px `--text-2`. 트리 메모 9px mono `--text-3`, 화살표 라벨 8px mono(가림 바탕 `--bg`) |
| 포인트 색 | `focus` 파일 이름(바탕 `--accent-soft`)과 카드의 경로만 |
| 영역·카드 | 영역 바탕 `--bg` 모서리 8(다이어그램 영역과 같음), 카드·커밋 띠 `--surface` + 선 `--line-strong` 0.8 모서리 6. 설명 괄호선 `--line-strong` 1 |
| 폭 | `min-width: 640px`, 좁은 열에서 그림 안 가로 스크롤 + `dgScroll` |

- 파일 줄은 저장소 원문(국문) 그대로 두고 영문 페이지에서도 옮기지 않는다. 설명과 라벨만 언어별.
- 접근성: SVG `aria-hidden`, 스크롤 상자 `role="region"` + `aria-label`(섹션 제목). `.sr-only`: 트리 이름 목록, 메모, 파일 경로, 설명마다 해당 줄, 커밋 규약.

#### 5.24.14 과제 선별 단위 격자 (selection)

Approach 목록 아래(위 `--sp-5`, `approach` 그림이 있으면 그 아래). `src/components/TaskSelection.astro`, g16 시안 ① B (11.17). 현재 AI 과제 추진 로드맵 1건.

| 요소 | 값 |
|---|---|
| 콘텐츠 | `diagrams/<slug>.yaml`의 `selection`: `stages[]`(2–5개: `count`, `name`, `sub`, `grid` 또는 `units`, 마지막을 뺀 단계마다 `step`), `legend[]`(종류·라벨). `grid`는 `of`칸 중 `picked`칸을 진하게(`split`: 꽉 찬 격자에서 앞 n칸만 한 단계 진하게, 예: 1차 수집). `units`는 종류별 네모(`kind`, `n`), 이름이 있으면 한 줄에 하나. 스키마가 단계 건수 = 진한 칸 수 또는 네모 수, 이름은 모두 있거나 없음(최대 4), 이름 없는 네모 36개 이하를 검사 |
| 배치 (SVG 720) | 단계 판 폭 112, 사이 간격 (720 − 112 × 단계 수) ÷ (단계 수 − 1). 머리: 건수 24px `--fw-strong` 고정폭 숫자(y 28), 이름 12px `--fw-strong`(y 48), 부제 9px mono `--text-3`(y 62). 칸은 y 76부터: 작은 칸 6px(8 간격, 14열), 네모 12px(16 간격, 6열), 이름 붙은 네모는 24 간격 + 오른쪽 이름 9px mono `--text-2` |
| 칸 | 꽉 찬 격자 `--line-strong`(`split` 뒤 칸은 투명도 0.6). 일부만 고른 격자는 나머지 `--line`, 고른 칸 `--text-2`. 고른 칸 위치는 고정 시드로 정한 임의 배치(점수 아님) |
| 단계 사이 | 화살표 `--text-3` 1.2(칸 영역 가운데 높이), 라벨 8px mono 자간 0.06em(가림 바탕 `--surface`) |
| 포인트 색 | 모든 네모가 `own`인 단계(수행팀 PoC)의 건수와 네모만 |
| 범례·폭 | 그림 아래 가는 선(`--line`) + 견본 16×12, 라벨 폭에 맞춰 배치. `min-width: 640px`, 좁은 열에서 그림 안 가로 스크롤 + `dgScroll` |

과제 종류 (5.24.14–16 공통): `own` 수행팀 PoC 바탕 `--accent-soft` + 선 `--accent` 1.2 / `poc` PoC 바탕 `--surface` + 선 `--text-2` 1.2 / `sol` 솔루션 도입 바탕 `--chip` + 선 `--line-strong` 0.8 / `dev` 개발 준비 바탕 `--surface` + 점선 `--text-3` `4 3` / `add` 수행팀 제안 과제 바탕 `--bg` + 선 `--text-3` 1.

- 접근성: SVG `aria-hidden`, 스크롤 상자 `role="region"` + `aria-label`(섹션 제목) + `tabindex="0"`. `.sr-only` 번호 목록: 단계마다 "이름: 건수 (부제). 종류 라벨 n, …"(이름 붙은 네모는 이름).

#### 5.24.15 분류 매트릭스 (matrix)

선별 그림 아래(위 `--sp-5`). `src/components/Quadrant.astro`, g16 시안 ② A (11.17). 현재 AI 과제 추진 로드맵 1건.

| 요소 | 값 |
|---|---|
| 콘텐츠 | `diagrams/<slug>.yaml`의 `matrix`: `x`·`y`(축 이름), `cells[4]`(`at` tl·tr·bl·br, `name`, `count`, `body` 두 줄(`\n`), `note`, `focus`). 가로는 왼쪽 낮음 → 오른쪽 높음, 세로는 아래 낮음 → 위 높음. 스키마가 모서리마다 1칸, `focus` 1개 이하를 검사 |
| 배치 (SVG 720 × 364) | 축 x 48·y 332, 화살표 `--text-2` 1.2. 칸 316 × 144, 간격 16, x 64·y 24부터. 축 이름 9px mono `--text-2`(세로축은 화살표 끝 오른쪽 위, 가로축은 아래 가운데), 끝 표시 `mxLow`·`mxHigh` 9px mono `--text-3` |
| 칸 | 바탕 `--bg` + 선 `--line-strong` 0.8, 모서리 8. `focus`는 바탕 `--accent-soft` + 선 `--accent` 1.2(포인트 색은 여기에만), 건수 0이면 바탕 없음 + 점선 `2 3` |
| 글자 | 이름 16px `--fw-strong`(x+16, y+32), 건수 28px `--fw-strong` 오른쪽 정렬(`focus` `--accent`, 0은 `--text-3`), 설명 12px `--text-2` 18 간격(y+62), 아래 메모 9px mono `--text-3`(바닥 −18) |
| 폭 | `min-width: 640px`, 좁은 열에서 그림 안 가로 스크롤 + `dgScroll` |

- 접근성: 스크롤 상자 `aria-label`은 "가로축 × 세로축" 이름(같은 섹션의 두 번째 그림이라 섹션 제목과 구분). `.sr-only` 목록: 칸마다 "이름 (세로축 높음/낮음, 가로축 높음/낮음): n건. 설명 메모"(`nTasks`).

#### 5.24.16 로드맵 Gantt (gantt)

새 섹션 Roadmap / 로드맵(Outcome 앞). `src/components/RoadmapGantt.astro`, g16 시안 ③ C (11.17). 현재 AI 과제 추진 로드맵 1건.

| 요소 | 값 |
|---|---|
| 콘텐츠 | `diagrams/<slug>.yaml`의 `gantt`: `start`(첫 해), `years`(1–3), `lanes[]`(`id`, `label`, `\n`으로 2줄), `tasks[]`(`lane`, `kind`, `from`·`to`: 첫 해 1분기 = 0인 분기 단위, 반 분기까지), `notes[]`(`lane`, `at` 분기, `anchor` start·end, `text`), `legend[]`. 스키마가 레인 id 중복·참조, 기간(`from` < `to` ≤ 해 × 4), 메모 레인을 검사 |
| 배치 (SVG 728) | 레인 머리 0–128, 기간 600(3년이면 분기 50). 위: 해 12px `--fw-strong` `--text-2`(y 16), 반기 9px mono `--text-3`(y 34, `half1`·`half2`). 세로선은 반기 `--line`, 해 경계 `--line-strong` |
| 레인 | 바탕 `--bg` 모서리 8, 사이 8. 높이 = 행 수 × 40 + 8(최소 76). 막대는 시작 순으로 비어 있는 첫 행에 들어간다(컴포넌트가 배치). 이름 12px `--fw-strong` `--text-2`, 아래 건수 9px mono `--text-3`(`nTasks`) |
| 막대 | 높이 32, 모서리 4, 양 끝 2씩 띄움. 모양은 과제 종류(5.24.14). 이름 11px `--fw-medium` `--text`, 왼쪽 6, 두 줄이면 12 간격 |
| 메모 | 레인 첫 행 높이에 9px mono `--text-3`, 가림 바탕 `--bg`(격자선을 가림) |
| 범례·폭 | 5.24.14와 같음 |

- 접근성: SVG `aria-hidden`, 스크롤 상자 `aria-label`(섹션 제목). `.sr-only`: 레인마다 "레인 (n건)" + 목록 "과제 (종류): 2024 Q1 – 2024 Q4"(`quarter`) + 메모 문장.

#### 5.24.17 실서비스 화면 (screens)

Context 목록 아래(위 `--sp-5`). `src/components/Screens.astro`, g15 시안 ⑦-C (11.16). 현재 법령 검색 1건.

| 요소 | 값 |
|---|---|
| 콘텐츠 | `caseStudy.screens`: `slices[]`(1–3개: `image`, `alt`, `notes[]` 1–3개 = `at` 크롭 높이 %, `title`, `body`), `gap`(조각 사이 생략 설명), `caption`, `url`. 이미지는 `src/assets/`(콘텐츠 기준 상대 경로), `<Picture>` AVIF/WebP 280·560w |
| 줄 | 크롭 1개 + 설명 목록, grid `312px 1fr`, `gap: --sp-5`, 세로 가운데. 크롭 왼쪽 여백 32px에 번호 원(20px `--accent` 바탕, `--surface` 글자 `--fs-2xs` `--fw-strong`)을 `at` 높이 가운데에 |
| 크롭 | 폭 280, 선 `--line-strong` + `--radius-sm`(밝은 화면 캡처가 다크 모드에서 떠 보이지 않게) |
| 설명 | 번호 원(크롭과 같음) + 이름 `--fs-sm` `--fw-strong` `--text`, 설명 `--fs-sm` `--text-2` 40ch. 번호는 조각을 이어서 1부터 |
| 생략 | 조각 사이 `gap` 한 줄: 폭 280, 위아래 점선 `--line-strong`, `--fs-xs` `--text-3` 가운데 |
| 캡션 | `caption` 뒤 괄호 안에 링크(주소의 호스트 이름): `legalQ live service, captured Nov 21, 2026 (legalq.dnotitia.ai)` (11.18). `--fs-xs` `--text-3`, 링크 `--text-2` 밑줄, hover `--accent` |
| 좁은 열 (≤560px 컨테이너) | 설명이 크롭 아래로, 크롭 최대 280 |

- 크롭 위 번호는 장식(`aria-hidden`)이고 같은 번호와 글이 설명 목록에 있다. 이미지 `alt`는 콘텐츠에서(질문과 보이는 내용).
- 캡처 방법은 `docs/design-drafts/g15/capture.mjs`: 실서비스에 예시 질문을 보내 답변 화면을 찍는다(질문 1회 = IP별 일일 제한 1회). 헤드리스 브라우저에 한자 글꼴이 없어 Noto Sans KR을 보조 글꼴로만 덧붙인다 (11.16).

## 6. Page Templates

페이지별 구성, 섹션 순서, 라우트, 언어 전환, head 메타. 컴포넌트 내부는 5장, 치수·브레이크포인트는 4장, 인쇄 조판은 10장을 따른다.

기준 시안: 홈 `g4/332-a2.html`(기준안 `base.html` + 탭 확정안), 케이스 스터디 `g4/332-a2-case.html`, CV `g4/333-a.html`, 404·푸터 `g4/335-a.html`, 파비콘·OG `g4/334-d.html`.

**표기**
- 컴포넌트 이름은 5장 이름을 쓴다 (→ 5장). 5장과 합칠 때 이름이 다르면 5장에 맞춘다.
- **[구현 기본값]**: 시안에 없어 일반 관례로 정한 값. 디자인 결정이 아니므로 시안 없이 구현하되, 바꾸려면 사용자에게 묻는다.
- **미정**: 결정이 필요하다. 해당 단계에서 사용자에게 묻는다.

**공통 규칙**
- 모든 내부 링크와 자산 경로는 루트 기준 절대 경로(`/…`)이고 끝에 `/`를 붙인다 (`trailingSlash: 'always'`). 404는 임의 경로에서 서비스되므로 상대 경로를 쓰면 깨진다.
- 앵커 id는 영문·국문이 같다 (영문 소문자). 언어 전환 시 앵커를 그대로 붙일 수 있게 하기 위해서다.
- `<html lang>`은 `/ko/` 아래면 `ko`, 그 밖은 `en`.
- 페이지 문장은 `src/content/`와 `src/i18n/`에서만 가져온다 (CLAUDE.md 규칙 2).

### 6.1 Routes

| 페이지 | 영문 | 국문 | 레이아웃 | 비고 |
|---|---|---|---|---|
| 홈 | `/` | `/ko/` | 사이트 셸: 프로필 사이드바 + 상단 메뉴 + 본문 + 푸터 | 단일 스크롤, 섹션 앵커는 6.2 |
| 케이스 스터디 | `/work/<slug>/` | `/ko/work/<slug>/` | 케이스 셸: 기록표 사이드바 + 상단 메뉴(Work 표시) + 문서 + 푸터 | `featured: true`이고 `caseStudy`가 있는 프로젝트만 생성. 현재 6건 (6.3) |
| CV (화면·인쇄) | `/cv/` | `/ko/cv/` | 종이 셸: 도구 막대 + A4 용지 한 장 | 사이드바·상단 메뉴 없음 (6.4) |
| CV PDF | `/cv/kwang-myung-yu-cv.pdf` | `/ko/cv/yu-kwang-myung-cv-ko.pdf` | — | 빌드 때 `scripts/cv-pdf.mjs`가 `dist/`에 생성(커밋 안 함). 사이드바 "Download CV"가 현재 언어 PDF로 연결. 경로는 `src/cv-pdf.mjs` 한 곳 |
| 404 | `/404.html` (모든 없는 경로) | 같은 파일 | 사이트 셸에서 섹션 대신 카드 하나 | GitHub Pages는 루트 `404.html` 하나만 쓴다. 국문 404 파일은 따로 만들지 않는다 (6.5) |

- `<slug>` = `src/content/projects/`의 파일 이름 (예: `samsung-scm-agent`). 영문·국문 같은 slug.
- `/work/`(목록 페이지)는 만들지 않는다. 목록은 홈 `#work`가 담당한다 [구현 기본값: 링크가 없으므로 404].
- 저장소 이름과 겹치는 경로(`sguys99.github.io/<repo>/`)가 생기지 않게 최상위 경로는 위 표의 것만 쓴다 (basic-plan 4.1).

**언어 전환 이동 대상**

| 지금 페이지 | 전환 후 | 앵커 |
|---|---|---|
| `/` ↔ `/ko/` | 반대 언어 홈 | 현재 섹션 앵커를 붙인다 (예: `/#ip` → `/ko/#ip`) |
| `/work/<slug>/` ↔ `/ko/work/<slug>/` | 같은 slug의 반대 언어 페이지 | 현재 섹션 앵커를 붙인다 (예: `#approach`) |
| `/cv/` ↔ `/ko/cv/` | 반대 언어 CV | 없음 |
| 404 | 반대 언어 홈 (`/` 또는 `/ko/`) | 없음. 반대 언어의 같은 경로가 있는지 알 수 없으므로 |

- "현재 섹션"은 scroll-spy가 표시 중인 섹션이다 (주소창 hash는 스크롤 후 낡을 수 있음). 페이지 맨 위면 앵커를 붙이지 않는다 [구현 기본값].
- 전환 컨트롤은 `href`가 반대 언어 경로인 링크로 만든다. JS가 꺼져 있어도 같은 페이지로 이동하고, JS는 앵커만 덧붙인다 [구현 기본값]. 시안은 `<button>`으로 제자리 다시 그리기였지만 사이트는 페이지가 언어별로 따로 있다.
- 데스크톱은 상단 메뉴 오른쪽 EN/KO, 모바일은 바의 언어 버튼과 메뉴 시트 Language 항목. 세 곳 모두 같은 대상으로 간다. 언어 선택은 저장하지 않는다 (주소가 곧 상태). 테마는 저장한다 (G1).

### 6.2 Home

**섹션 순서** (decision-log G6 "함께 정한 것", 11.9에서 Experience 묶음을 Work 앞으로)

| 순서 | 섹션 (en / ko 제목) | 앵커 id | 상단 탭 | 사용 컴포넌트 (5장) | 콘텐츠 출처 |
|---|---|---|---|---|---|
| — | 사이드바 | — | — | Sidebar 5.1 (Dossier Record: 사진, 이름 `h1`, 직함, 키/값 표 Email·GitHub·LinkedIn·CV) | `profile` (name, headline, contact) |
| — | 상단 메뉴 / 모바일 바 | — | — | Top navigation 5.2, Mobile bar + menu sheet 5.3 | `src/i18n/` |
| 1 | About / 소개 | `about` | About / 소개 | Card 5.14, Hero 5.15, Career trajectory 5.16, Education(11.9), Skills(5.15) | `profile` (taglines[0], about, trajectory, skills), `education` |
| 2 | Experience / 경력 | `experience` | Experience / 경력 | Card 5.14, Period ledger row 5.22(기간 열 + 단색 로고) | `experience` (6곳) + `public/` 로고 |
| 3 | Teaching, Books & Advisory / 강의, 저서, 자문 | `teaching` | Experience / 경력 | Card 5.14, Period ledger row 5.22 (Books, Teaching, Advisory 묶음) | `teaching` (`kind` 순서: book, teaching, advisory) |
| 4 | Awards / 수상 | `awards` | Experience / 경력 | Card 5.14, Period ledger row 5.22 | `awards` |
| 5 | Selected Work / 대표 프로젝트 | `work` | Work / 대표 프로젝트 | Card 5.14, Selected work list 5.18(번호 목록 01–06), Project ledger 5.19(전체 원장 + Domain·Capability 선택 상자 + 모두 보기) | `projects` (대표작: `featured`, `order` 순. 원장: 전체 20건) |
| 6 | Personal Projects / 개인 프로젝트 | `personal` | Personal / 개인 프로젝트 | Card 5.14, Personal projects index 5.20(번호 목록 + 상태 필터 + 웹사이트와 저장소 링크) | `personal` |
| 7 | IP & Publications / 지식재산과 출판물 | `ip` | Publications / 지식재산과 출판물 | Card 5.14, Index drawer 5.21(유형별 서랍: 특허·프로그램·논문·보고서, 서랍 id `ip-<유형>`) | `patents`, `software`, `publications` |
| 8 | Contact / 연락처 | `contact` | Contact / 연락처 | Card 5.14, Contact 5.23(의뢰 가능 분야 \| 이메일·복사·링크) | `profile` (availability, contact) |
| — | 푸터 | — | — | Footer 5.5 (Colophon 한 줄: ©·최종 수정일·사이트 소스·맨 위로) | 최종 수정일은 빌드 시 `src/content` 마지막 커밋 날짜 |

- 제목 단계: 사이드바 이름이 페이지의 `h1`, 섹션 제목 `h2`, 섹션 안 묶음(예: Books, Awards, Education)·대표작 제목 `h3`.
- 각 섹션은 `<section id aria-labelledby>`. `main`의 id는 `main` (푸터 "맨 위로"와 건너뛰기 링크의 대상).
- 예약 id: 위 8개 앵커, `main`, `side-contact`(사이드바 연락처 목록). 기준안의 사이드바 목록 id `contact`가 Contact 섹션과 충돌하므로 `side-contact`로 바꾼다 (decision-log G6 구현 시 처리).

**탭과 섹션 매핑 규칙** (3.3.2 A 수정안)

| 탭 (en / ko) | 링크 | 현재 표시되는 섹션 |
|---|---|---|
| About / 소개 | `#about` | `about` |
| Work / 대표 프로젝트 | `#work` | `work` |
| Experience / 경력 | `#experience` | `experience`, `teaching`, `awards` |
| Personal / 개인 프로젝트 | `#personal` | `personal` |
| Publications / 지식재산과 출판물 | `#ip` | `ip` |
| Contact / 연락처 | `#contact` | `contact` |

- 탭 순서와 섹션 순서는 같다. Experience 탭은 Teaching·Awards 구간을 지나는 동안에도 현재 상태를 유지한다 (탭이 덮는 섹션 목록을 마크업에 둔다. 시안은 `data-for="experience teaching awards"`).
- 현재 섹션 판정 (시안 그대로): 상단 메뉴 아래 끝 + 화면 높이 25% 선을 지난 마지막 섹션. 페이지 끝에 닿으면 마지막 섹션(Contact). 탭·앵커를 눌러 이동하면 사용자가 직접 스크롤(wheel, touchstart, keydown)할 때까지 누른 섹션을 유지한다 (짧은 Awards가 다음 섹션에 덮이지 않게).
- 현재 탭: `aria-current="true"` + 미끄러지는 밑줄(5.2, 모션은 3장 Motion).
- 모바일 바의 현재 섹션 이름은 탭 이름이 아니라 **섹션** 이름을 보인다 (예: Teaching 구간에서 "Teaching, Books & Advisory").
- 메뉴 시트: 탭 6개, Experience 아래 하위 링크 3개(Experience, Teaching, Books & Advisory, Awards). 하위 링크는 자기 섹션일 때만 현재 표시.
- 앵커 이동으로 들어온 섹션은 등장 효과를 건너뛴다 (decision-log G6, 3장 Motion).

**영문/국문 차이**
- 구성·순서·앵커 같음. 문구만 다르다 (탭·섹션 이름은 위 표).
- 기간 표기: 영문 `Mar 2024 – Jan 2025`, 국문 `2024.03 – 2025.01`. 현재 진행은 `Present` / `현재`.
- 국문의 서체·행간·자간은 7장.

### 6.3 Case study

**구조** (3.2.3 C 케이스 파일 + 3.3.2 케이스 메뉴)

| 영역 | 내용 | 컴포넌트 (5장) |
|---|---|---|
| 사이드바 (기록표) | ① 작은 프로필(사진·이름·직함, 홈 `#about` 링크) ② 경로: "← Selected Work / ← 대표 프로젝트"(홈 `#work`) + 위치 `01 / 05` ③ 프로젝트 제목 `h1` ④ 기록표: Client, Organization, Period, Role, Stack ⑤ "On this page" 번호 목차 ⑥ 이전·다음 | Case study 5.24 (기록표·목차·이전·다음) |
| 상단 메뉴 | 홈과 같은 탭 6개. 링크는 홈 섹션(`/#about` 등, 국문은 `/ko/#about`). **Work 탭을 현재로 고정** (밑줄 정지, 스크롤과 무관). 오른쪽 끝 EN/KO·테마 | Top navigation 5.2 (케이스 변형) |
| 모바일 바 | 이름 + 현재 **케이스 섹션** 이름. 이름 링크는 홈 `#work` | Mobile bar 5.3 |
| 메뉴 시트 | 첫 줄 "← Selected Work / ← 대표 프로젝트"(홈 `#work`), 이어서 케이스 섹션 목록. 언어·테마 | Menu sheet 5.3 |
| 본문 | 리드 문단(프로젝트 `summary`) + 번호 붙은 섹션 | Case study 5.24 (본문 섹션·아키텍처 표) |
| 본문 끝 | 이전·다음 한 번 더 | Case study 5.24 (이전·다음) |
| 푸터 | 홈과 같은 Colophon [구현 기본값: 시안은 임시 한 줄] | Footer 5.5 |

**기록표 항목** (값이 없는 행은 숨김)

| 키 (en / ko) | 출처 | 비고 |
|---|---|---|
| Client / 고객 | `client` (`public`이면 `name`, 아니면 `label`) | 실명은 승인된 2곳만 (CLAUDE.md 규칙 3) |
| Organization / 소속 | `org` | |
| Period / 기간 | `period` | `planned`이면 배지. 배지 문구는 홈과 같은 "In progress / 진행 중" (decision-log G6의 CV 배지 통일과 같은 기준) |
| Role / 역할 | `lead` | Lead일 때만 "Lead / 총괄". 별도 역할 필드 없음 (G4) |
| Stack / 기술 스택 | `stack` | 쉼표로 이음 (5.24.1) |

**본문 섹션 순서** (basic-plan 4.4: Context → Problem → My role → Approach & Architecture → Stack → Outcome)

| 번호 | 섹션 (en / ko) | 앵커 id | 출처 | 조건 |
|---|---|---|---|---|
| — | 리드 문단 | — | `summary` | 항상 |
| 01 | Context / 배경 | `context` | `caseStudy.context` | 항상 |
| 02 | Problem / 문제 | `problem` | `caseStudy.problem` | 항상 |
| 03 | My role / 역할 | `role` | `caseStudy.role` | 항상 |
| 04 | Approach / 접근 (+ Key decisions / 주요 결정 표) | `approach` | `caseStudy.approach`, `caseStudy.decisions` | 결정 표는 `decisions`가 있을 때만 |
| 05 | Architecture / 아키텍처 | `arch` | `src/content/diagrams/<slug>.yaml`의 `arch` 회로도, 없으면 `caseStudy.architecture` (계층 \| 구성 요소 \| 흐름 표) | 있을 때만. 없으면 번호를 당긴다 |
| 06 | Service flow / 서비스 흐름 | `flow` | `src/content/diagrams/<slug>.yaml`의 `flow` 회로도 | 있을 때만 |
| 07 | Outcome / 성과 | `outcome` | `caseStudy.outcome` | 항상. 진행 중(`present`·`planned`)이면 제목 옆 "In progress / 진행 중" 배지 |

- Stack은 본문 섹션이 아니라 기록표의 Stack 행으로 보인다 (시안 그대로). basic-plan 4.4의 Stack 단계는 이 행이 담당한다.
- 섹션 번호는 화면용 장식(`aria-hidden`), 제목은 `h2`. 결정 표 제목은 `h3`.
- 목차·모바일 바의 현재 섹션 판정: 화면 위 20%~아래 70%를 뺀 띠에 들어온 섹션 (시안 `rootMargin: -20% 0px -70% 0px`).

**이전·다음 순서**
- 목록 = `featured: true` **이고** `caseStudy`가 있는 프로젝트, `order` 오름차순. 홈 대표작 목록(5.18)와 같은 순서에서 케이스가 없는 항목만 빠진다.
- 처음 항목은 "이전" 칸, 마지막 항목은 "다음" 칸을 비워 둔다 (돌아가지 않음).
- 각 칸: "Previous / 이전" 또는 "Next / 다음" + 대상 제목. `rel="prev"`/`rel="next"`.
- 위치 표시 `NN / NN`의 분모도 이 목록 길이다 (현재 `/ 05`).

**케이스 스터디가 없는 대표작** (현재 그린소재 재고 조합 최적화)
- 페이지를 만들지 않는다. 홈 대표작 목록(5.18)에서 제목에 링크·화살표가 없고, 전체 원장에서도 링크가 없다 (G4 함께 정한 것).
- `caseStudy`가 채워지면 다음 빌드에서 페이지·이전·다음·위치 표시에 자동으로 들어간다. 따로 손댈 곳이 없어야 한다.

**영문/국문 차이**
- 같은 slug, 같은 섹션 id. 섹션 이름·기록표 키는 위 표. 언어 전환 시 현재 섹션 앵커 유지 (6.1).

### 6.4 CV

화면 보기 구조만 다룬다. A4 조판, 쪽 나눔, 쪽 하단 글자는 10장.

| 영역 | 내용 |
|---|---|
| 도구 막대 (`role` 없음, 10장) | 용지 위 오른쪽 정렬, 버튼 3개: 반대 언어("한국어" / "English", 6.1 규칙으로 반대 언어 CV로 이동), 테마("Theme / 테마"), 인쇄("Print / Save PDF" / "인쇄 / PDF 저장", 포인트 색). 인쇄 시 숨김 |
| 용지 (`main`) | 머리 + 섹션 13개. 화면에서는 테두리 있는 용지 한 장, ≤720px에서 테두리 없이 1열. 이때 행은 기간을 제목 줄 오른쪽 끝에 띄우고(`float: right`, 왼쪽 `--sp-3`) 본문은 전체 폭 (11.8 2026-11-12). 경력 직함(`h3 > .sub`)은 기호 없이 제목 아래 한 줄이고, 화면의 모든 폭과 인쇄에서 같다 (`display: block`, 11.18) |
| 머리 (`header`) | 이름 `h1`, 직함 줄(`headline (currentRole)`: `AI Engineer (Director, R&D Group, GenON)` / `AI Engineer (GenON R&D그룹 Director)`, 11.18), 연락처 열: 이메일, GitHub 호스트, LinkedIn 호스트, 사이트 주소(영문 `sguys99.github.io`, 국문 `sguys99.github.io/ko/`) |

사이드바·상단 메뉴·모바일 바·푸터 없음. 사진 없음 (3.3.3 A).

**섹션 순서** (333-a 그대로. 각 섹션: 왼쪽 칸 `h2`, 오른쪽 칸 행. 행 제목 `h3`)

| 순서 | en / ko | 출처 | 비고 |
|---|---|---|---|
| 1 | Profile / 소개 | `profile.about` | |
| 2 | Skills / 기술 | `profile.skills` | 키/값 표 |
| 3 | Experience / 경력 | `experience` | |
| 4 | Education / 학력 | `education` | |
| 5 | Selected Projects / 대표 프로젝트 | `projects` (`featured`, `order` 순) | 성과·스택 포함. 진행 중 배지는 "In progress / 진행 중" (시안의 "Planned"를 바꿈, decision-log G6) |
| 6 | Other Projects / 기타 프로젝트 | `projects` (나머지, 시작일 내림차순) | 촘촘한 목록 |
| 7 | Patents / 특허 | `patents` (날짜 내림차순) | 제목 옆 "등록 n, 출원 n". 등록번호 없음 (G6) |
| 8 | Software / 프로그램 등록 | `software` | 등록번호 없음. 날짜 없는 `pending` 항목은 기간 칸을 비운다 (같은 줄 상태가 이유를 말함, 11.18) |
| 9 | Papers / 논문 | `publications` (`paper`) | DOI 링크 |
| 10 | Selected Reports / 주요 보고서 | `publications` (`report`, `featured`) | 끝에 나머지 건수와 사이트 주소 한 줄. 총량 "50+"는 쓰지 않는다 (G4) |
| 11 | Teaching & Advisory / 강의와 자문 | `teaching` (book 제외) | |
| 12 | Books / 저서 | `teaching` (book) | `url` 있으면 링크 |
| 13 | Awards / 수상 | `awards` | |

- 기간 열은 연도만 (`2024 – 2025`, 같은 해면 한 번).
- 개인 프로젝트(`personal`)는 싣지 않는다 (시안 그대로).
- `<title>`: `Kwang Myung Yu | CV` / `유광명 | 이력서` (11.18).
- 진입 경로: 시안에 `/cv/` HTML 페이지로 가는 링크가 없다. 사이드바 "Download CV"는 PDF로 연결한다. HTML CV 링크는 두지 않는다 (11.8 사용자 결정).

### 6.5 404

3.3.5 A: 사이트 셸을 유지하고 본문에 카드 하나.

| 영역 | 404에서의 모습 |
|---|---|
| 사이드바 | 홈과 같음 (사진, 이름, 연락처, CV). 단 이름은 `h1`이 아닌 일반 문단으로 낮춘다 (아래 제목 단계) |
| 상단 메뉴 | 탭 목록 숨김, 언어·테마 컨트롤만 오른쪽 끝 |
| 모바일 바 | 이름 + 현재 위치 자리에 `404`. 이름 링크는 그 언어의 홈 |
| 본문 카드 | ① `404` (mono, 작은 글자) ② 제목 ③ 설명 한 줄(최대 52ch) ④ 버튼 2개 ⑤ 섹션 바로 가기 목록 |
| 푸터 | 홈과 같은 Colophon |

컴포넌트: Sidebar 5.1, Top navigation 5.2(탭 숨김 상태), Mobile bar + menu sheet 5.3, Card 5.14(404 카드), Buttons 5.6, Footer 5.5.

**문구** (335-a 그대로, 용어집 등록은 tasks 5.7)

| 항목 | en | ko |
|---|---|---|
| 제목 | Page not found | 페이지를 찾을 수 없습니다 |
| 설명 | The page you requested does not exist or has moved. | 요청하신 페이지가 없거나 주소가 바뀌었습니다. |
| 주 버튼 → 같은 언어 홈 | Go to home | 홈으로 |
| 보조 버튼 → 반대 언어 홈 (`lang` 속성 표시) | 한국어 홈 | English home |
| 바로 가기 목록 이름 (화면에는 숨김) | Sections | 섹션 바로 가기 |

**섹션 바로 가기**: 01 About `#about`, 02 Experience `#experience`, 03 Selected Work `#work`, 04 IP & Publications `#ip`. 링크는 그 언어의 홈 기준 (`/#ip`, `/ko/#ip`). 시안의 네 번째 항목 `patents`는 G6 이전 이름이므로 `ip`로 바꾼다.

**언어 판별** (decision-log G6 구현 시 처리)
- 경로 기준: `location.pathname`이 `/ko/` 또는 `/ko`로 시작하면 국문, 아니면 영문.
- 404 파일은 영문으로 빌드하고 국문 문구를 함께 넣어 둔다. 인라인 스크립트가 첫 그리기 전에 `<html lang>`, `<title>`, 카드·사이드바·메뉴 문구, 링크 대상을 국문으로 바꾼다 (깜빡임 없게 테마 스크립트와 같은 위치) [구현 기본값].
- JS가 꺼져 있으면 영문 404가 보인다. 보조 버튼으로 국문 홈에 갈 수 있다.
- 언어 전환 컨트롤은 반대 언어 홈으로 간다 (6.1).

**제목 단계** (decision-log G6 구현 시 처리. 시안은 카드 제목이 `h2`, 바로 가기 이름이 `h3`이고 `h1`이 사이드바 이름)
- 카드 제목 = `h1` (페이지 주제가 "페이지 없음"이므로).
- 사이드바 이름 = `p` (같은 스타일 유지).
- 바로 가기 목록 이름 = `h2` (`sr-only`).

**그 밖** [구현 기본값]
- `<title>`: `Page not found | Kwang Myung Yu` / `페이지를 찾을 수 없습니다 | 유광명` (11.18).
- `<meta name="robots" content="noindex">`. canonical·hreflang·JSON-LD 없음.
- 요청 주소는 보여 주지 않는다 (3.3.5 A에 없음).

### 6.6 Head & sharing

모든 페이지의 `<head>` 공통 항목. 구현 단계 tasks 5.8.

**title · description**

| 페이지 | `<title>` | `description` |
|---|---|---|
| 홈 | `Kwang Myung Yu \| AI Engineer` / `유광명 \| AI Engineer` [구현 기본값: `name \| headline`] | `profile.taglines[0]` [구현 기본값] |
| 케이스 스터디 | `<프로젝트 제목> \| Kwang Myung Yu` / `<프로젝트 제목> \| 유광명` | 프로젝트 `summary` [구현 기본값] |
| CV | `Kwang Myung Yu \| CV` / `유광명 \| 이력서` | `name, headline (currentRole)`: `Kwang Myung Yu, AI Engineer (Director, R&D Group, GenON)` / `유광명, AI Engineer (GenON R&D그룹 Director)` |
| 404 | 6.5 | `nf_body` (본문 문구 그대로, 국문 경로면 머리 스크립트가 국문으로 바꿈. 11.8, tasks 7.5) |

- `<title>`과 og:title의 구분자는 ` | ` (웹 탭 제목 관례, 11.18). description과 `og:image:alt`는 검색 결과와 스크린 리더에서 문장처럼 읽히는 자리라 쉼표와 괄호를 쓴다. 시안의 ` · `는 쓰지 않는다.
- 값은 모두 콘텐츠·i18n에서 조합한다. 페이지에 문장을 직접 쓰지 않는다.

**OG · 공유 카드** (명함형 A "Card on paper", 11.7 사용자 결정. 3.3.4 D의 OG를 대체)

| 항목 | 값 |
|---|---|
| 이미지 | 언어별 PNG 2장 (영문·국문), 1200×630, 라이트만. 종이색 바탕 위에 흰 명함 한 장(936×520, 1.8:1, 헤어라인 테두리, 그림자 없음). 위 줄: KM 타일(왼쪽) · `sguys99.github.io`(오른쪽, 모노). 아래: 풀네임(크게. 국문은 `유광명` 옆에 작은 모노 `Kwang Myung Yu`), 가는 선, 마지막 줄 직함 `AI Engineer`(포인트 색, 왼쪽) · `github.com/sguys99`(모노, 오른쪽). **현재 소속 줄 없음**(빠진 자리는 직함이 선 아래 줄로 내려가 위 줄의 좌우 짝과 맞춤). 사진·한 줄 소개 없음. 색은 3장 "자산 고정색" |
| 파일 경로 | `/og-en.png`, `/og-ko.png` [구현 기본값]. 원본 HTML `docs/design-drafts/og/og-a.html` (`?lang=en\|ko&theme=light\|dark`), 비교 페이지 `og/index.html` |
| 사용 | 모든 페이지가 자기 언어 이미지를 쓴다. 케이스 스터디별 이미지는 만들지 않는다 [구현 기본값: 시안이 사이트 공통 카드만 정함] |
| 메타 | `og:title`·`og:description`(= title·description), `og:url`(= canonical), `og:image`(절대 URL), `og:image:width` 1200, `og:image:height` 630, `og:image:alt`(이름, 직함: `Kwang Myung Yu, AI Engineer` / `유광명, AI Engineer`), `og:type` `website`, `og:site_name` 이름, `og:locale` `en_US` / `ko_KR`, `og:locale:alternate` 반대 언어, `twitter:card` `summary_large_image` [구현 기본값] |
| 생성 | **수동 갱신** (11.7). 빌드 시 생성하지 않고 의존성도 추가하지 않는다. 글자는 `og-a.html`에 직접 쓰여 있으므로 이름·직함·주소가 바뀌면 HTML을 고친 뒤 다시 렌더한다: `npm i --no-save playwright && npx playwright install chromium && node docs/design-drafts/og/render.mjs --site` → `public/og-en.png`, `public/og-ko.png`, `public/favicon.ico`. 인자 없이 실행하면 시안 비교용 `og/shots/`(A·B·C × 영/국 × 라이트/다크)를 다시 만든다. 이미 받아 둔 Chromium이 있으면 `CHROME=<실행 파일 경로>`로 설치를 건너뛴다 |

**파비콘 세트** (3.3.4 D, 파일 생성은 tasks 5.8)

| 파일 | 크기 | 내용 | `<link>` |
|---|---|---|---|
| `/favicon.svg` | 16 격자 (`viewBox 0 0 16 16`) | 334-d SVG 원본 그대로. 타일 `rx 3.5`, `prefers-color-scheme: dark`에서 타일·글자 반전 (색은 3장 자산 고정색) | `<link rel="icon" href="/favicon.svg" type="image/svg+xml">` |
| `/favicon.ico` | 16 + 32 (PNG 2장을 담은 ICO) | 라이트 타일. SVG 미지원 브라우저용. `favicon.svg`를 라이트로 렌더해 만든다 (위 `render.mjs --site`) | `<link rel="icon" href="/favicon.ico" sizes="32x32">` |
| `/apple-touch-icon.png` | 180×180 | 불투명, 바탕 = 타일색 `#141a22`, 라이트 마크. 다크 버전 없음 (iOS가 모서리를 둥글게 처리). 시안 원본 `g4/334/d-apple-touch-180.png` | `<link rel="apple-touch-icon" href="/apple-touch-icon.png">` |

- 파일 경로는 [구현 기본값] (루트 관례). 브라우저는 사이트의 테마 토글이 아니라 OS 설정을 따라 파비콘을 바꾼다 (SVG 미디어 쿼리 한계).
- `theme-color`, 웹 매니페스트는 시안에 없어 두지 않는다.

**canonical · hreflang** [구현 기본값]

| 페이지 | canonical | alternate |
|---|---|---|
| 홈 | `https://sguys99.github.io/` / `…/ko/` | `hreflang="en"` → 영문, `hreflang="ko"` → 국문, `hreflang="x-default"` → 영문 |
| 케이스 스터디 | `https://sguys99.github.io/work/<slug>/` / `…/ko/work/<slug>/` | 같은 방식 |
| CV | `…/cv/` / `…/ko/cv/` | 같은 방식 |
| 404 | 없음 | 없음 |

- 절대 URL, 끝에 `/`. Astro `site` 값(`https://sguys99.github.io`)으로 만든다.
- 두 언어 페이지는 서로를 가리키고 자기 자신도 포함한다.

**JSON-LD `Person`** [구현 기본값: 필드 선택] — 홈(`/`, `/ko/`)에만 넣는다. 값은 모두 `profile`에서.

| 필드 | 값 |
|---|---|
| `@context` / `@type` | `https://schema.org` / `Person` |
| `name` | 그 페이지 언어의 이름 (`Kwang Myung Yu` / `유광명`) |
| `alternateName` | 반대 언어 이름 |
| `jobTitle` | `headline` (AI Engineer) |
| `worksFor` | `{"@type": "Organization", "name": "GenON"}`: `experience`에서 `period.status: present`인 항목의 `org.en` 쉼표 앞 회사명 (11.7) |
| `url` | 그 페이지의 canonical |
| `image` | `https://sguys99.github.io/images/profile.jpg` |
| `email` | `mailto:` + `contact.email` |
| `sameAs` | `contact.github`, `contact.linkedin` |

- 전화번호·주소·생년 등 개인정보 필드는 넣지 않는다 (CLAUDE.md 규칙 3).
- 구현: `src/components/Head.astro` (Base의 `head` 슬롯에 넣음. props `lang`·`title`·`description`, 404는 `canonical={false}`로 canonical·hreflang·`og:url` 생략, 홈은 `person`으로 JSON-LD). `<title>`은 Base가 쓴다.

## 7. Bilingual Typography

영문(`/`)과 국문(`/ko/`)이 무엇이 다르고 왜 다른지를 정한다. 토큰 값은 "3. Tokens > Typography"를 따르고 여기서 반복하지 않는다. 출처: `g4/base.html`의 TYPE ROLES 블록과 `html:lang(ko)` 규칙, `case.html`, `335-a.html`(404), `333-a.html`(CV), `334-d.html`(OG).

원칙 세 가지.

- 국문은 대문자·넓은 자간으로 위계를 만들 수 없다. 그래서 **한 단계 큰 크기 + 굵기**로 대신한다.
- 한글은 글자 면이 꽉 차 있어 같은 크기에서 더 빽빽해 보인다. 그래서 **행간은 넓히고, 큰 제목의 자간은 조금 더 좁힌다**.
- 숫자·날짜는 언어와 관계없이 같은 모양이어야 목록이 정렬된다. 그래서 **메타는 국문에서도 Geist Mono를 유지**한다.

### 서체 적용과 폴백

| 상황 | 렌더 서체 | 근거 |
|---|---|---|
| 영문 페이지 본문·제목의 라틴 글자 | Geist | `--font` 첫 순위 |
| 영문 페이지 안의 한글 (`lang="ko"` 원제 `.it .og`) | Pretendard | 요소에 `--font-ko` 지정 |
| 영문 페이지에서 `lang` 없이 섞인 한글 | Pretendard (폴백) | Geist에 한글 없음 → `--font` 둘째 순위 |
| 국문 페이지의 한글 | Pretendard | `--font-ko` |
| 국문 페이지의 영문 단어·숫자 (본문·제목) | **Pretendard의 라틴 글리프** (Geist 아님) | `--font-ko`에 Geist가 없다. 한 줄 안에서 굵기·x높이가 어긋나지 않게 하려는 의도 |
| 메타 (`--font-meta`)의 숫자·라틴 | Geist Mono (두 언어 모두) | 정렬·인상 유지 |
| 메타 안의 한글 (`현재`, `건`, `곳` 등 숫자·날짜에 붙은 말) | Pretendard Variable (폴백) | Geist Mono에 한글 없음 → `--font-meta` 둘째 순위. 크기·굵기는 메타 규칙 그대로. 단어 라벨(배지·상태·푸터 등)은 아래 표처럼 `--font-ko`로 바꾼다 (11.8, tasks 6.17) |
| 웹폰트 로드 전·실패 | `system-ui` → Apple SD Gothic Neo 등 | 각 체인 뒤쪽 |

**국문에서 서체가 바뀌는 요소와 유지되는 요소** (시안 기준)

| 국문에서 `--font-ko`로 바꿈 (단어 라벨) | 국문에서도 `--font-meta` 유지 (숫자·날짜·짧은 표식) |
|---|---|
| `.sec-head h2`, `.eyebrow`, `.out .k`, `.sel-k`, `.pl-cap`, `.fig .s`, CV `.sec > h2`·`.row .meta`·`.note`, 그리고 공통 규칙(`global.css`)의 `.badge`·`.st`(상태)·`.chip-lnk`·`.pn-k`·`.foot`(연·날짜 `.num` 제외)·`.pl-status`·`.flow`·`.yh.word` | `.sec-head .meta`, `.traj .yrs`, `.proj-meta .num`, `.row .when`, `.pl-y`, `.idx`, footer의 연·날짜, `.mono`, `.it .mt a`(DOI), `.yg .yh`(연도) |

규칙: 요소의 내용이 **단어**면 국문에서 `--font-ko`, **숫자·날짜·기호**면 `--font-meta`를 유지한다.
- `.yg .yh`는 연도 숫자만 담으므로 국문에서도 Geist Mono를 유지한다 (시안은 국문에서 Pretendard로 바꿨으나 위 규칙에 맞춰 고침).

### 역할별 영/국 비교

토큰 이름으로 적는다. "같음"은 국문에서 따로 덮어쓰지 않는다는 뜻.

| 역할 (선택자) | 영문: 서체 / 크기 / 굵기 / 행간 / 자간 | 국문에서 바뀌는 것 | 이유 |
|---|---|---|---|
| 이름 `.name` | `--font-display` / `--fs-xl` (모바일 `--fs-lg`) / `--fw-name` / 1.25 / `--ls-name` | 서체만 (`--font-display` → `--font-ko`) | 세 글자 이름이라 조정 불필요 |
| 한 줄 소개 `.tagline`, 404 `.nf h2.ttl` | `--font-display` / `--fs-2xl` (모바일 `--fs-xl`) / `--fw-tagline` / `--lh-tagline` / `--ls-tagline`, `max-width: 30ch` | `--fw-tagline-ko` / `--lh-tagline-ko` / `--ls-tagline-ko`, `max-width: 24ch` | 한글 500은 큰 크기에서 가늘어 보임. 줄이 붙어 보여 행간을 넓힘. 한글 1ch가 넓어 폭 제한을 줄임 |
| 프로젝트 제목 `.proj h3` | `--font-display` / `--fs-lg` / `--fw-title` / `--lh-title` / `--ls-title` | `--ls-title-ko` | 한글 제목의 느슨함 보정 |
| 케이스 제목 `.cs-title` | `--font-display` / `--fs-xl` / `--fw-title` / 1.28 / `--ls-title` | 행간 1.4, `--ls-title-ko` | 두 줄로 넘어가는 국문 제목 대비 |
| 케이스 본문 제목 `.d-sec h2` | 상속 / `--fs-lg` / `--fw-title` / 1.4 / `--ls-title` | `--ls-title-ko` | 〃 |
| 섹션 제목 `.sec-head h2`, `.eyebrow` | `--font-meta` / `--fs-xs` / `--fw-eyebrow` / 상속 / `--ls-eyebrow`, 대문자 | `--font-ko` / `--fs-sm` / `--fw-strong` / `--ls-eyebrow-ko`, 변환 없음 | 대문자 위계를 크기·굵기로 대체 |
| 본문 `body` | `--font` / `--fs-md` / 400 / `--lh-body` / `--ls-body` | `--font-ko` / `--lh-body-ko` / `--ls-body-ko`, `word-break: keep-all` | 한글 가독 행간, 어절 단위 줄바꿈 |
| 보조 본문 (요약·설명) | 상속 / `--fs-sm` / 400 / 상속 / 상속 | 행간·자간만 body에서 상속 | 따로 덮어쓰지 않음 |
| 메타 (날짜·번호·건수·푸터) | `--font-meta` / `--fs-xs` / 400 / 상속 / 0 | 같음 (한글만 Pretendard 폴백) | 숫자 정렬 유지 |
| 배지 `.badge` | `--font-meta` / `--fs-2xs` / `--fw-medium` / 상속 / 0 | `--font-ko` / `--fs-xs` | 고정폭 공백이 `진행  중`처럼 벌어짐 (11.8, tasks 6.17) |
| 키 라벨 (사이드바 `.k`, `.lg-label`, `.rec dt`) | 상속 / `--fs-2xs` / `--fw-strong` / 상속 / `--ls-label`, 대문자 | `--fs-xs` / `--ls-label-ko`, 변환 없음 | 11px 한글은 너무 작음 |
| 케이스 소제목 `.d-sec h3` | 상속 / `--fs-xs` / `--fw-strong` / 상속 / `--ls-label`, 대문자 | `--fs-sm` / `--ls-label-ko` | 〃 |
| 선택 키 (`.sel-k`, `.out .k`) | `--font-meta` / `--fs-2xs` / 상속 / 상속 / `--ls-eyebrow`, 대문자 | `--font-ko` / `--fs-xs` / `--ls-eyebrow-ko` | 〃 |
| 표 머리 `.tbl th`, 모바일 `td[data-l]::before` | 상속 / `--fs-2xs` / `--fw-medium`(th) / 상속 / 0.08em → `--ls-eyebrow`로 정리, 대문자 | `--fs-xs` / 0 | 〃. 0.08em은 `.out .k`와 같은 이유로 정리 대상 |

정리 대상(토큰 후보): `.cs-title` 행간 1.28과 국문 1.4, `.d-sec h2` 1.4가 반복되면 `--lh-row` 또는 `--lh-tagline-ko`와 합칠지 구현 시 확인. CV(333-a)의 국문 조정(`--cv-lh-ko`, 기본 크기, `.sec > h2` 0.86em)은 "3. Tokens > Print (CV)"를 따른다.

### 줄바꿈

| 대상 | 규칙 | 이유 |
|---|---|---|
| 국문 페이지 `body` | `word-break: keep-all; overflow-wrap: anywhere;` | 어절 중간에서 끊지 않음. 긴 영문·URL만 넘칠 때 끊어 360px 가로 스크롤 방지 |
| 영문 페이지의 국문 원제 `.it .og` (`lang="ko"`) | `word-break: keep-all` | 같은 이유 |
| 이메일 `.mail`, DOI 링크 `.it .mt a` (두 언어) | `overflow-wrap: anywhere` | 긴 문자열이 칸을 넘지 않게 |
| 한 줄 소개 `.tagline` (두 언어), `.cs-title`, OG `.tg` | `text-wrap: balance` | G2 결정: 영문 모바일 외톨이 줄 처리. 줄 길이를 고르게 |
| 기간·연도·건수 칸 (`.pl-y`, `.pl-cap` 데스크톱) | `white-space: nowrap` | `2024.03 – 2025.08`이 중간에서 끊기지 않게 |
| 본문 문단 (`.about`, `.desc`, `.sum`) | `text-wrap: pretty` | 마지막 줄 한 단어 방지 (시안에 없던 보완. 미지원 브라우저는 무시) |
| 구분 쉼표 (스택 줄, 메타 줄, 건수 줄) | 쉼표는 앞 말에 붙여 쓰고 앞에 NBSP를 두지 않는다. 스택은 이름마다 `span`으로 묶고(케이스 사이드바 `inline-block; max-width: 100%`, 개인 프로젝트와 CV `nowrap`) 쉼표는 앞 이름 쪽에 둔다 | 쉼표는 앞 글자에 붙어 줄 머리에 오지 않는다. 11.8의 "구분자 앞 NBSP" 규칙을 대신함 (11.18) |
| 원장 Capability 태그 (`.pl-cap`, ≤560px) | 태그마다 `white-space: nowrap`, 줄은 태그 사이에서만 바뀜 | 360px 영문에서 `Control` / `& Optimization`처럼 태그 안에서 끊겨 `&`가 줄 머리에 왔다 (11.18) |
| 괄호로 덧붙인 값 (CV 머리, 학력, 기종 비교, 화면 캡션) | NBSP 없음 | 여는 괄호는 줄 머리에 와도 되는 기호 (11.18) |

`overflow-wrap: anywhere`는 최소 폭 계산에도 들어가므로 grid 칸이 좁아질 수 있다. 칸은 `minmax(0, 1fr)`을 유지한다.

### 대문자 라벨의 국문 처리

| 항목 | 영문 | 국문 |
|---|---|---|
| `text-transform` | `uppercase` | **`none`** (명시) |
| 자간 | `--ls-eyebrow`(0.06em) 또는 `--ls-label`(0.1em) | 각각 `--ls-eyebrow-ko`(0), `--ls-label-ko`(0.02em) |
| 크기 | `--fs-2xs` / `--fs-xs` | 한 단계 위 `--fs-xs` / `--fs-sm` |
| 서체 | 일부 `--font-meta` | `--font-ko` |

- **시안 버그**: base는 국문에서 `text-transform`을 풀지 않는다. 국문 사이드바 키 `GitHub`, `LinkedIn`이 `GITHUB`, `LINKEDIN`으로 보인다. 구현 시 대문자 라벨 선택자마다 `html:lang(ko) … { text-transform: none; }`를 둔다.

### 숫자

| 대상 | 처리 |
|---|---|
| `.num` (기간, 원장 연도, 번호 01–06, 섹션 건수, 필터 건수), `.mono`, 숫자 표 `.fig .n` | `font-variant-numeric: tabular-nums` |
| 그 밖의 본문 숫자 | 기본(비례 숫자) |

- `--font-meta`는 고정폭이라 tnum이 사실상 의미 없다. 실제 효과가 있는 곳은 비례 서체인 `.fig .n`(`--font-display`)과 필터 버튼 건수다.
- **시안 버그**: `body { font-feature-settings: "tnum" 0; }`가 상속되어 자식의 `font-variant-numeric: tabular-nums`를 덮는다(`font-feature-settings`가 나중에 적용됨). 구현에서는 body의 이 선언을 뺀다. 기본값이 이미 비례 숫자라 잃는 것 없음.
- 카운트업(331-c) 중에도 tnum이라 숫자 폭이 흔들리지 않는다.

### 구두점·기호

| 기호 | 용법 | 예 |
|---|---|---|
| en dash `–` 앞뒤 공백 | 기간 (두 언어 같음, glossary 9.1) | `Mar 2024 – Aug 2025` / `2024.03 – 2025.08`, `Jul 2026 – Present` / `2026.07 – 현재`, 궤적 `2023 – 2026` |
| en dash `–` 공백 없음 | 쪽 범위와 숫자 범위 | `pp. 107–114`, `1–4 weeks`, 정차 지점 번호 `1–2` |
| em dash `—` | 쓰지 않는다. 화면 글자, 대체 텍스트, 스크린 리더 문장, 메타, CV PDF 모두. 영문 문장은 마침표, 쉼표, 콜론, 괄호, 문장 재구성 중에서 고르고, 빈 칸 표시는 빈칸으로 둔다 (11.18) | CV 역할 `Title — role` → 역할을 제목 아래 줄로, CV 빈 날짜 `—` → 빈칸 |
| 쉼표 | 나열(두 언어, 영문은 Oxford comma)과 필드 구분(소속과 고객). 앞 말에 붙여 쓴다 | `RAG, 에이전트, Text-to-SQL`, 섹션 `Teaching, Books & Advisory` / `강의, 저서, 자문`, 건수 `7 registered, 8 filed` / `등록 7, 출원 8`, 메타 `PwC Consulting, Samsung Electronics`, 스택 `AgiBot SDK, SLAM, FastAPI` |
| "와/과" | 국문 두 말 나열 | `지식재산과 출판물`, `강의와 자문` |
| 괄호 | 앞 값에 덧붙는 값 | 직함 줄 `AI Engineer (Director, R&D Group, GenON)`, 기종 비교 `AgiBot X2 Ultra (Selected)`, 학력 `M.S. in Electrical Engineering (Control & network optimization)`, 캡션 `… 2026 (legalq.dnotitia.ai)` |
| 슬래시 `/` 붙임 | 국문 라벨 안 병렬 (분야, 역량, 궤적과 역량 표 머리, 다이어그램 라벨처럼 좁은 자리) | `제어/최적화`, `LLM 에이전트/RAG`. 이미 쓰는 기술 이름 짝 `LangChain/LangGraph`, `STT/TTS`도 같은 꼴 |
| 슬래시 ` / ` 앞뒤 공백 | 경력 직함 구분(국문도 영문 `role`과 같음), 위치, 분수 | `Director / AI Product Engineer`, `03 / 08`, `GPA 3.83 / 4.3` |
| 세로 막대 ` \| ` 앞뒤 공백 | 문서 제목(`<title>`, og:title)과 CV PDF 바닥글에만 | `Kwang Myung Yu \| AI Engineer`, `<프로젝트 제목> \| 유광명`, `유광명 \| 이력서 \| sguys99.github.io` |
| 가운뎃점 `·` | 나열과 구분에 쓰지 않는다. 남는 것은 단위와 수식, 법령 단위 표기뿐 | `N·m`, `Kd·ω`, `조·항`, `조·항·호` |
| 따옴표 | 곧은 따옴표 `"` (곡선 따옴표 `“ ”`는 쓰지 않음) | `"해외직구 세금이 어떻게 되나요?"` |

- **연도 범위 표기**: 모든 곳에서 glossary 9.1의 `2015 – 2022`(en dash 앞뒤 공백)로 통일한다. 시안의 원장 `yrs()`, IP 서랍 `yearSpan()`, CV `--cv-date` 주석은 공백 없이 `2015–2022`로 만들고 있어 구현할 때 고친다.
- 국문 날짜 월은 두 자리(`2024.03`), 영문은 세 글자 약어(마침표 없음).
- **중간점을 바꾸는 기준** (콘텐츠 문구, 11.18): 두 항목은 "와/과", 셋 이상은 쉼표, 쉼표 나열 안의 하위 묶음은 "와/과"나 `/`, 좁은 자리(다이어그램 상자, 태그, 표 머리)는 글자 수가 덜 느는 쉼표나 `/`. 영문 라벨의 ` · `는 쉼표, `and`, 괄호 중에서 고른다. `/`는 국문에서 "또는"으로도 읽히므로, 그리고의 뜻인 나열에는 쉼표나 "와/과"를 먼저 쓴다. 굳은 말 목록과 처리는 `docs/anti-ai-slop-report.md` 5장, 세부 기준은 `docs/anti-ai-slop-plan.md` 5.2.
- 바꾸지 않는 것: 발표된 제목(논문, 보고서, 특허, 책, 강의 제목의 `학부·석사` 등)과 회사, 조직, 직함 같은 고유명사. 프로젝트 제목은 문구를 두고 기호만 바꾼다 (`운영/정비이력`).

### 국문 페이지의 영문 표기

glossary를 따른다. 국문 페이지에서도 영문으로 두는 것:

- 대표 직함 `AI Engineer`, 직함 `Director` (glossary 1, 3)
- 회사·조직명 `GenON`, `Digital & AI`, `PwC` 등 glossary 2에 영문으로 적힌 것
- 약어·제품·라이브러리 (`RAG`, `LLM`, `VLA`, `PyTorch` 등, glossary 5.1)
- 영문 원제 (논문, 저널명, glossary 9.3)

렌더링: 이 영문은 `lang="en"`을 달지 않는다. 주변 국문과 같은 Pretendard로 그려 한 줄의 굵기가 맞게 한다. 영문 약어와 한글 사이는 띄운다(`RAG 기반`).

### `:lang()` 적용 방식

| 대상 | 방식 |
|---|---|
| 페이지 언어 | 레이아웃이 `<html lang="en">` / `<html lang="ko">`를 둔다. 404는 경로(`/ko/`)로 판별 (decision-log G6) |
| 국문 차이 규칙 | `html:lang(ko) .선택자 { … }`로 덮어쓴다. 기본 규칙은 영문 |
| `--font-display` | `:root`에서 `var(--font)`, `html:lang(ko)`에서 `var(--font-ko)`로 교체 |
| 페이지 안 다른 언어 조각 | 요소에 `lang` 속성: 국문 원제 `<span class="og" lang="ko">`, 언어 버튼 `EN`/`KO`에 각자 `lang`. 단 언어 세그먼트 항목은 `[lang="ko"]` 규칙을 이기는 `.seg > [hreflang]`로 `--font-meta` 고정 (11.8 2026-11-12) |

- **시안 버그**: base의 `:lang(ko) body, :lang(ko) { font-family: var(--font-ko); }`는 국문 페이지의 **모든 요소**에 (0,1,0) 명시도로 서체를 직접 건다. 이보다 앞에 있거나 명시도가 낮은 `--font-meta` 지정(예: 요소 선택자만 쓴 규칙)이 조용히 무시된다. 구현은 `html:lang(ko) body { font-family: var(--font-ko); }`로 상속시키고, 영문 페이지의 한글 조각은 `[lang="ko"] { font-family: var(--font-ko); }`로 따로 잡는다.

### 웹폰트 로딩

**필요한 굵기** (선택 시안 8개에서 수집. 700 이상 없음)

| 패밀리 | 굵기 | 쓰는 곳 |
|---|---|---|
| Geist | 400, 500, 600 | 본문, 메타 강조·탭·배지·한 줄 소개, 이름·제목·키 라벨 |
| Geist Mono | 400, 500 | 메타, 배지·연도 머리·eyebrow. **600 없음** → `--font-meta`에 600을 쓰지 않는다 (3장) |
| Pretendard Variable | 400, 500, 600 (가변 1파일) | 국문 전체. 600은 국문 한 줄 소개·섹션 제목·행 제목 |

**시안의 로딩**: Google Fonts CSS(`display=swap`) + jsDelivr `pretendard@v1.3.9` variable dynamic subset. 구현은 셀프 호스팅(tasks 5.2): `src/styles/fonts.css`(Geist 계열 `@font-face`) + `public/fonts/`(파일·라이선스).

| 항목 | 방침 |
|---|---|
| 방식 | 직접 쓴 `@font-face` + `public/fonts/`. Astro Fonts API는 패밀리 이름을 `Geist-<hash>`로 바꿔 토큰·인쇄의 서체명이 맞지 않고, Pretendard 분할 92개를 설정에 옮겨야 해서 쓰지 않음 |
| `font-display` | 세 패밀리 모두 `swap` (시안과 같음). 교체 시 흔들림은 아래 폴백 메트릭 보정으로 줄인다 |
| 프리로드 | 영문 페이지는 `Geist-Latin-wght.woff2` 1개만 `preload` (`Base.astro`, `lang === 'en'`). 국문 페이지는 프리로드 없음 (분할 파일 중 어느 것이 필요한지 미리 알 수 없음) |
| 국문 서브셋 | (a) Pretendard 1.3.9 배포본의 variable dynamic subset을 그대로 둠: 분할 파일 92개(`unicode-range`) + 공식 CSS `pretendardvariable-dynamic-subset.css`를 수정 없이 `public/fonts/pretendard/`에 두고 `<link>`로 연결. 영문 페이지의 국문 조각에도 필요해 두 언어 모두 연결. 콘텐츠가 바뀌어도 재생성 불필요. (b) 빌드 시 단일 서브셋은 채택 안 함 |
| 라틴 서브셋 | `geist` 1.9.2 가변 폰트를 fonttools로 한 번 잘라 저장: Google Fonts latin 범위 + 화살표(U+2190–21FF)·≤≥, 굵기 축 Geist 400–600 / Geist Mono 400–500. 각 약 24KB (원본 가변 약 70KB). 다시 자를 때는 같은 범위로 `fonttools varLib.instancer` → `fonttools subset --layout-features='*' --flavor=woff2` |
| 폴백 메트릭 보정 (`size-adjust` 등) | Geist만 보정: `"Geist Fallback"` = `local('Arial')` + `size-adjust: 104.76%`, `ascent-override: 95.94%`, `descent-override: 28.16%`, `line-gap-override: 0%` (capsize 공식, Astro와 같은 Arial 메트릭). `--font`에서 Geist 바로 뒤. Geist Mono는 고정폭 0.6em이 Courier New·Menlo와 같아 보정 안 함. Pretendard는 국문 폴백(Apple SD Gothic Neo 등)과 메트릭이 달라도 보정 안 함 |
| 라이선스 | 배포본 라이선스 파일로 SIL OFL 1.1 확인, 폰트 옆에 둠: `public/fonts/geist/LICENSE.txt`(Reserved Font Name 없음 → 서브셋도 같은 이름 사용 가능), `public/fonts/pretendard/LICENSE.txt`(RFN "Pretendard", 수정 없이 배포하므로 해당 없음) |
| 인쇄(CV) | `@page` 여백 상자는 웹폰트·변수를 못 쓸 수 있어 333-a가 서체명을 직접 적었다. 셀프 호스팅 `@font-face` 이름이 `"Geist Mono"`, `"Pretendard Variable"` 그대로라 같은 이름으로 해석됨 (실제 인쇄 확인은 CV 구현 때) |

## 8. Dark Mode

색 값과 대비비는 3장 Color 표를 따른다. 이 장은 테마를 고르는 방식과 다크 전용 처리만 다룬다.

### 테마 결정 순서

| 순서 | 조건 | 결과 |
|---|---|---|
| 1 | 저장된 수동 선택(`light` / `dark`)이 있음 | `<html data-theme="…">` 설정 |
| 2 | 저장값 없음 | `data-theme`를 **설정하지 않는다**. CSS `@media (prefers-color-scheme: dark)`가 OS 설정을 따른다 |

- 결정 근거: G1 "기본 테마는 시스템 설정을 따르고, 수동 전환은 기억한다".
- 시안 스크립트는 저장값이 없어도 OS 값을 읽어 `data-theme`을 늘 넣는다. 구현은 2번처럼 속성을 비워 둔다. 그래야 페이지를 연 채 OS 설정을 바꿔도 따라간다.
- 수동 선택을 지우고 시스템으로 돌아가는 UI는 시안에 없다. 두지 않는다.

### 저장

| 항목 | 값 |
|---|---|
| 저장소 | `localStorage` (같은 출처라 `/`와 `/ko/`가 공유) |
| 키 이름 | `theme` (값 `light` 또는 `dark`). 시안의 `?theme=` 쿼리는 시안 전용 |
| 값 | `"light"` 또는 `"dark"`. 그 외 값은 없는 것으로 본다 |
| 오류 처리 | 읽기·쓰기를 `try/catch`로 감싼다. 실패하면 2번(OS 설정)으로 동작하고 전환은 그 페이지에서만 유지 |

### 첫 페인트 전 스크립트

- `<head>`의 스타일시트보다 앞에 인라인 `<script>`로 둔다 (`is:inline`, 외부 파일 금지: 요청이 끝나기 전에 그려지면 깜빡인다).
- 하는 일: 저장값을 읽어 유효하면 `document.documentElement.dataset.theme`에 넣는다. 그 외는 하지 않는다.
- 시안 head 스크립트의 `?theme=`, `?lang=` 쿼리 처리와 `history.replaceState`(`setParam`)는 **시안 전용**이다. 구현하지 않는다. 언어는 경로(`/`, `/ko/`)와 빌드 시 `lang` 속성으로 정한다.

### 토큰 블록 두 벌

| 블록 | 선택자 | 적용 상황 |
|---|---|---|
| A | `@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) { … } }` | 저장값 없음 + OS 다크 |
| B | `:root[data-theme="dark"] { … }` | 수동으로 다크 선택 |

- 두 블록의 내용은 **같아야 한다** (3장 다크 열 전체, `color-scheme: dark` 포함). 하나를 고치면 다른 하나도 고친다.
- 다크에 따라 달라지는 다른 규칙(아이콘 표시 등)도 같은 두 조건에 나란히 건다. `[data-theme="dark"]`만 쓰면 OS 다크에서 빠진다.
- 수동 라이트(`data-theme="light"`)는 `:root` 기본값을 그대로 쓴다. 별도 블록 없음.

### `color-scheme`

- `:root`에 `color-scheme: light`, 두 다크 블록에 `color-scheme: dark`. 폼 컨트롤·스크롤바·`<select>` 옵션 목록이 테마를 따른다.
- `<meta name="color-scheme">`는 두지 않는다 (시안에 없음. 토큰이 이미 같은 일을 한다).

### 다크 전용 조정

| 대상 | 처리 | 출처 |
|---|---|---|
| 프로필 사진 | `filter: var(--photo-filter)` (다크 `brightness(0.86)`), 테두리 `--photo-ring` | base |
| 경력 로고 | 글자색 단색. 구현은 SVG를 `fill="currentColor"`로 정리해 인라인으로 넣고 `color: var(--text)`, `opacity: var(--logo-op)` / 현재 소속·hover `--logo-op-cur` | 3.2.7 C, decision-log G4 |
| 경력 로고 (대안) | SVG를 인라인으로 못 넣는 로고만 `<img>` + `filter: var(--logo-filter)` 사용. 이 경우 글자색과 완전히 같지 않음을 감수 | base |
| 파비콘 | SVG 안의 `@media (prefers-color-scheme: dark)`로 타일·글자 반전 (값은 3장 자산 고정색). **브라우저·OS 테마를 따르며 사이트의 수동 선택(`data-theme`)과 무관** | 334-d |
| apple-touch-icon, OG | 다크 없음 (라이트 고정) | 334-d, OG는 11.7 명함 A |
| 테마 전환 효과 | View Transitions 크로스페이드 `--m-theme` 320ms. 전환 중에는 `m-notx` 클래스로 개별 `transition`을 끈다. `document.startViewTransition`이 없거나 모션 줄이기면 즉시 전환 | 331-c |

로고 처리 방식이 `currentColor`로 바뀌면 3장의 `--logo-filter`는 대안 경로에서만 쓴다.

### 테마 전환 버튼

| 항목 | 규칙 |
|---|---|
| 위치 | 데스크톱 상단 메뉴 오른쪽 끝(`#theme`), 모바일 메뉴 시트 "Theme / 테마" 줄(`.theme-btn`). 인쇄용 CV 화면 도구 줄 |
| 형태 | `.icon-btn` (`--ctl-h-lg`), 아이콘 `--icon` |
| 아이콘 | 라이트일 때 달(`.i-moon`), 다크일 때 해(`.i-sun`) — 누르면 바뀔 테마를 보여준다. 표시 규칙은 위 두 다크 조건에 함께 건다 |
| 이름 | `aria-label` "Toggle dark mode" / "다크 모드 전환" (시안 문구) |
| 상태 | `aria-pressed` (`true` 또는 `false`)(다크일 때 true). 시안은 상태를 알리지 않아 스크린 리더가 현재 테마를 알 수 없음 |
| 동작 | 현재 실효 테마(`data-theme` 또는 OS 값)의 반대로 바꾸고 저장 |

---

## 9. Accessibility

### 기준

- **WCAG 2.2 AA**. 검수는 tasks 7.3(키보드·포커스·대비·대체 텍스트·제목·`lang`), 7.4(모션 줄이기), 7.5(Lighthouse 접근성 95 이상).
- 대비는 3장 대비비 표를 기준으로 한다. 본문 글자 4.5:1 이상(전 조합 충족), 포커스 링·선택 상태 같은 비텍스트 요소 3:1 이상. 선(`--line`, `--line-strong`)만으로 정보를 전달하지 않는다. 색을 바꿀 때는 3장 표를 다시 계산한다.

### 랜드마크

| 요소 | 홈 | 케이스 스터디 | 404 | CV |
|---|---|---|---|---|
| `<aside>` | 프로필 사이드바 (`aria-label` "Profile") | 프로젝트 기록표 | 프로필 사이드바 | — |
| `<header>` | 상단 메뉴 `.topbar` | 같음 (Work 탭 현재) | 같음 (탭 `nav` 숨김) | 화면 도구 막대 `.tools` (언어·테마·인쇄, 7.3) |
| `<nav>` | 탭 (`aria-label` "Sections"), 메뉴 시트 안 nav | 탭, 목차 `.toc`(`aria-label` "On this page"), 이전·다음 `.pn` | — | — |
| `<main id="main">` | 섹션 카드 | 번호 붙은 문서 | 404 카드 | CV 본문 |
| `<footer>` | 콜로폰 한 줄 (`main` 바로 뒤, 335-a를 고침) | 같음 | 같음 | — |

- 섹션은 `<section aria-labelledby="h-…">`. 404 카드는 `<article>`.
- `nav`가 둘 이상인 페이지는 모두 `aria-label`을 단다 (국문 페이지는 국문 이름).

### 제목 구조

| 페이지 | h1 | h2 | h3 | h4 |
|---|---|---|---|---|
| 홈 | 사이드바 이름 | 섹션 제목 (About … Contact) | 대표작 제목, 전체 프로젝트 원장 제목, 궤적 단계, 경력 행, 강의 등 묶음 라벨(`.lg-label`), 개인 프로젝트 이름, Contact eyebrow 2개 | 강의·수상 행 |
| 케이스 스터디 | 케이스 제목 (사이드바 기록표 안) | 문서 섹션 | 섹션 안 소제목 (예: Key decisions) | — |
| 404 | **404 제목** | 섹션 바로가기 목록 제목 (`.sr-only`) | — | — |
| CV | 이름 | 섹션 라벨 | 행 제목 | — |

- **404 정리 (decision-log 3.3)**: 시안은 사이드바 이름이 h1, 404 제목이 h2, 목록 제목이 h3이다. 구현은 404 페이지에서 사이드바 이름을 제목이 아닌 요소(`<p class="name">`)로 바꾸고, 404 제목을 h1, 목록 제목을 h2로 올린다. 모양은 같은 클래스로 유지.
- 케이스 스터디의 사이드바 이름(`.who` 링크)은 제목이 아니다.
- **시안 버그**: IP 서랍의 연도 머리(`.yh`)가 h4라서 섹션 h2 다음에 h3를 건너뛴다. 연도 머리를 h3로 올린다 (서랍 `summary` 안에는 제목을 넣지 않는다: 펼침 버튼 역할과 겹침).
- 메뉴 시트 제목 h2는 `<dialog>` 안이라 페이지 개요와 따로 본다.

### 본문 바로가기

시안에 없음. [구현 기본값] 최소 규칙:

| 항목 | 규칙 |
|---|---|
| 위치 | `<body>` 첫 요소, `<a class="skip" href="#main">` |
| 문구 | "Skip to content" / "본문 바로가기" (tasks 5.7에서 용어집 등록) |
| 표시 | 평소 `.sr-only`와 같은 방식으로 숨김, `:focus-visible`이면 왼쪽 위에 보임. `z-index: var(--z-skip)`(상단 메뉴 위), 바탕 `--surface`, 테두리 `--line`, 모서리 `--radius-xs` |
| 대상 | `<main id="main" tabindex="-1">` (포커스 이동 보장) |

### 키보드 순서

DOM 순서 = 탭 순서. **내비게이션 먼저**: 본문 바로가기 → 상단 메뉴 → 사이드바 → 본문 (11.7 사용자 결정. 시안은 사이드바 먼저). 보이는 배치는 4장 골격의 그리드 자리 지정으로 유지한다.

| 페이지 | 순서 |
|---|---|
| 홈 (데스크톱) | 본문 바로가기 → 탭 6개 → 언어 → 테마 → 사이드바(이메일, GitHub, LinkedIn, CV 다운로드) → 본문 |
| 홈 (≤860px) | 본문 바로가기 → 바 이름 링크 → 언어 → 메뉴 버튼 → 사이드바(이메일, GitHub, LinkedIn) → 본문. CV는 메뉴 시트 안(섹션 → 연락처 → CV → 언어 → 테마) |
| 케이스 스터디 | 본문 바로가기 → 탭 → 언어 → 테마 → 기록표(홈 링크, 목차, 이전·다음) → 본문 |

- `tabindex` 양수 금지. 숨긴 요소(`hidden`, 접힌 행)는 포커스되지 않아야 한다.
- 필터 버튼을 누른 뒤 목록이 다시 그려져도 포커스는 누른 버튼에 남긴다 (시안 `refocus`).
- CV 다운로드는 6.12부터 일반 링크(`href` + `download`)라 포커스된다.

### 포커스 표시

| 대상 | 규칙 |
|---|---|
| 기본 | `:focus-visible { outline: var(--focus-w) solid var(--focus); outline-offset: var(--focus-offset); border-radius: var(--radius-xs) }` |
| 탭, IP 서랍 `summary` | 안쪽 링: `outline-offset: calc(-1 * var(--focus-offset))` (스크롤 영역·선에 잘리지 않게) |
| 대표작 행 (제목 링크가 행 전체를 덮는 경우) | 링크 자신은 `outline: none`, `::after` 덮개에 링 (`outline-offset: 0`) |
| 선택 상자 `.sel` | `select`의 링을 끄고 감싼 `.sel:focus-within`에 링 + `border-color: var(--accent)` |
| 마우스 클릭 | `:focus-visible`만 쓰므로 링이 나오지 않는다. `:focus`에 링을 걸지 않는다 |

상단 메뉴가 고정이라 포커스된 요소가 그 밑에 가리지 않게 한다 (WCAG 2.4.11). 앵커 오프셋은 4장 `html { scroll-padding-top }`을 따른다.

등장 모션(5.14)으로 아직 투명한 카드 안의 요소에 키보드 포커스가 들어오면 그 카드와 위 카드를 즉시 완성 상태로 보인다(앵커 이동과 같은 처리, 7.3). 포커스된 요소가 투명한 채로 남지 않게 한다.

### 메뉴 시트 (≤860px)

| 항목 | 규칙 |
|---|---|
| 요소 | `<dialog class="sheet" aria-labelledby="sheet-title">`, `showModal()`로 연다 |
| 포커스 가둠 | `showModal()`이 바깥을 inert로 만든다. 별도 트랩 코드 없음 |
| 닫기 | Esc(기본 동작), 닫기 버튼(`aria-label` "Close menu" / 국문은 tasks 5.7), 바깥 backdrop 클릭, 시트 안 섹션 링크 클릭 |
| 포커스 복귀 | 닫으면 메뉴 버튼으로 돌아간다 (`<dialog>` 기본 동작. 안 되는 브라우저 대비로 `close` 이벤트에서 `menuBtn.focus()`) |
| 메뉴 버튼 | `aria-haspopup="dialog"`, `aria-controls="sheet"`, `aria-expanded`를 열고 닫을 때 갱신, `aria-label` "Open menu" |

### 현재 위치 `aria-current`

| 대상 | 값 |
|---|---|
| 상단 탭, 시트 섹션 링크 | 스크롤 위치의 섹션 링크에 `aria-current="true"`, 나머지는 속성을 지운다 (시안의 `"false"`는 쓰지 않음, 5.2) |
| 케이스 스터디 탭 | Work 탭 고정 `aria-current="true"` (332-a2-case) |
| 케이스 목차 `.toc` | 스크롤 위치에 따라 `aria-current="true"` |
| 언어 토글 `.seg` | 현재 언어 링크 `aria-current="true"` (5.4, 아래 `lang` 속성) |

색(`--text`, 밑줄 `--accent`)만이 아니라 속성으로도 현재 위치를 알린다. 탭 밑줄은 `aria-hidden` 장식.

### 상태 알림

| 상황 | 방법 | 문구 (시안) |
|---|---|---|
| 전체 프로젝트 필터 | `<p class="pl-status" role="status">`에 결과 수 | "Showing n of N projects" / "전체 N건 중 n건 표시" |
| 개인 프로젝트 상태 필터 | 시안은 알림 없음(버튼에 건수 표시). 같은 `role="status"` 한 줄을 `.sr-only`로 둔다(보이는 건수는 버튼에 이미 있음). 필터를 바꿀 때만 채우고 로드 때는 비워 둔다 (11.8 2026-11-12) | 전체 프로젝트 필터와 같은 `showing` 키: "Showing n of N projects" / "전체 N건 중 n건 표시" |
| 이메일 복사 | 버튼 글자 "Copy" → "Copied" 1800ms, 동시에 `.sr-only aria-live="polite"` 영역에 문장 → 1800ms 뒤 비움 | "Email address copied" / "이메일 주소를 복사했습니다" |
| 복사 버튼 이름 | `aria-label` "Copy email address: {주소}" (보이는 글자 "Copy"로 시작해 label-in-name 충족) | — |
| 접힘 토글 ("모두 보기") | `aria-expanded`, `aria-controls` | — |
| IP 서랍 | 기본 `<details>`. 펼침 상태는 브라우저가 알림 | — |

### 숫자 카운트업

- 숫자 셀은 최종값을 빌드 시 HTML에 넣는다 (JS 없이도 완성).
- 구조: `<dd class="n"><span aria-hidden="true">{표시값}</span><span class="sr-only">{최종값}</span></dd>`. 애니메이션은 `aria-hidden` 쪽만 바꾼다. 스크린 리더는 늘 최종값만 읽는다 (decision-log 3.3. 시안은 이 처리가 없음).
- 모션 줄이기면 카운트업하지 않는다.

### 대체 텍스트

| 이미지 | `alt` | 이유 |
|---|---|---|
| 사이드바·모바일 프로필 사진 | `""` | 바로 옆 h1에 이름이 있어 중복 (시안) |
| 케이스 스터디 `.who` 사진 | `""` | 같은 링크 안에 이름 글자가 있음 |
| 경력 행 로고 | `""` (인라인 SVG면 `aria-hidden="true"`) | 같은 행에 회사명 글자가 있음 |
| 프로젝트 메타 안 로고 (회사명 대신 표시) | 회사명 (예: "PwC") | 로고가 유일한 표기 |
| 아이콘 SVG | `aria-hidden="true"` | 장식. 아이콘만 있는 버튼은 버튼에 `aria-label` |
| 번호(01–06), 화살표 `.go`, 궤적 점·선 | `aria-hidden="true"` 또는 CSS 장식 | 순서는 `<ol>`이 전달 |
| 같은 문구가 반복되는 링크 (Repo, Demo) | `.sr-only` 로 대상 이름 덧붙임 (": {프로젝트 이름}") | 링크 목록에서 구분 |

### `lang` 속성

| 범위 | 값 |
|---|---|
| 페이지 | 영문 라우트 `<html lang="en">`, `/ko/` 라우트 `<html lang="ko">` (빌드 시 고정, JS로 바꾸지 않음) |
| 영문 페이지의 국문 원제 (IP 목록 `.og`) | `lang="ko"` |
| 언어 토글 버튼 `EN` / `KO`, 다른 언어 이름 링크("한국어" / "English") | 그 언어의 `lang` |
| 국문 페이지의 기술명·회사명 등 영문 고유명사 | 표시하지 않음 [구현 기본값] (짧은 고유명사라 발음 영향이 작음) |

- 구현에서 언어 전환은 버튼이 아니라 상대 언어 페이지로 가는 `<a href hreflang lang>` 링크다 (시안은 한 파일이라 버튼). 상단 토글의 현재 언어 표시는 `aria-current="true"`로 바꾼다.
- 404는 경로(`/ko/` 시작 여부)로 언어를 정한다 (decision-log 3.3).

### 터치 대상

- 최소 24×24px (WCAG 2.2 2.5.8). 컨트롤 높이 토큰 `--ctl-h-sm` 28 / `--ctl-h` 32 / `--ctl-h-lg` 36이 모두 충족(3장).
- 문장 안 링크(사이드바 연락처, 본문 링크)는 예외 대상. 아이콘만 있는 버튼은 `--ctl-h-lg` 정사각.
- CV 머리 연락처 링크 4개(줄마다 하나, 문장 아님)는 **화면에서만** `line-height: --ctl-h-sm` + 링크 `inline-block`으로 한 줄 28px 대상(`@media screen`). 인쇄·PDF는 `1.7` 그대로 (11.8 2026-11-12)

### 모션 줄이기 (`prefers-reduced-motion: reduce`)

331-c의 모든 모션을 끈다. 끈 상태가 완성 상태다. 같은 세션의 재방문(언어 전환·새로고침)도 아래 표 위 세 줄(등장, 궤적, 카운트업)은 같은 완성 상태로 보인다 (3장 Motion "세션 재생"). 모션 줄이기 설정은 세션 플래그와 관계없이 늘 우선한다.

| 끄는 것 | 대체 |
|---|---|
| 섹션 등장(fade/rise)과 행 순서 등장 | 처음부터 보임 (`m-wait` 미부여) |
| 경력 궤적 선 그리기·점 확대 | 처음부터 그려진 상태 |
| 숫자 카운트업 | 최종값 |
| 탭 밑줄 미끄러짐 | `.ink`가 transition 없이 즉시 이동 (5.2) |
| 테마 크로스페이드 (View Transitions) | 즉시 전환 |
| 언어 전환 크로스페이드 (`@view-transition`) | 즉시 이동 (`@view-transition`을 `no-preference` 안에만 선언) |
| 메뉴 시트 슬라이드·backdrop 페이드 | 즉시 표시 |
| hover 색·밑줄·chev 회전 등 모든 `transition` | 즉시 변경 (`*, *::before, *::after { transition: none !important; animation: none !important }`) |
| `scroll-behavior: smooth` | 즉시 이동 (`no-preference`에서만 smooth) |

JS도 `matchMedia('(prefers-reduced-motion: reduce)')`가 참이면 모션 코드를 실행하지 않는다 (CSS만 끄면 카운트업이 남는다).

### `.sr-only` 위치 버그 (decision-log G4)

- 문제: 시안 `.sr-only`는 `position: absolute`인데 기준 요소가 없어 문서 기준으로 배치되고, 360px에서 가로 스크롤을 만들 수 있다.
- 해결(tasks 5.1 전역 스타일): `.sr-only`를 담는 컴포넌트(카드 `.card`, 링크 행, 숫자 셀)에 `position: relative`를 주어 그 안에 머물게 한다. 정의는 시안 값 유지(`width/height: 1px; margin: -1px; overflow: hidden; clip: rect(0,0,0,0); clip-path: inset(50%); white-space: nowrap; border: 0`).
- 확인: tasks 7.1에서 360px 홈·케이스·404·CV의 `document.documentElement.scrollWidth`가 화면 폭과 같은지 본다.

---

## 10. Print

### 인쇄용 CV `/cv/`, `/ko/cv/` (333-a)

토큰은 3장 Print (CV). 화면에서는 A4 종이 미리보기, 인쇄에서는 종이 그대로.

**쪽**

| 항목 | 값 |
|---|---|
| 크기 | `@page { size: A4 }` |
| 여백 | `@page { margin: 15mm 16mm 16mm }` (`--cv-margin`. `@page`는 변수를 못 읽어 값을 직접 씀) |
| 분량 | 영문 5쪽, 국문 4쪽 (2026-11-22 확인. 시안과 공개 때는 각 4쪽이었고, 영문은 그린소재 케이스 스터디 추가(11.14, `cd3e7eb`)부터 5쪽. 고정 규칙 아님, tasks 7.10) |
| 쪽 하단 왼쪽 | `@bottom-left`: "{이름} \| CV \| sguys99.github.io" / "{이름} \| 이력서 \| sguys99.github.io" (11.18). 7pt Geist Mono, `#5f6a78` |
| 쪽 하단 오른쪽 | `@bottom-right`: `counter(page) " / " counter(pages)`. 같은 글꼴·색 |
| 사진 | 없음 |

- **시안 버그**: 시안은 쪽 하단 글자를 `content: var(--cv-foot)`로 넣는데, `@page` 여백 상자는 변수를 못 읽는다(시안 주석과 같은 이유). 구현은 라우트별로 빌드 시 문자열을 직접 쓴다.

**조판 (한 단 장부형)**

| 요소 | 규칙 |
|---|---|
| 머리 `.head` | 왼쪽 이름(h1, `--cv-fs-name`) + 직함 줄(직함 뒤 괄호에 현재 소속, `AI Engineer (Director, R&D Group, GenON)`. `--cv-fs-title`, `--text-2`, 11.18), 오른쪽 연락처 4줄(이메일, GitHub, LinkedIn, 사이트 주소. `--font-meta` `--cv-fs-meta`). 아래 1.5px `--text` 선, 4mm 패딩, 5mm 간격 |
| 섹션 `.sec` | 2열: 라벨 칸 `--cv-gutter` 24mm + 본문, 열 간격 `--cv-gap`. 위 1px `--line`, 상하 2.6mm |
| 라벨 칸 | 영문 `--font-meta` 대문자, `--cv-fs-label`, `--ls-eyebrow`, `--text-3`. 국문 `--font-ko` 600, 0.86em, 자간 0. 보조 줄(`small`, 예: 특허 `7 registered, 8 filed` / `등록 7, 출원 8`)은 라벨 아래 줄 |
| 라벨 칸 겹침 해소 | 라벨 보조 줄은 `display: block`으로 라벨 아래에 두고, Skills 키는 `min-width: 0; overflow-wrap: break-word`로 31mm 칸 안에서 줄바꿈해 본문을 덮지 않는다 (3.3.3 사용자 요청) |
| 행 `.row` | 2열: 기간 `--cv-date` 24mm + 내용, 간격 3mm. 행 사이 2.2mm, 촘촘한 목록(`.tight`) 1mm |
| 기간 | **한 줄** (`white-space: nowrap`), 연도만 (`2019 – 2023`, 같은 해면 하나, 진행 중이면 "Present / 현재"). 날짜 없는 항목(등록 진행 중 프로그램)은 빈칸 (11.18). 대시 양옆 thin space. `--cv-date`는 "2000, 2003 – 2006"(thin space 포함)이 한 줄에 들어가는 폭: 화면 28mm, 인쇄 24mm (11.8) |
| 행 내용 | 제목(`--fw-title`) + 부제(직무, 기호 없이 제목 아래 줄 `display: block`, `--text-2`) / 메타(회사, 고객을 쉼표로, `--font-meta`) / 요약과 성과(짧은 선 글머리, `--text-2`) / 스택(쉼표로 이음, `--font-meta`, `--text-3`) (11.18) |
| 촘촘한 목록 | 기타 프로젝트, 특허, 프로그램, 논문, 보고서, 강의와 자문, 저서, 수상, 학력: 제목과 메타를 한 줄로 이어 씀 |
| Skills | `<dl>` 2열, 키 `--cv-key` 31mm |
| 글자 | 기준 `--cv-base` (화면 13px, 인쇄 8.4pt), 행간 `--cv-lh` 1.5 / 국문 `--cv-lh-ko` 1.62, 국문 자간 -0.005em |
| 링크 | 글자색 그대로, 밑줄 없음. URL은 본문에 펼치지 않는다 (연락처는 이미 주소 글자) |

섹션 순서(시안): Profile → Skills → Experience → Education → Selected Projects → Other Projects → Patents → Software → Papers → Selected Reports → Teaching & Advisory → Books → Awards. 섹션 이름은 시안 UI 문구, 국문은 tasks 5.7 용어집에 맞춘다.

**쪽 나눔**

| 대상 | 규칙 |
|---|---|
| 행 `.row` | `break-inside: avoid` (한 항목이 두 쪽에 갈리지 않음) |
| 섹션 라벨 `.sec > h2` | `break-after: avoid` (라벨만 쪽 끝에 남지 않음) |
| 섹션 | 나눔 허용 (긴 섹션은 행 단위로 다음 쪽으로 넘어감) |

**내용 규칙**

- 특허·프로그램 **등록번호를 싣지 않는다**. 상태(Registered / Filed / Pending)만 (1.1.4, 3.3 결정).
- 상태 배지 `.st`: `--cv-fs-label` Geist Mono 500, `--text-3`, 1px `--line-strong` 테두리, `--radius-xs`. **시안의 "Planned / 예정" 배지는 홈과 같은 "In progress / 진행 중"으로 바꾼다** (decision-log 3.3).
- 보고서는 대표 건만 싣고 끝에 "+n more reports at sguys99.github.io" 안내 한 줄 (시안 문구, 국문은 tasks 5.7).
- 고객사 표기는 콘텐츠의 공개 여부를 따른다 (승인된 2곳 외 업종 표기, CLAUDE.md 규칙 3).

**색**

- 인쇄는 화면 테마와 관계없이 라이트 팔레트, `--bg`·`--surface`는 `#ffffff` (3장 Color "인쇄", 333-a `@media print`). 다크 블록 두 벌보다 뒤에 `@media print { :root, :root[data-theme] { … } }`로 덮는다.
- 시안 CV 본문은 포인트 색을 쓰지 않는다(`.st.on`은 정의만 있고 미사용). 배경색 인쇄에 의존하지 않는다.

**화면 전용**

| 요소 | 화면 | 인쇄 |
|---|---|---|
| 도구 줄 `.tools` (언어, 테마, "Print / Save PDF") | 종이 위 오른쪽 | `display: none` |
| 종이 `.cv` | `--cv-paper-w`, `--cv-pad`, `--surface` 바탕, `--line` 테두리, `--radius-sm` | 여백·테두리·모서리 없음, 쪽 흐름 |
| ≤720px | 라벨 칸·연락처·Skills를 1열로, 좌우 테두리 없음. 행: 기간은 제목 줄 오른쪽 끝(`float`). 직함이 제목 아래 줄인 것은 모든 폭과 인쇄가 같다 (11.18) | — (기간 열 그대로) |

- 도구 줄은 시안의 `role="toolbar"`를 쓰지 않는다 [구현 기본값]: toolbar 역할은 화살표 키 이동을 요구하는데 버튼 3개라 일반 Tab 이동이 맞다.
- 도구 줄의 언어 전환은 `/cv/` ↔ `/ko/cv/` 링크, 테마는 8장 버튼과 같은 동작.

### 일반 페이지 인쇄 (홈, 케이스 스터디, 404)

시안에는 등장 효과 강제 완성(`.m-wait { opacity: 1; transform: none }`)만 있다. [구현 기본값] 최소 규칙:

| 항목 | 규칙 |
|---|---|
| 색 | CV와 같은 인쇄 라이트 팔레트 |
| 숨김 | 상단 메뉴 `.topbar`, 메뉴 시트, 본문 바로가기, 언어·테마 버튼, 복사 버튼, 필터·"모두 보기" 토글, 푸터의 "맨 위로" |
| 사이드바 | 고정 해제, 본문 위에 흐름으로 (2열 격자 해제) |
| 카드 | 테두리 유지, 그림자 없음, 행 단위 `break-inside: avoid` |
| 모션 | 등장 상태 완성, 카운트업 최종값 (331-c) |
| 접힌 목록 | 접힌 상태 그대로 인쇄 (펼침 강제하지 않음) — 전체 이력은 `/cv/`가 담당 |

### PDF (6.12)와의 관계

- PDF는 **`/cv/`, `/ko/cv/`의 인쇄 결과를 그대로** 쓴다. PDF 전용 레이아웃이나 스타일을 따로 두지 않는다.
- 빌드 후 두 페이지를 인쇄 매체로 렌더링해 영문·국문 PDF를 만들고, 사이드바 CV 다운로드와 연결한다. 도구는 Playwright Chromium (`scripts/cv-pdf.mjs`: `dist/`를 `node:http`로 띄워 `page.pdf({ preferCSSPageSize: true, printBackground: false })`, `colorScheme: 'light'`). `@page` 여백 상자·`counter(pages)` 지원, 영·국 각 4쪽(6.12 확인).
- 확인은 tasks 7.10(내용·조판), tasks 7.11(브라우저 인쇄).

## 11. Decision Log

Gate별 시안과 선택 기록. 시안은 `docs/design-drafts/`에 둔다. 각 결정의 "→" 뒤는 이 문서에서 그 결정을 반영한 절이다.
Gate 기록 아래 있던 "이후로 넘긴 것 / 구현 시 처리할 것"은 11.6 이관 항목 추적 표로 모았다.
(원본 초안: `docs/design-drafts/decision-log.md`, 2026-11-10 이곳으로 옮김)

### 11.1 G1. 전체 콘셉트 — 2026-11-10

**선택: A. Quiet Dossier + 상단 메뉴 + 중앙 정렬** (시안 `docs/design-drafts/g1/a3.html`에 A′의 중앙 정렬을 더한 형태)

| 시안 | 파일 | 결과 | 반영 |
|---|---|---|---|
| A. Quiet Dossier | `docs/design-drafts/g1/a.html` | 기반으로 선택 | → 1장 콘셉트, 2장 |
| A′. A + 참고 사이트 골격·서체 역할 | `docs/design-drafts/g1/a2.html` | 중앙 정렬만 채택 | → 4장 페이지 골격 (홈) |
| A + 상단 메뉴 | `docs/design-drafts/g1/a3.html` | 채택 | → 5.2 |
| B. Editorial Dossier | `docs/design-drafts/g1/b.html` | 미채택 | — |
| C. Blueprint Dossier | `docs/design-drafts/g1/c.html` | 미채택 | — |

비교 페이지: `docs/design-drafts/g1/index.html`, 화면 캡처: `docs/design-drafts/g1/shots/`

**확정한 것**

| 결정 | 반영 |
|---|---|
| 차가운 무채색 바탕, 얇은 선의 카드, 포인트 색 1개(슬레이트 블루 계열)의 차분한 인상 | → 1장 시각 언어 요약, 3장 Color, 5.14 |
| 고정 왼쪽 사이드바(사진, 이름, 직함, 소속, 연락처)와 카드형 섹션 | → 5.1, 5.14 |
| 본문 위 고정 상단 메뉴: 섹션 앵커 이동, 현재 섹션 밑줄 표시, 오른쪽 끝에 언어·테마 전환. 사이드바의 섹션 목차는 두지 않는다 | → 5.2, 5.4 |
| 사이드바와 본문을 묶어 화면 가운데 정렬 (넓은 화면에서 오른쪽 빈 공간 제거) | → 4장 페이지 골격 (홈) |
| 기본 테마는 시스템 설정을 따르고, 수동 전환은 기억한다 (2.1 답변) | → 8장 테마 결정 순서·저장, 5.4 |

**이유**
- 사용자가 세 시안 중 A의 정제된 인상을 가장 선호했다.
- 섹션이 많고 긴 페이지라서 현재 위치를 보여주는 상단 메뉴가 필요하다는 데 동의했다.
- A′와 비교한 결과 가운데 정렬이 넓은 화면의 균형을 개선했다.

### 11.2 G2 + G3. 기본 인상 (1차 검토, 3.1) — 2026-11-10

시안: `docs/design-drafts/g2/` (비교 페이지 `docs/design-drafts/g2/index.html`, 캡처 `docs/design-drafts/g2/shots/`). 기준안은 `docs/design-drafts/g2/base.html`. 아래 시안 이름(`311-a` 등)은 `docs/design-drafts/g2/311-a.html`을 뜻한다.

| 항목 | 선택 | 미채택 | 반영 |
|---|---|---|---|
| 3.1.1 서체 | **A. Geist(본문·제목) + Geist Mono(메타) + Pretendard(국문)** `docs/design-drafts/g2/311-a.html` | B. 역할 분리, C. 에디토리얼 세리프 | → 3장 Typography, 7장 |
| 3.1.2 색 | **A. Slate Ink** `docs/design-drafts/g2/312-a.html` | B. Deep Teal, C. Graphite | → 3장 Color |
| 3.1.3 사이드바 | **C. Dossier Record** `docs/design-drafts/g2/313-c.html`: 중간 크기 사진 + 키/값 표(소속, 이메일, GitHub, LinkedIn) + CV 다운로드 자리 | A. Portrait Column, B. Masthead + Open to | → 5.1 |
| 3.1.4 한 줄 소개 | **A.** "Building industrial AI, from control rooms to humanoid robots." `docs/design-drafts/g2/314-a.html` | B, C | → 5.15 |
| 3.1.5 경력 궤적 | **기준안 유지**: G1의 가로 타임라인(점 + 선, 현재 단계만 채운 점과 포인트 색) `docs/design-drafts/g2/base.html` | A. Span bar, B. Rail cards, C. Ledger stepper (세 안 모두 기준안보다 못하다는 판단) | → 5.16 |
| 3.1.6 모바일 전환 | **C + 바에 언어 버튼**: 얇은 고정 바(이름 / 현재 섹션) + 언어 버튼 + 메뉴 시트(섹션, 연락처, 테마) `docs/design-drafts/g2/316-c.html` | A. 상단 프로필 + 고정 탭, B. 축약 프로필 바 | → 4장 모바일 골격, 5.3, 5.4 |

**이유**
- 서체·색은 G1의 Quiet Dossier 인상을 가장 그대로 잇고 국·영문 전환 시 톤이 유지되는 안을 골랐다.
- 사이드바는 연락처를 바로 확인할 수 있고 Dossier 콘셉트와 맞는 기록형 표를 골랐다.
- 경력 궤적은 새 시안 세 개가 모두 기존 가로 타임라인보다 무겁거나 덜 깔끔했다.
- 모바일은 360px에서도 잘리는 요소가 없는 메뉴 시트를 고르고, 자주 쓰는 언어 전환만 바에 꺼냈다.

### 11.3 G4 + G5. 콘텐츠 표현 (2차 검토, 3.2) — 2026-11-10

시안: `docs/design-drafts/g3/` (비교 페이지 `docs/design-drafts/g3/index.html`, 캡처 `docs/design-drafts/g3/shots/`). 기준안은 1차 선택을 합친 `docs/design-drafts/g3/base.html`.

| 항목 | 선택 | 미채택 | 반영 |
|---|---|---|---|
| 3.2.1 대표작 | **A. 번호 매긴 목록** `docs/design-drafts/g3/321-a.html`: 01–06 한 열 목록, 가는 선 구분, 완료 건은 성과 첫 줄. 카드 안의 카드(이중 테두리) 해소 | B. 리드 + 선 격자, C. 성과 지표 목록 | → 5.18 |
| 3.2.2 전체 프로젝트 | **B. 대표작 아래 원장** `docs/design-drafts/g3/322-b.html`: 한 줄 원장 + Domain·Capability 선택 상자 2개, "모두 보기" 접힘. 대표 행의 왼쪽 포인트 색 선은 사용자 요청으로 삭제(대표 배지만 유지) | A. 인덱스 표, C. 연도별 + 필터 패널 | → 5.19, 5.10, 5.9 |
| 3.2.3 케이스 스터디 | **C. 케이스 파일** `docs/design-drafts/g3/323-c.html`: 사이드바를 프로젝트 기록표(고객, 기간, 역할, 스택, 번호 목차, 이전·다음)로 교체, 본문은 번호 붙은 문서, 아키텍처는 표(계층 \| 구성 요소 \| 흐름) | A. 사이드바 유지, B. 읽기 칼럼 | → 4장 케이스 스터디 페이지 골격, 5.24, 6.3 |
| 3.2.4 개인 프로젝트 | **B. 번호 목록 (Index)** `docs/design-drafts/g3/324-b.html`: 고정폭 번호 목록 + 상태 필터, 저장소·데모 버튼 | A. 저장소 그리드, C. 가로 선반 | → 5.20 |
| 3.2.5 특허·프로그램·논문·보고서 | **B. 색인 서랍** `docs/design-drafts/g3/325-b.html`: 유형별 한 줄(건수·내역·연도 범위), 열면 연도별 목록 | A. 유형별 원장, C. 연대기 | → 5.21 |
| 3.2.6 경력·강의·수상 행 | **A. 기간 원장** `docs/design-drafts/g3/326-a.html`: 왼쪽 기간 열 + 항목, 세 섹션 같은 문법 | B. 세로 레일, C. 2단 색인 | → 5.22 |
| 3.2.7 회사·기관 표기 | **C. 단색 공식 로고** `docs/design-drafts/g3/327-c.html`: 경력 6곳에만 공식 로고를 글자색 단색으로. 고객사는 텍스트 그대로, 로고 없음 | A. 텍스트만, B. 이니셜 배지 | → 5.11 |
| 3.2.8 Contact·숫자 요약 | **A. 숫자 표 + 2단 Contact** `docs/design-drafts/g3/328-a.html`: 궤적 아래 4칸 숫자 표(콘텐츠에서 계산), Contact는 의뢰 가능 분야 \| 이메일·복사·링크 | B. 사이드바 숫자, C. 숫자 띠 + 버튼 | → 5.17, 5.23, 5.8 |

**함께 정한 것**

| 결정 | 반영 |
|---|---|
| 로고: 경력 6곳(GenON, PwC, MakinaRocks, 삼성전기, KEPCO, 포스코이앤씨) 공식 로고 사용을 승인. 출처는 `docs/design-drafts/g3/327-logos/SOURCES.txt`. 고객사 로고는 쓰지 않는다 | → 5.11, 2장 Do |
| Lead 배지 국문은 "총괄" (용어집 갱신) | → 5.7, 1장 UI 문구 어조 |
| 케이스 스터디의 역할은 별도 필드 없이 Lead 여부만 표시한다 | → 5.24.1, 6.3 |
| 보고서 총량("50+")은 표기하지 않는다. 콘텐츠에 있는 19건 기준 (`325-b`에서 문구 삭제) | → 2장 Don't, 5.21, 6.4 |
| 케이스 스터디가 없는 대표작(그린소재 재고 조합 최적화)은 링크 없이 표시한다 | → 5.18, 6.3 |
| 연수(경력 년수)는 표기하지 않는다 (1.1.4 결정 유지) | → 2장 Principles·Don't, 5.17 |

**이유**
- 홈은 행(기간·번호 | 내용) 문법 하나로 통일해 Quiet Dossier의 정돈된 인상을 유지한다 (3.2.1 A, 3.2.6 A).
- 긴 목록은 첫 화면을 짧게 하고 필요할 때 펼친다 (3.2.2 B, 3.2.5 B).
- 케이스 스터디는 메타정보와 목차가 늘 보이는 기록표 형식이 Dossier 콘셉트와 가장 잘 맞는다.

### 11.4 G6 + 부가 요소. 마감 (3차 검토, 3.3) — 2026-11-10

시안: `docs/design-drafts/g4/` (비교 페이지 `docs/design-drafts/g4/index.html`, 캡처 `docs/design-drafts/g4/shots/`). 기준안은 1·2차 선택을 합친 `docs/design-drafts/g4/base.html`(홈)과 `docs/design-drafts/g4/case.html`(케이스 스터디).

| 항목 | 선택 | 미채택 | 반영 |
|---|---|---|---|
| 3.3.1 모션 | **C. 표현적이되 조용한** `docs/design-drafts/g4/331-c.html`: 섹션 첫 등장 시 행이 60ms 간격으로 순서 등장(최대 8행, 행당 420ms), 경력 궤적 선이 구간마다 그려짐, 숫자 4개 900ms 카운트업 1회, 탭 밑줄 이동, 테마·언어 크로스페이드, 메뉴 시트 슬라이드. `prefers-reduced-motion`이면 모두 끔 | A. 거의 정적, B. 은은한 모션 | → 3장 Motion, 2장 Principles 7, 9장 모션 줄이기 |
| 3.3.2 상단 메뉴 | **A 수정안** `docs/design-drafts/g4/332-a2.html`: 탭 6개 About · Work · Experience · Personal · Publications · Contact, 포인트 색 2px 밑줄이 현재 탭으로 미끄러짐. Experience 탭은 강의·수상 구간에서도 유지. 케이스 스터디에도 같은 메뉴(Work 표시) `docs/design-drafts/g4/332-a2-case.html` | A 원안(5개 묶음), B. 전체 + 더 보기, C. 번호 탭 + 진행선 | → 5.2, 5.3, 6.2 |
| 3.3.3 인쇄용 CV | **A. 장부형 한 단** `docs/design-drafts/g4/333-a.html`: A4 4쪽(영·국), 사진 없음, 쪽 하단에 이름·CV·주소와 쪽 번호. 사용자 요청으로 라벨 칸 겹침 해소, 기간 한 줄 표기 | B. 2쪽 요약형, C. 사진 포함 도시에형 | → 3장 Print (CV), 6.4, 10장 |
| 3.3.4 파비콘·OG | **D. KM 타일** `docs/design-drafts/g4/334-d.html`: 사용자 지정 "KM" 모노그램, 16px 격자에 맞춘 SVG(다크 모드에서 타일 반전), OG는 밝은 바탕에 KM 타일·이름·직함·한 줄 소개(사진 없음) | A. 잉크 타일 KY, B. k-dot, C. KMY + 사진 | → 3장 Color (파비콘·OG 색), 6.6, 8장 다크 전용 조정 |
| 3.3.5 404·푸터 | **A. 콜로폰 한 줄** `docs/design-drafts/g4/335-a.html`: 본문 끝 헤어라인 아래 ©·최종 수정일·소스·맨 위로 한 줄, 404는 사이드바를 유지한 카드 하나 | B. 기록형 푸터 + 이중 언어 404, C. 인덱스 푸터 | → 5.5, 4장 404 골격, 6.5 |

**함께 정한 것**

| 결정 | 반영 |
|---|---|
| 섹션 순서 변경: About → Selected Work(전체 프로젝트 원장 포함) → Experience → Teaching · Books · Advisory → Awards & Education → Personal Projects → IP & Publications → Contact. basic-plan 4.1의 순서를 이에 맞춘다 | → 5.14, 6.2 |
| 특허·프로그램·논문·보고서 섹션 이름: **IP & Publications / 지식재산 · 출판물**, 앵커 `#ip`. 탭은 "Publications / 지식재산 · 출판물" | → 5.21, 5.2 |
| 탭 국문: 소개 · 대표 프로젝트 · 경력 · 개인 프로젝트 · 지식재산 · 출판물 · 연락처 | → 5.2 |
| 861~1000px 좁은 데스크톱에서는 탭 간격을 32px→16px로 줄인다 | → 4장 브레이크포인트, 5.2 (`--sp-6`→`--sp-4`) |
| CV에 특허·프로그램 등록번호는 싣지 않는다 (1.1.4 결정 유지) | → 2장 Don't, 6.4 |

**이유**
- 모션은 첫인상의 리듬을 원해 가장 표현적인 안을 골랐다. 대신 한 번만 재생하고 모션 줄이기 설정을 따른다.
- 메뉴는 탭 수를 줄이되 대표작과 개인 프로젝트를 구분해 보이도록 각각 탭을 두었다.
- CV는 내용이 늘어도 쪽 나눔이 안정적인 한 단 장부형을 골랐다.

### 11.5 단계 4. DESIGN.md 작성 — 2026-11-10

선택한 시안(`docs/design-drafts/g4/base.html`, `case.html`과 3차 확정안)을 이 문서로 옮기면서 정한 것.

**사용자가 정한 것**

| 결정 | 반영 |
|---|---|
| 시안에 직접 쓰인 값을 토큰으로 정리하고 단계를 합친다: 대문자 라벨 자간 2단계(`--ls-label` 0.1em, `--ls-eyebrow` 0.06em), 컨트롤 높이 3단계(`--ctl-h-sm` 28 / `--ctl-h` 32 / `--ctl-h-lg` 36), `.chip-lnk` 아이콘 13→14px(`--icon-sm`), 행 제목 행간 1.4→1.45(`--lh-row`) | → 3장 각 하위 절의 "정리 이력" 표 |
| 경력 궤적 마지막 구간의 그라디언트 페이드는 "그라디언트 금지" 원칙의 예외로 유지한다. 넘침 마스크와 선택 상자 화살표도 기능 요소라 예외로 둔다 | → 2장 Don't, 5.16, 5.10 |

**사용자 결정 (2026-11-11)**

| 결정 | 반영 |
|---|---|
| 등장 모션(궤적 선 그리기, 숫자 카운트업, 행 순서 등장)은 세션의 첫 방문 때만 재생한다. 같은 세션의 언어 전환·새로고침은 바로 최종 상태. `sessionStorage` 플래그, 접근 불가면 재생. 3.3.1의 "한 번만" 원칙 확장 | → 2장 원칙 7, 3장 Motion "세션 재생", 5.14, 5.16, 5.17, 9장 모션 줄이기 |
| GenON 로고는 현재 PNG를 CSS `mask-image` + `background-color: currentColor`로 쓴다. 나머지 5곳은 `currentColor` SVG | → 5.11 |
| 대표작 표시는 원장 배지 `.badge.f` 한 모양으로 통일하고 IP 목록의 `.sel-mark` 글자 표시는 없앤다 | → 5.7, 5.19, 5.21, 3장 Typography, 7장 |
| 본문 열 하단 여백은 모든 폭에서 `--sp-8`(64px), 마지막 카드 → 푸터는 `--sp-6`(32px) 한 번만(겹쳐 더하지 않음) | → 4장 세로 리듬·페이지 골격·와이어프레임, 5.5 |

**구현 기본값 (오케스트레이터 결정, 4.10 DESIGN.md 검토에서 사용자 확인)**

| 결정 | 반영 |
|---|---|
| 연도 범위는 모든 곳에서 `2015 – 2022`(en dash 앞뒤 공백, glossary 9.1)로 통일. 시안의 `yrs()`, `yearSpan()`, CV 날짜의 공백 없는 표기는 고친다 | → 7장 구두점·기호 |
| 진행 중 배지 "Planned / 예정"은 홈·CV·케이스 스터디 모두 "In progress / 진행 중"으로 통일 | → 5.7, 5.24.5, 6.3, 6.4, 10장 |
| 테마 수동 선택 저장 키는 `localStorage`의 `theme` (`light` / `dark`) | → 8장 저장, 5.4 |
| 앵커 오프셋은 요소별 `scroll-margin-top` 대신 `html { scroll-padding-top }` 하나로 둔다 | → 4장 앵커 스크롤 오프셋 |
| 시안 버그 수정: 사이드바 GitHub·LinkedIn 링크의 접근성 이름 누락 | → 5.1 |
| 시안 버그 수정: 제목 단계 (404 h1, IP 서랍 연도 머리 h4→h3) | → 9장 제목 구조, 6.5 |
| 시안 버그 수정: `footer`가 `main` 안이라 contentinfo 랜드마크가 아님 → `main` 바로 뒤로 | → 5.5 |
| 시안 버그 수정: tnum 상속 (`body`의 `font-feature-settings: "tnum" 0`이 자식의 `tabular-nums`를 덮음 → body 선언 삭제) | → 7장 숫자 |
| 시안 버그 수정: `:lang(ko)` 서체 지정의 명시도가 `--font-meta`를 덮음 → `html:lang(ko) body` 상속으로 | → 7장 `:lang()` 적용 방식 |
| 시안 버그 수정: 케이스 목차 비현재 번호 색 `--line-strong`(라이트 1.62:1) → `--text-3` | → 5.24.2 |

### 11.6 이관 항목 추적

각 Gate에서 뒤로 넘긴 일과 구현 때 처리하기로 한 일을 한 표로 모았다. 처리 위치의 숫자는 DESIGN.md 절, "tasks"는 `docs/tasks.md` 작업 번호.

| 항목 | 출처 Gate | 처리 위치 | 상태 |
|---|---|---|---|
| 서체: A는 Geist, A′는 역할 분리(Space Grotesk / Public Sans / IBM Plex Mono). G2(3.1.1)에서 결정 | G1 | G2 3.1.1 → 3장 Typography | 문서에 반영됨 → 3장 Typography |
| 포인트 색과 다크 팔레트 → G2(3.1.2) | G1 | G2 3.1.2 → 3장 Color | 문서에 반영됨 → 3장 Color, 8장 |
| 경력 궤적 표현(A 가로 타임라인, A′ 칩, C 세로 축) → G3(3.1.5) | G1 | G3 3.1.5 → 5.16 | 문서에 반영됨 → 5.16 |
| 대표작 카드의 이중 테두리(카드 안의 카드) → G4(3.2.1)에서 해소 | G1 | G4 3.2.1 → 5.18 | 문서에 반영됨 → 5.18, 2장 Don't |
| 분야·역량 태그에 국문 값이 없어 국문 화면에서도 영문으로 표시됨 | G1 | tasks 5.7 (5.7 Tags & badges: 국문 표기는 `src/i18n/`) | 구현됨 → `src/i18n/ui.ts` `tag()` (용어집 6절 표기, tasks 5.7) |
| 한 줄 소개 A와 About 첫 문장의 구조·단어 중복 | G2 + G3 | tasks 1.2.11 (5.15 남은 일) | 콘텐츠 검토 대기 |
| 한 줄 소개 영문 모바일 외톨이 줄 → `text-wrap: balance` | G2 + G3 | 5.15 | 문서에 반영됨 → 5.15 |
| 사이드바 CV 다운로드 연결 (그 전까지 비활성 자리 표시) | G2 + G3 | tasks 6.12 (5.1 CV disabled) | 구현됨 → 5.1 (현재 언어 PDF, tasks 6.12) |
| 상단 메뉴 구성: Personal Projects, Teaching, Awards, Contact 탭을 어디까지 둘지 | G4 + G5 | G6 3.3.2 → 5.2 | 문서에 반영됨 → 5.2 |
| 특허 섹션 이름("Patents & Publications"는 좁음)과 앵커 `#ip` | G4 + G5 | G6 함께 정한 것 → 5.21, 5.2 | 문서에 반영됨 → 5.21 |
| 개인 프로젝트 상태 문구("Active / In progress / Archived")와 정렬 순서(콘텐츠에 순서 필드 없음) | G4 + G5 | tasks 1.5.6 (5.20 남은 일) | 콘텐츠 검토 대기 |
| 새 UI 문구(Selected, Open to, Copy, 케이스 스터디 섹션 이름, 강의·저서·자문 라벨 등) 용어집 등록 | G4 + G5 | tasks 5.7 | 구현됨 → `src/i18n/ui.ts`, 용어집 7절 (tasks 5.7) |
| 용어집 [확인 필요] 영문 표기가 Teaching 섹션에 그대로 노출됨 | G4 + G5 | tasks 1.2.11 (5.22 남은 일) | 콘텐츠 검토 대기 |
| `.sr-only`가 위치 기준 요소 없이 절대 배치되어 가로 스크롤을 만들 수 있음 (G6에서 다시 지적) | G4 + G5, G6 | 9장 `.sr-only` 위치 버그, 4장 360px 가로 스크롤 방지 → tasks 5.1 | 구현됨 → `global.css` (tasks 5.1) |
| 다크에서 로고 단색 처리(filter + opacity)가 글자색과 다름 → SVG를 `currentColor`로 정리. genon은 PNG라 방식 미정 | G4 + G5 | 5.11 | 결정됨 → 5.11 (genon은 `mask-image`, 11.5) |
| 탭으로 이동한 직후 카드가 비어 보임 → 앵커 이동으로 들어온 섹션은 등장 효과를 건너뜀 | G6 | 3장 Motion, 4장 앵커 스크롤 오프셋 | 문서에 반영됨 → 3장 Motion |
| 카운트업 중 숫자는 `aria-hidden`, 최종값을 읽게 함 | G6 | 5.17, 9장 숫자 카운트업 | 문서에 반영됨 → 5.17 |
| 404 언어 판별은 경로(`/ko/`) 기준 | G6 | 4장 404 골격, 6.5, 7장 `:lang()` 적용 방식 | 문서에 반영됨 → 6.5 |
| 404 제목 단계(h1/h2) 정리 | G6 | 9장 제목 구조, 6.5 | 문서에 반영됨 → 9장 제목 구조 |
| 사이드바 연락처 목록과 Contact 섹션의 id 충돌 → `side-contact` | G6 | 5.1 | 문서에 반영됨 → 5.1 |
| 상단 메뉴 위쪽의 정체 모를 흔적 (시안 `332-a2` 캡처) | G6 | 5.2 (반투명 바 뒤 본문으로 추정, 구현 후 브라우저 확인) | 확인됨 (tasks 5.4): 바(`--header-bg` 90% + blur) 밑을 지나는 카드 바탕·섹션 제목이 흐리게 비친 것. 명세대로의 반투명 효과이며 버그 아님. 바꾸려면 디자인 결정 필요 |
| CV의 도슨트 건 "Planned" 배지 → "In progress / 진행 중" | G6 | 5.7, 6.4, 10장 (11.5에서 케이스 스터디까지 확대) | 문서에 반영됨 → 5.7 |
| 새 UI 문구(최종 수정, 맨 위로, 페이지를 찾을 수 없습니다 등) 용어집 등록 | G6 | tasks 5.7 (5.5 국문 문구) | 구현됨 → `src/i18n/ui.ts`, 용어집 7절 (tasks 5.7) |
| apple-touch-icon 180, favicon.ico 대체 파일 생성 | G6 | tasks 5.8 (6.6 파일 목록) | 구현됨 → `public/` (tasks 5.8, ICO는 16+32) |
| 개인 프로젝트 `in-progress` 국문: 5.20 "개발 중" ↔ 5.7 "진행 중" | 단계 4 | tasks 1.5.6 문안 검토 (5.20, 5.7) | 결정됨 → 11.8 ("진행 중"으로 통일, `ui.ts`·용어집 7절·5.20 반영) |
| 웹폰트 자체 호스팅 방식·국문 서브셋·폴백 메트릭 | 단계 4 | tasks 5.2 (3장 Typography, 7장 웹폰트 로딩) | 구현됨 → 7장 웹폰트 로딩 (직접 `@font-face`, Pretendard 배포본 dynamic subset, Geist 폴백 보정) |
| ≤1100px `main` 하단 패딩 64→32px, 마지막 카드→푸터 간격 56px | 단계 4 | tasks 5.3, 5.9 | 구현됨: `main` 쪽(tasks 5.3: 모든 폭 하단 `--sp-6`, 마지막 카드 `margin-bottom: 0`), 푸터 아래 `--sp-8`(tasks 5.9, `src/components/Footer.astro`). 마지막 카드 → 푸터 32px, 모든 폭 |
| `100vh`/`100dvh` 단위를 맞출지 | 단계 4 | tasks 5.3 (4장 확인할 점) | 구현됨 → 11.7 (`dvh`, `vh` 폴백. `.shell`, 사이드바, 메뉴 시트) |
| 케이스 아키텍처 표 `.flow` nowrap이 360px에서 넘칠 수 있음 | 단계 4 | tasks 7.1 (4장 360px 가로 스크롤 방지) | 해결 → 11.8 (tasks 6.10: 대상·라벨만 nowrap, 좁은 칸은 쌓인 표. 360–1440px 넘침 0) |
| 사이드바 CV 다운로드 활성 상태의 모양 (시안 없음) | 단계 4 | tasks 6.12 (5.1) | 결정됨 → 11.8 (B안 기록표 행, 현재 소속 행 제거, 모바일은 메뉴 시트 CV 줄. 5.1, 5.3) |
| "Selected / 대표" 표시가 원장 `.badge.f`와 IP `.sel-mark` 두 모양 | 단계 4 | tasks 5.10 (5.7) | 구현됨 → `src/components/Badge.astro` `kind="selected"` 한 모양 (tasks 5.10) |
| DOI 없이 `url`만 있는 논문의 표시 방법 | 단계 4 | tasks 6.6 (5.21) | 결정 필요 (해당 콘텐츠가 생길 때) |
| CV PDF 파일 경로·이름, HTML CV(`/cv/`) 진입 링크를 둘지 | 단계 4 | tasks 6.12 (6.1, 6.4) | 일부 결정 → 11.8 (PDF만 노출, HTML CV는 링크 없음. 파일 이름은 6.12) |
| OG 이미지를 빌드 시 생성할지 수동 갱신할지 | 단계 4 | tasks 5.8 (6.6) | 구현됨 → 11.7 (명함형 A, 수동 PNG, `og/render.mjs`) (tasks 5.8) |
| JSON-LD `worksFor` 회사명: `profile`에 필드 추가 또는 상수 (콘텐츠 스키마 변경) | 단계 4 | tasks 5.8 (6.6) | 구현됨 → 11.7 (experience 현재 항목) (tasks 5.8) |
| `.cs-title`·`.d-sec h2` 행간 1.28/1.4를 기존 행간 토큰과 합칠지 | 단계 4 | tasks 6.10 (7장 역할별 영/국 비교) | 해결 → 11.8 (tasks 6.10: `--lh-title`·`--lh-tagline-ko`·`--lh-row`로 합침) |

### 11.7 단계 5. 구현: 기반 — 2026-11-11

**사용자 결정**

| 결정 | 반영 |
|---|---|
| 국문 웹폰트는 Pretendard 배포본의 dynamic subset(유니코드 범위별 분할 파일)을 그대로 셀프 호스팅한다 | → 7장 웹폰트 로딩 |
| OG 공유 이미지는 3.3.4 D(KM 타일)를 바꿔 명함형 A "Card on paper"로 한다. 종이색 바탕 위 흰 명함, KM 마크·주소·풀네임·직함·GitHub. **현재 소속 줄은 넣지 않는다.** 한 번 만든 PNG를 수동 갱신(빌드 시 생성 안 함). 파비콘은 KM 유지. 시안 `docs/design-drafts/og/` | → 6.6 |
| JSON-LD `worksFor`는 `experience`에서 종료일이 없는 항목의 회사명으로 만든다 (스키마 변경 없음) | → 6.6 |
| 텍스트 선택 색은 `--accent-soft` 바탕, 글자색 유지 (라이트·다크 공통) | → `src/styles/global.css` |
| 키보드·DOM 순서는 **내비게이션 먼저**: 본문 바로가기 → 상단 메뉴(데스크톱 탭·토글, 모바일 바) → 사이드바 → 본문. 보이는 배치는 그대로(그리드 자리 지정). 데스크톱과 모바일이 같은 DOM으로 같은 원칙을 따른다 (tasks 5.4, 아래 tasks 5.3 줄의 확인 요청에 대한 답) | → 4장 페이지 골격·모바일 골격, 9장 키보드 순서 |
| 861~1000px에서는 좁은 폭에서만 상단 탭 간격을 줄인다 (2026-11-11 "좁은 폭에서만 간격 축소"). 구현: ≤1000 탭 간격 `--sp-4`→`--sp-3`, 1001px 이상은 그대로. 바 좌우 패딩은 줄이지 않았다: 탭 간격만으로 861px에서 마지막 탭과 언어 세그먼트 사이 영문 25px·국문 31px(탭 목록 넘침 없음)이 되고, 패딩을 줄이면 탭·컨트롤 끝이 카드 끝(8px)과 어긋난다. 측정 861/880/900/930/960/1000/1100px 영·국 | → 4장 브레이크포인트, 5.2 반응형 |

**구현 기본값 (오케스트레이터 결정)**

| 결정 | 이유 |
|---|---|
| 화면 높이는 `100dvh`, 앞에 `100vh`를 폴백으로 둔다 | 모바일 주소창 높이 변화에 맞추고, 미지원 브라우저도 대응 |
| 메뉴 시트가 열려 있는 동안 페이지 스크롤을 잠근다: `html:has(.sheet[open]) { overflow: hidden }` (tasks 5.3) | 명세에 없음. 모달 `<dialog>`는 배경 스크롤을 막지 않아 시트 뒤 본문이 움직임. JS 없이 CSS 한 줄 |
| 본문 바로가기는 `.sr-only`와 같은 숨김을 `:not(:focus-visible)`에만 걸고, `main:focus`의 링은 끈다 (tasks 5.3) | `main`(`tabindex="-1"`) 전체에 포커스 링이 그려지지 않게 |
| ~~키보드 순서: DOM은 4장 골격대로 사이드바 → 오른쪽 열(상단 바) (tasks 5.3)~~ → 위 사용자 결정(내비게이션 먼저)으로 대체 (tasks 5.4) | 9장 키보드 순서의 모바일 줄(바 → 사이드바)은 데스크톱 줄(사이드바 → 탭)과 같은 DOM으로 동시에 맞출 수 없었다 |
| 현재 섹션 판정은 5.2 명세대로 위치 기반(`scroll` + rAF, 판정선 = 바 아래 + 화면 25%)으로 한다. `IntersectionObserver`는 쓰지 않는다 (tasks 5.4) | 페이지 끝 처리와 짧은 섹션(Awards) 판정이 위치 계산 쪽이 단순하고 시안과 같다 |
| 모바일 바의 현재 섹션 이름은 섹션 제목(`#h-{id}`)의 글자를 그대로 쓴다 (tasks 5.4) | 섹션 이름 문구를 클라이언트에 따로 싣지 않는다. 제목과 바 이름이 늘 같다 |
| 메뉴 시트의 섹션 링크는 앵커 이동이 시작된 뒤(`setTimeout`) 시트를 닫는다 (tasks 5.4) | 클릭 즉시 닫으면 Chromium에서 앵커 스크롤이 취소되어 위치가 어긋났다(5.3 버그) |
| UI 문구는 `src/i18n/ui.ts` 한 파일의 `{ en, ko }` 사전. 값이 빠지거나 비었거나 en/ko의 `{자리}`가 다르면, 또는 `DOMAINS`·`CAPABILITIES` 값에 국문 태그가 없으면 모듈 로드 시 오류를 내 빌드가 실패한다 (tasks 5.7) | 빌드(`astro build`)는 타입 검사를 하지 않고, `astro check`는 의존성(@astrojs/check) 추가가 필요하다. 콘텐츠 스키마와 같은 "한쪽이 비면 빌드 실패" 규칙(CLAUDE.md 규칙 2) |
| 명세에 국문이 없던 문구는 시안 사전을 따르고, 시안에도 없으면 새로 정했다: CV 보고서 끝줄 "보고서 n건 더 보기: {주소}", 아키텍처 흐름 화살표 낭독 글자 "연결 / 되돌아감", 개인 프로젝트 필터 결과 알림은 원장과 같은 "Showing n of N projects / 전체 N건 중 n건 표시" (tasks 5.7) | 문구 어조(1장)만 맞춘 기본값. 바꾸려면 용어집 7절과 `ui.ts`를 함께 고친다 |
| OG 명함에서 현재 소속 줄을 뺀 뒤, 직함 `AI Engineer`를 이름 아래에서 선 아래 줄 왼쪽으로 옮겨 `github.com/sguys99`와 좌우 짝을 이룬다 (선 위 여백 36→40, 아래 22→24px). 렌더는 `docs/design-drafts/og/render.mjs`, 파비콘 ICO도 같은 스크립트가 PNG 16·32를 ICO 머리에 직접 싸서 만든다 (tasks 5.8) | 소속을 빼면 마지막 줄이 GitHub 하나만 오른쪽에 남아 한쪽으로 기운다. 위 줄(KM · 주소)과 아래 줄(직함 · GitHub)이 대칭이 되고 이름이 홀로 가운데 무게를 가진다. ICO는 의존성 없이 수십 줄로 충분 |
| 공통 컴포넌트는 `src/components/`에 하나씩(Card, SectionHead, Tags, Badge, Status, ExtLink, ChipLink, CopyButton, Disclosure, ToggleAll, Select, Logo, LedgerRow, LedgerGroup). 마크업이 없는 `.btn`·`.btn.pri`·`.linkish`와 여러 컴포넌트에 걸친 등장 모션 CSS는 `global.css`. 한 섹션만 쓰는 링크 모양(`.mail`, `.links a`, `.pp-head-link`, `.it .mt a`)은 그 섹션 컴포넌트에서 만든다 (tasks 5.10) | 쓰는 곳이 하나인 모양을 미리 공통화하지 않는다 |
| 로고 파일은 `src/assets/logos/`에 두고 컴포넌트가 import한다(SVG는 `?raw`로 인라인, genon PNG는 빌드 산출 URL을 `mask-image`로). SVG 루트에서는 `viewBox`와 `fill`만 남기고 높이는 CSS, 너비는 비율로, `preserveAspectRatio="xMinYMid meet"`로 왼쪽 정렬 (tasks 5.10) | 인라인이라야 `currentColor`가 먹는다. 5.11 "public/ 또는 컴포넌트 import" 중 import |
| 세션 플래그 `motion-played`는 모션을 재생할 수 있는 첫 페이지 로드에서 바로 쓴다(`src/scripts/motion.ts`의 `playMotion`). 해시가 붙은 주소로 처음 들어오면 대상 카드와 그 위 카드는 등장 효과 없이 시작 (tasks 5.10) | 같은 로드 안의 카드·궤적·카운트업이 한 값을 공유. 앵커 이동 규칙(5.14)을 첫 로드에도 적용 |
| ~~그룹 머리 아래 첫 행 위 패딩 `--sp-3` 유지~~ → 사용자 결정(2026-11-11): 시안대로 0. 이메일 복사 버튼은 Contact에만 두고 사이드바에는 두지 않는다 | 승인 시안 화면과 일치 |

### 11.8 단계 6. 구현: 섹션과 페이지 — 2026-11-11

**사용자 결정**

| 결정 | 반영 |
|---|---|
| CV PDF는 Playwright를 devDependency로 추가해 빌드 후 `/cv/`, `/ko/cv/`를 PDF로 출력한다 | → tasks 6.12, 10장 PDF |
| PDF만 노출한다: 사이드바 Download CV → 현재 언어 PDF. HTML CV는 링크 없이 주소로만 접근. 파일 이름은 6.12에서 확정 | → tasks 6.12, 5.1, 6.4 |
| 개인 프로젝트 `in-progress` 국문은 "진행 중"으로 사이트 전체 통일 (5.20 시안의 "개발 중" 대신) | → 5.20, `src/i18n/ui.ts`, 용어집 7절 |
| 사이드바 CV는 **B안(기록표 행 `CV │ Download PDF ↓`)**. 대신 기록표에서 현재 소속(Now) 행을 뺀다 → 기록표 = Email · GitHub · LinkedIn · CV (2026-11-11). 시안 `docs/design-drafts/g5/cv-button/`. 현재 소속은 홈 Experience와 JSON-LD `worksFor`에 남고, CV 인쇄 머리(`headline · currentRole`)와 케이스 스터디 기록표는 그대로 | → 5.1, 6.2, 4장 와이어프레임, `ui.ts`(`now`·`placeholder` 키, `Badge` `placeholder` 종류 삭제), 용어집 7.3 |
| 모바일(≤860px)은 메뉴 시트 연락처 줄 끝에 "Download CV (PDF) / CV 다운로드 (PDF)" 한 줄(현재 언어 PDF, `download`) (2026-11-11) | → 5.3, 9장 키보드 순서 |
| 선택 상태를 색만으로 구분하지 않는다 (WCAG 1.4.1): 언어 세그먼트·개인 프로젝트 상태 필터(`.seg`)의 선택 항목에 `--accent` 1px 안쪽 테두리(`inset` `box-shadow`)를 더하고 바탕 `--accent-soft`는 유지. 밑줄과 안쪽 테두리 중 안쪽 테두리를 고름 (2026-11-12) | → 5.4 선택됨, 5.20, `global.css`. 알약 모양에 밑줄은 어색하고, 원장 선택 상자 `.sel.on`(테두리 `--accent`)과 같은 표현이며 크기가 변하지 않음. 대비: 테두리 대 선택 바탕 라이트 6.07·다크 6.86, 대 세그먼트 바탕 7.16·7.98 |
| CV 머리 연락처 링크는 화면에서만 줄 간격을 넓혀 대상 높이 24px 이상 (WCAG 2.5.8). 인쇄·PDF 조판은 그대로 (2026-11-12) | → 9장 터치 대상, `Cv.astro` `@media screen`. 줄 높이 `--ctl-h-sm`(28px), 링크 `inline-block`. PDF 영·국 4쪽 그대로, 전 쪽 렌더링 픽셀 동일 |
| 개인 프로젝트 상태 필터에 `.sr-only` `role="status"` 결과 알림. 문구는 전체 프로젝트 원장과 같은 `showing` 키, 필터를 바꿀 때만 (2026-11-12) | → 5.20, 9장 상태 알림. 9장 표(같은 `role="status"`)와 5.20(알림 없음)의 불일치를 9장 쪽으로 맞춤. 보이는 건수는 버튼에 이미 있어 화면에는 숨김 |
| 언어 전환 크로스페이드(3장 `--m-lang`, 5.4, 9장)를 명세대로 구현: `no-preference` 안 `@view-transition { navigation: auto }` + `::view-transition-old/new(root)` `--m-lang`(테마 전환 중 `data-vt="theme"`과 겹치지 않게 `html:not([data-vt])`). 명세 이름("언어 전환 크로스페이드")과 331-c 모션 목록(테마·언어만)에 따라 언어가 바뀌는 이동에만 적용하고 같은 언어 이동은 `pagereveal`에서 건너뜀 (2026-11-12) | → 5.4 모션, `global.css`, `Base.astro`. `navigation: auto`만 두면 홈 → 케이스 같은 모든 같은 사이트 이동에 크로스페이드가 걸려 명세에 없는 모션이 생긴다 |
| 7.1 반응형 후속 시안 4건 선택 (2026-11-12, 시안 `docs/design-drafts/g7/responsive/`): ① CV 화면 ≤720px **B안** — 기간을 제목 줄 오른쪽 끝에 띄우고 본문은 전체 폭. 시안을 다듬어 직함("— 직함")은 제목 아래 한 줄로 내림 | → 6.4, 10장 화면 전용, `Cv.astro` `@media screen and (max-width: 720px)`. 이력서다운 모양에 본문 폭 최대. 시안 그대로는 기간 옆에서 `PwC Consulting, Digital / & AI`처럼 이름이 일찍 꺾였는데, 직함을 내리면 기간 옆에는 조직 이름만 남아 360px에서도 대부분 한 줄. 대시를 별도 `<span>`으로 감추는 방법은 PDF 글자 위치가 0.002pt 바뀌어(국문 1쪽 픽셀 차이) 버리고 마크업은 그대로 둠. PDF 영·국 4쪽, 전 쪽 픽셀 동일 |
| ② 케이스 기록표 861–1100px **B안** — 스택 행만 키 위·값 아래 | → 5.24.1, `CaseStudy.astro`. 바뀌는 곳이 가장 적고, 값 열 약 107px에서 이름 하나에 한 줄씩 늘어지던 스택만 풀림 |
| ③ 모바일 이전·다음 **B안** — 라벨을 제목 위 작은 대문자로, 제목은 본문색·한 단계 크게(`--fs-md`) | → 5.24.5, `CasePager.astro` `.end`. 글 끝의 다음 행동이라 탭 대상이 분명하고, 언어와 무관하게 제목 시작이 맞음. 넓은 폭 사이드바 이전·다음은 그대로 |
| ④ 진행 배지 줄바꿈 **A안** — 배지 여백을 앞 요소로 옮김 | → 5.7, 5.24.3, `Badge.astro`·`CaseStudy.astro`. 줄이 바뀐 배지가 8px 들여 써지던 정렬 문제. 한 줄일 때 모양은 그대로(영·국) |
| ⑤ 메뉴 시트 하위 목차 현재 항목에 그룹 행과 같은 점(`--dot` `--accent`)을 더함 (2026-11-12) | → 5.3, `MenuSheet.astro`. 위 "선택 상태를 색만으로 구분하지 않는다"와 같은 원칙(7.3 후속에서 남겨 둔 건). 새 모양 없이 시트 그룹 행의 점을 재사용, 점은 그룹 행 점과 같은 세로 줄 |
| 언어 세그먼트 `EN`·`KO`를 같은 `--font-meta`로 그린다(모바일 `.lang-btn`과 같음). `lang`·`hreflang` 속성은 유지 (2026-11-12, 사용자 결정) | → 5.4 항목, 7장 다른 언어 조각, `global.css` `.seg > [hreflang]`. 전에는 `KO`만 `[lang="ko"]` → `--font-ko`라 두 항목 서체가 달랐고, 영문 데스크톱이 `KO` 두 글자 때문에 Pretendard 라틴 분할(38KB)을 받았다 (tasks 7.5) |
| 보이는 글자와 접근 이름을 맞춘다 (WCAG 2.5.3 label in name): 모바일 `.lang-btn` "KO, 한국어로 보기" / "EN, View in English", 사이드바 CV 링크 "Download PDF (CV)" / "PDF 다운로드 (CV)". 보이는 모양은 그대로 (2026-11-12, 사용자 결정) | → 5.1 CV 링크, 5.3 `.lang-btn`, `ui.ts` `switchLang`·`cvPdfName`. 데스크톱 세그먼트는 `aria-label` 없이 보이는 글자가 이름이라 해당 없음. 다른 `aria-label`(GitHub·LinkedIn·이메일 복사)은 이미 보이는 글자를 담고, 테마·메뉴는 아이콘 버튼 |

| 6.17 중간 검토(2026-11-12): 현재 구현 그대로 유지. 케이스 사이드바 경계 ≤1100px와 아키텍처 표의 칸 폭(container query, ≤560px) 쌓기, 국문 단어 라벨 `--font-ko`, 모바일 소속 줄 제거를 승인. 제안했던 다듬기(국문 CV 키, HTML CV `noindex`, `order` 필드, `·` 줄바꿈 금지, 섹션 제목·직함 구분자 통일, 404 간격, 국문 건수 붙여쓰기)는 적용하지 않음 | → 3장, 5.24, 7장 |

**구현 기본값**

| 결정 | 이유 |
|---|---|
| 숫자 카운트업은 카드가 아니라 `.figs`를 `IntersectionObserver`로 보고 처음 보일 때 시작한다. 재생할 세션이면 스크립트 실행 시 보이는 숫자를 0으로 두고, `beforeprint`에서 최종값으로 채운다 (tasks 6.1) | About은 첫 화면이라 `m-wait`가 없지만 모바일에서는 숫자 표가 첫 화면 아래에 있다. 인쇄는 완성 상태(3장 Motion) |
| 카운트업 시간은 `--m-count`를 읽되 단위를 함께 해석한다(`ms`가 아니면 초). 시작 시각은 첫 rAF 프레임 시각 (tasks 6.1) | 빌드 CSS 압축이 `900ms`를 `.9s`로 바꿔 `parseFloat`만 쓰면 0.9ms가 되어 즉시 끝났다 |
| 궤적 구간 번호 `--i`는 About 컴포넌트 안에서 `:nth-child`로 준다(전역 대상 행 목록에 `.traj`를 넣지 않음) (tasks 6.1) | 궤적은 순서 등장 대상 행이 아니라 그리기 지연에만 `--i`를 쓴다 |
| 대표작 행 hover 동안 Capability 태그(`.tag.k`) 바탕을 `--surface`로 바꾼다 (tasks 6.2) | `.tag.k` 바탕(`--accent-soft`)과 `--row-tint`가 같은 색이라 hover 때 태그 모양이 사라졌다(승인 시안 331-c도 같음). 글자색·모양은 그대로 |
| 기간 표기는 `src/i18n/ui.ts`의 `fmtPeriod(lang, period)` 하나로 만든다: `start` – `end`, `present`면 `Present / 현재`, `end`가 없거나 `start`와 같으면 한 달만 (tasks 6.2) | 7장 구두점 규칙(en dash 앞뒤 공백, 국문 `2024.03`, 영문 `Mar 2024`)을 경력·원장·케이스가 같이 쓰게 |
| 프로젝트 `org.en` → 로고 키 대응은 `Logo.astro`의 `ORG_LOGO`에 둔다. 없는 소속(예: GIVita)은 글자 (tasks 6.2) | 프로젝트의 `org`는 짧은 회사 이름이라 `experience`의 `org`(부서 포함)와 글자로 맞지 않는다. 5.11 "로고 데이터 파일" 쪽 |
| 케이스 스터디가 없는 대표작은 배지 없이 링크·화살표·hover만 뺀다 (tasks 6.2) | 5.18 "케이스 없음" 행 그대로. Placeholder 배지는 사이드바 CV 자리 전용(5.7) |
| 경력 행 순서는 `period.start` 내림차순으로 정렬한다 (tasks 6.3) | 5.22는 "콘텐츠 순서(최신 먼저)"지만 데이터 로더(`content.config.ts`의 `data()`)가 항목을 키 알파벳 순으로 돌려준다. 콘텐츠 파일 순서와 결과가 같다 |
| 로고별 세로 보정 `dy`(로고 자기 높이의 %, `translate`)를 로고 데이터에 둔다. 지금은 pwc만 `-12%` (tasks 6.3) | pwc 그림은 viewBox 위쪽 16/53이 비어 잉크가 상자 아래로 치우쳐, 옆 글자보다 2.5px(대표작 메타)·3.4px(≤560 경력 칸) 낮아 보였다. 배율 `--s`·상자 크기는 그대로 두고 잉크 중심만 상자 중심에 맞춘다. 다른 SVG는 잉크가 viewBox를 꽉 채워 0, genon PNG는 눈으로 맞음 |
| 전체 프로젝트 원장 연도 열 `--col-year-wide`를 88px → 104px로 넓힌다 (tasks 6.4) | 7장 연도 범위 규칙(en dash 앞뒤 공백)으로 `2026 – Present`가 고정폭 서체 `--fs-xs`에서 100px라, 88px 열을 넘쳐 제목과 4px만 남았다. 5.19 "줄바꿈 없음"을 지키려 열을 넓힘(국문 `2026 – 현재`는 그대로 들어감) |
| 원장 소속은 로고 없이 글자로 쓴다 (`org` · 고객) (tasks 6.4) | 5.19 명세·시안 그대로. 한 줄 원장이라 대표작 메타(5.18)와 달리 로고를 넣지 않음 |
| 필터는 행에 `data-out`만 붙이고 접힘은 `ToggleAll`이 맡는다. 필터가 목록에 `rows-change` 이벤트를 보내면 접힘으로 돌아가고, `detail.all`(필터 하나라도 걸림)이면 맞는 행을 모두 보이고 버튼을 숨긴다. `data-out` 행은 "모두 보기" 건수에서 빠진다 (tasks 6.4) | 5.9 B "필터를 바꾸면 접힘으로" + 5.19 "필터 선택 시 맞는 행 모두"를 한 컴포넌트로. 개인 프로젝트(6.5)는 `all` 없이 보내면 필터 + 접힘이 함께 동작 |
| 상태 줄은 JS가 켜지면 처음부터 `Showing 20 of 20 projects`를 보인다 (tasks 6.4) | 시안 322-b 그대로(`statusText`를 늘 채움). JS 없음이면 비어 숨김 |
| 선택 상자 항목 건수는 빌드 때 필터 없는 값으로 넣고, 스크립트가 바뀔 때마다 다시 센다(항목 `data-label` + ` (n)`) (tasks 6.4) | 선택 상자를 다시 만들지 않아 포커스가 남는다(5.19 포커스) |
| 개인 프로젝트 같은 상태 안의 "콘텐츠 순서"는 파일 이름(`id`) 순으로 명시 정렬한다 (tasks 6.5) | 5.20 정렬 규칙(`active` → `in-progress` → `archived`) 그대로. glob 로더 순서에 기대지 않도록 `id`로 고정. 순서 필드가 생기면 바꿈 |
| 개인 프로젝트 필터에는 결과 알림 줄(`role="status"`)을 두지 않는다 (tasks 6.5) | 5.20·시안 324-b에 없음. 눌린 버튼의 `aria-pressed`와 버튼 글자의 건수로 결과를 알 수 있다 |
| ≤560px에서 필터 버튼 사이 `gap` 0, 버튼 좌우 여백 `--sp-2` (tasks 6.5) | 5.20 `gap: --sp-2`·`.seg` 좌우 10px로는 360px 영문에서 `.seg` 알약이 두 줄로 접혀 타원이 됐다. 줄이면 한 줄에 들어감(여유 약 1px, 넘치면 줄바꿈으로 남음) |
| 필터 버튼 안 상태 글자와 건수는 한 줄 `inline-flex`, 사이 `--sp-1` (tasks 6.5) | `.seg` 항목이 `inline-grid`라 글자와 `<span class="num">`이 두 줄로 쌓였다. 시안처럼 `All 10` 한 줄 |
| 국문 상태 글자(`.st`)는 `--font-ko` (tasks 6.5) | 5.20은 `--font-meta`지만 한글 고정폭 서체가 없어 넓은 공백으로 "운영  중"이 벌어졌다. `.pl-cap`·`.sec-head` 국문과 같은 전환 |
| IP 서랍 같은 날짜(연도) 안의 순서는 `date`(논문·보고서는 `year`) 내림차순 다음 `id` 순 (tasks 6.6) | 5.21은 연도 내림차순만 정함. 데이터 로더가 YAML 키 순서를 지키지 않아(11.8 경력) 파일 순서 대신 `id`로 고정 |
| 서랍 연도 범위 `.dy`는 `fmtYears`로 `2013 – 2026`(en dash 앞뒤 공백) (tasks 6.6) | 5.21 예시 `YYYY–YYYY`·시안은 공백 없음이지만 7장 연도 범위 규칙과 원장(6.4)에 맞춤. 96px 열에 들어감 |
| IP 섹션 머리 오른쪽에 전체 건수 `47 records` / `총 47건`(`recordCount`) (tasks 6.6) | 5.21에 없음. 시안 325-b 그대로(4유형 합계). 보고서 총량 "50+"가 아니라 콘텐츠 건수 |
| 국문 "등록 진행 중" 연도 칸 제목은 `--font-ko` + `text-wrap: balance` (tasks 6.5와 같은 이유, tasks 6.6) | 연도가 아닌 글자라 고정폭 서체의 넓은 공백이 생기고, 56px 열에서 "등록 진행 / 중"으로 끊겼다 → "등록 / 진행 중". 숫자 연도는 `--font-meta` 유지(5.21) |
| DOI 링크는 `ExtLink`(밑줄·↗)가 아니라 5.21 `.it .mt a`(글자 `--accent`, 밑줄은 hover 때만, ↗ 없음) (tasks 6.6) | 5.21·시안 그대로. 11.7 "한 섹션만 쓰는 링크 모양은 그 섹션 컴포넌트에서" |
| 보고서 대표 배지는 `.tt` 안 제목 뒤에 공백 하나 두고 붙인다 (tasks 6.6) | 원장(6.4)과 같은 방식. 좁은 폭에서 제목과 함께 줄바꿈(5.7 반응형) |
| 학력 행의 "콘텐츠 순서"는 `period.start` 내림차순으로 정렬한다 (tasks 6.8) | 데이터 로더가 YAML 키 순서를 지키지 않음(11.8 경력과 같은 이유). 결과는 콘텐츠 파일 순서(KAIST → 부산대)와 같다 |
| Contact 링크 목록 `.links`(세로)는 `align-items: start`로 링크 폭을 글자만큼으로 한다 (tasks 6.9) | 시안은 기본 `stretch`라 링크 오른쪽 빈 칸까지 눌리고 포커스 링이 열 폭 전체로 그려졌다 |
| 케이스 제목·본문 제목 행간은 기존 토큰으로 합친다: `.cs-title` 영문 `--lh-title`(1.28→1.35), 국문 `--lh-tagline-ko`(1.4 그대로), `.d-sec h2` `--lh-row`(1.4→1.45). 새 토큰 없음 (tasks 6.10, 11.6) | 5.24 제목은 대표작 제목(`--lh-title`)과 같은 서체·굵기의 프로젝트 제목이고, 본문 h2는 단계 4에서 행 제목 1.4를 1.45로 합친 선례를 따름. 차이는 줄당 1–2px |
| 케이스 사이드바 `--sidebar`는 ≤1100px에서 280px (명세 ≤1000px) (tasks 6.10) | 340px이면 1001px 부근에서 탭 6개 + 토글이 바를 넘쳤다(영문 11px, 국문 5px). 홈과 같은 브레이크포인트로 맞춤 |
| 아키텍처 흐름 `.flow`는 줄 전체가 아니라 대상(`→ NN 계층명`)과 흐름 라벨만 줄바꿈 없음 (tasks 6.10, 11.6) | 5.24.4 "줄바꿈 없음"이면 360px에서 최대 26px, 561–1100px에서 표가 카드를 최대 193px 넘쳤다 |
| 표(결정·아키텍처)의 쌓인 기록 모양은 뷰포트 ≤560px가 아니라 표가 든 칸의 폭 ≤560px일 때(container query) (tasks 6.10) | 사이드바가 있는 861–1000px에서 본문 칸이 391–540px라 3열 표가 들어가지 않았다(아키텍처 표 최소 폭 약 480px). 쌓인 모양은 5.24.4 그대로 |
| 국문 흐름 글자(`.flow`)는 `--font-ko` (tasks 6.10) | 한글 계층명·라벨이 고정폭 서체에서 공백이 넓게 벌어졌다. 6.5 `.st`와 같은 전환 |
| 목차 현재 판정은 IntersectionObserver 띠 대신 홈 scroll-spy를 재사용하고 판정선만 바 아래 + 화면 20%로 둔다(페이지 끝은 Outcome, 클릭 후 고정 포함) (tasks 6.10) | 5.24.2·6.3 띠(-20%/-70%) 안의 선이라 결과가 같고, 띠 방식은 짧은 마지막 절이 띠에 닿지 않아 Outcome이 현재가 되지 않았다. 언어 링크 hash 갱신도 같은 코드가 맡음 |
| 성과 진행 중 배지는 `h2` 밖, 제목과 같은 줄(`.hd`)에 둔다 (tasks 6.10) | 모바일 바 현재 절 이름을 `h2` 글자에서 읽어 배지 글자가 섞이지 않게 |
| 사이드바 `.who`는 이름·직함을 한 글자 상자로 묶는다 (tasks 6.10) | 280px 사이드바에서 사진·이름·직함이 따로 줄어들어 각각 두 줄로 접혔다 |
| CV 섹션 라벨에 `break-after: avoid`를 걸지 않는다 (10장 쪽 나눔 표와 다름) (tasks 6.11) | 라벨과 본문이 한 격자 행이라 Chromium은 첫 행이 안 들어가면 라벨도 함께 넘긴다. 이 속성을 걸면 섹션이 쪽에 걸치는 것 자체를 피하려 해 영문 1쪽이 머리만 남고 5쪽이 됐다. 빼면 영·국 각 4쪽, 라벨만 남는 쪽 끝 없음 |
| 인쇄 라이트 팔레트 선택자에 `:root:not([data-theme='light'])`를 더한다 (`tokens.css`, tasks 6.11) | OS 다크 + 수동 선택 없음이면 다크 블록(같은 선택자, 더 높은 특이도)이 이겨 흰 종이에 밝은 글자로 인쇄됐다. 홈·케이스 인쇄도 같은 버그 |
| CV 성과 글머리 짧은 선은 `background`가 아니라 `border-top` (tasks 6.11) | PDF 출력(`printBackground` 기본 꺼짐)에서 배경이 빠져 선이 사라졌다. 10장 "배경색 인쇄에 의존하지 않는다" |
| CV "In progress / 진행 중" 배지는 `period.status: planned`인 대표작에만 (tasks 6.11) | `present`는 기간 열이 이미 "Present / 현재". 시안 333-a의 Planned 자리 그대로, 케이스 Outcome 배지(6.10)와 같은 조건 |
| CV 특허 상태는 홈 서랍과 같은 3가지(Registered / Filed / Filing in progress), 날짜 없는 프로그램은 기간 열 `—`이고 맨 위 (tasks 6.11) | 번호는 싣지 않고 상태만(10장). 번호 없는 출원을 "출원"으로 쓰면 홈과 어긋난다. 정렬은 IP 서랍(6.6)과 같은 규칙 |
| CV 정렬은 홈과 같은 규칙: 경력·학력·기타 프로젝트 `period.start` 내림차순(+ `id`), 대표작 `order`, 특허·프로그램·논문·보고서 날짜 내림차순(+ `id`), 강의·자문·저서·수상 마지막 연도 → 첫 연도 → `id` (tasks 6.11) | 데이터 로더가 YAML 순서를 지키지 않는다(위 경력 행) |
| CV 도구 막대 테마 버튼은 `ThemeToggle`에 글자 슬롯을 받아 재사용한다. 글자가 이름이라 `aria-label` 없이 `aria-pressed`만. 인쇄 버튼은 JS가 켜질 때만 보인다. 버튼 높이 `--ctl-h` (tasks 6.11) | 같은 저장·전환 동작(8장)을 한 스크립트로. 보이는 글자와 이름 일치(9장). 인쇄 버튼은 `window.print()`가 필요하다. 시안 버튼(약 28px)을 터치 대상 토큰에 맞춤 |
| HTML CV는 `noindex`를 걸지 않는다. canonical·hreflang은 6.6 표대로 (tasks 6.11) | 명세에 검색 제외 규칙이 없고 6.6이 CV에 canonical을 준다. 사이트 링크는 두지 않는다(위 사용자 결정). sitemap에는 넣지 않는다(tasks 6.16) |
| `npm run build` = `astro build && node scripts/cv-pdf.mjs`. 별도 `build:pdf`를 두지 않는다. Chromium이 없으면 `npx playwright install chromium` 안내와 함께 실패 (tasks 6.12) | 배포 산출물에 PDF가 늘 함께 있어야 사이드바 링크가 깨지지 않는다. 따로 두면 PDF 없는 빌드를 배포할 수 있다. CI는 `npx playwright install --with-deps chromium` 필요(tasks 8.1) |
| PDF 파일은 CV 페이지 폴더에 둔다: `/cv/kwang-myung-yu-cv.pdf`, `/ko/cv/yu-kwang-myung-cv-ko.pdf`. 경로는 `src/cv-pdf.mjs` 한 곳에서 사이드바와 스크립트가 같이 읽는다 (tasks 6.12) | 사용자 결정 파일 이름. `public/`에 두지 않아 커밋되지 않는다(`dist/` 무시) |
| PDF 메타데이터는 Chromium이 넣는 Title(`<title>` = `Kwang Myung Yu · CV` / `유광명 · 이력서`)만. Author는 비어 있음 (tasks 6.12) | Chromium `page.pdf`는 Author를 쓰지 않는다. 넣으려면 PDF 후처리 의존성이 필요해 넣지 않음 |
| ~~사이드바 CV 링크 활성 모양은 **임시**: 기존 자리 모양에서 Placeholder 배지와 disabled 스타일(점선, `--text-2`, `not-allowed`)만 걷고 실선 테두리 + 오른쪽 다운로드 아이콘(`Icon` `download`, `sm`), hover 글자·테두리 `--accent`. **사용자 선택 대기**: 시안 `docs/design-drafts/g5/cv-button/` A(외곽선 버튼, 지금 구현)·B(기록표 5번째 행 `CV`)·C(`--accent-soft` 바탕 + `PDF` 표기) (tasks 6.12)~~ → 사용자 결정(2026-11-11): B안 기록표 행 + 현재 소속 행 제거 (위 사용자 결정 표) | 5.1·11.6에서 활성 모양이 미정이고 시안이 없다. 규칙 1에 따라 시안을 내고 명세에 가장 가까운 안을 임시로 둠 |
| ~~≤860px에서는 CV 링크를 그대로 숨긴다(5.1 반응형). 메뉴 시트에도 CV 링크가 없다 (tasks 6.12)~~ → 사용자 결정(2026-11-11): 사이드바 CV 행은 숨기고 메뉴 시트 연락처 끝에 CV 줄 | 명세대로. 시안은 모바일 연락처 줄 끝에 `CV (PDF)`를 더한 모양을 함께 보여 줌 — 모바일 노출 여부도 사용자 선택과 함께 결정 |
| 404의 국문 전환은 영문 셸 + `<template>` 안의 국문 셸을 함께 빌드해 두고, `head` 인라인 스크립트가 경로 `/ko`이면 `lang`·`<title>`을 바꾸고 영문 셸을 숨기며(`html:lang(ko) #nf-en`), `body` 끝 인라인 스크립트가 영문 셸을 국문 셸로 바꾼다. 템플릿 안 스크립트는 지우고 영문 셸의 모듈 스크립트(파서가 이미 예약)가 바뀐 DOM에 붙는다. 이를 위해 `Page.astro`를 `Base` + `Shell.astro`(셸 본체)로 나눔 (tasks 6.13) | 6.5 "문구·링크 대상을 국문으로 바꾼다"를 문자열 교체 대신 같은 컴포넌트로 만든 국문 마크업으로 처리해 문구가 `ui.ts`·콘텐츠에만 남는다. 첫 그리기 전에 숨겨 깜빡임 없음. JS 꺼짐이면 영문 그대로(6.5) |
| 404 `<title>`은 `Page not found · Kwang Myung Yu` / `페이지를 찾을 수 없습니다 · 유광명` (tasks 6.13) | 6.6 "6.5 참조"이고 6.5에 값이 없음. 시안 335-a 그대로(케이스 `제목 · 이름`과 같은 꼴) |
| 404 메뉴 시트는 탭 6개를 그 언어 홈 앵커(`/#about`, `/ko/#about` …)로 두고 하위 섹션 링크·현재 표시는 없다 (tasks 6.13) | 5.3 시트는 홈 탭을 쓰지만 404에는 섹션이 없어 같은 페이지 앵커가 깨진다. 6.5 바로 가기 목록과 같은 "그 언어 홈 기준" |
| 프로필 사진은 `astro:assets` `<Picture>`로 AVIF → WebP → JPEG 폴백. 사이드바는 `widths` 64·128·132·192·264·396 + `sizes="(max-width: 860px) 64px, 132px"`, `loading="eager"`·`fetchpriority="high"`. 케이스 `.who`는 28px 정사각(`fit="cover"`, `position="top"`) 1x·2x·3x, `eager`(fetchpriority 없음) (tasks 6.15) | 실제 표시 폭(132·64·28px) 기준 1x–3x. 첫 화면 사진이라 지연 로딩하지 않음. 원본 1200×1500 JPEG 204KB → 데스크톱 2x AVIF 4.6KB, 모바일 2x AVIF 1.5KB, 케이스 2x AVIF 0.6KB |
| 사진 원본은 `src/assets/profile.jpg`, `public/images/profile.jpg`는 JSON-LD `image`용으로 그대로 둔다 (tasks 6.15) | JSON-LD는 해시 없는 고정 절대 URL이 필요하다. 페이지에서는 더 이상 받지 않는다 |
| genon 로고 마스크는 `getImage` 폭 320px(WebP)로 줄인다 (tasks 6.15) | 표시 최대 약 99×20px, 3x까지 덮음. 1024px PNG 11.4KB → 6.5KB, 마스크 모양 라이트/다크 확인 |
| sitemap·robots는 의존성 없이 Astro 엔드포인트(`src/pages/sitemap.xml.ts`, `robots.txt.ts`)로 만든다. URL 목록은 홈 + `caseList()`(6.3) × `LANGS`, 각 URL에 en/ko/x-default `xhtml:link`(Head와 같은 `langPath`). `lastmod`는 푸터와 같은 `src/content` 마지막 커밋 날짜(`Footer.astro` `contentDate()`), git이 없으면 생략. robots.txt는 전체 허용 + `Sitemap:` (tasks 6.16) | 페이지가 12개라 `@astrojs/sitemap`이 필요 없다. 콘텐츠에서 만들어 케이스가 늘면 자동 포함. 페이지별 날짜는 콘텐츠 파일·컴포넌트 변경을 다 따라가기 어려워 사이트 하나의 날짜로 통일 |
| sitemap에 HTML CV(`/cv/`, `/ko/cv/`)·PDF·404를 넣지 않는다. CV에 `noindex`는 걸지 않는다(6.11 그대로) (tasks 6.16) | 공개 진입점은 사이드바의 PDF이고 HTML CV는 링크 없는 인쇄 원본(사용자 결정). 링크가 없어 검색엔진이 찾을 길이 거의 없으므로 `noindex`까지 걸 필요는 없고, 걸면 6.6 canonical·hreflang 규칙과 어긋난다 |
| 국문 페이지에서 한글 **단어**를 담는 고정폭 라벨은 공통 규칙 하나로 `--font-ko`: `html:lang(ko) :is(.badge, .st, .chip-lnk, .pn-k, .foot, .pl-status, .flow, .yh.word)` (`global.css`). 푸터의 연·날짜(`.num`)는 `--font-meta` 유지. 6.5 `.st`·6.6 `.yh.word`·6.10 `.flow`·6.11 CV `.st`의 개별 규칙은 이 규칙으로 흡수 (tasks 6.17) | Geist Mono에 한글이 없어 한글은 Pretendard로 폴백되지만 공백은 Geist Mono의 넓은 공백이라 `진행  중`·`최종  수정`처럼 벌어졌다. 7장 규칙 "단어면 `--font-ko`, 숫자·날짜면 `--font-meta`"를 배지·푸터에도 적용(7장 표 갱신). 크기까지 바뀌는 라벨(`.sel-k`, `.pl-cap`, `.eyebrow` 등)은 각 컴포넌트에 남김. 숫자에 붙은 `현재`·`건`·`곳`은 영문과 같은 메타 모양을 위해 고정폭 유지 |
| 줄바꿈 기본: `:where(p, li, dd) { text-wrap: pretty }`, `:where(h2, h3) { text-wrap: balance }` (`global.css`, 명시도 0이라 컴포넌트 규칙이 이김). 숫자 표 보조줄 `.fig .s`도 `balance` (tasks 6.17) | 7장 줄바꿈 표의 본문 문단 `pretty`가 구현에 빠져 있었다(명세 누락 수정). 360px 국문 소개 마지막 줄 `총괄.`, 대표작 제목 `…(GenP) / 개발`·`…로봇 / 구축`처럼 외톨이 단어가 남았다. Chromium `pretty`는 두 줄 제목의 외톨이를 고치지 못해 제목은 `.tagline`·`.cs-title`과 같은 `balance`. 900px 숫자 표 `등록 진행 / 중 2` → `등록 8 · 등록 / 진행 중 2` |
| 기술 스택은 이름마다 `<span>` + `white-space: nowrap`, 구분자 앞은 NBSP(`\u00a0· `, `\u00a0/ `): 케이스 사이드바, 개인 프로젝트, CV. 원장·CV의 `조직 · 고객`도 NBSP 구분자 (tasks 6.17) | `Unitree / SDK`, `FAST- / LIO2`, `GitHub / Pages`, `Hugging / Face`처럼 이름 안에서 줄이 끊기고, 줄이 `· Power generation company`처럼 구분자로 시작했다. 줄은 이름 사이에서만 끊기고 구분자는 앞 이름에 붙는다 |
| CV 기간 열 `--cv-date`를 화면 28mm, 인쇄 24mm로 나눈다 (`tokens.css`, tasks 7.1) | 대시 양옆 thin space가 Geist Mono에서 한 칸 폭이라 화면(13px)에서 `2000, 2003 – 2006`이 24mm(91px)를 넘어 제목과 겹쳤다(103px). 인쇄(8.4pt)는 24mm 안에 들어가 PDF 조판은 그대로 |
| 기술 스택 항목은 `nowrap` 대신 `inline-block; max-width: 100%; vertical-align: top`, 구분자 `\u00a0·`는 앞 이름의 `<span>` 안에 둔다 (케이스 사이드바, tasks 7.1). 개인 프로젝트·CV는 6.17 그대로 | 861–1100px(사이드바 280px)에서 `Qwen 8B (fine-tuned)`, `AgiBot X2 Ultra`가 값 열(107px)보다 길어 사이드바 밖으로 넘쳤다. 열보다 긴 이름만 안에서 줄을 바꾸고, 구분자가 줄 머리에 오지 않는 6.17 규칙은 유지 |
| 케이스 기간 뒤 `In progress` 배지 앞에 `<wbr>` (tasks 7.1) | 기간과 배지 사이에 줄바꿈 자리가 없어 280px 사이드바에서 배지가 넘쳤다 |
| 영문 월·연 사이 NBSP(`Oct\u00a02026`, `ui.ts` `ym`), 숫자 표·서랍의 `등록 n · 출원 n` 구분자 앞 NBSP (`regFiled`, `regPending`, tasks 7.1) | `Oct 2026 – Jan / 2027`처럼 날짜 안에서 끊기고, `7 registered / · 8 filed`처럼 줄이 구분자로 시작했다(6.17 규칙 누락) |
| CV 도구 막대 `.tools`를 `<div>`에서 `<header>`로 (banner 랜드마크). 모양 그대로 (tasks 7.3) | axe `region`: 언어·테마·인쇄 링크·버튼이 어느 랜드마크에도 없었다. 9장 랜드마크 표 CV 열 갱신 |
| 등장 모션 대기 카드(`.m-wait`) 안에 `focusin`이 오면 앵커 이동과 같은 `reveal`로 그 카드와 위 카드를 즉시 완성 (`Card.astro`, tasks 7.3) | Tab으로 첫 화면 아래 카드에 들어가면 포커스된 링크가 400ms 뒤에도 투명(390px 대표작 행 불투명도 0, 1440px 저서 링크 0.05)이라 포커스 링이 보이지 않았다(WCAG 2.4.7). 스크롤 등장은 그대로 |
| 404에 `meta description` = i18n `nf_body` (영문 기본, `/ko` 경로면 제목과 함께 국문으로 교체, `404.astro`, tasks 7.5). 6.6 표의 "없음"을 바꿈 | Lighthouse SEO 92(`meta-description` 실패)로 7.5 기준 95 미달. 새 문구 없이 본문 문구를 재사용 |
| 일반 페이지 인쇄(10장)에서 빠졌던 숨김을 적용: `.topbar`(언어·테마·메뉴 버튼), 원장 필터 `.pl-tools`·상태 `.pl-status`, 개인 프로젝트 `.filters`, 푸터 "맨 위로". 카드 머리 `.sec-head`와 셸 안 `h2–h4`는 `break-after: avoid` (CV는 제외, 10장 CV 주석). 셸·사이드바·케이스 사이드바의 `max-width: 860px` 쿼리에 `print`를 더해 종이 폭과 관계없이 1열 (`global.css`·`Shell`·`Sidebar`·`CaseStudy`, tasks 7.11) | 상단 메뉴와 필터가 인쇄되고, 카드 머리만 쪽 끝에 남았으며, A4 가로 인쇄에서는 고정 사이드바가 첫 쪽에만 나오고 이후 쪽 왼쪽 1/4이 비었다. 10장 "사이드바 고정 해제, 2열 격자 해제"와 숨김 목록을 그대로 따름 |

### 11.9 운영 변경 — 2026-11-13

| 결정 | 이유 |
|---|---|
| About 카드의 숫자 표(5.17: 프로젝트·특허·SW·저서 건수 4칸)와 카운트업 모션, `--m-count` 토큰을 삭제. 대체 요소는 두지 않고 궤적 다음에 역량 표가 바로 온다 | 사용자 요청. 건수는 IP 서랍(5.21)과 CV에 그대로 남는다 |
| About 궤적과 역량 표 사이에 학력을 넣는다 (시안 C 작은 원장, `docs/design-drafts/g8/`). 머리표 `Education`/`학력`(카드 머리 h2와 같은 eyebrow 모양, h3) + 행마다 연도(`fmtYears`) \| **학교** 학위 · 세부전공 \| `GPA n / n` 3열, 560px 이하 1열. 데이터는 `education` 컬렉션(`focus`·`gpa` 선택 필드 추가). Awards & Education 카드는 `Awards`/`수상`으로 바꾸고 학력 묶음을 뺀다. 시안 A(2칸 띠)·B(역량 표 첫 행)는 고르지 않음 | 사용자 선택. 숫자 표를 뺀 자리를 학력으로 채우고, 같은 내용이 두 번 나오지 않게 Awards 카드에서 뺐다. GPA는 이력서 값 그대로 |
| Awards 카드는 그룹 머리(`수상 4`)를 빼고 행을 `<ol class="lg">`에 바로 둔다(Experience와 같은 구조, 행 제목 h3). 건수는 카드 머리 오른쪽 `recordCount`(`4 records`/`총 4건`) | 학력을 빼서 묶음이 하나만 남아 카드 제목과 그룹 이름이 `수상 / 수상`으로 겹쳤다 |
| 홈 섹션 순서를 About → Experience → Teaching → Awards → Selected Work → Personal → IP → Contact로, 상단 탭을 About · Experience · Work · Personal · Publications · Contact로 바꾼다 (`SECTIONS`·`TABS`, 404 바로 가기도 같은 순서). G6 결정(Work가 About 다음)을 바꿈 | 사용자 요청. About이 궤적·학력으로 끝나 경력이 바로 이어지는 흐름이 자연스럽다. Experience 탭이 Teaching·Awards까지 덮으므로 셋을 붙여서 옮겼다. 대표작은 세 카드 아래로 내려간다 |
| About의 학력과 역량 표 사이 여백 `--sp-4` → `--sp-6` (궤적과 학력 사이와 같음) | 사용자 요청. 두 표가 붙어 한 덩어리로 보였다 |

### 11.10 케이스 스터디 다이어그램 — 2026-11-21

시안: `docs/design-drafts/g9/` (A 회로도 SVG / B 단계 원장 HTML / C 개요 + 확대 HTML, 영문·국문 × 라이트·다크 × 데스크톱·모바일 캡처 `shots/`). 자료: 프로젝트 service flow 자료의 구성도와 흐름도(G-Matrix 2.0판).

| 결정 | 이유 |
|---|---|
| 시안 A(회로도)를 고름. 케이스 스터디에 다이어그램 공통 컴포넌트 `Diagram.astro`를 두고, 내용은 `src/content/diagrams/<slug>.yaml`(`legend`, `arch`, `flow`)에서 그린다. B·C는 고르지 않음 | 사용자 선택. 텍스트만 있던 페이지에 구조가 한눈에 보이는 그림이 필요했다. 글자와 좌표를 콘텐츠에 두어 영문·국문을 한 곳에서 관리한다(규칙 2) |
| SCM: Architecture 섹션에 서비스 구성도, 새 섹션 Service flow / 서비스 흐름(`flow`, Outcome 앞)에 흐름도. 기존 계층 표(`caseStudy.architecture`)는 SCM에서 삭제하고 같은 내용은 화면 낭독기용 텍스트로만 남긴다. 다른 4건은 표 그대로 | 사용자 요청. 3.2.3 C의 "그림 대신 표"를 회로도가 있는 케이스에 한해 바꿈 |
| 모델·배포 그림(개발계/운영계, 학습 서버)은 넣지 않는다 | 사용자 요청 |
| 포인트 색은 파인튜닝 sLLM 노드에만. LLM은 진한 테두리, 검색·DB·규칙은 옅은 바탕. 원본 자료의 sLLM/LLM/로직 범례를 그대로 정보로 쓴다 | 포인트 색 1개 원칙(2장)과 맞고, Text-to-SQL에 파인튜닝 모델을 쓴 결정(주요 결정 2)이 그림에서 드러난다 |
| 모델 표기는 사이트 확정 기준: Qwen 8B 파인튜닝이 엔티티 추출·Pseudo Query 두 역할, 생성은 Llama 3.1 70B. 흐름도의 Predefined 분기와 개인화·권한 확인 단계는 넣지 않는다 | 사용자 결정 (자료의 llama 3 8b 표기와 달라 확인함) |
| 고객 내부 명칭(시스템·플랫폼·BI 제품명, 사내 클라우드)과 인프라 사양은 일반 명칭으로: SCM DB, LLMOps 플랫폼, LLM 서버, 외부 시황 DB, BI 엔진 | CLAUDE.md 규칙 3, 1.5.2 공개 범위(내부 용어·인프라 사양 일반화) |
| 좁은 열(<640px: 861–1100px, ≤860px)에서는 그림을 줄이지 않고 그림 안에서 가로 스크롤 + 안내 한 줄(`dgScroll`) | 줄이면 12px 글자가 6px 아래로 내려가 읽을 수 없다. 페이지 가로 스크롤은 생기지 않는다 |
| diagram-design 점검표(§9)로 다시 검사해 위반만 고침: 라우터에서 나가는 연결선 3개가 가로선을 공유하던 것을 연결 지점별로 분리, 연결선 라벨 모두 가림 바탕 + 6~10px 간격, 이름 굵기 600·부제 9px·라벨 8px. 흐름도의 A2A 라벨은 둘 자리가 없어 뺌(구성도에 남음). 복잡도 예산(노드 9개)은 원본처럼 한 장에 전체를 보이려고 넘긴 채 둠 | 사용자 결정 ("규칙 위반만 수정"). 개요 + 상세로 나누는 안은 고르지 않음 |

### 11.11 고객 상담 어시스턴트 케이스 다이어그램 — 2026-11-21

시안: `docs/design-drafts/g11/` (A 회로도 통일 / B 여정 지도 + 계층 / C 전후 대비(여정만), 영문·국문 × 라이트·다크 × 데스크톱·모바일 캡처 `shots/`). 자료: 프로젝트 개요 자료(고객 여정, 플랫폼 구성, 1~3차 흐름).

| 결정 | 이유 |
|---|---|
| 다이어그램 4개를 조합으로 고름: 고객 여정 B(곡선 여정 지도 + 고충 말풍선), 아키텍처 진화 A(버전별 파이프라인), 아키텍처 B(계층 스택), 서비스 흐름 A(세로 3갈래) | 사용자 선택. 텍스트만 있던 페이지에 문제(여정 단절)부터 구조, 흐름, 3차에 걸친 개선까지 그림으로 보이게 |
| 고객 여정은 Problem 목록 위(`problem`), 진화는 Approach 목록 아래·결정 표 앞(`approach`)에 둔다. 섹션 번호는 그대로이고 Service flow만 새 섹션 | 사용자 결정(여정 = Problem). 진화는 사용자에게 제안해 추가. 자리 이름을 섹션 기준으로 둬 다른 케이스도 같은 자리를 쓸 수 있게 |
| 포인트 색: sLLM이 없으므로 아키텍처·흐름에서는 LLM 없이 답하는 Predefined 1곳(`focus`), 여정에서는 고충 번호, 진화에서는 버전마다 추가된 모듈(`new`) | 포인트 색 1개 원칙(2장). Predefined는 LLM 비용 50% 절감(주요 결정 3)과 이어짐 |
| 진화 그림의 지표는 사이트에 있는 것만: 2차 평균 응답 10초·LLM 비용 50% 절감, 3차 5초(포인트 색). 1차 지표는 없음 | 규칙 2(없는 사실을 만들지 않음) |
| 영문 제목을 "AI Assistant for Customer Service"로 바꿈. 국문 제목과 주소(`/work/samsung-consultation-assistant/`)는 그대로 | 사용자 요청. Title Case는 다른 프로젝트 제목과 맞춤(사용자 선택) |
| 원본의 응대 기능 19칸은 그리지 않음. 제3자 서비스명(포털·쇼핑몰)은 일반 명칭으로 | 사이트 성과 문구(18개 시나리오)와 개수가 달라 확인함. 사용자 선택(대표 기능만). 규칙 3 |
| 기존 계층 표(`caseStudy.architecture`)는 이 케이스에서 삭제 (SCM과 같음) | 회로도가 대신하고 같은 내용은 화면 낭독기용 텍스트로 남음 |
| 여정 곡선은 diagram-design의 직각 연결선 규칙 예외, 아키텍처·흐름은 노드 수 예산(9개) 초과를 그대로 둠 | 곡선은 노드 사이 연결이 아니라 고객 경로. 예산 초과는 SCM(11.10)과 같은 이유 |

### 11.12 원자재 가격 예측 케이스 다이어그램 — 2026-11-21

시안: `docs/design-drafts/g10/` (아키텍처 A 두 구역 / B 순환 / C 계층 띠, 서비스 흐름 A 기존·개선 두 줄 / B 스윔레인 / C 개요 + 확대, 실험 A 축 원장 / B 최종 비교 막대 / C 노선도. 영문·국문 × 라이트·다크 × 데스크톱·모바일 캡처 `shots/`, 비교 페이지 `review.html`). 자료: 최종보고·수행계획서(`docs/project-references/price-forecasting/`).

| 결정 | 이유 |
|---|---|
| 아키텍처 A(위 학습 파이프라인, 아래 현업 대시보드 4페이지), 서비스 흐름 C(구매 절차 한 줄에서 견적 검토를 펼침), 실험 B(최종 비교 막대 + 설정 행렬)를 고름 | 사용자 선택(제안안). 세 그림이 시스템·업무·근거를 나눠 맡아 겹치지 않음 |
| 실험 결과는 그림이 아닌 차트라 새 필드 `results`와 `ResultsChart.astro`로 그린다(5.24.6). 자리는 Approach 목록 아래 소제목, 목차 항목은 늘리지 않음 | 사용자 결정(소제목). 노드·연결선 형식으로 표현할 수 없음 |
| 실험 차트는 같은 시험 구간의 최종 비교(최종보고 35장)만 쓴다. 축별 비교 값(30–33장)은 축마다 시험 구간이 달라 싣지 않음 | 축별 값을 이어 놓으면 오차가 누적해 내려간 것처럼 읽힌다 |
| 원자재(면 펄프 원료: 면화·린터·비스코스), SCFI, 출처(USDA·FRED·NASA)와 중간 MAPE 수치를 실명으로 싣는다 | 사용자 승인 |
| 포인트 색은 예측 모델 노드(`focus`)와 최종 모델 막대·설정 원에만 | 포인트 색 1개 원칙(2장). sLLM이 없는 케이스의 `focus` 규칙(11.11)을 따름 |
| 기존 계층 표(`caseStudy.architecture`)는 이 케이스에서 삭제 (SCM과 같음). 결정 2의 벤치마크 문구를 자료에 맞춤(Persistence·린터 가격 규칙·선형 회귀, 지수평활 삭제). 영문 제목을 "Raw-Material Price Forecasting and Market Dashboard"로 줄임 | 회로도가 표를 대신함. 문구는 자료와 어긋나 사용자 확인. 제목은 사용자 요청 |
| 노드 수 예산(9개) 초과(아키텍처 14개)는 그대로 둠 | SCM(11.10)과 같은 이유: 한 장에 전체 구조를 보임 |

### 11.13 도슨트 휴머노이드 케이스 스터디 — 2026-11-21

시안: `docs/design-drafts/g13/` (관람 동선 A 평면 개념도 / B 시나리오 레인 / C 노선도, 아키텍처 A 4구역 회로도 / B 계층 띠 / C 배치와 경계, 안전 A 거리 원 + 3경로 정지 / B 거리 눈금 + 표 / C 3중 방호, 기종 비교 A 표 / B 선화 + 표 / C 제품 사진 + 표, 단계 확장 A 역할 표 / B 인계선 막대 / C 단계 카드. 영문·국문 × 라이트·다크 × 데스크톱·모바일 캡처 `shots/`, 비교 페이지 `review.html`). 자료: 착수보고서(최종), 포커스 세미나 발표, 제안서·제안 발표(`docs/project-references/docent/`).

| 결정 | 이유 |
|---|---|
| 관람 동선 A, 아키텍처 A, 안전 A, 기종 비교 C, 단계 확장 B를 고름 | 사용자 선택. AI 서비스가 아닌 로봇 과제라 공간(동선)·안전·기종이 핵심이고, 글만으로는 지루함 |
| 새 섹션 2개: Visitor journey / 관람 동선(Approach 뒤), Safety / 안전 체계(Service flow 뒤). 기종 비교는 Approach의 결정 표 아래, 단계 확장은 Outcome 목록 아래 소제목(목차 항목을 늘리지 않음) | 사용자 결정(새 섹션 추가). 다른 케이스에도 쓸 수 있게 일반 필드로 만듦 |
| 다이어그램에 평면도·안전용 요소 추가: `marks`(정차 지점 번호), `route`(걷는 구간), `rings`(거리 원), `texts`, `zones[].dash`, 노드 `ghost`, 연결선 `acc`, 범례 `acc-line` (5.24.4) | 기존 노드·연결선만으로는 평면 위 지점과 거리 범위를 그릴 수 없음. 모두 추가만 하고 기존 필드는 바꾸지 않음 |
| 포인트 색: 관람 동선은 정차 지점 번호, 아키텍처·안전은 비상정지가 판단 계층(LLM)을 거치지 않고 전신 제어로 가는 안전 채널 1개 경로 | 이 과제의 핵심 설계(판단과 제어 분리, 3경로 비상정지)가 그림에서 드러나게. 포인트 색 1개 원칙(2장) |
| 기종 비교에 제조사 제품 사진(세미나 9쪽 원본)을 쓰고 출처를 표기 | 사용자 선택(시안 C). 공개 사이트의 제조사 이미지 이용 조건은 확인이 필요하다고 알렸고, 사진은 `src/assets/robots/` 두 장만 커밋 |
| 고객사·브랜드·캐릭터 이름, 공장 지역, 주관사·협력사·담당자 이름, 실제 멘트, 서버 사양은 싣지 않음. 로비 배치는 "개념도"로 표기하고 실측 좌표를 쓰지 않음 | CLAUDE.md 규칙 3 |
| 역할은 "PM 및 아키텍처 설계" 유지 | 사용자 답변(착수보고서의 PL 표기와 다름을 확인함) |
| 기존 계층 표(`caseStudy.architecture`)는 이 케이스에서 삭제 (SCM과 같음). 노드 수 예산 초과(아키텍처 16개)는 그대로 둠 | 회로도가 표를 대신함. SCM(11.10)과 같은 이유 |

### 11.14 그린소재 재고 조합 최적화 케이스 스터디 — 2026-11-21

시안: `docs/design-drafts/g12/` (아키텍처 A 학습 | 엔진 나란히 / B 엔진 중심 / C 배치 관점, 서비스 흐름 A 스윔레인 / B 세로 척추 / C 루프 중심, Before → After A 위아래 두 줄 / B 좌우 기둥 + 지표 / C 바뀐 단계만, 학습 파이프라인 A·B. 비교 페이지 `index.html`(`make.mjs`), 캡처 `shots/`, 구현 확인 `shots/impl/`). 자료: 수행계획서·점도예측 결과·최종보고(`docs/project-references/green-material/`).

| 결정 | 이유 |
|---|---|
| Problem에 Before → After A(현행·개선 두 줄, 영역 메모에 건당 소요 시간), Architecture에 A(오프라인 학습 프로그램과 MixPlanner 엔진을 나란히, 데이터 원천은 바닥), Service flow에 A(담당자·자동화 스윔레인, 4단계 열)를 고름. 학습 파이프라인 그림은 넣지 않음 | 사용자 선택. 학습 단계는 아키텍처 왼쪽 구역에 이미 있음 |
| 새 노드 종류 `step`(LLM이 아닌 자동화 단계, `llm`과 같은 모양)과 `decision`(판정 마름모) | 탐색 알고리즘 단계를 `llm`으로 적으면 의미가 어긋남. 판정은 흐름의 분기점이라 상자와 구분 |
| 포인트 색(`focus`)은 점도 예측 모델 1곳(흐름에서는 점도 예측 단계) | 포인트 색 1개 원칙(2장), 11.11의 `focus` 규칙 |
| 고객 내부 명칭은 일반화(OIS → 믹싱 계획 시스템, 제품 브랜드·제품 코드 제외). WMS·MES·LIMS는 시스템 종류라 그대로. MixPlanner와 함수명은 수행팀이 만든 패키지라 표기 | CLAUDE.md 규칙 3, tasks 1.5.2 공개 범위 |
| 아키텍처 엔진 영역 이름의 "파일럿 서버"는 영역 메모(오른쪽)로 옮김 | 계획 화면 ↔ 초기화 연결선이 영역 이름을 가르지 않게 |
| 기간 2024-03 – 2024-09(PoC + 파일럿), 역할 Lead, 성과 마지막 줄은 파일럿 완료와 인계 | 사용자 답변(2026-11-21) |
| 노드 수 예산(9개) 초과(아키텍처 13, 흐름 11, 문제 12)는 그대로 둠 | SCM(11.10)과 같은 이유: 한 장에 전체 구조를 보임 |

### 11.15 GenP 휴머노이드 제품 케이스 스터디 — 2026-11-21

시안: `docs/design-drafts/g14/` (공통 코어 + 프로파일 A 교체 경계선 / B 기능 행렬 / C 슬롯, 도메인 표 A 항목×도메인 / B 도메인×항목, 아키텍처 A 4구역 회로도 / B 계층 띠 / C 배치와 경계, 명령에서 토크까지 A 계단 / B 깔때기 / C 가로 릴레이, 학습 루프 A 고리 / B 파이프라인 / C 에피소드 해부, 하드웨어 A 사진 + 지시선 / B 사양 카드 / C 표준 구성 1식. 비교 페이지 `review.html`(`make.mjs`·`shoot.mjs`·`review.mjs`), 캡처 `shots/`). 자료: 제품 정의서 v0.3, 제품 사양서 v0.1, 아키텍처 rev0.6, 상용화 로드맵 v0.2, 회사소개서(고객 대상), 생활 지원 시연 시나리오 (`docs/project-references/genp/`).

| 결정 | 이유 |
|---|---|
| 코어 + 프로파일 A, 도메인 표 B, 아키텍처 C, 명령에서 토크까지 A, 학습 루프 C, 하드웨어 C를 고름. 하드웨어 C에 A의 로봇 사양(머리 센서·컴퓨터·관절·팔·크기·배터리·오디오·속도·통신)을 띠로 더함 | 사용자 선택(2026-11-21). C에는 로봇 사양이 없다는 사용자 지적 |
| 아키텍처는 Agentic 버전(Phase 2·3, To-Be)만 그리고, 그림 아래 "Phase 2·3 목표 구조" 한 줄(`archNote`)을 둠 | 사용자 결정. 아직 구현되지 않은 구조임을 명시 |
| 새 섹션 2개: From command to torque / 명령에서 토크까지(Approach 다음), Learning loop / 학습 루프(Outcome 앞). 도메인 표는 Approach 그림 아래, 표준 구성은 Architecture 그림 아래 소제목 | 사용자 결정(추천 순서). 다른 케이스에도 쓸 수 있게 일반 필드로 만듦 |
| 새 컴포넌트 `LayerStack`·`EpisodeLoop`·`DomainTable`·`StandardSet`(5.24.9–5.24.12). `Diagram.astro`에 `divider`(포인트 색 점선 경계), 연결선 `dash`·`remote`, 라벨 `anchor: end`, 범례 `dash-line`·`acc-dash` 추가 | 교체 경계선과 원격·옵션 연결을 기존 문법으로 그릴 수 없음. 모두 추가만 하고 기존 필드는 바꾸지 않음 |
| 포인트 색: 코어 그림은 맞춤 경계선, 아키텍처는 현장 밖으로 나가는 유일한 길(반출 게이트웨이), 계단은 VLA 계층과 액션 청크, 학습 루프는 평가 단계와 되돌림 경로 | 그림마다 제품의 핵심 설계 하나가 드러나게. 포인트 색 1개 원칙(2장) |
| 회사소개서 그림·Ops 콘솔 캡처는 쓰지 않고 내용만 다시 그림. 계단의 좌표·액션 청크·관절 눈금은 예시 모양이며 그림 아래 "예시"로 표기 | 사용자 결정. 회사소개서 원본도 "Illustrative" |
| 기술 스택을 사양서 기준으로 교체(GR00T N1.7, GEAR-SONIC, Nav2, FAST-LIO2, FSR-VLN, ROS 2, ZMQ, Whisper, FastAPI, Next.js) | 사용자 결정. 이전의 LeRobot·Isaac Lab·MuJoCo는 사양서에 없음 |
| 시장 진단·경쟁사·가격·트랙 포트폴리오·고객/기관 이름·담당자 이름, 사양서의 TBD 값(서버 GPU 등)은 싣지 않음 | CLAUDE.md 규칙 3, 대외비 자료. 공개 범위는 제품·기술과 회사소개서(고객 대상)에 있는 내용 |
| 도슨트 사례는 번호 대신 "별도 사례 / own case study"로 가리킴 | 대표 프로젝트 순서가 바뀌면 번호가 어긋남 |
| G1 제품 사진은 도슨트 기종 비교와 같은 파일(`src/assets/robots/unitree-g1.jpg`) | 이용 조건 확인 과제(tasks.md)를 한 곳에서 관리 |

### 11.16 법령 검색 Agentic RAG 케이스 스터디 — 2026-11-22

시안: `docs/design-drafts/g15/` (⑦ 실서비스 화면 A 브라우저 + 휴대전화 / B 휴대전화 두 장 / C 답변 해부, ① 질문 해부 A 질문 → 근거 → 한계 / B 유형 × 방식 매트릭스 / C 이전 vs 이후, ⑥ 프롬프트 구조 A 문서 지도 / B 처리 단계 정렬 / C 숫자 원장, ② 저장소 지도 A 파일 구조도 / B 경로 5단계 / C 발췌 → 호출 → 조문, ⑤ 지식원 비교 A 비교표 / B 마주 보는 막대 / C 세 갈래, ③ 아키텍처 A 4구역 / B 계층 스택 / C 허브, ④ 서비스 흐름 A 의도 6행 × 두 레인 / B 결정 순서도 / C 시퀀스. 비교 페이지 `review.html`, 캡처 `shots/`, 구현 확인 `shots/impl/`, YAML 변환 `export.mjs`). 자료: `docs/project-references/legal/`(시스템 프롬프트, 저장소 문서·설정), legalQ 실서비스 답변(2026-11-21).

| 결정 | 이유 |
|---|---|
| ⑦-C, ①-C, ⑥-B, ②-A, ⑤-A, ③-B, ④-A를 고름 | 사용자 선택 |
| 새 섹션 System prompt / 시스템 프롬프트(Approach 뒤)에 ⑥ 프롬프트 구조(`prompt`)와 ② 저장소 지도(`repomap`, 5.24.13). 실서비스 화면은 Context 목록 아래(`screens`, 5.24.17), 지식원 비교는 결정 표 아래 `compare` | 사용자 결정(새 섹션). 이 과제의 핵심 산출물인 시스템 프롬프트가 목차에 드러나게 |
| 프롬프트 개정 이력(r2~r6) 그림 대신 프롬프트 내부 구조 | 사용자 요청 |
| Seahorse 이름과 legalQ 링크·화면을 싣고 기록표에 소속 행은 두지 않음. 기간 2026-03 – 06, Role 행 없음(본문에 ML 엔지니어로 전체 아키텍처·벡터 DB·프롬프트 설계, 배포). 성과는 정성 | 사용자 결정. 경력 6곳 외 소속은 표기하지 않음(CLAUDE.md 규칙 3). 평가 수치 자료 없음(규칙 2) |
| legalize-mcp(FastMCP)는 본문(역할)에만 "설계"로 쓰고 그림은 운영 구성(Seahorse MCP + GitHub MCP)대로. 벡터 DB는 12개 → 약 3,046개 확장과 조·항 단위 재적재를 실제 한 일로 씀 | 사용자 답변 |
| ①의 근거: 실서비스 답변(근로기준법 7개 조, 전세사기피해자법 제2·3조, 관세법 면세 조문)과 재적재 문서의 사실(기본 청크 1,000자, 기본 검색 결과 3개) | 규칙 2(없는 사실을 만들지 않음) |
| 다이어그램 확장: `texts[].style`(name)·`bullet`, 연결선 `style: line`(화살촉 없음, 낭독 연결에서 뺌), 자리 `prompt`·`repomap`. `compare`는 이미지·`pick`·`credit`을 선택으로, 옵션 이름은 언어별 가능. 모두 추가만 하고 기존 필드는 바꾸지 않음 | ④의 의도 척추와 행 이름, 함께 쓰는 두 선택지의 비교표를 그리기 위해 |
| 포인트 색: 실서비스 화면 번호, 문제는 에이전트와 한계 번호, 프롬프트는 참고 지식, 저장소 지도는 열리는 파일, 아키텍처는 시스템 프롬프트, 흐름은 최신 원문 재확인 경로 1개 | 포인트 색 1개 원칙(2장)을 그림마다 |
| Selected Work 카드는 소속(`org`)이 없으면 기간만 표시 | 소속 없는 대표 프로젝트가 처음 생겨 빌드가 실패함(버그 수정). 원장·CV와 같은 처리 |
| 순서 3번째(GenP, 도슨트 다음). 뒤 프로젝트를 한 칸씩 밀고, 같은 날 다른 작업에서 AI 마스터플랜이 6번에 들어와 원자재 가격 예측 7, 그린소재 8 | 사용자 선택(기간순). 번호 겹침 방지 |
| 실서비스 캡처: 예시 질문 6회 사용. 헤드리스 브라우저에 한자 글꼴이 없어 Noto Sans KR을 보조 글꼴로만 덧붙임. 같은 질문인데 데스크톱·모바일 답변의 절차 표가 3·4단계로 다름(LLM 답변 차이) | 화면 내용은 바꾸지 않음 |
| 노드 수 예산(9개) 초과(흐름 17, 아키텍처 15)는 그대로 둠 | SCM(11.10)과 같은 이유: 한 장에 전체 구조를 보임 |

### 11.17 AI 과제 추진 로드맵 케이스 스터디 — 2026-11-22

시안: `docs/design-drafts/g16/` (① 과제 선별 A 단계 원장 막대 / B 단위 격자 / C 2개월 타임라인 흐름, ② 분류 매트릭스 A 컨설팅 2×2 / B 표형 2×2 + 단위 네모 / C ①+② 합본, ③ 3개년 로드맵 A 추진 방향별 Gantt / B 착수 시점 점도표 / C 추진 방식별 Gantt + 배치 원칙. 비교 페이지 `index.html`(`make.mjs`), 캡처 `shots/`, 구현 확인 `shots/impl/`(`verify.mjs`)). 자료: `docs/project-references/ai-roadmap/`(AI 과제 추진 Roadmap 2024-05, 수행사례 2025-01, 수행계획서 2024-02).

| 결정 | 이유 |
|---|---|
| 새 항목을 만들지 않고 기존 `lotte-ai-masterplan`을 대표 프로젝트(순서 6, 원자재 가격 예측 바로 위)로 올려 케이스 스터디를 붙임 | 사용자 결정. 이미 로드맵과 PoC 3건을 묶은 항목이라 전체 목록에 같은 과제가 두 번 나오지 않게. 롯데 3건이 로드맵 → 가격 예측 → 그린소재 순으로 이어짐 |
| 제목을 "AI Roadmap Consulting and PoC Delivery / AI 과제 추진 로드맵 수립 컨설팅 및 PoC 수행"으로 바꿈. 주소는 그대로 | 사용자 선택. 컨설팅 경험을 드러내기 위해 |
| 그림 3개: ① B(Approach 목록 아래), ② A(① 아래), ③ C(새 섹션 Roadmap / 로드맵, Outcome 앞) | 사용자 선택. ③의 자리는 제안대로 |
| 새 필드 `selection`·`matrix`·`gantt`와 컴포넌트 `TaskSelection`·`Quadrant`·`RoadmapGantt`(5.24.14–16). 세 그림이 과제 종류 5개(`own`·`poc`·`sol`·`dev`·`add`)를 같은 모양으로 씀. 파일 기본 `legend`는 노드 그림이 없으면 생략 가능(빈 목록) | 노드·연결선 형식으로는 단위 격자·사분면·Gantt를 그릴 수 없음. 기존 필드는 바꾸지 않고 추가만 |
| 자체 LLM 플랫폼 PoC는 Outcome 한 줄만. 아키텍처·평가 그림은 넣지 않음 | 사용자 결정 |
| 역할은 PM 총괄 + PoC 3건 리드. 로드맵 트랙은 컨설턴트 1명이 맡았으므로(수행계획서) "로드맵을 직접 수립"으로 쓰지 않음 | 사용자 답변 |
| 로드맵은 2024-05 최종본 26건. 과제명은 일반 명칭으로 바꾸고 공장·제품·부서명, 재무 효과(억 원), 임원 인용은 싣지 않음. 막대 위치는 장표 도형 좌표를 반 분기 단위로 환산 | 사용자 선택(일반 명칭 + 건수). CLAUDE.md 규칙 3 |
| LLM 플랫폼은 2024-05 로드맵에 없고 이후 추가된 과제라 ①의 마지막 단 부제를 "2 planned + 1 added / 계획 2 + 추가 1"로 구분 | 규칙 2(없는 사실을 만들지 않음) |
| 매트릭스 축은 자료(6장) 배치 그대로 가로 사업 영향도, 세로 기술 성숙도. 건수는 7장 분류 결과(PoC 12, 솔루션 8, 개발 준비 4, 모니터링 0) | 자료와 어긋나지 않게 |
| 데이터 거버넌스·데이터 레이크(수행팀 제안 2건)는 ③에서 별도 레인 + `add` 모양 | ①의 "+2"와 같은 모양으로 이어지게 |
| 포인트 색: ①은 수행팀 PoC 3건, ②는 PoC 칸, ③은 수행팀 PoC 막대 2건 | 포인트 색 1개 원칙(2장) |
| 복잡도 예산(Gantt 12개) 초과(26개)는 그대로 둠 | 로드맵의 규모 자체가 결과물. SCM(11.10)과 같은 이유 |

### 11.18 AI 흔적 제거 — 2026-11-22

시안: `docs/design-drafts/g17/` (구분자 A 글자 구분 / B 문장 부호와 말 / C 여백과 선. 5쪽 × 4안(지금, A, B, C) × 4조합(영문/국문, 1280/360, 라이트/다크)과 CV PDF 첫 쪽, 끝 쪽. 비교 페이지 `index.html`(`make.mjs`), 캡처 `shots/`(`shoot.mjs`), 규칙 `variants.mjs`), `docs/design-drafts/g17/tone/` (윤문 강도 보수 / 중간 / 적극, 표본 57쌍 `samples.md`). 진단: `docs/anti-ai-slop-report.md` (판단 필요 15건은 7장). 계획: `docs/anti-ai-slop-plan.md` (결정 2장, 표기 기준 5장).

| 결정 | 이유 |
|---|---|
| 구분자는 B 조합. 자리 성격별로 (1) 키워드 나열은 쉼표, 국문 두 말은 "와/과" (섹션 `Teaching, Books & Advisory` / `강의, 저서, 자문`, `지식재산과 출판물`, CV `강의와 자문`, 건수 줄 `7 registered, 8 filed`, 스택 줄, 원장 역량 줄, 표준 구성 `LLM, STT, TTS`) (2) 필드는 소속과 고객 사이 쉼표(`PwC Consulting, Samsung Electronics`, 대표작 로고 뒤 고객도 쉼표), 덧붙는 값은 괄호(CV 머리 `AI Engineer (Director, R&D Group, GenON)`, 학력 세부전공, 기종 비교 `AgiBot X2 Ultra (Selected)`, 화면 캡션의 주소) (3) 문서 제목은 ` \| ` (4) 국문 라벨 안 병렬은 `/` (5) 빈 날짜는 빈칸. A와 C는 고르지 않음 | 사용자 선택 (시안 README의 추천안: B를 기본으로, (3)은 ` \| `, (4)는 `/`). 구분자가 가장 많이 남는 곳은 CV PDF와 복사 텍스트인데, B는 두 곳에서 보이는 그대로 읽히고 A처럼 슬래시 뜻(`03 / 08`, `GPA 3.83 / 4.3`, 영문 직함)이 섞이지 않는다. C는 화면이 가장 조용하지만 PDF 글자층에서 숨긴 쉼표가 빠져 `PwC Consulting        Samsung Electronics`처럼 구분이 사라지고 구현 범위가 가장 크다 |
| 문서 제목(`<title>`, og:title)과 CV PDF 바닥글만 ` \| ` (`Kwang Myung Yu \| AI Engineer`, `<프로젝트 제목> \| 유광명`, `Kwang Myung Yu \| CV`, `유광명 \| 이력서 \| sguys99.github.io`). CV meta description과 `og:image:alt`는 쉼표와 괄호 (`Kwang Myung Yu, AI Engineer (Director, R&D Group, GenON)`, `유광명, AI Engineer`). 홈 description은 한 줄 소개라 그대로 | B의 쉼표 제목은 국문에서 어색하고(`페이지를 찾을 수 없습니다, 유광명`), 탭 제목의 세로 막대는 웹 관례라 눈에 띄지 않는다. description은 검색 결과에서, alt는 스크린 리더에서 문장처럼 읽히는 자리라 B 그대로 (계획서 2장 작업자 판단) |
| 국문 라벨 안 병렬은 "와/과" 대신 `/` (`제어/최적화`, `석유화학/철강`, `LLM 에이전트/RAG`). 분야와 역량 이름(`ui.ts` `TAG_KO`, 바뀌는 것 5개)과 같은 성격의 콘텐츠 라벨에 쓴다. 영문은 `&` 그대로 | 칩과 필터 선택 상자에서 짧고(`석유화학/철강 (3)`) 분류 이름으로 익숙하며 쉼표 나열과 겹치지 않는다. "와/과"는 라벨이 길어진다. `/`는 "또는"으로도 읽혀 문장 안 나열에는 쓰지 않는다 |
| CV 경력 역할은 기호 없이 제목 아래 줄로 (`GenON, R&D Group` 다음 줄에 `Director / AI Product Engineer`). 화면의 모든 폭과 인쇄에서 `.row h3 > .sub { display: block }` | 소속에 쉼표, 영문 직함에 슬래시가 있어 쉼표나 슬래시로 이으면 겹치고, 괄호는 PDF에서 괄호만 남은 줄이 된다. 역할 앞 `—`를 다른 글자 묶음으로 나누면 PDF 글자가 밀리던 이력(`Cv.astro` 주석)도 기호가 없어져 함께 해소된다 |
| CV 날짜 없는 항목(등록 진행 중 프로그램 2건)의 `—`는 빈칸 | 홈 IP 서랍과 같은 처리(날짜 없는 항목을 "Pending / 등록 진행 중" 묶음에 두고 연도를 비움). 같은 줄 상태 `Pending`이 이유를 말한다 |
| 세 안 공통 처리와 새로 찾은 자리: 원장 역량 태그는 태그마다 `nowrap`, 분야 `<b>` 끝에 쉼표를 글자로 둔다(데스크톱은 숨김, 모바일은 `b::after` 대신 보임), `dgWith` 국문은 `{a}, {b} 연동`, 표준 구성 그림의 스크린 리더 문장은 em dash 4개 대신 `{robot} and {server}: …` / `{robot}, {server} 연결: …` 꼴. 개인 프로젝트 스택 줄의 `NBSP/ `는 고른 안의 (1)에 맞춰 쉼표 (5.19, 5.20, 5.24.4, 5.24.12) | 시안 조사에서 찾은 지금 화면의 결함 2건(360px 영문 원장 `Control` / `& Optimization`의 `&` 줄 머리, 원장 복사 텍스트 `RoboticsPhysical AI`)과 숨은 자리. "와/과"는 `{a}` 끝 글자의 받침에 따라 달라 자동으로 붙일 수 없다. 스택 줄은 케이스 사이드바, CV와 기호를 맞춘다 |
| 구분 쉼표는 앞 말에 붙이고 앞에 NBSP를 두지 않는다. 괄호도 NBSP 없음. 11.8의 "구분자 앞 NBSP"(tasks 6.17, 7.1)는 이 규칙으로 대신한다 (7장 줄바꿈) | 쉼표는 줄 머리에 오지 않고 여는 괄호는 줄 머리에 와도 된다. 시안 80쪽에서 줄 머리 구분 글자 0, 360px 가로 넘침 0 |
| 윤문 강도는 중간을 기본으로 하고, 두 줄을 넘는 긴 영문 문장(진단 보고서 P12)과 비교 결론(`verdict`)만 적극. 연결어미 뒤 쉼표 정리는 중간에 포함. 국문이 영문과 다른 곳은 영문에 맞추고, 국문이 더 구체적이면 영문 보완을 확인 | 사용자 선택. 중간은 표본의 스캔 신호를 1개(영문 자체가 요구 문장이라 남는 당위 결말)로 줄이면서 국문 변경 20.4%로 humanize 경고선(30%) 아래이고, 사실 대조 차이는 의도한 1건뿐이다. 보수는 연결어미 뒤 쉼표, 명사 더미, 꾸밈용 범위가 남고, 적극 전면은 국문 프로필이 33.2% 바뀌며 없던 연결이 생긴다. 긴 문장과 결론 문장에서는 적극안이 가장 짧고 정보가 같다 |
| 국문 콘텐츠는 명사형 종결로 통일. 한 문장이면 마침표 없음, 두 문장 이상이면 문장마다 마침표. `~함`, `~음`, `~한다.`는 사실을 담은 명사로 고치고, `상태`, `방식`, `구조`는 다른 명사가 없을 때만. 예외: 한 줄 소개(영문과 짝을 맞춰 마침표), 경력 요약(6곳 모양을 맞춰 마침표), 표 칸과 다이어그램 라벨의 평가어와 상태어(`없음`, `강함`), 고객 목소리 말풍선과 따옴표 안 인용. UI 안내 문장의 합니다체는 그대로 (1장 어조 표) | 계획서 2장 결정과 보고서 7장 9, 11번. 25자 이상 국문 360개 중 ③ 14, ④ 10이 결정 근거, 트레이드오프, 문제 목록, 그림 설명, 비교 결론에 몰려 있었고 1장 어조 표에 이 자리의 규칙이 없었다. `~하는 방식`, `~있는 상태`를 기계적으로 붙이면 빈 머리명사가 새로 생긴다 (강도 시안 8장 3번) |
| 당위 결말: `~해야 함`은 명사형으로 고치고, `~필요`는 영문에 `must`, `needs`가 있을 때만 쓴다. 문제 목록의 `필요` 결말은 사례마다 1개 이하 | 영문 트레이드오프는 비용을 명사구로 쓰는데 국문만 `~필요`로 끝나 당위 결말(humanize I-4)이 됐다 (보고서 7장 10번, 강도 시안 8장 2번) |
| 중간점 대체 기준은 계획서 5.2 (두 항목 "와/과", 셋 이상 쉼표, 좁은 자리는 쉼표나 `/`, 영문 라벨의 ` · `는 쉼표, `and`, 괄호). 굳은 말은 보고서 5장 제안대로 풀거나 `/`, `~`로 바꾸고, 남기는 것은 단위 `N·m`, 수식 `Kd·ω`, 법령 단위 `조·항`, `조·항·호`뿐. 경력 직함 구분(`Director · AI Product Engineer` 등)은 영문 `role`과 같은 ` / ` (7장 구두점·기호) | 콘텐츠 중간점 617개 중 550개가 케이스 스터디 8건에 있다. 쉼표나 "와/과"로 풀면 뜻이 바뀌거나 어색한 묶음 25개는 따로 판단했다. `조·항`은 법령 단위 표기 관례이고 용어집도 같은 표기, `Kd·ω`는 제어 법칙 수식의 곱셈 기호다 (보고서 7장 12, 13번) |
| em dash(`—`)는 화면 글자, 대체 텍스트, 스크린 리더 문장, 메타, CV PDF 어디에도 쓰지 않는다. en dash(`–`)는 기간과 숫자 범위에만 | 계획서 2장 결정. antislop 영문 점검(R-02) 대상이고, 지금 콘텐츠 2곳과 컴포넌트 6곳에 있다. en dash 39곳은 모두 기간과 숫자 범위라 유지 (보고서 4.3) |
| 결정 제목은 고른 것을 담은 명사구. `, not`과 "A가 아닌 B"는 쓰지 않고 버린 대안은 이유 칸에 둔다. 검토한 대안 자체가 정보인 5개(docent `decisions[1]`, lotte-inventory `decisions[0]`, lotte-price `decisions[0]`, samsung-scm `decisions[0]`, `decisions[2]`)만 비교 틀(`instead of`, `over`, "A 대신 B")을 남긴다 | 결정 제목 24개 중 13개가 비교 틀(`, not` 4, `instead of`와 `over` 6, `A, B` 대구 3)이라 하나씩은 자연스러워도 묶음으로 신호가 된다. 버린 대안은 바로 아래 근거 문장이 이미 설명한다 (보고서 7장 3번, 강도 시안 8장 1번) |
| 영문 시제: 끝난 일은 과거형, 진행 중인 일(현재 역할과 진행 중 프로젝트)은 현재형. 1장의 "현재 역할만 현재형"을 넓힘 | docent의 `summary`와 `highlights`, genp의 `summary`가 `Delivering`, `Leading`처럼 `-ing`로 시작하고, `approach` 목록에도 과거형 사이에 `-ing` 3곳이 섞여 있었다 (8곳, 보고서 7장 2번) |
| 영문 형식 세부: About 궤적 단계 이름(`h3`)과 역량 표 머리(`dt`)는 Title Case 유지 (`Control & Automation`, `Serving & Infrastructure`), 따옴표는 곧은 따옴표 `"`로 통일 | 두 자리는 용어집 9.4의 제목형 라벨이라 목록 문장의 sentence case 규칙 밖이다. 곡선 따옴표는 genp에만 섞여 있다 (보고서 7장 8번) |

반영한 명세: 1장 어조 표(그림 설명과 결정 근거 행, 시제, 궤적과 역량 표 머리 행, 섹션 제목 예시), 5.2, 5.3, 5.7, 5.13, 5.15, 5.18, 5.19, 5.20, 5.21, 5.22, 5.24.1, 5.24.3, 5.24.4, 5.24.7, 5.24.12, 5.24.17, 6.2~6.6, 7장 줄바꿈과 구두점·기호, 10장. 5.17(삭제된 숫자 표)과 11.1~11.17은 기록이라 그대로 둔다. 구현은 계획서 단계 3, 콘텐츠 문구는 단계 4~5.

### 11.19 홈 프로필 시작 높이 (2026-12-08)

[선택한 시안 2](docs/design-drafts/sidebar-position/option-2.png)

| 결정 | 이유 |
|---|---|
| 데스크톱 홈에서 사진 윗선을 About 카드의 섹션 라벨과 맞춘다. 프로필 전체가 74px 내려간다. | 사용자가 2안을 선택했다. 사진 위에 여백을 두고 양쪽 열의 내용을 같은 높이에서 읽기 시작할 수 있다. |

### 11.20 포트폴리오 디자인 승인 (2026-12-22)

사용자가 [2차 시안 E/F/G/H](docs/portfolio-plan.md#4-디자인-시안-비교)를 모두 승인했다. 국문판과 영문판을 각각 네 가지 디자인으로 제작한다.

| 결정 | 이유 |
|---|---|
| 16:9 화면에 사진을 쓰지 않는다. 국문, 영문, 수치와 도식에는 Pretendard Regular와 Bold를 쓴다. 상단 제목은 20pt, 헤드라인은 16pt, 본문과 도식은 12–14pt로 맞춘다. | 사용자가 지정한 글자 크기와 서체로 두 언어의 정보 위계를 통일하고, 사진이 차지하던 공간에 역할과 설계 근거를 담는다. |
| 05장은 음성 명령, 로컬 서버의 모델 추론, 로봇의 실시간 제어, 관제시스템의 동작 확인을 편집 가능한 도형과 화살표로 연결한다. 음성, 물리 버튼, 관제시스템에서 시작하는 비상정지 경로는 따로 그린다. | 추론과 제어를 어디서 수행하는지 보여 주고, 계획이 늦어져도 로봇이 정지할 수 있는 이유를 설명한다. |
| E 궤도. 연한 바탕(`#F8F8FE`)에 보라색(`#473BB8`) 궤도를 그린다. 05장은 로봇에 궤도를 반복하고 일반 명령 아래에 비상정지 입력을 한 줄로 모은다. | 표지와 본문을 밝게 유지하면서 실시간 제어를 담당하는 로봇을 쉽게 찾을 수 있다. |
| F 설계도. 코발트색(`#1234A9`) 표지와 옅은 파란색(`#EFF5FF`) 도면을 쓴다. 02장의 두 오차 막대는 같은 축에 놓고 05장은 입체 그림 아래 장치와 동작을 짝지어 쓴다. | 예측 오차의 차이를 같은 척도로 비교하고 서버와 로봇이 각각 맡은 기능을 읽을 수 있다. |
| G 접지. 미색(`#F6F5F0`) 종이와 먹색(`#1B1A18`) 띠에 주홍색(`#F24321`)으로 강조한다. 왼쪽은 접힌 종이를 따라 명령이 위에서 아래로 흐르고 오른쪽은 세 입력이 한 정지 지점에 모인다. | 순서대로 실행되는 명령과 각각 독립적으로 작동하는 비상정지 입력을 나란히 비교할 수 있다. |
| H 파형. 짙은 녹색(`#083C3C`) 바탕에 민트색(`#BDEEDD`) 파형과 연결선을 쓴다. 02장은 빗금과 채움으로 두 막대를 구분하고 05장은 세 입력을 아래쪽 정지선에 연결한다. | 화면에서 두 제어 경로가 뚜렷하고 흑백으로도 기준 오차와 PoC 결과를 구별할 수 있다. |

### 11.21 포트폴리오 목차와 사례 양식 개정 (2026-12-22)

사용자가 독립 목차, 한 쪽의 경력 요약과 흐름, 프로젝트명 고정, 사진과 기술 도식 보강을 요청했다. [개정 목차](docs/portfolio-plan.md#1-목차-확정)를 적용한다. 11.20의 E/F/G/H와 글자 크기는 유지한다.

| 결정 | 이유 |
|---|---|
| 02쪽에 전체 목차를 두고 03쪽에 경력 요약과 흐름을 합친다. | 같은 내용을 두 번 읽지 않고 원하는 사례로 바로 이동할 수 있다. |
| 대표 프로젝트명, 기간과 상태는 고정한다. 설명과 단계별 본문에서 사용 장면, 역할, 설계와 검증 결과를 구분한다. | 같은 프로젝트의 연속된 쪽을 알아볼 수 있고 사례 사이에서 같은 항목을 비교할 수 있다. |
| 프로필 사진과 사용이 확인된 실행 화면을 넣는다. 기술 도식과 비교 차트는 편집 가능한 도형으로 제작한다. | 실제 화면, 가상 예시와 평가 결과를 구분하고 설계 세부 사항을 확인할 수 있다. |

### 11.22 포트폴리오 표지와 GenP 실물 자료 (2026-12-22)

[제작 계획](docs/portfolio-plan.md#6-검수와-전달)의 01쪽과 04–06쪽에 적용한다. 표지에 관해서는 11.21의 사진 결정을 대체한다.

| 결정 | 이유 |
|---|---|
| 포트폴리오 표지에는 사람 얼굴과 프로필 사진을 넣지 않는다. 국영문 E/F/G/H 모두 제목과 기존 서식의 도형으로 구성하고 생성 입력에서도 인물 사진을 뺀다. | 사용자가 표지에서 인물 사진을 제외해 달라고 거듭 요청했다. 이후 재생성할 때도 유지한다. |
| GenP 04–06쪽에 기종 사진, 연구실 보행과 센서 자료, 편집 가능한 제어와 안전 도식을 싣는다. | 사용자가 요청한 실제 자료로 기체와 제어 계층을 연결한다. 연구실 시연, 도슨트 현장 적용과 검수 목표를 구분한다. |

### 11.23 포트폴리오 legalQ 검색 근거 (2026-12-22)

[제작 계획](docs/portfolio-plan.md#6-검수와-전달)의 07–08쪽에 11.16의 실서비스 화면과 11.20의 E/F/G/H 서식을 적용한다. 11.22의 표지 원칙은 그대로 유지한다.

| 결정 | 이유 |
|---|---|
| 07쪽에서 한 답변의 근로기준법 제23조 제1항과 절차 표를 확대하고 해설본에서 원래 화면 두 장을 제공한다. | 사용자가 요청한 실제 화면을 읽을 수 있게 하고 조문 원문과 서비스가 작성한 요약을 구분한다. |
| 08쪽에서 일상어와 조문 번호의 검색 경로를 나란히 놓고 최신 원문 확인 지점을 연결한다. 색인 단위는 같은 조문에 청크 경계를 달리 표시해 비교한다. | 질문을 분류하는 이유와 원문 인용을 위해 색인을 바꾼 이유를 한 사례로 설명한다. |

### 11.24 포트폴리오 삼성전자 SCM 조회와 검증 (2026-12-23)

[제작 계획](docs/portfolio-plan.md#6-검수와-전달)의 09–10쪽에 적용한다. 11.20의 E/F/G/H 서식과 11.22의 표지 원칙을 유지한다.

| 결정 | 이유 |
|---|---|
| 09쪽에 제안서의 분석 삽화를 넣고 재구성한 질문의 조회 기간과 집계 단위를 구분한다. 해설본에서 주별 수량과 합계를 전환한다. | 사용자가 요청한 원본 시각 자료를 활용하면서 실제 업무 화면과 수량은 제외한다. 합계에서 알 수 없는 주별 차이를 보여 준다. |
| 10쪽에 데이터 조회, 업무 지원, 시황 검색의 세 경로를 그리고 BI 엔진의 검증과 SQL 실행을 구분한다. | 두 모델의 역할과 운영 DB에 직접 접근하지 않는 설계를 설명하고, 평가셋의 SQL 생성 정확도와 후속 수주 범위를 구분한다. |

### 11.25 포트폴리오 삼성전자 온라인 상담과 제품 추천 (2026-12-26)

[제작 계획](docs/portfolio-plan.md#6-검수와-전달)의 11–12쪽에 적용한다. 11.20의 네 가지 서식과 11.22의 인물 없는 표지를 유지한다.

| 결정 | 이유 |
|---|---|
| 11쪽은 프로젝트 삽화에서 검색과 답변 부분을 보여 준다. 재구성 화면에는 두 노트북의 무게를 공통 기준선에 맞추고 막대 끝 사이에 400g을 표시한다. | 고객이 매일 노트북을 들고 다닌다는 말에서 휴대성이라는 기준을 찾고 제품 사양에서 추천 근거를 읽을 수 있다. |
| 12쪽은 하위 질의, 원질의, 답변 조건이 병렬로 처리되는 과정을 그린다. 평균 응답 시간은 같은 축에서 비교하고 LLM 호출 비용은 사전 답변 설명에 붙인다. | 검색 병렬화와 사전 답변 적용이 각각 어떤 지표를 바꿨는지 구별할 수 있다. |
| 해설본은 사양과 추천 근거를 전환하고 공개 사례의 도식 4개를 각각 확대할 수 있게 한다. | 한 장에 담기 어려운 고객 여정과 조회 단계를 원래 순서로 살펴볼 수 있다. |

### 11.26 포트폴리오 온라인 상담 5쪽 구성 (2026-12-26)

[제작 계획](docs/portfolio-plan.md#6-검수와-전달)의 11~15쪽은 11.25의 두 쪽 구성을 대체한다. 사용자가 요청한 다섯 쪽 이내의 분량과 세로 구분선, 작은 도식 글자를 적용한다.

| 결정 | 이유 |
|---|---|
| 공개 사례의 7개 절을 5쪽에 배치하고 현재 절을 상단에 강조한다. | 고객 여정, 버전별 개선, 아키텍처, 서비스 흐름을 발표 본문에서 모두 보여 준다. |
| 질문은 프로젝트 기록과 개요 PDF에서 인용한다. | 제품 추천 평가 사례, 등록된 FAQ, 시제품의 가격 문의를 구분한다. |
| 세로선을 기준으로 설명과 그림을 나눈다. 14쪽은 1차와 2차, 15쪽은 3차와 성과를 나란히 둔다. | 검색 흐름에서 달라진 분기와 응답 시간의 측정 범위를 한눈에 비교할 수 있다. |
| 기존 제목 20pt와 설명 16pt를 유지하고 이 다섯 쪽만 도식과 보조 표기에 8~11pt를 허용한다. | 원본 도식의 구성 요소와 경로를 한 장에 유지한다. 해설에서는 그림을 확대할 수 있다. |

### 11.27 포트폴리오 삼성전자 SCM 5쪽 구성 (2026-12-26)

[제작 계획](docs/portfolio-plan.md#6-검수와-전달)의 09~13쪽을 사용자가 요청한 온라인 상담 편의 2단 구성으로 확장한다. 11.26의 온라인 상담은 내용과 서식을 유지하고 14~18쪽으로 이동한다.

| 결정 | 이유 |
|---|---|
| 공개 사례의 7개 절을 5쪽에 나누고 세로선으로 설명과 도식을 구분한다. | 질문에서 평가까지 읽는 순서와 현재 절을 온라인 상담 편에 맞춘다. |
| 제안서 6쪽의 삽화와 질문, 26쪽의 복합 질문과 하위 질의 두 개를 사용한다. | 조회 조건의 추출과 서로 다른 두 View의 결합을 실제 설계 예시로 설명한다. |
| 11쪽 구성도와 12쪽 서비스 흐름도에 8~11pt 도식 글자와 모델별 범례를 적용한다. | 구성 요소와 처리 순서를 구별하고 모델의 역할과 BI 엔진의 실행 경로를 추적할 수 있다. |
| 13쪽은 학습과 추론, 개발과 운영을 나눠 그리고 평가 결과와 후속 사업 범위를 병기한다. | SQL 생성 정확도의 평가 범위와 2단계에서 다룰 기능을 구분한다. |

### 11.28 포트폴리오 국가 법령정보 검색 서비스 legalQ 3쪽 구성 (2026-12-26)

[제작 계획](docs/portfolio-plan.md#6-검수와-전달)의 07~09쪽은 삼성전자 SCM 편의 세로 구분선과 고정 제목을 유지한다. [공개 사례](https://sguys99.github.io/ko/work/legal-agentic-rag/)의 여덟 항목 중 각 쪽에서 다루는 항목에 밑줄을 긋는다.

| 결정 | 이유 |
|---|---|
| 07쪽은 실제 질문과 기존 검색의 한계를 왼쪽에, 같은 답변의 조문과 절차 표를 오른쪽에 둔다. | 한 번에 가져오던 청크 세 개로는 일곱 조문에 걸친 답변을 만들기 어려웠던 이유를 보여 준다. |
| 08쪽은 초기 적재 과정, 색인 경계와 파일 구조를 왼쪽에, 베타 서비스 아키텍처를 오른쪽에 그린다. | 법령 개정 때 실행하는 색인 갱신과 질문을 받았을 때의 조회를 구분한다. |
| 09쪽은 프롬프트의 일곱 단계와 여섯 가지 조회 경로를 나란히 놓고, 도구별로 열을 나눈다. | 첫 조회에는 채운 원, 조건부 조회에는 빈 원을 사용해 색 없이도 검증과 예외 처리를 구별할 수 있다. |
| PPTX에서는 글자와 선을 직접 편집하고 해설본에서는 다섯 도식을 확대할 수 있게 한다. | 작은 화면에서도 주석과 도구 이름을 읽고 원본 답변을 확인할 수 있다. |

### 11.29 포트폴리오 GenP 휴머노이드 제품 개발 5쪽 구성 (2026-12-31)

[제작 계획](docs/portfolio-plan.md#6-검수와-전달)의 04~08쪽은 삼성전자 SCM 편에서 정한 세로 구분선과 일곱 항목을 사용한다. 사용자가 정한 제목 **GenP 휴머노이드 제품 개발**을 다섯 쪽에 유지하고 [브랜드 체험관 도슨트 구축](https://sguys99.github.io/ko/work/docent-humanoid/)을 적용 사례로 넣는다.

| 결정 | 이유 |
|---|---|
| 04쪽은 G1 사진과 연구실 보행 시연 세 컷을 태스크 팩과 공통 코어 옆에 둔다. | 학습과 시연을 마친 생활 지원, 첫 구축을 진행 중인 도슨트, 정의 예정인 현장 감시를 구별한다. |
| 05쪽은 1단계 실행 구조와 음성 명령 하나가 관절 토크로 바뀌는 과정을 나란히 둔다. | 하드웨어가 담당하는 기능과 각 제어 계층의 출력을 연결한다. |
| 06쪽은 시연 기록과 모델 학습, 평가, 실패 장면 재수집을 연결한다. | 분리수거 예시와 별도 조작 실험의 센서 화면을 구분하고 실제 구현 성과와 확장 계획을 분리한다. |
| 07쪽은 X2 Ultra 사진, 성함을 확인하는 실제 문구와 직원의 역할을 네 단계 동선과 짝짓는다. | 관람객, 로봇, 직원이 각 지점에서 하는 일을 설명한다. |
| 08쪽은 실시간 제어와 대화 계층을 구분하고 비상정지 세 경로를 별도로 그린다. | 보행 중 거리 감지에 따른 정지와 비상정지는 복귀 조건이 다르다. 착수 당시 검수 기준은 목표로 표시한다. |

[GenP](https://sguys99.github.io/ko/work/genp-humanoid/)와 도슨트의 공개 도식 아홉 개와 1단계 실행 구조는 오프라인 해설에서 확대할 수 있다. PPTX와 PDF에 쓰는 사진 원본은 유지하고 해설에는 WebP 사본을 사용한다.

### 11.30 포트폴리오 소개와 경력 (2026-12-31)

사용자가 첨부한 [홈 소개와 경력](https://sguys99.github.io/ko/) 화면의 순서와 구성을 [제작 계획](docs/portfolio-plan.md#1-목차-확정)의 03~04쪽에 적용한다. 11.20의 네 서식을 유지하고 두 쪽 발췌본에는 E 서식을 쓴다.

| 결정 | 이유 |
|---|---|
| 03쪽은 소개문 아래에 제어/자동화부터 Physical AI까지 네 시기를 가로로 놓고 현재 시점을 강조한다. 그 아래에는 기술과 적용 분야를 다섯 행으로 정리한다. | 시기마다 어떤 문제를 풀었는지 읽고, 분야별로 사용한 기술을 찾아볼 수 있다. |
| 04쪽은 `2026.07 ~ 현재`의 GenON R&D그룹부터 입사월 역순으로 여섯 곳을 싣는다. 왼쪽에는 기간과 로고를, 오른쪽에는 부서명, 직책과 업무를 배치한다. | 재직 기간을 확인하면서 회사별로 담당한 제품과 개발 범위를 함께 읽을 수 있다. |
| 03~04쪽에서는 학력을 제외한다. 표지와 두 쪽에 인물 사진을 쓰지 않는다. | 사용자 요청에 따라 소개와 실무 경험에 지면을 할애한다. |

### 11.31 기타 프로젝트(산업용 머신러닝) (2027-01-01)

[포트폴리오 제작 계획](docs/portfolio-plan.md#1-목차-확정)의 3절은 삼성전자 SCM 사례에 쓴 두 단 구성, 세로 구분선과 일곱 항목을 유지한다. 목차의 사례 번호 11~13에 두 쪽씩 배정한다. 실제 쪽 번호는 23~28로 표시한다.

| 결정 | 이유 |
|---|---|
| 그린소재는 수작업과 자동화 비교 옆에 점도 산점도를 놓고, 다음 쪽에서 학습과 탐색 구조를 담당자의 업무 흐름과 나란히 보여 준다. | 점도 예측 한 번과 계획 전체의 시간을 구별하고, 모의시험에서 조합을 찾지 못한 두 경우를 확인할 수 있다. |
| 가격 예측은 구매 담당자가 보는 화면과 견적 검토 절차를 먼저 보여 주고, 학습 구조와 일곱 가지 실험의 오차를 다음 쪽에 배치한다. | 업무에서 모델을 사용하는 시점과 평가 조건을 각각 읽을 수 있다. |
| 절연유 진단은 시료 채취와 분석 장비 사진에 이어 정상 영역과 복원 오차를 별도로 그린다. | 모델이 검토 대상을 선별하는 원리와 담당자가 정밀진단을 결정하는 절차를 구분한다. |

### 11.32 변압기 절연유 이상탐지 (2027-01-01)

[산업용 머신러닝 13번 사례](docs/portfolio-plan.md#1-목차-확정)에 27~29쪽을 배정한다. 앞선 두 사례의 두 단 구성과 구분선을 유지한다.

| 결정 | 이유 |
|---|---|
| 27쪽에서 절연유 이상탐지 요약 20쪽의 막대 높이와 배치, 태그 경로, 두 분포 사이의 화살표를 복원한다. | 시료 비율, 레이블 누락, 시기에 따른 변화가 원본과 같은 순서로 읽힌다. 막대 높이는 개념도이며 수치는 본문에서 확인한다. |
| 28쪽은 리샘플링한 학습 표본에서 트리 분류기로 가는 경로와 원래 비율을 유지한 시험 표본의 경로를 분리한다. | 개발자가 확인한 지도학습 방식에 맞춰 XGBoost와 LightGBM을 예로 든다. 두 경로가 만나는 지점에서 레이블과 예측을 대조한다. |
| 29쪽은 원본 16쪽의 점 좌표와 13~14쪽의 Autoencoder 구조를 PowerPoint 도형으로 옮긴다. 세 쪽 모두 정상은 파란 원, 이상은 주황색 삼각형으로 나타낸다. | Deep SVDD의 정상 영역과 Autoencoder의 복원 오차를 비교할 때 시료의 종류를 모양만으로도 구별할 수 있다. 신경망과 판정 기준은 각각 편집할 수 있다. |

### 11.33 포트폴리오 소개와 경력에 컨설팅 경험 통합 (2027-01-01)

[포트폴리오 목차](docs/portfolio-plan.md#1-목차-확정)에서 기술 리더십과 컨설팅을 독립된 절로 두지 않는다. 전체 35쪽 구성에서 산업용 머신러닝 다음에 사이드 프로젝트를 배치한다.

| 결정 | 이유 |
|---|---|
| 3쪽 소개문에 기업 AI 전략과 기술 로드맵 수립을 포함하고 네 시기 연표와 역량 표는 유지한다. | 산업 현장의 모델 개발부터 기업 서비스와 휴머노이드 제품 총괄까지 담당 범위가 확장된 과정을 한눈에 보여 준다. |
| 4쪽 PwC 항목에서 과제 163건 평가, 3개년 로드맵 수립과 PoC 3건 총괄을 함께 제시한다. | 컨설팅 실적은 해당 경력에서 확인하고, 제품 책임과 운영 이관은 GenP와 온라인 상담 사례에서 확인할 수 있다. |

### 11.34 포트폴리오 개인 프로젝트와 마지막 인사 (2027-01-02)

[개인 프로젝트](docs/portfolio-plan.md#4-개인-프로젝트) 12건은 홈페이지와 같은 순서로 30~35쪽에 싣는다. 국문과 영문 모두 한 쪽에 두 건씩 왼쪽부터 읽는다.

| 결정 | 이유 |
|---|---|
| 중앙 세로선 양쪽에 같은 폭으로 16:9 화면을 한 장씩 배치한다. 화면 비율이 다르면 원본을 잘라내지 않고 여백을 둔다. | 서비스의 이름과 실제 사용 화면을 한눈에 대조하고 세부 메뉴와 결과를 보존한다. |
| 화면 아래에 순번과 프로젝트명, 웹사이트 또는 GitHub 링크를 놓고 설명과 기술 목록을 가는 선으로 구분한다. | 여섯 쪽에서 각 프로젝트의 기능과 구현 기술을 같은 위치에서 찾을 수 있다. |
| 36쪽에는 표지의 도형을 크게 넣고 Thank you와 이름만 남긴다. | 표지와 같은 시각 요소로 발표를 마무리한다. |
