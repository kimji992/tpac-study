# TPAC 학습·문제풀이

자금세탁방지 업무능력 검정시험(TPAC) 대비 웹 앱입니다. 빌드 과정 없이 정적 파일만으로 동작하며, GitHub Pages에 바로 올릴 수 있습니다.

## 구성

| 파일 | 내용 |
|------|------|
| `index.html` | 앱 본체 (React + Babel CDN, 빌드 불필요) |
| `data-questions.js` | 문제은행 (교재 예상문제 기반, 정답·해설 포함) |
| `data-content.js` | 학습 콘텐츠 (개념 카드·플래시카드·요약노트·연혁표) |

## 기능

- **학습하기** — 세부교과목별 ① 개념 카드(교재 목차 + 핵심 정리) ② 플래시카드(용어↔설명 뒤집기) ③ 요약노트(시험 직전 총정리)
- **문제풀이** — 세부교과목 / 과목 / 전 과목 모의고사, 5지선다 즉시 채점·해설, 진행바
- **결과** — 1,000점 환산·등급(1+·1·2·3) 판정, 세부교과목별 정답률, 오답 복습
- **연혁표** — 국제·국내 AML/CFT 통합 연혁 (최빈출 영역)

과목 구성은 공식 배점표를 따릅니다.
- 과목① 자금세탁방지 제도 (500점): 글로벌 기준 200점 / 국내 제도 300점
- 과목② 자금세탁방지 실무 (500점): 위험과 방법 100 / 위험평가 50 / CDD 150 / CTR·STR 200

## GitHub Pages 배포 방법

1. GitHub에서 새 저장소를 만든다 (예: `tpac-study`).
2. 이 폴더의 파일 3개(`index.html`, `data-questions.js`, `data-content.js`)를 저장소 루트에 올린다.
   ```bash
   git init
   git add index.html data-questions.js data-content.js README.md
   git commit -m "TPAC 학습 사이트"
   git branch -M main
   git remote add origin https://github.com/<사용자명>/tpac-study.git
   git push -u origin main
   ```
3. 저장소 **Settings → Pages** 로 이동한다.
4. **Source** 를 `Deploy from a branch`, **Branch** 를 `main` / `/ (root)` 로 설정하고 저장한다.
5. 1~2분 뒤 `https://<사용자명>.github.io/tpac-study/` 에서 접속된다.

> 세 파일이 같은 폴더에 있어야 합니다. `index.html` 이 같은 경로의 `data-*.js` 를 불러옵니다.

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

학습 콘텐츠와 문제는 한국금융연수원 TPAC 교재(정정증보판, 2026.4 기준)를 바탕으로 재구성한 **자가학습 자료**입니다. 실제 기출문제가 아니며, 법령 수치·기준은 개정될 수 있으므로 실제 응시 전 최신 공식 교재·법령으로 확인하세요.
