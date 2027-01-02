# tasks.md — 운영 체크리스트

공개(2026-11-12) 이후의 반복 점검, 대기 중인 작업, Backlog를 관리합니다.
단계 0~9의 구축 기록은 [`tasks-archive.md`](tasks-archive.md), 목적·범위는 [`basic-plan.md`](basic-plan.md), 항목 추가 방법은 `CLAUDE.md`의 "콘텐츠 갱신 절차"를 봅니다.
작업을 끝내면 `[x]`로 바꾸고, 새 작업은 Backlog에 추가합니다.

## 진행 현황

| 단계 | 내용 | 상태 |
|---|---|---|
| 0 | 저장소와 개발 환경 준비 | 완료 |
| 1 | 콘텐츠 작성 (영문 → 국문) | 작성 완료, 사용자 검토·자료 대기 (아래 "대기 중") |
| 2 | 디자인 콘셉트 선정 (G1) | 완료 (A + 상단 메뉴 + 중앙 정렬) |
| 3 | 세부 디자인 (G2~G6) | 완료 |
| 4 | DESIGN.md 작성 | 완료 |
| 5 | 구현: 기반 | 완료 |
| 6 | 구현: 섹션과 페이지 | 완료 (2026-11-12) |
| 7 | 검수 | 완료 (2026-11-12) |
| 8 | 배포와 공개 | 완료 (2026-11-12) |
| 9 | 운영 준비 | 완료 (2026-11-12) |

---

## 운영 체크리스트

### 콘텐츠 추가·수정 시

1. 안내형 명령으로 추가: `/add-project` (프로젝트), `/add-entry` (경력·특허·SW·논문·강의·수상·학력·개인 프로젝트). 직접 고칠 때는 CLAUDE.md "콘텐츠 갱신 절차"의 파일 표를 따름
2. 영문 먼저, 국문을 맞춤. 고객사는 기본 익명, 새 용어는 `docs/glossary.md`에 먼저 추가
3. `npm run build` 통과 (스키마 검사 → CV PDF 재생성 → 내부 링크 검사)
4. `npm run preview`로 `/`·`/ko/`, 해당 섹션, `/work/<slug>/`, `/cv/` 확인 (라이트/다크, 데스크톱/모바일)
5. `npm run format:check`
6. 작업 단위로 커밋. `master` push는 사용자가 요청할 때만 (push = 공개)

### 배포 후 확인 (`master` push마다)

- [ ] GitHub Actions `Deploy to GitHub Pages`(`.github/workflows/deploy.yml`) 성공
- [ ] `https://sguys99.github.io/`와 `/ko/`에서 바뀐 부분 확인
- [ ] CV PDF 2건이 새로 받아짐: `/cv/kwang-myung-yu-cv.pdf`, `/ko/cv/yu-kwang-myung-cv-ko.pdf`
- [ ] 케이스 스터디를 추가·수정했다면 `/work/<slug>/`와 국문 경로

### 정기 점검 (분기 1회 정도)

- [ ] GoatCounter(사이트 코드 `sguys99`, `src/layouts/Base.astro`) 집계가 들어오는지
- [ ] Google Search Console: 색인 범위, sitemap 상태 (확인 파일 `public/googlee85bfe6a00318f16.html` 유지)
- [ ] 의존성 갱신: `npm outdated` → Astro·Playwright·Prettier 업데이트 후 `npm run build`
- [ ] Node LTS(`.nvmrc`, 현재 24)와 워크플로 액션 버전 확인
- [ ] Lighthouse 재측정 (성능·접근성·SEO 95 이상, basic-plan 1.2). 저장소에 측정 스크립트는 없음

---

## 대기 중 (사용자 자료)

단계 1에서 넘어온 미완료 항목입니다. 번호는 `tasks-archive.md` 단계 1과 같습니다.

- [ ] 1.2.11 **[확인]** 영문 전체 검토. 사용자가 나중에 검토하기로 한 영문 원본은 이번에 다듬은 문구로 검토한다. 수정 사항은 국문에도 반영한다.
- [ ] 1.3.2 **[확인]** 국문 전체 검토. 이번에 다듬은 국문 문구를 영문 원본과 함께 검토한다.
- [ ] 1.5.2 **[확인]** 대표 프로젝트별 질문 (배경, 문제, 본인 역할, 접근, 성과, 공개 가능 범위). 자료에 없는 수치는 만들지 않음
  - 답변(2026-11-09): SCM SQL 정확도 "95% 이상 달성" 표기 / SCM 모델은 경력기술서 기준(Text-to-SQL Qwen 8B 파인튜닝 + 생성 Llama 3.1 70B) / 공개 범위: 성과 수치와 개념 아키텍처는 싣고, 고객 내부 용어·인프라 사양·운영 정책은 일반화 / 그린소재 재고 조합 최적화는 자료 대기(자리만) / GenP·도슨트는 진행 중이라 성과 없이 작성
- [ ] 1.5.3 케이스 스터디 영문·국문 작성 (Context → Problem → My role → Approach & Architecture → Stack → Outcome) — 6건 작성(`caseStudy` 필드). 그린소재 재고 조합 최적화는 2026-11-21 자료 받아 작성(11.14)
- [ ] 1.5.6 **[확인]** 케이스 스터디, 개인 프로젝트 문안 검토 — 사실 확인 3건 모두 맞음(2026-11-09), 개인 프로젝트 oathkeeper·lunchmate 추가와 데모 링크 3건 추가 요청. 문안 전체 검토는 1.2.11·1.3.2와 함께 나중에. 개인 프로젝트 `in-progress` 국문은 "진행 중"으로 통일(사용자 결정 2026-11-11, DESIGN.md 11.8)

---

## Backlog (공개 이후 검토)

- [ ] [포트폴리오 호환성 확인](portfolio-plan.md#6-검수와-전달). 별도 PC의 PowerPoint에서 제목과 차트 도형을 편집하고 저장한 뒤 다시 열어 확인한다.

- [x] [포트폴리오 개인 프로젝트와 마지막 인사](portfolio-plan.md#4-개인-프로젝트) (2027-01-02). 30~35쪽에 홈페이지 순서로 12건을 두 건씩 배치했다. 각 프로젝트의 실제 화면 아래에 설명과 링크, 주요 기술을 적었다. 연구와 지식재산, 지식 공유와 이력, 연락처를 빼고 36쪽은 감사 인사와 이름으로 마무리했다. 국영문 전체본과 7쪽 발췌본, 확대 가능한 HTML은 `docs/private/portfolio/31-personal/`에 보관한다.
- [x] [포트폴리오 소개와 경력에 컨설팅 경험 통합](portfolio-plan.md#1-목차-확정) (2027-01-01). 별도 리더십 페이지를 삭제하고 3쪽에 기업 AI 전략과 기술 로드맵 수립을, 4쪽 PwC 경력에 과제 163건 평가와 3개년 로드맵 수립, PoC 3건 총괄을 반영했다. 국영문 35쪽 전체본과 2쪽 발췌본은 `docs/private/portfolio/30-summary/`에 보관한다.
- [x] [변압기 절연유 이상탐지 개정](portfolio-plan.md#6-검수와-전달) (2027-01-01). 27~29쪽에 원본의 데이터 문제 도식 세 가지, 클래스 불균형 보정 후 트리 기반 지도학습, Deep SVDD와 Autoencoder 판정 기준을 담았다. 정상과 이상을 원과 삼각형으로 통일하고 신경망은 편집 가능한 도형으로 그렸다. `docs/private/portfolio/29-dga/`에 36쪽 전체본, 7쪽 산업용 머신러닝 발췌본, 3쪽 절연유 진단 발췌본과 해설을 보관한다.
- [x] [포트폴리오 기타 프로젝트(산업용 머신러닝)](portfolio-plan.md#6-검수와-전달) (2027-01-01). 사례 11~13을 그린소재 재고 조합 최적화, 원자재 가격 예측, 변압기 절연유 이상탐지 순으로 23~28쪽에 배치했다. `docs/private/portfolio/28-industrial/`에 35쪽 전체본, 국영문 6쪽 발췌본과 오프라인 해설을 보관한다.

- [x] [포트폴리오 소개와 경력 03–04쪽](portfolio-plan.md#6-검수와-전달) (2026-12-31). 3쪽에 홈 소개문과 네 시기의 가로 연표, 다섯 분야의 역량 표를 배치했다. 4쪽은 GenON부터 최신순으로 여섯 곳의 로고, 기간, 직책과 담당 업무를 실었다. 두 쪽에서 학력과 인물 사진을 제외했다. `docs/private/portfolio/27-career/`에 31쪽 전체본, 국영문 2쪽 발췌본과 오프라인 해설을 보관한다.

- [x] [포트폴리오 GenP 휴머노이드 제품 개발 04–08쪽](portfolio-plan.md#6-검수와-전달) (2026-12-31). 공통 코어, 제어 계층, 학습과 평가 3쪽에 브랜드 체험관 도슨트 적용 2쪽을 포함했다. `docs/private/portfolio/25-genp/`에 전체 30쪽과 국영문 5쪽 발췌본, 도식 10개를 확대하는 해설을 보관한다. legalQ는 09–11쪽, 삼성전자 SCM은 12–16쪽, 온라인 상담은 17–21쪽이다.

- [x] [포트폴리오 legalQ 07–09쪽](portfolio-plan.md#6-검수와-전달) (2026-12-26). 실제 질문과 답변, 초기 적재와 조·항 단위 색인, 저장소 지도, 아키텍처, 프롬프트와 여섯 조회 경로를 국영문 3쪽에 담았다. 전체 28쪽과 별도 발췌본, 확대 해설본을 검수했다.

- [x] [포트폴리오 삼성전자 SCM 09–13쪽](portfolio-plan.md#6-검수와-전달) (2026-12-26). 제안서의 매출 질문과 복합 조회, 서비스 아키텍처, 세 에이전트의 흐름, 배포와 평가 결과를 국영문 5쪽에 담았다. `docs/private/portfolio/23-scm/`에 SCM 전용 파일과 확대 해설, 전체 27쪽 비교본을 보관한다. 온라인 상담은 14–18쪽으로 이동했다.

- [x] [포트폴리오 삼성전자 온라인 상담 11–15쪽](portfolio-plan.md#6-검수와-전달) (2026-12-26). 이전 2쪽을 대체했다. 국영문 5쪽에 공개 사례의 7개 절, 프로젝트 원문 질문, 고객 여정, 버전별 개선, 주요 결정, 아키텍처, 1~3차 서비스 흐름과 성과를 반영했다. `docs/private/portfolio/22-consultation/`에 상담 전용 파일 4개와 전체 24쪽 비교본을 보관한다.

- [x] [포트폴리오 삼성전자 온라인 상담 11–12쪽](portfolio-plan.md#6-검수와-전달) (2026-12-26). 프로젝트 삽화, 가상 제품 추천 사례, 병렬 검색 구조와 버전별 변경 이유를 국영문으로 작성했다. 응답 시간과 호출 비용을 구분하고 발표자 노트에 자동 평가와 수동 검토의 범위를 적었다. 8개 덱의 비교본은 `docs/private/portfolio/21-consultation/index.html`, 국영문 해설은 같은 폴더의 `consultation-ko.html`과 `consultation-en.html`에 있다.

- [x] [포트폴리오 삼성전자 SCM 09–10쪽](portfolio-plan.md#6-검수와-전달) (2026-12-23). 제안서 삽화, 가상 주별 조회 예시, 에이전트 분기와 BI 검증, 평가 결과와 발표자 노트를 반영했다. 8개 덱에서 차트와 도형을 PowerPoint로 편집해 확인했다. 비교본은 `docs/private/portfolio/20-scm/index.html`, 국영문 상세 해설은 같은 폴더의 `scm-ko.html`과 `scm-en.html`에 있다.

- [x] [포트폴리오 legalQ 07–08쪽](portfolio-plan.md#6-검수와-전달) (2026-12-22). 국영문 E/F/G/H에 실서비스 화면과 검색 경로, 조·항 단위 색인 비교, 발표자 노트를 반영했다. 8개 덱을 PowerPoint에서 편집해 확인했다. 비교본은 `docs/private/portfolio/19-legalq/index.html`에서 열고 상세 도식 5개와 실제 답변은 같은 폴더의 `legalq-ko.html`과 `legalq-en.html`에서 읽는다.

- [x] [포트폴리오 표지와 GenP 04–06쪽](portfolio-plan.md#6-검수와-전달) (2026-12-22). E/F/G/H 국영문 표지와 제작 소스에서 인물 사진을 제외했다. GenP 실물 자료 6장과 제어, 평가, 안전 도식과 발표자 노트를 넣었다. 8개 덱을 PowerPoint에서 편집해 확인했다. 비공개 비교본과 도식 7개를 담은 해설본은 `docs/private/portfolio/18-genp/index.html`에서 연다.

- [x] [포트폴리오 전면 개정](portfolio-plan.md#1-목차-확정) (2026-12-22). 02쪽 독립 목차, 03쪽 경력 요약과 흐름, 대표 프로젝트명과 공통 항목을 고정했다. 홈페이지와 원자료로 국영문 원고와 기술 도식을 다시 만들고 승인된 프로필과 실행 화면을 넣었다. E/F/G/H 총 168쪽을 검수하고 Windows PowerPoint에서 8개 덱의 복사본을 수정해 재확인했다. 비공개 개정판은 `docs/private/portfolio/17-rewrite/index.html`에서 비교한다. 기존에 보류한 업무 사진은 제외했다.

- [x] [구판 포트폴리오 전체 제작과 전달](portfolio-plan.md#5-승인한-디자인으로-전체-제작) (2026-12-22). E/F/G/H 국문과 영문 각 21장, 총 8개 덱을 PPTX와 PDF로 제작했다. 168장의 문구, 링크, 글꼴, 이미지와 공개 범위를 대조했다. 같은 PC의 Windows PowerPoint에서 복사본을 편집하고 빈 폴더에서 전량 재생성했다. 비공개 비교 화면은 `docs/private/portfolio/16-full/index.html`에 있다.

- [x] [포트폴리오 디자인 2차 비교](portfolio-plan.md#4-디자인-시안-비교) (2026-12-22). 사진 없이 Pretendard로 다시 구성한 E/F/G/H 16장과 서식 4종을 검수했다. 비공개 검토본은 `docs/private/portfolio/15-edition/index.html`에서 연다. 사용자가 네 안을 모두 승인해 [디자인 결정](../DESIGN.md#1120-포트폴리오-디자인-승인-2026-12-22)을 기록했다. 다음은 네 가지 디자인의 국문판과 영문판 제작이다.

- [x] [포트폴리오 디자인 1차 비교](portfolio-plan.md#4-디자인-시안-비교) (2026-12-21). A/B/C와 조합안 D의 16장을 비교했다. 2026-12-22 사용자 피드백에 따라 네 안 모두 미채택.

- [x] [포트폴리오 원고](portfolio-plan.md#3-국문과-영문-원고-확정) (2026-12-21). 영문 수정 제안 3건을 포함한 국영문 21장을 승인받았다. [원고 텍스트](../src/content/portfolio.yaml)만 공개하고 사진과 캡처는 비공개로 유지한다. 다음은 디자인 시안 세 가지 비교

- [x] [포트폴리오 근거와 사진](portfolio-plan.md#2-근거와-사진-확보) (2026-12-21). 본문 21장의 근거와 이미지 후보 34건을 대조했다. 삽입용 사본 9건의 PPTX 재추출과 비공개 보관을 검증했다. 다음은 장별 영문과 국문 원고 작성 및 승인

- [x] [포트폴리오 준비와 목차 확정](portfolio-plan.md) (2026-12-21). [PPTX 검수 환경](portfolio-tools.md) 구축, [디자인 자료 비교](portfolio-design-references.md)와 외부 도구 사용 기준 정리. [목차 검토](portfolio-outline.md) 후 국문판과 영문판 모두 부록 없이 본문 21장으로 사용자 승인.

- [x] [이력서 기반 포트폴리오 작업 계획](portfolio-plan.md) 작성 (2026-12-21). 범용 AI Engineer 지원용 국문판과 영문판의 21장 구성 제안. 목차, 원고, 디자인 시안 승인 후 제작

- [x] [포트폴리오 구성안](portfolio-brainstorming.md)을 21장으로 확장 (2026-12-21). GenP와 도슨트 적용 사례 3장, 사이드 프로젝트 12건 3장, 대표 프로젝트 공통 작성 양식과 SCM 예시 추가

- [x] [포트폴리오 구성안](portfolio-brainstorming.md) 개편 (2026-12-21). 대표 프로젝트와 산업용 머신러닝을 구분하고 컨설팅 경험, 사이드 프로젝트 후보, 사진과 실행 화면 활용 계획, 도슨트 고객사 익명화 기준을 반영

- [x] [이력서 기반 포트폴리오 제작 구상](portfolio-brainstorming.md) 정리 (2026-12-21). Codex와 ChatGPT의 역할, 디자인 시안 방향 3개, 18장 구성안, 제작 도구와 검수 기준

- [x] 자랑터, 서울 창업가, 출근길의 영문·국문 소개 추가 (2026-12-08). 웹사이트가 있는 개인 프로젝트는 운영 중으로 표시하고 웹사이트 버튼만 제공

- [x] 데스크톱 홈 프로필을 74px 내려 사진 윗선을 About 라벨에 맞춤 (2026-12-08, DESIGN.md 11.19, 시안 2)

- [x] 개인 프로젝트 12건 재배치 (2026-11-26). 요청 순서와 영문/국문 이름을 적용하고 웹사이트와 저장소 링크를 갱신

- [x] Codex 작업 환경 연결 (2026-11-22). `AGENTS.md`에서 프로젝트 규칙·메모·명령을 안내하고, Claude Code와 스킬 원본 및 MCP 서버 구성을 맞춤
- [x] SCM 케이스 스터디 다이어그램 (2026-11-21, DESIGN.md 11.10): 시안 3개(g9) 중 A 회로도 선택. Architecture에 서비스 구성도, 새 섹션 Service flow에 흐름도. 공통 컴포넌트 `Diagram.astro` + `src/content/diagrams/<slug>.yaml`
- [x] 고객 상담 어시스턴트 케이스 스터디 다이어그램 (2026-11-21, DESIGN.md 11.11): 시안 g11에서 여정 B·진화 A·아키텍처 B·흐름 A 조합. 영문 제목 "AI Assistant for Customer Service". `Diagram.astro`에 `focus`·`new` 종류, 단계 띠·경로·접점·고충 말풍선·영역 메모, 자리 `problem`·`approach` 추가
- [x] 원자재 가격 예측 케이스 스터디 다이어그램 (2026-11-21, DESIGN.md 11.12): 시안 g10에서 아키텍처 A·서비스 흐름 C·실험 B 조합. 실험 결과 차트 `ResultsChart.astro` + `results` 필드(5.24.6). 영문 제목 "Raw-Material Price Forecasting and Market Dashboard", 결정 2 벤치마크 문구를 자료에 맞춤
- [x] 그린소재 재고 조합 최적화 케이스 스터디 + 다이어그램 (2026-11-21, DESIGN.md 11.14): 자료 3건으로 `caseStudy` 영문·국문 작성(기간 2024-03 – 09, Lead, 파일럿 완료). 시안 g12에서 Before → After A(Problem)·아키텍처 A·서비스 흐름 A. `Diagram.astro`에 `step`·`decision` 종류 추가
- [x] 도슨트 휴머노이드 케이스 스터디 + 다이어그램 (2026-11-21, DESIGN.md 11.13): 착수보고서·포커스 세미나로 본문 영문·국문 보강(주요 결정 4건, 검수 기준(안)). 시안 g13에서 관람 동선 A·아키텍처 A·안전 A·기종 비교 C·단계 확장 B. 새 섹션 Visitor journey·Safety, `Comparison.astro`·`RoleShift.astro`, `Diagram.astro`에 정차 지점·걷는 구간·거리 원·`ghost`·`acc` 추가
- [ ] 기종 비교 제품 사진(Unitree, AgiBot) 공개 사이트 이용 조건 확인 (11.13). 문제가 있으면 시안 B(선화)로 교체. G1 사진은 GenP 표준 구성(11.15)에도 쓰임
- [x] GenP 휴머노이드 제품 케이스 스터디 + 다이어그램 (2026-11-21, DESIGN.md 11.15): 자료 6건(`docs/project-references/genp/`)으로 본문 영문·국문 재작성(주요 결정 4건, 기술 스택 사양서 기준). 시안 g14에서 코어+프로파일 A·도메인 표 B·아키텍처 C(Phase 2·3 목표 구조)·명령에서 토크까지 A·학습 루프 C·표준 구성 C(+A 로봇 사양). 새 섹션 2개, 컴포넌트 `LayerStack`·`EpisodeLoop`·`DomainTable`·`StandardSet`, `Diagram.astro`에 `divider`·`dash`·`remote`
- [x] 법령 검색 Agentic RAG 케이스 스터디 + 다이어그램 (2026-11-22, DESIGN.md 11.16): Selected Work 3번째로 추가(소속 행 없음, Seahorse·legalQ 링크 게재 승인), 본문 영문·국문 작성(성과 정성). 시안 g15에서 실서비스 화면 C·이전 vs 이후·프롬프트 구조 B·저장소 지도 A·지식원 비교표·계층 스택·의도 6행. 새 섹션 System prompt, `RepoMap.astro`·`Screens.astro`, `Comparison.astro` 이미지 선택, `Diagram.astro`에 행 이름·척추(`texts.style`·`bullet`, `line`). Selected Work 카드 소속 없는 경우 버그 수정
- [x] AI 과제 추진 로드맵 케이스 스터디 + 다이어그램 (2026-11-22, DESIGN.md 11.17): 기존 항목 `lotte-ai-masterplan`을 대표 프로젝트 6번(원자재 가격 예측 위)으로 올리고 제목을 "AI Roadmap Consulting and PoC Delivery / AI 과제 추진 로드맵 수립 컨설팅 및 PoC 수행"으로 바꿈. 자료 3건(`docs/project-references/ai-roadmap/`)으로 본문 영문·국문 작성(역할 PM 총괄 + PoC 3건 리드, LLM 플랫폼은 한 줄). 시안 g16에서 과제 선별 B·분류 매트릭스 A·로드맵 C. 새 섹션 Roadmap, `TaskSelection`·`Quadrant`·`RoadmapGantt`
- [x] 소개·기술 문구 수정 (2026-11-22): About 영문·국문에서 GenON·GenP 이름 제외, 프로그래밍에 C#(윈도우 프로그래밍) 추가. 용어집에 Windows programming
- [x] 토큰 사용 줄이기 (2026-11-23): 지난 18개 세션을 분석한 결과 소비 원인은 스크린샷 438장(세션당 최대 81장)과 DESIGN.md 통째 조회였음. CLAUDE.md에 "문서 읽기"(`scripts/doc-section.mjs`로 절만 읽기)와 "화면 확인"(측정은 DOM, 직접 보는 이미지는 작업당 2장) 규칙을 추가하고 중복을 줄임. 무관한 스킬 18개는 자동 호출을 끔(`/이름`으로 호출 가능). superpowers 플러그인은 이 프로젝트에서 끔. 커밋 규칙은 "작업 단위로 커밋, push는 요청 시"로 통일하고 `.claude/memory/`를 삭제
- [x] **AI 흔적 제거** (2026-11-22 시작). 빌드와 서식, 영문과 국문 문구, 화면 88개 조합을 검수했다. 8.6에서 사용자가 최종 검토를 마쳐 단계 0~8을 완료했다. [단계별 체크리스트](anti-ai-slop-plan.md), [진단 보고서](anti-ai-slop-report.md)
- [ ] legalQ 화면 캡처 갱신: 서비스 화면이 바뀌면 `docs/design-drafts/g15/capture.mjs`로 다시 찍어 `src/assets/legalq/` 교체 (실서비스 질문 1회 = 일일 제한 1회)
- [ ] CV 섹션 제목 복사 텍스트 붙음 (2026-11-22 발견, 단계 3 이전부터): `/cv/` 360px에서 `h2` 안 `<small>` 건수가 inline이라 innerText와 복사가 `PATENTS7 registered, 8 filed`, `특허등록 7, 출원 8`로 붙음. 원인 `Cv.astro` 모바일 규칙 `.sec > h2 small { display: inline; margin-left }`. 원장의 같은 결함은 3.2에서 고침 (`docs/anti-ai-slop-plan.md` 3.5)
- [ ] 라틴 글자 간격 불균일 (2026-11-22 발견, 원인 미확인): 국문 CV PDF와 국문 화면에서 `S enior Data S cientist`, `Gen ON`, `Tele op`처럼 벌어지고 일부는 붙음 (기준 커밋에도 같음, `docs/anti-ai-slop-plan.md` 3.4). Pretendard 동적 서브셋의 라틴 조판 문제로 추정. Linux Chromium 캡처의 영문 다이어그램 글자(`Persisten ce`)도 같은 원인인지 함께 확인
- [ ] 국문 글꼴 빌드 서브셋 검토 (국문 홈 Pretendard 분할 441KB, 7.5)
- [ ] WebKit 글꼴 중복 요청: 영문 페이지에서 Geist를 preload(cors)와 `@font-face`로 두 번 받음(24.5KB), Pretendard 라틴 분할 1개 추가 요청(원인 미확인) (7.6)
- [ ] WebKit 국문 기간 줄바꿈: `2026.10 – 2027.01 [진행 중]`이 대시 뒤에서 꺾임(`<wbr>` 앞 여백), 넘침 없음 (7.6)
- [ ] 국문 홈 인쇄: "개인 프로젝트" 카드 머리가 5쪽 끝에 홀로 남음(Chromium이 그리드 첫 행 앞 `break-after: avoid` 무시) (7.11)
- [ ] 블로그 또는 글 목록 연결 (basic-plan 10.3 Q5: 블로그 계획 여부 결정 포함)
- [ ] 강연 자료·발표 영상 섹션
- [ ] 프로젝트 필터 상태를 주소에 반영 (공유 가능한 링크)
- [ ] 개인 도메인 연결
- [ ] Search Console 재확인: sitemap 발견 페이지 12건, 예전 블로그 주소 색인 정리, `/cv/` 색인 여부
- [ ] 저장소 About 설명 "personal blog" 교체 (문구 미정)
- [ ] Lighthouse를 실제 GitHub Pages 주소에서 재측정 (지금 값은 로컬, basic-plan 1.2)
- [ ] Lighthouse 정기 측정 자동화: GitHub Actions로 라이브 주소(`/`, `/ko/`, `/cv/`)를 매달 측정하고 95 미만이면 실패 처리 (현재 측정 스크립트 없음)
