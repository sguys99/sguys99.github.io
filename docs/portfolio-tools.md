# 포트폴리오 PPTX 검수 도구

2026-12-21에 Ubuntu 24.04에서 검증했다. [작업 계획](portfolio-plan.md)의 국문판과 영문판에 각각 적용한다. 생성 도구와 검수 도구는 Git에서 제외한 `_workspace/portfolio-tools/`에만 설치한다. 사이트 빌드에는 의존성을 추가하지 않는다.

## 설치 기준

- [JetBrains/skills의 Slides](https://github.com/JetBrains/skills/blob/3f53782dec7b5424bf6e8efbb90a46ee26f31798/slides/SKILL.md)는 OpenAI가 작성한 스킬이다. [Apache License 2.0](https://github.com/JetBrains/skills/blob/3f53782dec7b5424bf6e8efbb90a46ee26f31798/slides/LICENSE.txt)에 따라 로컬에서 검수 스크립트를 사용한다. 도구 자체는 배포하지 않는다. 나중에 재배포할 때는 제4조에 따라 라이선스 사본을 동봉하고 관련 고지와 해당하는 NOTICE를 유지하며 수정한 파일에 변경 사실을 표시한다.
- PPTX 생성에는 Node.js 24.21.0과 [PptxGenJS 4.0.1](https://github.com/gitbrent/PptxGenJS/tree/v4.0.1)을 사용했다. 검수에는 Python 3.12.3, uv 0.10.0과 [스크립트](https://github.com/JetBrains/skills/tree/3f53782dec7b5424bf6e8efbb90a46ee26f31798/slides/scripts)에서 불러오는 패키지를 사용했다.
- 시스템에 LibreOffice Impress 24.2.7.2(`soffice`), Poppler 24.02.0(`pdfinfo`, `pdftoppm`, `pdffonts`), Fontconfig 2.15.0(`fc-list`, `fc-match`)이 필요하다. `fc-match Inter`와 `fc-match Pretendard`가 각각 해당 글꼴을 가리키는지 확인한다.

새 환경에서는 저장소 루트에서 다음을 한 번 실행한다.

```bash
mkdir -p _workspace/portfolio-tools
cd _workspace/portfolio-tools
npm init -y
npm install --save-exact pptxgenjs@4.0.1
git clone --sparse https://github.com/JetBrains/skills.git jetbrains-skills
git -C jetbrains-skills sparse-checkout set slides
git -C jetbrains-skills checkout --detach 3f53782dec7b5424bf6e8efbb90a46ee26f31798
uv venv --python 3.12.3
uv pip install --python .venv/bin/python numpy==2.5.5 pillow==13.0.0 \
  pdf2image==1.17.1 python-pptx==1.0.2 lxml==6.2.1 \
  typing-extensions==4.16.0 xlsxwriter==3.3.7
uv pip check --python .venv/bin/python
```

## 실행과 판정

`_workspace/portfolio-tools/`에서 실행한다. 예시의 `portfolio-ko.pptx`를 검사할 파일로 바꾼다. 넘침 검사기가 임시 폴더에 확대본과 이미지를 남기므로 실행별 비공개 폴더에 모은다.

```bash
(
set -e
deck=portfolio-ko.pptx
scripts=jetbrains-skills/slides/scripts
out=$(mktemp -d "$PWD/check.XXXXXXXX")
export TMPDIR="$out"
echo "$out"
.venv/bin/python "$scripts/slides_test.py" "$deck" > "$out/overflow.log"
.venv/bin/python "$scripts/detect_font.py" "$deck" --json > "$out/fonts.json"
.venv/bin/python "$scripts/render_slides.py" "$deck" --output_dir "$out/pages"
.venv/bin/python "$scripts/create_montage.py" --input_dir "$out/pages" --output_file "$out/montage.png"
soffice "-env:UserInstallation=file://$out/lo" --headless --convert-to pdf --outdir "$out" "$deck"
pdffonts "$out/$(basename "$deck" .pptx).pdf"
grep -Fx 'Test passed. No overflow detected.' "$out/overflow.log"
.venv/bin/python -c 'import json, sys
d = json.load(sys.stdin)
sys.exit(0 if d["font_missing_overall"] == d["font_substituted_overall"] == [] else 1)' < "$out/fonts.json"
)
```

**두 검사기 모두 문제를 발견해도 종료 코드가 0이다.** 위의 성공 문구 검사와 JSON 검사를 각각 확인한다. 어느 하나라도 실패하면 `overflow.log`의 1부터 시작하는 장 번호와 이미지 경로, `fonts.json`의 `*_by_slide`를 보고 원인을 찾는다. 모아보기와 장별 PNG에서 슬라이드 내부의 겹침, 텍스트 상자 잘림과 줄바꿈을 별도로 살핀다.

| 16:9 합성 PPTX로 검증한 조건 | 확인 결과 |
|---|---|
| 영문 Inter, 국문 Pretendard, 테두리 안의 도형 | 두 검사 통과. PNG와 모아보기 생성, PDF 두 글꼴 포함 |
| 1장 오른쪽을 넘는 도형과 설치하지 않은 글꼴 | 넘침과 누락 모두 1장으로 보고 |
| 한글에도 Inter 지정 | 검사기는 이상 없음으로 보고했지만 PDF에서 Pretendard가 추가로 검출됨 |

마지막 사례처럼 문자별 글꼴 대체는 누락될 수 있다. 인도할 PDF에도 `pdffonts`를 실행해 글꼴 이름과 포함 여부(`emb`)를 대조하고, 다른 PC의 PowerPoint에서 다시 확인한다.

## 외부 도구 사용 범위

- Figma와 Canva 등 외부 도구에는 공개 자료만 입력한다. [디자인 참고 자료](portfolio-design-references.md)는 공개 미리보기에서 배치만 비교했다. 템플릿이나 사진을 복제할 때는 개별 이용 조건과 출처 표시 의무를 먼저 확인한다.
- 이력서 원본, 고객 자료, 사용 허가 내역과 미승인 시안은 로컬에서만 다룬다. 검수용 사본과 출력물도 `_workspace/`에 두고 커밋에서 제외한다. 도슨트 사례는 문구와 사진 모두에서 고객사를 식별할 단서를 제거한다.
- PPTX 제작과 검수는 현재 로컬 도구로 진행한다. 기능이 겹치는 플러그인은 설치를 보류하고, 공동 편집이 필요해지면 SlidesGPT 도입 여부를 검토한다.
