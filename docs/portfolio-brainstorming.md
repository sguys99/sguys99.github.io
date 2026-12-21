# 이력서 기반 포트폴리오 제작 구상

2026-12-21 검토안. 디자인과 분량은 실제 콘텐츠를 넣은 시안을 비교한 뒤 결정한다.

**Codex로 편집 가능한 PPTX를 만들고, ChatGPT로 지원 직무에 맞는 이야기의 흐름과 디자인을 검토한다.** 제출용 PDF와 다음 개정에 사용할 생성 소스도 함께 남긴다. 기존 홈페이지와 같은 자료를 쓰면 프로젝트를 추가하거나 국문판과 영문판을 갱신할 때 수치와 표기를 맞추기 쉽다.

## 1. Codex와 ChatGPT의 역할

| 작업 | 추천 도구 | 선택 이유 |
|---|---|---|
| 지원 직무에 맞는 사례 선정 | ChatGPT | 채용 담당자와 기술 면접관의 관점에서 각각 어떤 경험을 앞에 둘지 비교하기 좋다. |
| 디자인 탐색과 초안 검토 | ChatGPT, Canva, Figma | 같은 내용을 여러 레이아웃으로 비교하고 제목이나 설명을 짧게 다듬을 수 있다. |
| 원본 대조와 국문/영문 관리 | Codex | 저장소의 경력, 프로젝트, 용어집을 함께 확인하고 두 언어에 같은 기준을 적용할 수 있다. |
| PPTX 제작과 반복 수정 | Codex, PptxGenJS | 공통 레이아웃을 재사용하고 텍스트, 도형, 차트를 PowerPoint에서 편집할 수 있게 만든다. |
| 최종 교정 | PowerPoint, ChatGPT for PowerPoint | 실제 발표 환경에서 줄바꿈과 글꼴을 확인하고 필요한 페이지만 수정한다. |

한 번에 초안을 만들고 화면에서 직접 고치는 작업은 [ChatGPT Slides](https://help.openai.com/en/articles/20001605-creating-and-collaborating-on-slides-in-chatgpt)로도 시작할 수 있다. 이 프로젝트에서는 홈페이지에 정리된 경력 자료와 도식 8건을 계속 활용할 수 있어 Codex를 주 제작 도구로 추천한다.

## 2. 디자인 시안 세 가지

세 시안에 같은 표지, 경력 요약, 프로젝트 한 장을 넣는다. 첫눈에 어떤 역할을 맡았고 어떤 변화를 만들었는지 읽히는지, PDF에서도 도식과 본문이 잘 보이는지 비교한다.

| 시안 | 표현 방식 | 잘 맞는 장면과 주의점 |
|---|---|---|
| A. Swiss Editorial Minimal | 흰 바탕, 짙은 본문, 파란 강조색, 비대칭 그리드와 넓은 여백 | 경력 요약과 인쇄용 PDF에 잘 맞는다. 비슷한 구성이 반복되면 주요 성과가 묻힐 수 있다. |
| B. Apple-inspired Minimal | 한 장에 한 메시지, 큰 제품 사진이나 숫자, 밝고 어두운 배경의 교차 | 휴머노이드 제품과 성과를 강조하기 좋다. 설명이 많은 사례는 장수가 늘어난다. |
| C. Technical Minimal | 얇은 선으로 그린 시스템 구조도, 정렬된 데이터, 기술 라벨에만 고정폭 서체 사용 | 에이전트와 로봇 제어 구조를 설명하기 좋다. 구성 요소가 많으면 핵심 설계 판단이 잘 보이지 않는다. |

**추천 조합은 A를 기본으로, 제품 소개와 성과에는 B를, 기술 도식에는 C를 적용하는 방식이다.** 로봇 사진과 서비스 실행 화면을 크게 배치한다. 도식은 사진에서 드러나지 않는 제어 방식이나 검색 과정 등 핵심 설계 결정을 설명할 때 곁들인다.

- 색상은 [홈페이지 디자인 토큰](../src/styles/tokens.css)의 흰색 `#FFFFFF`, 옅은 회색 `#F3F5F8`, 본문색 `#141A22`, 강조색 `#2B5A8A`를 우선 검토한다.
- 영문 서체 후보는 Inter와 Helvetica Neue, 국문은 Pretendard다. 다른 PC에서 글꼴이 바뀌거나 한글 줄바꿈이 달라지는지 확인한다.
- 장식용 아이콘, 반복되는 카드, 과도한 그라데이션은 줄인다. 실제 제품이나 성과를 설명하는 사진과 도식에 공간을 쓴다.

## 3. 16:9 포트폴리오 구성안

기본안은 **21장**이다. 대표 프로젝트 네 건에 9장을 배정한다. GenP는 제품 정의, 시스템 설계, 도슨트 적용 사례를 세 장에 걸쳐 소개한다. 나머지 세 서비스는 각각 두 장으로 구성한다.

| 페이지 | 주제 | 보여줄 내용 |
|---|---|---|
| 01 | 표지 | [프로필](../src/content/profile.yaml)의 이름과 직함, “Building industrial AI, from control rooms to humanoid robots.” |
| 02 | 경력 요약과 핵심 역량 | 컨설턴트로 정의한 과제, 엔지니어로 설계한 시스템, 기술 리더로 책임진 제품 |
| 03 | 경력 흐름 | 플랜트 제어에서 산업용 ML, 생성형 AI, Physical AI로 이어진 과정 |
| 04–06 | [GenP 휴머노이드](../src/content/projects/genp-humanoid.md) | 제품 정의와 공통 아키텍처, [브랜드 체험관 도슨트 로봇](../src/content/projects/docent-humanoid.md) 적용 사례 |
| 07–08 | [국가 법령정보 검색 서비스 legalQ](../src/content/projects/legal-agentic-rag.md) | 일상어 질문에서 관련 조문을 찾고 현행 원문과 출처를 확인하는 과정 |
| 09–10 | [삼성전자 SCM](../src/content/projects/samsung-scm-agent.md) | 계획 담당자의 자연어 질문과 조회 결과, Text-to-SQL 설계와 정확도 평가 |
| 11–12 | [삼성전자 온라인 상담 지원 및 제품 추천](../src/content/projects/samsung-consultation-assistant.md) | 고객 문의와 제품 추천을 처리하는 과정, 검색 병렬화와 응답 시간 개선 |
| 13 | 산업용 머신러닝 / 구매와 생산 계획 | 롯데정밀화학의 [원자재 가격 예측](../src/content/projects/lotte-price-forecasting.md)과 [그린소재 재고 조합 최적화](../src/content/projects/lotte-inventory-blend-optimization.md) |
| 14 | 산업용 머신러닝 / 설비 진단과 검사 | [변압기 절연유 데이터 기반 이상탐지](../src/content/projects/transformer-dga-anomaly-detection.md)와 [제조 외관검사 자동화](../src/content/projects/visual-inspection-platform.md) |
| 15 | 기술 리더십과 컨설팅 | 고객의 AI 과제 평가와 우선순위 결정, PoC 총괄, 제품 설계와 운영 책임 |
| 16–18 | 사이드 프로젝트 | 지식 관리와 발행, 개발과 학습, 커뮤니티와 게임 등 세 주제로 분류 |
| 19 | 연구와 지식재산 | 특허, 소프트웨어 등록, 논문과 보고서 |
| 20 | 지식 공유와 이력 | 강의, 자문, 저서, 학력과 수상을 지원 직무에 맞춰 선별 |
| 21 | 연락처 | 홈페이지, GitHub, LinkedIn |

### 대표 프로젝트 공통 작성 양식

프로젝트명, 기간, 진행 상태를 적고 아래 여섯 항목을 채운다. **자료를 정리할 때는 같은 질문을 쓰고, 발표에서는 사례마다 가장 설득력 있는 장면을 앞에 둔다.** 항목을 합치거나 근거가 없는 항목은 생략해도 된다.

| 항목 | 작성할 내용 | 기입 예시 / 삼성전자 SCM |
|---|---|---|
| 배경과 목표 | 누가 어떤 불편을 겪었고 무엇을 바꾸려 했는가? | SQL을 모르는 계획 담당자가 전문가에게 의뢰하던 데이터 조회를 직접 처리하도록 지원 |
| 내 역할과 범위 | 팀에서 책임진 결정과 직접 구현한 부분은 무엇인가? | 7명 규모 프로젝트 총괄, 서비스 구조 설계, 데이터 조회 파이프라인과 학습 스크립트 개발 |
| 핵심 설계 | 어떤 제약 때문에 이 구조를 선택했는가? 구조도나 흐름도 한 개로 설명 | 범용 모델이 엔티티 코드를 혼동해 Qwen 8B를 파인튜닝하고, 질문에서 코드 매핑과 조회까지의 흐름을 도식화 |
| 수행 과정 | 문제를 어떻게 풀고 검증했는가? 주요 단계나 시행착오를 선별 | 정확도 기준 합의 → 학습 데이터셋 구축 → 모델 학습 → 평가셋 검증 |
| 결과와 근거 | 무엇이 달라졌고 어떤 조건에서 확인했는가? | 평가셋 기준 SQL 생성 정확도 **95% 이상** 달성. 계획 담당자가 자연어로 조회하고 차트를 직접 확인 |
| 사진과 실행 화면 | 어떤 장면으로 결과를 보여줄 수 있는가? 이미지와 짧은 설명을 짝지어 준비 | 같은 질문의 입력 화면과 결과 차트를 나란히 배치하고, 직접 조회할 수 있게 된 항목을 표시 |

수행 과정은 팀이 개발하고 검증한 순서로, 흐름도는 시스템이 요청을 처리하는 순서로 구분한다. 진행 중인 프로젝트는 현재 구현한 범위와 남은 검수 기준을 따로 적는다. 수치가 없어도 실제 배포 화면이나 사용 방식의 변화로 결과를 보여줄 수 있다.

### 4–6장. GenP에서 도슨트 적용까지

세 장에 같은 프로젝트명을 유지하고, 제품 총괄(PO)로서 정한 공통 기능이 도슨트 현장의 어떤 요구와 연결되는지 보여준다.

| 페이지 | 핵심 질문 | 내용과 시각 자료 |
|---|---|---|
| 04. 제품 정의 | 여러 현장에서 공통으로 필요한 기능은 무엇인가? | 로봇 작업 사진을 크게 배치한다. 음성 대화, 이동, 조작 등 공통 기능과 현장별로 바꾸는 과업과 콘텐츠를 구분하고 PO로서 맡은 제품 정의와 로드맵 수립을 소개한다. |
| 05. 설계와 구현 | 명령이 어떻게 로봇 동작으로 이어지는가? | 관제 화면 옆에 음성 명령, 작업 실행, 상태 확인 흐름을 그린다. 로컬 서버와 로봇의 제어 역할을 나눈 이유를 설명하고 VLA 학습과 평가 과정은 짧게 덧붙인다. |
| 06. 적용 사례 | 체험관에서 관람객을 어떻게 맞이하는가? | 도슨트 사진에 환영 인사 → 성함 확인 → 기념품 전달 → 포토타임 순서를 표시한다. 현장 PM으로서 정한 다국어 안내, 충돌 방지, 비상정지 요구사항과 검수 범위를 관제 화면에 연결한다. |

**도슨트 고객사는 공개 문서와 제출용 PPT, PDF 모두 익명으로 유지한다.** 사진과 화면에서도 로고, 간판, 장소를 식별할 수 있는 단서와 관람객 얼굴을 가리거나 해당 장면을 제외한다.

### 7–12장. 서비스별 사용 장면과 설계 결정

첫 장에서는 사용자가 겪은 문제와 본인의 역할을 실제 화면으로 소개한다. 둘째 장에서는 결과를 바꾼 기술적 결정과 검증 근거에 집중한다.

| 프로젝트 | 첫 장 / 사용 장면과 역할 | 둘째 장 / 설계와 결과 |
|---|---|---|
| 07–08. legalQ | 모바일 답변에서 일상어 질문, 조문 원문, 출처를 확대한다. ML 엔지니어로서 맡은 검색 설계와 배포 범위를 밝힌다. | 관련 조문은 의미 검색으로 찾고 현행 원문은 MCP로 확인하는 과정을 그린다. 검색 대상이 법령 12개에서 약 3,046개로 확대된 과정과 베타 공개 결과를 보여준다. |
| 09–10. SCM | 계획 담당자가 질문을 입력하고 결과 차트를 확인하는 화면에 직접 개발한 조회 기능을 표시한다. | 코드 매핑에서 발생한 오류와 모델을 파인튜닝한 이유를 설명한다. 평가셋 기준 SQL 생성 정확도 **95% 이상**을 함께 표시한다. |
| 11–12. 온라인 상담 지원 및 제품 추천 | 상담 대화와 추천 결과를 연결한다. 프로젝트 총괄로서 정의한 18개 응대 시나리오 중 한 사례를 고른다. | 검색을 병렬로 실행하도록 바꾼 과정을 보여주고, 2차와 3차 버전의 평균 응답 시간 **10초 → 5초**를 비교한다. |

제작 단계에서 사용자가 제공할 참고 이미지와 파일을 우선한다. 각 화면은 질문과 결과를 읽을 수 있게 확대한다. 실제 화면을 공개하기 어려워 예시를 재구성하면 재구성 화면임을 표시한다.

### 13–14장. 산업용 머신러닝

- **구매와 생산 계획**은 시황 대시보드와 믹싱 계획 결과를 나란히 배치한다. 원자재 가격 예측은 규칙 기반 방식 대비 예측 오차(MAPE) **5.9% → 1.3%**, 재고 조합 최적화는 계획 한 건에 걸린 시간 **약 20분 → 약 10초**를 보여준다. 재고 조합을 산출한 범위는 모의시험 20건 중 18건으로 밝힌다.
- **설비 진단과 검사**는 변압기 절연유의 용존가스 분석(DGA) 데이터에서 이상을 찾는 과정과 제조 현장의 외관검사 화면을 비교한다. 전자는 준지도학습 모델 개발, 후자는 검사 설비에서 모델을 구동하고 배포하는 플랫폼 설계에 초점을 둔다.

### 15장. 기술 리더십과 컨설팅

| 역할 | 본인이 내린 결정과 책임 범위 |
|---|---|
| 컨설턴트 | [롯데정밀화학 AI 로드맵](../src/content/projects/lotte-ai-masterplan.md)에서 부문별 임원 인터뷰로 추진 방향을 정하고, 고객사가 발굴한 과제 163건을 평가해 26개 과제의 3개년 로드맵 수립 |
| 프로젝트 총괄(PM) | 고객사 AI 추진 TF와 진행 상황을 검토하고, PoC 3건의 문제 정의와 모델 선정, 학습 계획 수립을 주도 |
| 기술 리더와 제품 총괄(PO) | 삼성전자 상담 서비스의 아키텍처 설계와 운영 이관, GenP의 제품 정의와 상용화 로드맵 수립 |

### 16–18장. 사이드 프로젝트

[개인 프로젝트 12건](../src/content/personal/)을 주제별로 네 건씩 묶는다. 각 장에서 한 프로젝트의 실행 화면을 크게 보여주고 나머지 세 건은 용도 한 줄과 링크로 소개한다. 아래의 대표 화면과 분류는 제안이며 지원 직무에 따라 강조할 프로젝트를 바꿀 수 있다.

| 페이지 | 대표 화면 | 함께 소개할 프로젝트 |
|---|---|---|
| 16. 지식 관리와 발행 | [AI Daybook](../src/content/personal/ai-daybook.md)의 날짜별 AI 뉴스와 논문 선별 결과 | [AI Wiki](../src/content/personal/ai-wiki.md)의 자료 검색, [링크 다이제스트](../src/content/personal/link-digest.md)의 주간 뉴스레터, [유로 다이제스트](../src/content/personal/euro-digest.md)의 축구 브리핑 |
| 17. 개발과 학습 | [MCP Connectors](../src/content/personal/mcp-connectors.md)의 로컬 Inspector에서 도구를 실행하고 검증하는 화면 | [Oathkeeper](../src/content/personal/oathkeeper.md)의 AI 프로젝트 수주 검토(진행 중), [pyRoad](../src/content/personal/pyroad.md)의 파이썬 실습, [The Startup CTO's Handbook](../src/content/personal/startup-cto-handbook.md) |
| 18. 커뮤니티와 게임, 생활 앱 | [자랑터](../src/content/personal/jarangter.md)에서 제작자가 작품과 제작 과정을 공유하는 화면 | [런치메이트](../src/content/personal/lunchmate.md)의 메뉴 투표, [서울 창업가](../src/content/personal/seoul-founder.md)의 창업 시뮬레이션, [출근길](../src/content/personal/commute-racer.md)의 경로 선택과 기록 경쟁 |

## 4. 제작 스킬과 도구

### PowerPoint 제작 후보

| 우선순위 | 도구 | 활용 방법 |
|---|---|---|
| 1 | [Slides 스킬](https://github.com/JetBrains/skills/tree/main/slides)과 [PptxGenJS](https://github.com/gitbrent/PptxGenJS) | PPTX와 생성 소스를 함께 만들고 각 장을 렌더링해 넘침, 겹침, 글꼴 대체를 확인한다. |
| 2 | [Anthropic PPTX 스킬](https://github.com/anthropics/skills/tree/main/skills/pptx) | 기존 PPTX나 템플릿을 분석하고 레이아웃을 유지하며 수정할 때 검토한다. 도입 전 라이선스를 확인한다. |
| 3 | 개인 전용 포트폴리오 스킬 | 구성이 안정된 뒤 언어, 지원 직무, 분량에 따라 사례 선정과 파일 생성을 반복할 때 만든다. |

개인 전용 스킬을 만든다면 `/portfolio --lang en --target physical-ai`처럼 요청하는 방식을 고려한다. 아직 구현된 명령은 없다.

### 기존 스킬 활용

| 작업 | 스킬 |
|---|---|
| 아키텍처, 처리 흐름, 경력 타임라인 | `diagram-design` |
| 서체, 색상, 여백과 개인 브랜드 검토 | `minimalist-ui`, `high-end-visual-design`, `brandkit` |
| 국문 윤문 | `humanize-korean` |
| 영문 문구와 화면 최종 점검 | `antislop-copywriting`, `antislop-ui` |
| 개념 설명용 이미지가 필요한 경우 | `imagegen` |
| 기존 Google Slides 템플릿 적용과 수정 | `google-slides` |

### 플러그인과 템플릿

검토 당시 연결된 Canva, Figma, Google Drive부터 활용한다. 시안을 비교한 뒤 필요에 따라 추가 도구를 검토한다.

- [Canva](https://openai.com/business/plugins/canva/)에서 표지와 본문 구성을 빠르게 비교하고, [Figma Community](https://www.figma.com/community/search?query=minimal%20portfolio%20presentation)에서 그리드와 도식 배치를 참고한다.
- [Behance의 Swiss Portfolio](https://www.behance.net/search/projects/swiss%20portfolio%20presentation)와 [Minimal Editorial](https://www.behance.net/search/projects/minimal%20editorial%20presentation)에서 긴 경력과 숫자를 어떻게 배치했는지 살펴본다.
- 편집용 템플릿은 [Microsoft PowerPoint](https://powerpoint.cloud.microsoft/create/en/portfolio-maker/), [Canva Templates](https://www.canva.com/templates/), [Envato Elements](https://elements.envato.com/), [Slidesgo](https://slidesgo.com/), [Pitch](https://pitch.com/templates)에서 찾는다. 사용할 때는 개별 라이선스와 출처 표시 조건을 확인한다.
- 공동 편집에는 [Google Slides](https://slides.google.com/), PowerPoint 안에서 문안과 배치를 수정할 때는 [ChatGPT for PowerPoint](https://help.openai.com/en/articles/20001242-chatgpt-for-powerpoint)를 검토한다. 계정별로 제공 여부가 다를 수 있다.
- [Gamma](https://gamma.app/), [Beautiful.ai](https://www.beautiful.ai/), [SlidesGPT](https://slidesgpt.com/)는 자동으로 만든 초안과 레이아웃을 비교할 때 쓸 수 있는 후보들이다.

| 검색 목적 | 추천 검색어 |
|---|---|
| 편집 디자인 | `Swiss Style Portfolio Presentation`, `Minimal Editorial Portfolio` |
| 직무와 리더십 | `Senior Engineer Portfolio`, `Technical Leadership Portfolio` |
| 기술 사례와 구조도 | `AI Engineer Case Study Presentation`, `Minimal Architecture Presentation` |
| 색상과 서체 | `Modern Corporate Editorial Design`, `Black White Typography Presentation` |

## 5. 제작 순서와 검수 기준

1. **자료 대조**
   검토 당시 작업 폴더에는 원본 이력서 DOCX가 없었다. 제작 시 최신 이력서와 [콘텐츠 원본](../src/content/), [기본 계획](basic-plan.md)을 대조한다. 원본 이력서는 `docs/private/`에만 보관한다.
2. **사례와 시각 자료 선정**
   대표 프로젝트 공통 작성 양식을 바탕으로 사례별 강조점과 사이드 프로젝트의 대표 화면을 정한다. 제공받은 사진과 실행 화면의 출처, 사용 범위, 익명화 여부를 확인하고 시안에 쓸 장면을 고른다. 영문을 먼저 확정하고 [용어집](glossary.md)에 맞춰 국문을 작성한다.
3. **시안 비교**
   A, B, C에 같은 내용을 적용한 뒤 각 안의 장단점을 함께 제시한다. 선택한 방향으로 공통 레이아웃을 만든다.
4. **전체 제작**
   [다이어그램 데이터](../src/content/diagrams/)를 활용하고, 수정할 제목과 수치, 핵심 도형은 PowerPoint에서 개별 편집할 수 있게 만든다.
5. **검수**
   역할과 수치의 근거, 고객사 실명 공개 범위, 개인정보를 확인한다. 고객사 로고와 전화번호는 제외한다. PPTX와 PDF에서 한글 줄바꿈, 글꼴 대체, 정렬, 요소 겹침, 잘림, 링크를 확인한다.
6. **전달**
   편집용 PPTX, 제출용 PDF, 재생성에 필요한 소스 파일을 정리한다. PowerPoint에서 최종 수정한 내용은 다음 생성에도 반영되도록 원본에 맞춘다.
