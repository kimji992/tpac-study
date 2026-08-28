# TPAC 학습·문제풀이

자금세탁방지 업무능력 검정시험(TPAC) 대비 웹 앱입니다. 빌드 과정 없이 정적 파일만으로 동작하며, GitHub Pages에 바로 올릴 수 있습니다.

## 구성

| 파일 | 내용 |
|------|------|
| `index.html` | 앱 본체 (React + Babel CDN, 빌드 불필요) |
| `data-questions.js` | 본 시험 문제은행 173문항 (교재 근거, 정답·해설 포함) |
| `data-content.js` | 학습 콘텐츠 (개념 카드·플래시카드·요약노트·연혁표) |
| `data-tables.js` | 교재 본문 표 (세부교과목별 원문 표) |
| `data-aml-timeline.js` | AML 연혁 학습·퀴즈 (연혁표 원문) |
| `data-memorize.js` | 암기 마스터 (16개 주제 · 카드 53개 · 퀴즈 402문항) + 암기 가이드 22종 |

## 기능

- **학습하기** — 세부교과목별 ① 개념 카드(교재 목차 + 핵심 정리) ② 플래시카드(용어↔설명 뒤집기) ③ 요약노트(시험 직전 총정리)
- **문제풀이** — 세부교과목 / 과목 / 전 과목 모의고사, 5지선다 즉시 채점·해설, 진행바
- **결과** — 1,000점 환산·등급(1+·1·2·3) 판정, 세부교과목별 정답률, 오답 복습
- **암기 마스터** — 16개 주제(FATF 40권고 · FATF 조직·평가 · 과태료·벌칙 · CDD 트리거·실소유자 · 국제조약 · UN 안보리결의 · EU AMLD · 상호평가 라운드 · TBML · 업권별 위험 · 위험평가 · STR/CTR · 국내 법률체계·FIU · VASP 제재·최신 이슈 · 3단계·ML/TF/PF · OX 함정·숫자 총정리)별 암기 카드 + 전용 퀴즈 402문항 **112문항**
- **암기 가이드** — 모든 퀴즈에서 정답 확인 후 해설 아래에 표시. 왜 그 제도가 도입됐는지, 시간 흐름이 어떻게 되는지, 어떻게 외우는지를 담은 맥락 설명. 문항의 주제를 자동 판별해 해당 가이드를 연결하고, 없으면 세부교과목 가이드로 대체
- **연혁** — 국제·국내 AML/CFT 통합 연혁 63건, 시대순 학습 + 연혁 퀴즈 **74문항** (최빈출 영역)

과목 구성은 공식 배점표를 따릅니다.
- 과목① 자금세탁방지 제도 (500점): 글로벌 기준 200점 / 국내 제도 300점
- 과목② 자금세탁방지 실무 (500점): 위험과 방법 100 / 위험평가 50 / CDD 150 / CTR·STR 200

## 문항 규모

| 구분 | 문항 수 |
|------|--------|
| 본 문제은행 (영역별 시험·모의고사·랜덤) | 173 |
| 암기 마스터 (16개 주제) | 402 |
| AML 연혁 퀴즈 | 103 |
| **합계** | **678** |

모든 문항은 한국금융연수원 TPAC 교재(정정증보판 2026.4)와 AML 연혁표에서만 도출했습니다.

## 학습 기록 저장

정답·오답 이력, 주제별 정답률, 응시 기록은 브라우저의 `localStorage`에 저장됩니다(키: `tpac.study.v1`).

- 서버로 전송되지 않으며 기기·브라우저 단위로만 남습니다
- 시크릿 모드나 `file://`로 직접 열면 저장되지 않을 수 있습니다. GitHub Pages 주소로 접속하세요
- 기록은 **학습 현황 → 기록 초기화**에서 언제든 지울 수 있습니다

## 아직 채우지 못한 부분

아래는 제공된 자료에 근거가 없어 문항을 만들지 않은 항목입니다. 교재 원문을 확보하면 추가할 수 있습니다.

- FATF 개별 권고 R.18 · R.19 · R.27 · R.31 · R.33 · R.34 — 교재 3장 「R.1~R.40 완전 정리표」 필요
- UN 안보리결의 1373의 세부 내용 — 결의 목록에는 있으나 각론 설명 없음
- 과목② CDD 영역 본 문제은행 13문항 (실제 출제 15문항 / 150점) — 과목2 교재 PDF 필요

## GitHub Pages 배포 방법

1. GitHub에서 새 저장소를 만든다 (예: `tpac-study`).
2. 이 폴더의 파일 6개(`index.html`, `data-questions.js`, `data-content.js`, `data-tables.js`, `data-aml-timeline.js`, `data-memorize.js`)를 저장소 루트에 올린다.
   ```bash
   git init
   git add index.html data-questions.js data-content.js data-tables.js data-aml-timeline.js data-memorize.js README.md
   git commit -m "TPAC 학습 사이트"
   git branch -M main
   git remote add origin https://github.com/<사용자명>/tpac-study.git
   git push -u origin main
   ```
3. 저장소 **Settings → Pages** 로 이동한다.
4. **Source** 를 `Deploy from a branch`, **Branch** 를 `main` / `/ (root)` 로 설정하고 저장한다.
5. 1~2분 뒤 `https://<사용자명>.github.io/tpac-study/` 에서 접속된다.

> 모든 파일이 같은 폴더에 있어야 합니다. `index.html` 이 같은 경로의 `data-*.js` 를 불러옵니다.

## 문제·콘텐츠 추가

`data-questions.js` 의 배열에 아래 형식으로 항목을 추가하면 자동 반영됩니다.

```js
{ subject:"system", unit:"domestic", chapter:"과태료",
  q:"질문 내용",
  choices:["보기1","보기2","보기3","보기4","보기5"],
  answer:1,              // 정답 인덱스 (0~4)
  explain:"해설 내용" },
```

- `subject`: `system`(제도) | `practice`(실무)
- `unit`: `global` `domestic` `risk` `ra` `cdd` `report`

학습 콘텐츠(개념·플래시카드·요약·연혁)는 `data-content.js` 에서 수정합니다.

## 참고

학습 콘텐츠·문제는 제공된 TPAC 교재 자료에 한해 구성했습니다.
- 문제: 워드 시험문제 40문항(정답표 검증) + 과목1·과목2 PDF 예상문제
- 학습: 과목1·과목2 PDF 본문의 표·설명, AML 연혁표 PDF
법령 수치·기준은 개정될 수 있으므로 실제 응시 전 최신 공식 교재·법령으로 확인하세요.
